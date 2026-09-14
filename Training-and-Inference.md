# 模型架构、训练与推理

[← 返回 Wiki 首页](Home)

数据平台的终点不是“生成若干文件”，而是向训练和评测提供稳定、可解释的 Tensor Batch；模型系统的输出也不只是权重，而是带完整血缘的 Model Artifact、EvalRun 和问题样本。两侧通过版本化数据合同连接。

## 1. 数据到训练的合同

不同训练阶段需要不同语义字段：

| 类型 | 典型样本 | 关键处理 |
|-|-|-|
| Pretrain | 连续文本或文档片段 | Tokenize、截断、拼接、因果 Loss Mask |
| SFT | 指令、上下文、回答 | 模板化、角色边界、只对目标回答计算 Loss |
| Preference | Prompt、chosen、rejected | 成对完整性、相同上下文、偏好来源与置信度 |
| Vision/Multimodal | 图像或视频、文本、标签 | Processor、尺寸与帧采样、跨模态对齐、任务标签 |

从 DatasetVersion 到 Tensor 的职责通常拆分为：

1. Reader 按 Manifest 与 split 读取样本。
2. Tokenizer 或 Processor 把原始语义映射为模型输入。
3. Sampler 决定顺序、混合比例和分布式 rank 的样本集合。
4. Collator 做动态 Padding、Packing 和 Batch 组装。
5. 生成 attention_mask、position_ids、labels 与 loss_mask。
6. 训练循环将 Batch 移到设备，执行前向、反向与更新。

Tokenizer、模板、最大长度、截断策略和 Collator 都会改变训练语义，因此必须版本化，并进入 TrainingRun 的 fingerprint。

## 2. Batch 构造

Padding 将不同长度样本补到统一 Shape，但会产生无效计算。Bucketing 把相近长度样本放在一起，减少 Padding。Packing 将多个短样本拼入固定长度序列，提高 Token 利用率，但必须正确处理样本边界、位置编码与 Loss Mask。

分布式读取还要保证：

- 各 rank 的样本不重复且总体不遗漏。
- 固定 Seed 在恢复后生成相同顺序。
- 梯度累积期间的有效 Token 数可比较。
- 最后一个不完整 Batch 的处理策略明确。
- 混合数据集的采样权重与实际曝光量可观测。

## 3. Decoder-only Transformer

完整公式、真实矩阵计算与 Python 示例见 [Transformer 完整计算过程详解](Transformer-Computation)，以 Rnj 1.5 的公开权重贯穿文本编码、全部 32 层和 KV Cache 验证。

设输入 Token 数为 T，隐藏维度为 D。Token Embedding 将 token_id 映射为 T × D 的向量，位置编码加入顺序信息。每个 Transformer Block 通常包含：

1. Normalization。
2. Masked Self-Attention：每个位置只能读取自身和之前位置。
3. Residual Connection。
4. MLP 或门控前馈网络。
5. 第二条 Residual Connection。

Self-Attention 将输入投影为 Q、K、V，多头并行计算相关性；Causal Mask 阻止未来信息泄漏。最后的 LM Head 将隐藏状态映射为词表大小的 logits，交叉熵衡量目标 Token 的负对数似然。

注意力的直接计算量随序列长度近似按 T² 增长。长上下文会同时增加激活、通信和 KV Cache 成本，因此序列长度是数据、训练与推理共同的系统参数。

## 4. 视觉与多模态模型

CNN 通过局部卷积与层级特征提取建模图像；ViT 将图像切分为 Patch，把每个 Patch 投影为 Token 后使用 Transformer。CLIP 使用图像编码器和文本编码器，把匹配图文拉近、不匹配图文推远。

多模态生成模型常见链路是：

~~~mermaid
flowchart LR
    I[Image / Video] --> E[Vision Encoder]
    E --> P[Projector / Resampler]
    P --> L[Language Model]
    T[Text Tokens] --> L
    L --> O[Text or Structured Output]
~~~

Projector 负责把视觉特征映射到语言模型隐藏空间。训练数据必须明确媒体与文本的对齐关系、媒体采样策略、特殊 Token、Loss 计算范围和缺失模态处理。

## 5. PyTorch 训练循环

最小训练循环由以下状态组成：

- nn.Module 中的参数与缓冲区。
- 前向计算生成 logits 与 loss。
- Autograd Graph 记录可微操作。
- backward 计算梯度。
- Optimizer 更新参数。
- Scheduler 调整学习率。
- Checkpoint 保存恢复所需的模型、优化器、调度器、随机数与数据位置。

