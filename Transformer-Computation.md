# Transformer 完整计算过程详解

[← 模型架构、训练与推理](Training-and-Inference) · [Wiki 首页](Home)

以 **Rnj 1.5** 的公开权重为实例，按“完整流程 → 逐章公式与数值计算 → Python 验算”展开。四处 RMSNorm、Q/K Norm、YaRN 与局部注意力属于该模型的具体设计。

[配套 Python 代码与运行说明](https://github.com/lulijun1204/trainfoundry/tree/71942e3a78e31ae31d93a6e58172bb0269decc91/trainfoundry/transformer_demo)。正文代码按章节顺序共享同一会话，`MODEL_DIR` 和 `TRACE_DIR` 的设置见运行说明；数学推导及运行结果可直接阅读。

## 1. 大纲

| 章节 | 计算内容 |
| --- | --- |
| 2 | 真实模型的完整前向流程 |
| 3 | 文本、官方对话模板、特殊 token、真实 ID 与 embedding |
| 4—5 | Gemma RMSNorm、QKV 投影、32/8 GQA、QK Norm |
| 6—7 | YaRN、局部／全局 mask、softmax 与 Value 聚合 |
| 8—9 | GeGLU、四处归一化、残差、共享词表投影与 soft cap |
| 10—12 | KV Cache、成本、逐层与增量计算验算 |
| 13 | 模型版本与实现来源 |

## 2. 完整计算流程

本次计算使用 EssentialAI/rnj-1.5-instruct 的公开权重，固定版本 126e2fbce5670bbca6a0212a5c293b2e2a397bdf。完整运行 32 层、4096 隐藏维度与 128256 项词表，使用 checkpoint 原始 FP32 权重，不量化、不缩小矩阵。正文展示切片；参与计算的张量和每个点积都是完整尺寸。

```text
用户文本「我爱你」
  ↓ 官方 chat template（系统消息、BOS、角色头、EOT、assistant 前缀）
模板字符串 → 官方 BPE tokenizer → 35 个 token IDs
  ↓ E[ids]，E=[128256,4096]；embedding × √4096 = ×64
X=[35,4096]
  ↓ 依次通过全部 32 个 Transformer block
┌────────────────────────────────────────────────┐
│ input RMSNorm                                  │
│   ↓ Q/K/V 投影 → Q:32 heads，K/V:8 heads         │
│   ↓ Q Norm / K Norm（每 head 128 维）           │
│   ↓ YaRN（Q/K，前后半区配对）                   │
│   ↓ QKᵀ/√128 → 因果+局部或全局 mask → softmax │
│   ↓ 权重×V → 拼接32个head → 输出投影 Wo        │
│   ↓ post-attention RMSNorm → 加回原 X = X₁     │
│ pre-feedforward RMSNorm(X₁)                     │
│   ↓ gate/up 投影：[35,16384]                    │
│   ↓ GELU_tanh(gate) ⊙ up → down 投影           │
│   ↓ post-feedforward RMSNorm → 加回 X₁         │
└────────────────────────────────────────────────┘
  ↓ Final RMSNorm → 取最后位置4096维向量
与 embedding 共享的词表投影 → logits=[128256]
  ↓ 30×tanh(logits/30) → softmax → 完整概率分布
选择下一个 token → 检查结束条件 → 追加并使用逐层 KV Cache
```

| 项目 | 真实配置 |
| --- | --- |
| 层数 / 隐藏维度 | 32 / 4096 |
| Q heads / KV heads / head dim | 32 / 8 / 128 |
| FFN / 词表维度 | 16384 / 128256 |
| 输入长度 | 35 |
| 局部层 / 全局层 | 21 / 11 |
| 最大上下文 | 163840 |
| YaRN factor / attention_factor | 20 / 1.0 |
| 局部 block size / lookback | 4096 / 前一个 block |

注意力层型按 config.layer_types 逐层读取，不使用简单的“每三层局部加一层全局”替代。CPU 实现显式计算注意力矩阵以便观察，公开 GPU 实现可用融合内核完成相同运算；本次验证不是 GPU 吞吐测试。

```text
层号从0开始：
00: chunked_attention
01: chunked_attention
02: chunked_attention
03: full_attention
04: chunked_attention
05: chunked_attention
06: chunked_attention
07: full_attention
08: chunked_attention
09: chunked_attention
10: chunked_attention
11: full_attention
12: chunked_attention
13: full_attention
14: full_attention
15: full_attention
16: full_attention
17: full_attention
18: chunked_attention
19: full_attention
20: chunked_attention
21: chunked_attention
22: chunked_attention
23: full_attention
24: chunked_attention
25: chunked_attention
26: chunked_attention
27: full_attention
28: chunked_attention
29: chunked_attention
30: chunked_attention
31: chunked_attention
```

## 3. 文本、特殊 Token、真实 ID 与 Embedding

输入消息为 user: 我爱你。首先执行模型发布的 chat template。该模板自动加入默认系统消息和 BOS，每条完整消息后加入 EOT，最后添加尚未结束的 assistant 角色头。此处不能凭直觉在末尾额外追加 EOS，也不能在模板编码后再次自动加入 BOS。

```text
<|begin_of_text|><|start_header_id|>system<|end_header_id|>
You are rnj-1.5, a foundation model trained by Essential AI.
<|eot_id|><|start_header_id|>user<|end_header_id|>
我爱你<|eot_id|><|start_header_id|>assistant<|end_header_id|>

```

| 特殊 token | 真实 ID | 用途 |
| --- | --- | --- |
| &lt;\|begin_of_text\|&gt; | 128000 | 模板开头的 BOS |
| &lt;\|start_header_id\|&gt; | 128006 | 角色头开始 |
| &lt;\|end_header_id\|&gt; | 128007 | 角色头结束 |
| &lt;\|eot_id\|&gt; | 128009 | 消息／轮次结束；生成配置中的停止 ID |
| &lt;\|end_of_text\|&gt; | 128001 | tokenizer 的 EOS；本次生成配置也将其指定为 pad ID |

固定版本存在元数据差异：config.json 写 bos=2、eos=1、pad=0；tokenizer 的 BOS/EOS 实际为 128000/128001；generation_config.json 写 bos=128000、eos=128009、pad=128001。模板和真实编码结果决定输入 token；generation_config 决定此处的停止判断，不能混用这三组字段。

正文“我爱你”的真实编码为 [37046,103312,57668]，模板化输入则共有35项。角色名称 system/user/assistant 是普通 token 文本，角色边界才是特殊 token。token 字符串可能采用字节级可见表示；单个 token 解码并不总是独立完整字符，因此同时展示 token 字符串与解码片段。

| 位置 | ID | token字符串 | 解码片段 | 特殊 |
| --- | --- | --- | --- | --- |
| 0 | 128000 | &lt;\|begin_of_text\|&gt; | '&lt;\|begin_of_text\|&gt;' | True |
| 1 | 128006 | &lt;\|start_header_id\|&gt; | '&lt;\|start_header_id\|&gt;' | False |
| 2 | 9125 | system | 'system' | False |
| 3 | 128007 | &lt;\|end_header_id\|&gt; | '&lt;\|end_header_id\|&gt;' | False |
| 4 | 198 | Ċ | '\n' | False |
| 5 | 2675 | You | 'You' | False |
| 6 | 527 | Ġare | ' are' | False |
| 7 | 56939 | Ġrn | ' rn' | False |
| 8 | 73 | j | 'j' | False |
| 9 | 12 | - | '-' | False |
| 10 | 16 | 1 | '1' | False |
| 11 | 13 | . | '.' | False |
| 12 | 20 | 5 | '5' | False |
| 13 | 11 | , | ',' | False |
| 14 | 264 | Ġa | ' a' | False |
| 15 | 16665 | Ġfoundation | ' foundation' | False |
| 16 | 1646 | Ġmodel | ' model' | False |
| 17 | 16572 | Ġtrained | ' trained' | False |
| 18 | 555 | Ġby | ' by' | False |
| 19 | 48833 | ĠEssential | ' Essential' | False |
| 20 | 15592 | ĠAI | ' AI' | False |
| 21 | 627 | .Ċ | '.\n' | False |
| 22 | 128009 | &lt;\|eot_id\|&gt; | '&lt;\|eot_id\|&gt;' | False |
| 23 | 128006 | &lt;\|start_header_id\|&gt; | '&lt;\|start_header_id\|&gt;' | False |
| 24 | 882 | user | 'user' | False |
| 25 | 128007 | &lt;\|end_header_id\|&gt; | '&lt;\|end_header_id\|&gt;' | False |
| 26 | 198 | Ċ | '\n' | False |
| 27 | 37046 | æĪĳ | '我' | False |
| 28 | 103312 | çĪ± | '爱' | False |
| 29 | 57668 | ä½ł | '你' | False |
| 30 | 128009 | &lt;\|eot_id\|&gt; | '&lt;\|eot_id\|&gt;' | False |
| 31 | 128006 | &lt;\|start_header_id\|&gt; | '&lt;\|start_header_id\|&gt;' | False |
| 32 | 78191 | assistant | 'assistant' | False |
| 33 | 128007 | &lt;\|end_header_id\|&gt; | '&lt;\|end_header_id\|&gt;' | False |
| 34 | 198 | Ċ | '\n' | False |

```python
import torch
from trainfoundry.transformer_demo.real_model import Checkpoint, tokenize_chat
# MODEL_DIR 指向固定版本模型快照；TRACE_DIR 指向同一次真实计算的产物目录。
checkpoint = Checkpoint(MODEL_DIR)
tokenizer, ids, token_report = tokenize_chat(MODEL_DIR, "我爱你")
print("正文IDs:", token_report["raw_text_ids"])
print("模板IDs:", ids)
embedding_trace = torch.load(TRACE_DIR / "prefill/embedding.pt", weights_only=True)
embedding = checkpoint.weight("model.embed_tokens.weight")[torch.tensor(ids)]
torch.testing.assert_close(embedding, embedding_trace["embedding"])
print("完整 embedding shape:", tuple(embedding.shape))
print("正文3个token，每行展示前8维:", embedding[27:30, :8])
```

```text
正文IDs: [37046, 103312, 57668]
模板IDs: [128000, 128006, 9125, 128007, 198, 2675, 527, 56939, 73, 12, 16, 13, 20, 11, 264, 16665, 1646, 16572, 555, 48833, 15592, 627, 128009, 128006, 882, 128007, 198, 37046, 103312, 57668, 128009, 128006, 78191, 128007, 198]
完整 embedding shape: (35, 4096)
正文3个token，每行展示前8维: tensor([[ 5.0952e-04, -8.0568e-04, -1.3155e-04,  9.9362e-04,  5.6416e-04,
          3.8389e-04,  1.4418e-03, -1.4153e-04],
        [ 8.2790e-04, -2.1979e-04, -6.0769e-04,  8.2081e-04, -8.4449e-04,
          3.4227e-04, -4.0231e-05, -3.8462e-04],
        [ 1.5136e-04, -2.6314e-04, -2.1885e-04,  6.8755e-05,  1.8739e-04,
          2.8026e-04,  4.3502e-04,  1.4365e-04]])
```

$$
E[ids_{27:30},0:8]=\begin{bmatrix}0.00051 & -0.00081 & -0.00013 & 0.00099 & 0.00056 & 0.00038 & 0.00144 & -0.00014\\0.00083 & -0.00022 & -0.00061 & 0.00082 & -0.00084 & 0.00034 & -0.00004 & -0.00038\\0.00015 & -0.00026 & -0.00022 & 0.00007 & 0.00019 & 0.00028 & 0.00044 & 0.00014\end{bmatrix}
$$

$$
E\in\mathbb{R}^{128256\times4096},\quad X=64E[ids]\in\mathbb{R}^{35\times4096}
$$

此处64倍缩放是公开推理结构的一部分。特殊 token 与普通 token 都查询同一个真实 embedding 矩阵；它们不会绕过 Transformer。

## 4. RMSNorm：真实4096维向量与权重偏移

RMSNorm用于控制每个token隐藏向量的数值尺度，避免尺度变化直接放大后续投影和注意力分数。它沿特征维归一化，不混合不同token，不减去均值；可学习的gamma再调整各维尺度。因此它不是给向量补充位置信息，也不是把向量变成概率。

$$
r_t=\sqrt{\frac1{4096}\sum_{j=0}^{4095}X_{t,j}^2+10^{-6}},\quad Z_{t,j}=\frac{X_{t,j}}{r_t}(1+w_j)
$$

该模型使用 Gemma 风格 RMSNorm：checkpoint 存储 w，真正的缩放参数是 gamma=1+w。不能把 w 直接当 gamma。以下选最后一个输入位置，分母使用全部4096项，结果只展示前8维。

```python
from trainfoundry.transformer_demo.real_model import rms_norm
c = checkpoint.config
layer0 = torch.load(TRACE_DIR / "prefill/layer_00.pt", weights_only=True)
x = layer0["input"][-1]
norm_weight = checkpoint.weight("model.layers.0.input_layernorm.weight")
mean_square = x.square().mean()
denominator = torch.sqrt(mean_square + c["rms_norm_eps"])
z = rms_norm(x, norm_weight, c["rms_norm_eps"])
print("求和项数:", x.numel(), "平方均值:", mean_square.item(), "分母:", denominator.item())
print("w[:8]:", norm_weight[:8], "gamma[:8]:", 1 + norm_weight[:8])
print("Z[:8]:", z[:8])
torch.testing.assert_close(z, layer0["norm"][-1])
```

```text
求和项数: 4096 平方均值: 0.0023702429607510567 分母: 0.048695411533117294
w[:8]: tensor([0.0355, 0.1222, 0.0851, 0.1284, 0.1184, 0.1590, 0.3486, 1.2837]) gamma[:8]: tensor([1.0355, 1.1222, 1.0851, 1.1284, 1.1184, 1.1590, 1.3486, 2.2837])
Z[:8]: tensor([-0.6925, -0.4802,  0.4203, -3.0668, -1.0311,  1.6488,  0.6194, -6.3089])
```

把本次真实数值代入第0维；以下数字为显示时舍入，代码仍使用完整FP32数值：

$$
Z_{34,0}=\frac{-0.032566812}{0.048695412}\times(1.0355312)\approx -0.69254881
$$

## 5. QKV、GQA 与 QK Norm

$$
Q=ZW_Q^T,\ K=ZW_K^T,\ V=ZW_V^T
$$

$$
W_Q:[4096,4096],\quad W_K,W_V:[1024,4096]
$$

PyTorch checkpoint 的线性权重按 [输出维度,输入维度] 存储，因而行向量计算是 Z @ W.T。Q 重排为 [35,32,128]，K/V 重排为 [35,8,128]；每4个 Query head 共享一组 KV。随后对每个128维 Q/K head 再做 Gemma RMSNorm，V 不做这次归一化。

```python
weight_q = checkpoint.weight("model.layers.0.self_attn.q_proj.weight")
terms = layer0["norm"][-1] * weight_q[0]
computed = terms.sum()
print("Q最后位置head0维度0：4096项求和 =", computed.item())
print("前8项贡献（不是全部求和项）:", terms[:8])
print("真实投影结果:", layer0["q"][-1,0,0].item())
torch.testing.assert_close(computed, layer0["q"][-1,0,0], atol=1e-4, rtol=1e-4)
print("Q/K:", tuple(layer0["q"].shape), tuple(layer0["k"].shape))
print("Q Norm前后，head0前8维:", layer0["q"][-1,0,:8], layer0["q_norm"][-1,0,:8])
```

```text
Q最后位置head0维度0：4096项求和 = -0.6151978969573975
前8项贡献（不是全部求和项）: tensor([ 0.0178,  0.0061,  0.0099, -0.0596, -0.0721, -0.0561, -0.0055, -0.1170])
真实投影结果: -0.6152000427246094
Q/K: (35, 32, 128) (35, 8, 128)
Q Norm前后，head0前8维: tensor([-0.6152,  0.8573,  0.4799, -0.6862,  0.1045, -0.5802, -0.0501,  0.8071]) tensor([-0.2330,  0.3546,  0.1363, -0.2914,  0.0420, -0.2147, -0.0140,  0.3384])
```

## 6. YaRN：完整频率表与位置旋转

$$
\omega_i=10000^{-2i/128},\quad \omega_i'=\omega_i(1-r_i)+\frac{\omega_i}{20}r_i
$$

$$
c(\beta)=\frac{128\ln(8192/(2\pi\beta))}{2\ln10000},\quad a=\max(0,\lfloor c(64)\rfloor),\quad b=\min(127,\lceil c(1)\rceil),\quad r_i=\operatorname{clip}\left(\frac{i-a}{b-a},0,1\right)
$$

r_i 是按原生长度8192、beta_fast=64、beta_slow=1计算的截断线性过渡权重。模型按前后半区配对：(0,64)、(1,65)…(63,127)，不是相邻坐标配对。两个层型使用各自配置，此版本两组参数相同。

$$
q'_i=q_i\cos(p\omega_i')-q_{i+64}\sin(p\omega_i'),\quad q'_{i+64}=q_{i+64}\cos(p\omega_i')+q_i\sin(p\omega_i')
$$

固定版本显式设置 attention_factor=1.0，因此不能把博客示意中的1.2906直接乘到Q/K。本讲稿以固定 checkpoint 配置及公开推理实现为准。

```python
from trainfoundry.transformer_demo.real_model import yarn_parameters
frequency, factor = yarn_parameters(c, c["layer_types"][0])
print("全部64个频率:", frequency)
print("attention_factor:", factor)
p = len(ids) - 1
q = layer0["q_norm"][p,0]
angle = p * frequency[0]
pair = torch.stack((q[0]*angle.cos()-q[64]*angle.sin(),
                    q[64]*angle.cos()+q[0]*angle.sin()))
print("位置:", p, "坐标对(0,64)旋转前:", q[[0,64]], "旋转后:", pair)
torch.testing.assert_close(pair, layer0["q_rotated"][p,0,[0,64]])
```

```text
全部64个频率: tensor([1.0000e+00, 8.6596e-01, 7.4989e-01, 6.4938e-01, 5.6234e-01, 4.8697e-01,
        4.2170e-01, 3.6517e-01, 3.1623e-01, 2.7384e-01, 2.3714e-01, 2.0535e-01,
        1.7783e-01, 1.5399e-01, 1.3335e-01, 1.1548e-01, 1.0000e-01, 8.6596e-02,
        7.4989e-02, 6.4938e-02, 5.6234e-02, 4.7155e-02, 3.9499e-02, 3.3048e-02,
        2.7617e-02, 2.3048e-02, 1.9208e-02, 1.5983e-02, 1.3278e-02, 1.1010e-02,
        9.1124e-03, 7.5253e-03, 6.2000e-03, 5.0948e-03, 4.1744e-03, 3.4093e-03,
        2.7742e-03, 2.2482e-03, 1.8133e-03, 1.4546e-03, 1.1595e-03, 9.1737e-04,
        7.1932e-04, 5.5787e-04, 4.2679e-04, 3.2082e-04, 2.3559e-04, 1.6744e-04,
        1.1333e-04, 7.0720e-05, 3.7495e-05, 3.2469e-05, 2.8117e-05, 2.4348e-05,
        2.1085e-05, 1.8259e-05, 1.5811e-05, 1.3692e-05, 1.1857e-05, 1.0268e-05,
        8.8914e-06, 7.6996e-06, 6.6676e-06, 5.7739e-06])
attention_factor: 1.0
位置: 34 坐标对(0,64)旋转前: tensor([-0.2330, -1.4975]) 旋转后: tensor([0.9900, 1.1474])
```

## 7. 真实 Attention 矩阵：Mask、Softmax 与 Value

$$
S_{h,t,s}=\frac{\sum_{j=0}^{127}Q'_{t,h,j}K'_{s,\lfloor h/4\rfloor,j}}{\sqrt{128}},\quad A=\operatorname{softmax}(S+M),\quad O=AV
$$

全局层允许 s≤t；局部层额外要求 s≥(floor(t/4096)−1)×4096。35个输入 token 都位于首个 block，因此本次局部层与全局层的可见位置相同，但代码仍按真实层型构造 mask。边界测试另外覆盖4095、4096、8191、8192位置，不用短输入结果证明长上下文边界正确。

```python
h, t, s = 0, len(ids)-1, 0
terms128 = layer0["q_rotated"][t,h] * layer0["k_cache"][s,h//4]
score = terms128.sum() / c["query_pre_attn_scalar"]**0.5
print("128项求和的缩放分数:", score.item())
torch.testing.assert_close(score, layer0["scores"][h,t,s], atol=1e-4, rtol=1e-4)
print("完整矩阵shape:", tuple(layer0["scores"].shape))
print("head0最后4个query/最后4个key分数切片:", layer0["scores"][0,-4:,-4:])
print("同位置mask:", layer0["mask"][-4:,-4:])
print("最后query对全部35个key的权重:", layer0["attention"][0,-1])
weighted_value = (layer0["attention"][0,-1,:,None] * layer0["v_cache"][:,0]).sum(0)
print("对全部key聚合后的前8维:", weighted_value[:8])
torch.testing.assert_close(weighted_value, layer0["heads"][-1,0], atol=1e-4, rtol=1e-4)
```

```text
128项求和的缩放分数: -0.31712090969085693
完整矩阵shape: (32, 35, 35)
head0最后4个query/最后4个key分数切片: tensor([[ 2.4172,  1.1753,  3.3155,  2.1654],
        [ 3.5029,  2.0339,  2.5925,  2.9306],
        [ 2.9746,  1.5474,  2.7422,  2.5374],
        [-0.3081,  0.2210,  1.4088, -2.6352]])
同位置mask: tensor([[ True, False, False, False],
        [ True,  True, False, False],
        [ True,  True,  True, False],
        [ True,  True,  True,  True]])
最后query对全部35个key的权重: tensor([0.0208, 0.0291, 0.0193, 0.1412, 0.0019, 0.0098, 0.0026, 0.0458, 0.0028,
        0.0026, 0.0007, 0.0003, 0.0013, 0.0005, 0.0010, 0.0062, 0.0297, 0.0024,
        0.0017, 0.0156, 0.0702, 0.0023, 0.0713, 0.0297, 0.0245, 0.1196, 0.0019,
        0.0298, 0.0632, 0.0147, 0.0622, 0.0210, 0.0356, 0.1167, 0.0020])
对全部key聚合后的前8维: tensor([-2.1150,  5.7496,  1.2296, -2.0088,  2.4573, -0.1959,  9.3320,  1.1175])
```

$$
S_{h=0,31:35,31:35}=\begin{bmatrix}2.41725 & 1.17532 & 3.31550 & 2.16540\\3.50289 & 2.03388 & 2.59249 & 2.93063\\2.97462 & 1.54742 & 2.74215 & 2.53744\\-0.30809 & 0.22095 & 1.40882 & -2.63522\end{bmatrix}
$$

$$
A_{h=0,31:35,31:35}=\begin{bmatrix}0.03803 & 0.00000 & 0.00000 & 0.00000\\0.11753 & 0.02705 & 0.00000 & 0.00000\\0.06486 & 0.01556 & 0.05140 & 0.00000\\0.02096 & 0.03557 & 0.11667 & 0.00204\end{bmatrix}
$$

权重沿全部可见 key 归一化，不能只对上面的4×4切片做softmax来替代真实结果。拼接32个128维head后回到4096维，经过Wo投影、post-attention RMSNorm，再加回原始输入。

$$
X_1=X+\operatorname{RMSNorm}_{post-attn}(\operatorname{Concat}(O)W_O^T)
$$

## 8. GeGLU、四处 Norm 与两次残差

$$
U=\operatorname{RMSNorm}_{pre-ffn}(X_1),\quad G=\operatorname{GELU}_{tanh}(UW_g^T),\quad B=UW_u^T
$$

$$
Y=(G\odot B)W_d^T,\quad X_2=X_1+\operatorname{RMSNorm}_{post-ffn}(Y)
$$

$$
\operatorname{GELU}_{tanh}(x)=\frac{x}{2}\left[1+\tanh\left(\sqrt{2/\pi}(x+0.044715x^3)\right)\right]
$$

Wg/Wu 均为 [16384,4096]，Wd 为 [4096,16384]。tanh近似是该模型明确选择的激活定义，不替换成另一种GELU。每个block共有input、post-attention、pre-feedforward、post-feedforward四处RMSNorm；Q/K Norm是额外的head内归一化。

```python
down_weight = checkpoint.weight("model.layers.0.mlp.down_proj.weight")
ffn_terms = layer0["product"][-1] * down_weight[0]
print("down投影一个输出分量的16384项求和:", ffn_terms.sum().item())
print("gate/up/product，各展示前8维:")
for name in ["gate_pre", "gate", "up", "product", "down", "post_ffn", "output"]:
    print(name, tuple(layer0[name].shape), layer0[name][-1,:8])
torch.testing.assert_close(ffn_terms.sum(), layer0["down"][-1,0], atol=1e-4, rtol=1e-4)
torch.testing.assert_close(layer0["output"], layer0["residual1"]+layer0["post_ffn"])
```

```text
down投影一个输出分量的16384项求和: 1.1890575885772705
gate/up/product，各展示前8维:
gate_pre (35, 16384) tensor([-1.4890e+00,  3.9382e-01, -8.6890e-01, -1.3304e+00, -6.8308e-01,
        -1.3065e+00, -6.1357e-26, -1.0411e+00])
gate (35, 16384) tensor([-1.0184e-01,  2.5721e-01, -1.6733e-01, -1.2223e-01, -1.6896e-01,
        -1.2525e-01, -3.0679e-26, -1.5520e-01])
up (35, 16384) tensor([-1.4497e+00,  2.8575e-01, -4.6291e-03, -5.8574e-01, -1.4239e-01,
         5.7088e-01, -1.2532e-26,  1.4573e-01])
product (35, 16384) tensor([ 0.1476,  0.0735,  0.0008,  0.0716,  0.0241, -0.0715,  0.0000, -0.0226])
down (35, 4096) tensor([ 1.1891, -0.7645, -1.1751,  0.0434, -0.1732, -0.5462,  0.8484,  3.4302])
post_ffn (35, 4096) tensor([ 0.0261, -0.0149, -0.0127,  0.0012, -0.0030, -0.0107,  0.0104,  0.1529])
output (35, 4096) tensor([-0.0121, -0.0361,  0.0036, -0.0875, -0.0454,  0.0485,  0.0280, -0.0312])
```

## 9. 真实词表输出与结束条件

$$
h=\operatorname{RMSNorm}_{final}(X_{32})_{T-1},\quad \ell=hE^T,\quad \hat\ell=30\tanh(\ell/30),\quad p=\operatorname{softmax}(\hat\ell)
$$

该checkpoint没有独立的lm_head权重，词表投影与embedding共享。公开推理路径在这里直接计算hEᵀ再做soft cap，没有额外除以64。不能把训练侧示意公式直接拼接到发布权重的推理路径。所有128256个logits都参与softmax；这里只列概率最高的10项。

```python
output = torch.load(TRACE_DIR / "prefill/output.pt", weights_only=True)
probabilities = output["probabilities"]
top = probabilities.topk(10)
print("完整logits维度:", output["logits"].shape, "概率和:", probabilities.sum().item())
for index, probability in zip(top.indices.tolist(), top.values.tolist(), strict=True):
    print(index, repr(tokenizer.decode([index])), probability)
new_id = int(probabilities.argmax())
print("greedy下一token:", new_id, repr(tokenizer.decode([new_id])))
```

```text
完整logits维度: torch.Size([128256]) 概率和: 1.0001083612442017
37046 '我' 0.47954556345939636
109122 '谢' 0.23264910280704498
101600 '很' 0.03845518082380295
40 'I' 0.03794154152274132
99750 '感' 0.027902932837605476
57668 '你' 0.027789928019046783
111358 '作为' 0.02259092964231968
108008 '非常' 0.020001040771603584
33764 '对' 0.009692277759313583
31809 '小' 0.005131197161972523
greedy下一token: 37046 '我'
```

本次实际选择 token 37046，解码片段为 '我'。此处显式采用greedy argmax。generation_config的停止ID为128009；只有生成该ID才按此条件结束。输入已有EOT只是历史消息边界，不会阻止新assistant继续生成。

## 10. KV Cache：真实32层的增量验证

每层缓存旋转后的K与V，各为 [35,8,128]。追加1个token后，每层只计算新位置的投影、注意力和FFN，查询已有KV；本次累计缓存变为 [36,8,128]。位置必须从35继续，不能重新从0开始。

$$
K^{new}=\operatorname{Concat}(K^{old},k_{35}),\quad V^{new}=\operatorname{Concat}(V^{old},v_{35})
$$

```python
decode0 = torch.load(TRACE_DIR / "decode/layer_00.pt", weights_only=True)
decode_output = torch.load(TRACE_DIR / "decode/output.pt", weights_only=True)
print("新增Q:", decode0["q"].shape, "累计K:", decode0["k_cache"].shape)
print("decode分数矩阵:", decode0["scores"].shape)
print("decode完整logits:", decode_output["logits"].shape)
```

```text
新增Q: torch.Size([1, 32, 128]) 累计K: torch.Size([36, 8, 128])
decode分数矩阵: torch.Size([32, 1, 36])
decode完整logits: torch.Size([128256])
```

真实权重下，增量路径与36-token完整重算的全部128256个最终logits对照，最大绝对误差为 8.0108643e-05，通过 atol=rtol=1e-3 的FP32检查。这里保留全部缓存以便观察；长序列生产实现可按局部mask淘汰不再需要的局部KV。

## 11. 真实容量与算力账本

$$
\operatorname{KVBytes}=2LBTH_{kv}D_hs
$$

该版本21个局部层、11个全局层。全部保留KV时按32层计；实现局部缓存淘汰后，全局层仍随T增长，局部层最多保留当前及前一block，长度上界8192。FP32每元素4bytes；BF16是2bytes，需要明确计算口径。

```python
local = c["layer_types"].count("chunked_attention")
global_layers = c["layer_types"].count("full_attention")
t, bytes_per_element = len(ids), 4
actual = 2*c["num_hidden_layers"]*t*c["num_key_value_heads"]*c["head_dim"]*bytes_per_element
long_t = 32768
all_kept = 2*32*long_t*8*128*2
evicted_upper = 2*(global_layers*long_t+local*8192)*8*128*2
print("本次35-token FP32 KV bytes:", actual)
print("32k BF16 全保留GiB:", all_kept/2**30)
print("32k BF16局部淘汰后上界GiB:", evicted_upper/2**30)
```

```text
本次35-token FP32 KV bytes: 9175040
32k BF16 全保留GiB: 4.0
32k BF16局部淘汰后上界GiB: 2.03125
```

$$
\operatorname{FLOPs}_{QK^T+AV}\approx4BH_qT^2D_h\ (full\ prefill),\quad4BH_qTD_h\ (single\ query)
$$

乘加计2 FLOPs，上式排除投影、softmax和FFN，并按完整稠密矩阵而非只算下三角计数。局部层按其真实可见范围计算；减少KV head会减少缓存，但不会同比减少所有Q heads对应的注意力乘法。

## 12. 完整张量与验证结果

| 验证项 | 结果与范围 |
| --- | --- |
| 真实输入 | 官方模板与tokenizer，35 tokens |
| 真实参数 | 8,310,501,376 个FP32参数，完整32层 |
| 解码器对照 | 32层逐层对照Transformers Gemma3DecoderLayer；最大误差 0 |
| YaRN | 完整64频率对照Transformers YaRN函数，两种层型均通过 |
| 局部mask边界 | 4095 / 4096 / 8191 / 8192 的精确可见位置 |
| KV Cache | 全部输出logits对照完整重算；最大误差 8.0108643e-05 |
| 文档切片 | 仅展示切片；实际求和项数4096、128、16384保持完整 |

每层完整中间张量保存在layer_00.pt至layer_31.pt，输入与最终输出另存；不只保存正文里的前8维。逐层参考对照使用相同真实权重，并显式传入Rnj的mask与YaRN结果。它验证解码器运算，不声称已运行vLLM的GPU融合内核，也不代表完成160k长上下文基准测试。

## 13. 固定版本与实现来源

模型与tokenizer：https://huggingface.co/EssentialAI/rnj-1.5-instruct/tree/126e2fbce5670bbca6a0212a5c293b2e2a397bdf

公开Rnj结构：https://github.com/vllm-project/vllm/blob/410f6da5c4bb62010728502035bee1b5f0eab2ac/vllm/model_executor/models/rnj1.py

YaRN实现：https://github.com/vllm-project/vllm/blob/410f6da5c4bb62010728502035bee1b5f0eab2ac/vllm/model_executor/layers/rotary_embedding/yarn_scaling_rope.py

本次参考运算环境：PyTorch 2.13.0、Transformers 5.17.0、Safetensors 0.8.0。公开checkpoint、运行时源码与原博客示意不同的地方，正文均按明确的固定版本说明。
