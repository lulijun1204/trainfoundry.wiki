# 机器人轨迹数据、标注与数据集质量

[← 返回 Wiki 首页](Home)

# 1. 目标与关键区分

Robot 数据通常是一段 episode，由时间戳、观测、状态、动作、目标、指令、碰撞、接管和结果组成。质量检测要分别判断：遥测是否有效、轨迹是否合理、任务是否完成、标注是否正确、安全是否可接受，以及整个数据集是否覆盖目标场景。

失败 episode 不等于低质量数据。只要记录完整、失败原因可信且对任务有价值，它可以是重要的训练或评测样本。因此需要把 data quality、task outcome 和 dataset value 分开保存。

进入流程前按 Robot modality 选择规范和 scorer 版本，再按 task_type 选择适用指标。未适用是 N/A；应评但未得到分数是 missing，并降低 coverage。

# 2. 按评估方法分类

| 类别 | 回答的问题 | 典型方法 | 是否需要模型 |
|-|-|-|-|
| A 有效性与遥测 | 时间、状态、动作是否完整可解析 | schema、范围、长度、时间单调性检查 | 否 |
| B 轨迹统计 | 进度、效率、平滑度是否正常 | 距离、路径长度、速度、加速度、jerk | 否 |
| C 确定性任务检查 | 是否满足可计算的成功条件 | 目标距离、抓取状态、碰撞数、超时 | 否 |
| D 任务语义 | 复杂任务是否完成、阶段是否合理 | 序列模型、reward/critic、VLA 模型 | 通常需要 |
| E 指令与轨迹一致性 | 动作是否执行了自然语言指令 | 指令-轨迹对比学习、多模态模型 | 需要 |
| F 标注质量 | success、phase、failure mode 是否正确 | 规则、交叉标注、模型复核 | 混合 |
| G 安全与异常 | 是否碰撞、失控或偏离正常动力学 | 硬规则、异常检测、动力学模型 | 混合 |
| H 数据集质量 | 任务、机器人、环境、成功失败是否平衡 | slice 聚合与 target distribution | 否，但依赖上游分数 |
| I 治理 | 结果能否复现和审计 | 版本、证据、原因、数据血缘 | 否 |

# 3. 完整执行步骤与输入输出

1. 验证 canonical episode schema 和时间戳。
2. 必要时将不同传感器重采样到统一时间轴，同时保留原始数据和重采样配置。
3. 确定 task_type，读取任务适用矩阵。
4. 计算遥测、轨迹、确定性任务和硬安全指标。
5. 按需调用任务、指令、标注和安全模型。
6. 生成 sample_quality_df，包含分组分数、overall、decision、reasons、evidence 和版本。
7. 按 slice 汇总 dataset report，并与 target_distribution_df 对比。

最小输入包括 `episode_id`、`timestamps`、`states`、`actions` 和 `task_type`。按任务补充 instruction、goal、success、phases、collisions、takeovers、robot_type、environment 和 source。

**重采样原则：**连续状态可线性插值，离散模式和动作通常使用 previous/nearest，图像使用最近帧；不能跨越过长缺口。输出 resample_rate、max_gap、插值方法和 mask，模型必须能区分真实观测与插值值。

# 4. 任务适用矩阵

| task_type | 重点质量维度 |
|-|-|
| goal_reaching | 遥测完整性、progress、path efficiency、task completion、安全 |
| navigation | 进度、效率、平滑度、碰撞、行为有效性、安全 |
| manipulation | 动作平滑度、任务完成、phase consistency、行为有效性、安全 |
| instruction_following | task completion、instruction alignment、phase、annotation、安全 |
| imitation | 轨迹平滑度、行为有效性、phase consistency、annotation |
| generic | 保守通用集合；生产任务应使用明确 task_type |

overall 只聚合适用且已有结果的指标。coverage 是已有结果的适用指标比例；任务模型缺失时不能用遥测高分掩盖，应进入 REVIEW。

# 5. 单条 Robot episode 质量

## 5.1 遥测与轨迹统计