正确的更新顺序通常是清空梯度、前向、缩放后的反向、梯度裁剪、优化器更新和学习率更新。混合精度降低显存与带宽压力，但需要处理数值范围和 loss scaling。

可复现 Checkpoint 不应只保存模型权重。它还要绑定代码版本、容器镜像、超参数、DatasetVersion、Tokenizer/Processor、分布式拓扑和已消费数据位置。

## 6. 分布式训练策略

| 策略 | 主要切分对象 | 主要代价 | 适用方向 |
|-|-|-|-|
| Data Parallel / DDP | Batch | 梯度 All-Reduce | 模型可放入单卡 |
| FSDP / ZeRO | 参数、梯度、优化器状态 | Gather 与 Reduce-Scatter | 单卡放不下完整训练状态 |
| Tensor Parallel | 单层矩阵 | 高频层内通信 | 单层本身过大 |
| Pipeline Parallel | 网络层 | Pipeline bubble、调度复杂度 | 模型可按层切分 |
| Sequence/Context Parallel | 序列维度 | 注意力相关通信 | 超长上下文 |

梯度累积让多个 micro-batch 合成一次参数更新，可降低单步显存，但增加更新延迟。实际系统往往组合多种并行方式；选择依据是参数、优化器状态、激活和通信分别占多少资源。

## 7. 自回归推理

LLM 推理分为两个阶段：

- Prefill：一次处理全部 Prompt Token，计算首个输出并建立每层的 KV Cache。它偏计算密集。
- Decode：每步输入一个新 Token，复用 KV Cache 生成下一个 Token。它偏内存带宽与调度。

生成过程从 logits 得到概率分布，再按策略选择 Token：

- Temperature 控制分布平滑程度。
- Top-k 只保留概率最高的 k 个候选。
- Top-p 保留累计概率达到阈值的最小候选集合。
- Greedy 选择最大概率 Token。
- Beam Search 维护多个高分序列，适合部分确定性任务，但成本更高。

量化降低权重或 KV Cache 的位宽，以交换显存、吞吐与精度。任何量化结论都应在代表性任务和目标硬件上评测。

## 8. 推理服务引擎

在线服务需要同时优化首 Token 延迟、逐 Token 延迟和总吞吐：

- TTFT：请求到首个 Token 的时间，受排队、Prefill 和调度影响。
- TPOT：相邻输出 Token 的平均时间，主要反映 Decode 效率。
- Throughput：单位时间处理的请求数或 Token 数。

Continuous Batching 在请求到达和结束时动态调整 Batch，避免等待固定批次。Paged Attention 将 KV Cache 分页管理，降低连续内存需求和碎片。调度器还要处理长短请求混合、优先级、抢占、前缀缓存和多模型资源隔离。

服务容量估算必须区分 Prompt Token 和 Output Token，因为两者的计算形态不同。只看请求数会掩盖上下文长度分布造成的资源差异。

## 9. Benchmark 与 Eval

数据质量回答“样本是否适合作为输入”，模型评测回答“模型在固定任务上表现如何”。Benchmark Dataset 必须冻结版本，并隔离于训练数据和去重索引，避免污染。

常见指标包括：

- 分类：Accuracy、Precision、Recall、F1。
- 检测与分割：IoU、mAP。
- 生成：Exact Match、ROUGE 等任务指标。
- 代码：Pass@k。
- 偏好：Win Rate、成对人工判断或经过校准的 Judge。
- 服务：成功率、TTFT、TPOT、吞吐、显存与成本。

EvalRun 应绑定 Model Artifact、Benchmark DatasetVersion、代码、配置和 Judge 版本，并保存逐样本结果。只有保留逐样本结果，聚合指标变化才能归因到具体任务、数据切片和错误类型。

## 10. 数据—模型反馈闭环

~~~mermaid
flowchart LR
    D[DatasetVersion] --> T[TrainingRun]
    T --> C[Checkpoint]
    C --> M[Model Artifact]
    M --> E[EvalRun / Online Metrics]
    E --> F[Failure Slices]
    F --> A[Review / Annotation]
    A --> N[New DatasetVersion]
    N --> T
~~~

闭环中的每条边都必须有版本和血缘。问题样本不能直接修改原版本；修复、补标、重采样或删除传播应产生新版本。对比实验应尽量只改变一个变量，才能判断指标变化来自数据、模型、代码还是服务配置。