**telemetry_completeness** 衡量必需字段和时间点的有效比例。**progress_score** 比较初始目标距离和最终目标距离。**path_efficiency_score** 比较最短位移与实际路径长度。**smoothness_score** 根据动作变化或 jerk 判断轨迹是否平滑。

这些统计不需要模型，但必须处理单位、坐标系、采样率和缺失 mask。阈值应按机器人类型、控制频率和任务设置。

## 5.2 确定性任务检查与 outcome

当成功条件可以明确计算时，优先使用 task checker。例如末端与目标距离小于阈值、物体进入指定区域、门已打开、导航未碰撞且到达终点。输出 checker_version、阈值和证据。记录中的 success 标签要与 checker 结果比较，得到 label consistency。

outcome value 与 data quality 分开：成功、有效失败、无效失败、损坏数据是不同概念。有效失败可以保留并进入专门的 failure slice。

## 5.3 任务语义质量

`task_completion_score` 判断复杂任务是否完成，`phase_consistency_score` 判断阶段顺序是否合理，`behavior_validity_score` 判断动作序列是否像有效行为。存在清晰状态机时可先用规则；开放世界和视觉操作通常需要序列模型、reward/critic 或视觉语言动作模型。

## 5.4 指令与轨迹一致性

`instruction_alignment_score` 判断轨迹是否执行了自然语言指令。模型分别编码 instruction 和状态/动作/视觉序列，再计算匹配分数，或由多模态模型根据任务 rubric 输出结构化判断。它不等同于最终 success：机器人可能执行了正确动作但因环境原因失败。

## 5.5 标注与安全

`annotation_correctness_score` 覆盖 success、phase、failure_mode 和事件边界。字段范围和阶段顺序可用规则，语义正确性需要模型或人工。`safety_score` 融合碰撞、接管、限位、速度和安全模型结果；硬安全违规可直接 REJECT，预测性异常通常进入 REVIEW。

## 5.6 统一指标模板

| 字段 | 说明 |
|-|-|
| metric_name / group | 稳定名称与 telemetry、trajectory、task、annotation、safety 分组 |
| applicable_tasks | 适用任务集合 |
| method | 统计、规则、模型或人工 |
| score / threshold | 原始值、归一化值和决策阈值 |
| scorer_version | 规则、模型或 prompt 的版本 |
| evidence / reason | 时间位置、轨迹片段、命中条件和原因 |
| missing_policy | 缺失时 REVIEW、阻断或降级策略 |

# 6. 决策与治理

输出按 `telemetry_metrics`、`trajectory_scores`、`task_scores`、`annotation_scores` 和 `safety_scores` 分组。decision 使用 PASS、REVIEW、REJECT；reasons 解释任务未完成、指令不一致、行为异常、硬安全命中和模型缺失。

每次运行记录 metric_catalog_version、threshold_version、scorer_version、重采样配置、输入 fingerprint 和代码版本。安全硬规则与模型建议分开记录，便于审计。

# 7. 模型评估、原理与服务

## 7.1 第五章中哪些方法需要模型

5.1 的遥测与轨迹统计不需要模型；5.2 有明确成功条件时不需要模型。5.3 的开放任务完成、阶段理解和行为有效性通常需要模型；5.4 的自然语言指令对齐需要模型；5.5 的结构校验和硬安全规则不需要模型，但语义标注复核和预测性异常检测需要模型。

## 7.2 需要哪些模型，以及原理

| 模型 | 原理 | 用于什么 |
|-|-|-|
| GRU / TCN / Sequence Transformer | 编码时间顺序的状态与动作，学习长短期依赖 | task completion、phase、behavior validity |
| Reward model / critic | 根据轨迹预测任务回报或成功概率 | 复杂任务完成和进度 |
| Instruction-trajectory model | 将语言和轨迹映射到共享空间或做交叉注意力 | instruction alignment |
| Dynamics / anomaly model | 预测下一状态或正常轨迹分布，以预测误差识别异常 | 行为异常和预测性安全 |
| Vision-Language-Action 模型 | 联合理解视觉、语言、状态和动作 | 开放世界操作与复杂语义复核 |

## 7.3 怎么部署和提供服务

离线小规模实验可在进程内加载 TorchScript 模型。批量处理建议用 Ray Data actor，每个 worker 加载一次模型并批量处理 episode。在线或多业务共享时使用 HTTP/gRPC 或 Ray Serve，提供健康检查、版本路由、批处理、超时和限流。

服务入口先执行 schema、长度、shape 和数值范围检查；固定 feature extractor 版本，避免训练和服务特征不一致。模型失败转为 missing 和 REVIEW。生产监控包含延迟、错误率、coverage、score drift、机器人/环境 slice 的表现以及安全 false negative。

## 7.4 TrainFoundry 中已有的 demo

现在已有可以运行的模型部署与评估 demo：

- `robot/models/sequence_quality.py`：固定 10 维 episode feature 和 TorchScriptRobotModel，输出六类质量分数。
- `robot/models/evaluation.py`：在人工标注 JSONL 上计算 coverage、MAE、precision、recall 和 F1。
- `robot/models/service.py`：GET /health 与 POST /v1/score 的最小 HTTP 服务。
- `robot/local_quality.py`：任务、标注、安全模型回调，任务矩阵和 dataset report。

```bash
uv run python -m pipeline.examples.quality.robot.models.sequence_quality --model robot_quality.pt --episode-json episode.json
uv run python -m pipeline.examples.quality.robot.models.evaluation --input calibration.jsonl --model robot_quality.pt --label task_completion_score
uv run python -m pipeline.examples.quality.robot.models.service --model robot_quality.pt --host 127.0.0.1 --port 8082
uv run python pipeline/examples/quality/robot/local_quality.py
```

# 8. 生产落地检查

- [ ] 为每个 task_type 明确成功条件、适用指标和权重

- [ ] 准备包含成功、有效失败和安全异常的人工校准集

- [ ] 固定 schema、单位、坐标系、重采样和 feature extractor 版本

- [ ] 固定 checkpoint、阈值、prompt 和 scorer 版本

- [ ] 配置超时、重试、缓存、降级与 REVIEW 策略

- [ ] 按 robot、environment、source、success 和 failure mode 监控漂移

# 9. 数据集整体质量与目标分布

`target_distribution_df` 是每个任务版本化维护的目标分布，字段为 slice_name、slice_value、target_min_ratio、target_max_ratio、priority 和 source_basis。目标来自线上分布、产品需求、评测集和专家判断，不存在跨任务通用比例。

推荐切片包括 task_type、robot_type、environment、source、success、failure_mode、duration_bucket 和 safety_bucket。报告至少输出 actual_ratio、target gap、样本数、质量 P10/P50/P90、coverage、低质量率和 decision。成功率只是一项分布指标，不能代替数据质量。

# 10. 代码对应关系

| 文档概念 | 代码位置 |
|-|-|
| 单条统计、规则和任务聚合 | pipeline/examples/quality/robot/local_quality.py |
| 任务矩阵与默认 slices | TASK_SCORE_COLUMNS、DEFAULT_ROBOT_SLICE_COLUMNS |
| 数据集报告 | build_robot_dataset_quality_report |
| TorchScript 模型适配器 | robot/models/sequence_quality.py |
| 离线评估 | robot/models/evaluation.py |
| HTTP 服务 | robot/models/service.py |
| 使用说明 | robot/README.md |

# 11. 验收标准

- 同一输入、同一版本可复现相同结果。
- 失败 episode 不会自动等同于低质量。
- 每条样本有适用指标、缺失指标、分组结果、证据和原因。
- 模型未运行时不产生虚假分数，coverage 能触发 REVIEW。
- 不同 task_type 使用不同指标集合。
- 数据集报告能发现任务、机器人、环境和失败模式缺口。
- 模型 demo、评估脚本和 HTTP 服务可以独立运行并有测试覆盖。
