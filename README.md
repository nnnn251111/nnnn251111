# Niu Tao

**真实与仿真环境中的遥操作、机器人学习与操作。**
**Teleoperation, robot learning and manipulation in real and simulated environments.**

我围绕人类示范与机器人执行之间的连接开展项目：从遥操作和同步数据采集，到 IL／VLA 策略适配、感知增强、几何教师与仿真基础。

I build the connection between human demonstrations and robot execution: teleoperation and synchronized data, IL/VLA adaptation, perception enhancement, geometry teachers and simulation foundations.

[个人网站 / Website](https://nnnn251111.github.io/) · [邮箱 / Email](mailto:18896938258@163.com) · [GitHub](https://github.com/nnnn251111?tab=repositories)

## 项目 / Projects

| 项目 / Project | 定位与主要工作 / Focus & contribution |
| --- | --- |
| **[MotionBridge](https://github.com/unitreerobotics/R1-7A)**<br>从人类动作到机器人示范<br>Human motion to robot demonstrations | 面向 R1Arm 单／双臂操作，连接 XR 人体输入、约束运动学、平滑控制与同步示范数据，构建机器人学习的数据入口。<br><br>A single- and dual-arm R1Arm workflow connecting XR input, constrained kinematics, smooth control and synchronized demonstrations for robot learning.<br><br>**关键工作：贯通 PICO／XRoboToolkit、Placo QP IK、DLS 回退、中层轨迹整形与底层电机执行。**<br>Key work: integrate PICO/XRoboToolkit, Placo QP IK, DLS fallback, intermediate trajectory shaping and low-level motor execution. |
| **[PolicyFoundry](https://github.com/nnnn251111/r1arm-policy-learning)**<br>从示范到具身策略<br>Demonstrations to embodied policies | 围绕 IL 与 VLA 构建 R1Arm 数据适配、训练微调与真机部署流程，以 ACT、Diffusion Policy 和 π 系列等为方法实例，覆盖从基础操作到复杂物体干扰的场景。<br><br>An R1Arm adaptation, fine-tuning and real-robot deployment workflow for IL and VLA, using methods such as ACT, Diffusion Policy and the π family across progressively harder manipulation scenes.<br><br>**关键工作：统一数据与动作语义，对齐模型观测和动作分块，并通过异步推理与 RTC 改善执行连续性。**<br>Key work: preserve data/action semantics, align observations and action chunks, and improve execution continuity through asynchronous inference and RTC. |
| **[QSπ](https://github.com/nnnn251111/QSpi)**<br>语义锚定的机器人操作<br>Semantically grounded manipulation | 将任务语义转化为可跟踪的目标身份，通过候选分割、视觉语言选择与一致的视觉预处理，帮助策略在相似物体干扰下关注指定对象。<br><br>Turn task semantics into a trackable object identity through candidate segmentation, vision-language selection and consistent visual preprocessing for manipulation among similar-looking distractors.<br><br>**关键工作：SAM3 → Qwen3-VL 候选 ID 选择 → SAM3 跟踪 → 前景保留／背景压暗 → π₀.₅ 执行。**<br>Key work: SAM3 → Qwen3-VL candidate-ID selection → SAM3 tracking → foreground preservation/background dimming → π₀.₅ execution. |
| **[GeoBridge](https://github.com/nnnn251111/r1arm-lingbot)**<br>几何教师辅助的操作学习<br>Geometry-guided manipulation learning<br>**未完待续 / To be continued** | 面向将眉笔放入透明亚克力盒第二层的操作任务，开展 LingBot-VLA v2 的 R1Arm 适配与教师辅助训练，并建立独立的深度估计及细化分析链路。<br><br>Adapt LingBot-VLA v2 to R1Arm for placing an eyebrow pencil into the second tier of a transparent acrylic box, with teacher-assisted training and an independent depth-estimation/refinement workflow.<br><br>**关键工作：机器人与相机映射、LoRA／FSDP、既有几何／视频教师蒸馏，以及冻结 MoGe-2 → LingBot-Depth-v0.5 分析。**<br>Key work: embodiment/camera mapping, LoRA/FSDP, existing geometry/video distillation, and frozen MoGe-2 → LingBot-Depth-v0.5 analysis. |
| **[SimFoundry](https://github.com/nnnn251111/SIM-VLA-RUA)**<br>面向策略学习的仿真基础<br>Simulation foundations for policy learning<br>**未完待续 / To be continued** | 围绕 SIM-VLA-RUA 建立 LIBERO 源场景重建、资产解析、Panda 坐标标定与采集导出基础，为仿真中的 IL／VLA 基线及后续 RUA 尝试准备环境和数据。<br><br>Build LIBERO source-scene reconstruction, asset resolution, Panda frame calibration and collection/export foundations in SIM-VLA-RUA for simulation IL/VLA baselines and later RUA studies.<br><br>**关键工作：保留源任务、动作与坐标语义，将场景重建、可执行迁移、策略训练和 RUA 评估分阶段推进。**<br>Key work: preserve source task, action and frame semantics while staging reconstruction, executable migration, policy training and RUA evaluation. |

## 整体路线 / Connected workflow

![整体技术路线 / Connected technical workflow](assets/diagrams/overview.png)

### MotionBridge — 从人类动作到机器人示范
*Human motion to robot demonstrations*

**核心技术：Placo QP 约束 IK · DLS 回退求解 · 反馈轨迹整形 · 动作／状态同步记录**

**Core methods:** Placo QP constrained IK · DLS fallback · Feedback trajectory shaping · Synchronized action/state recording

面向 R1Arm 单／双臂操作，连接 XR 人体输入、约束运动学、平滑控制与同步示范数据，构建机器人学习的数据入口。

A single- and dual-arm R1Arm workflow connecting XR input, constrained kinematics, smooth control and synchronized demonstrations for robot learning.

**关键工作：贯通 PICO／XRoboToolkit、Placo QP IK、DLS 回退、中层轨迹整形与底层电机执行。**

Key work: integrate PICO/XRoboToolkit, Placo QP IK, DLS fallback, intermediate trajectory shaping and low-level motor execution.

![MotionBridge 中英文技术路线 / Bilingual technical route](assets/diagrams/teleoperation.png)

<details>
<summary>技术方案与关键实现 / Technical approach & key implementation</summary>

**相对运动映射与约束逆运动学 / Relative mapping & constrained IK**

以使能时刻的手柄参考位姿为锚点，将 PICO／XRoboToolkit 的相对运动映射到机器人坐标系。通过 Placo QP IK 求解关节目标，并保留 DLS 回退路径，兼顾可达性、关节限位与连续操作。单臂与双臂共用采集与控制约定。

Anchor controller motion to the reference pose at engagement and map relative PICO/XRoboToolkit motion into robot coordinates. Placo QP IK produces joint targets with a DLS fallback, accounting for reachability, joint limits and continuity. Single- and dual-arm modes share data and control conventions.

**连接 IK 与电机的轨迹整形 / Trajectory shaping between IK & motors**

中层结合位置反馈、速度阻尼、速度／加速度约束及 jerk 平滑，将离散 IK 目标转为连续电机指令。联调底层 MIT 控制、重力前馈与限位保护，保留标定、反馈新鲜度和通信检查，避免将模型目标直接当作无约束电机指令。

The intermediate layer combines position feedback, velocity damping, velocity/acceleration constraints and jerk smoothing to turn discrete IK targets into continuous motor commands. Integration includes MIT control, gravity feedforward and limit protection, with calibration, feedback-freshness and communication checks.

**动作、状态与时间对齐 / Action, state & time alignment**

区分测量状态 q_measured、控制目标 q_purpose 与最终电机目标 q_motor_target；按采集版本明确动作标签，避免混用。策略／记录按 30 Hz 时间线组织，底层控制为 90 Hz，同时记录相机角色、夹爪单位与时间戳，服务后续 IL／VLA 数据转换。

Keep measured state q_measured, intended targets q_purpose and final motor targets q_motor_target distinct; action labels follow the recording version. Policy/recording uses a 30 Hz timeline with 90 Hz control. Camera roles, gripper units and timestamps support subsequent IL/VLA dataset conversion.

**同步采集与分级回放 / Synchronized recording & staged replay**

搭建 action／state 与多相机 RGB 的 MCAP 录制链路，保留诊断字段与暂停边界。通过离线检查、仿真回放及显式启用的真机回放验证数据与执行链路；数据可读性与机器人任务成功分别评估。

Record action/state and multi-camera RGB in MCAP with diagnostics and explicit pause boundaries. Offline inspection, simulation replay and explicitly enabled physical replay validate the data and execution path; readable data and task success are assessed separately.

</details>

**当前进展与结果口径 / Current progress & result scope**

已记录的实验结果：XR 数据从主机接收到电机指令发送完成的延迟 P95 为 24.24 ms；关节指令与实际反馈的单关节绝对跟踪误差 RMS 为 2.30°。这些指标对应当时的测试链路与配置，不代表相机到动作的端到端延迟，也不作为所有工况的保证。

Recorded experimental results: P95 latency of 24.24 ms from host receipt of XR data to completed motor-command transmission; RMS of per-joint absolute command-to-feedback tracking error of 2.30°. These describe the tested setup, not camera-to-action latency or a guarantee across operating conditions.

**后续尝试 / Further experiments**

在固定控制参数和操作动作下扩展延迟、跟踪与异常恢复对照，完善跨场景示范质量评估。

Extend latency, tracking and recovery comparisons under matched control settings and operator motion, and assess demonstration quality across scenes.

[代码 / Code](https://github.com/unitreerobotics/R1-7A) · [技术介绍 / Technical overview](https://nnnn251111.github.io/projects/teleoperation.html)

### PolicyFoundry — 从示范到具身策略
*Demonstrations to embodied policies*

**核心技术：IL／VLA 具身适配 · 全量／LoRA 微调 · 动作表征对齐 · 异步推理 · RTC 实时分块**

**Core methods:** IL/VLA embodiment adaptation · Full / LoRA fine-tuning · Action-representation alignment · Asynchronous inference · Real-time chunking (RTC)

围绕 IL 与 VLA 构建 R1Arm 数据适配、训练微调与真机部署流程，以 ACT、Diffusion Policy 和 π 系列等为方法实例，覆盖从基础操作到复杂物体干扰的场景。

An R1Arm adaptation, fine-tuning and real-robot deployment workflow for IL and VLA, using methods such as ACT, Diffusion Policy and the π family across progressively harder manipulation scenes.

**关键工作：统一数据与动作语义，对齐模型观测和动作分块，并通过异步推理与 RTC 改善执行连续性。**

Key work: preserve data/action semantics, align observations and action chunks, and improve execution continuity through asynchronous inference and RTC.

![PolicyFoundry 中英文技术路线 / Bilingual technical route](assets/diagrams/policy-learning.png)

<details>
<summary>技术方案与关键实现 / Technical approach & key implementation</summary>

**以 IL／VLA 为主线的方法适配 / IL/VLA adaptation across policy families**

基于 LeRobot／OpenPI 开展模仿学习与 VLA 的数据适配、训练及部署，以 ACT、Diffusion Policy、π 系列为具体实例；根据模型和实验配置采用全量或 LoRA 微调。通用架构、训练器与基础实现沿用兼容的上游版本，仓库聚焦 R1Arm 特有的转换、配置和部署适配。

Use LeRobot/OpenPI for IL and VLA data adaptation, training and deployment, with ACT, Diffusion Policy and the π family as concrete examples. Full or LoRA fine-tuning is selected per model and experiment. Compatible upstream implementations provide generic architectures and trainers; the repository focuses on R1Arm converters, configurations and deployment adapters.

**机器人数据与动作表征 / Robot data & action representation**

明确单臂 8 维、双臂 16 维的关节及夹爪排列，独立配置相机角色、单位、归一化与缺失模态。不同策略遵循各自训练变换：例如 ACT 使用绝对目标，当前 π₀.₅ 适配将关节目标转为相对观测状态的增量、保留夹爪绝对量，并在推理端还原绝对目标。

Define joint/gripper ordering for 8-D single-arm and 16-D dual-arm observations/actions, with explicit camera roles, units, normalization and missing modalities. Transforms follow the policy recipe: ACT uses absolute targets; the current π₀.₅ adapter makes joint targets state-relative while keeping grippers absolute, then reconstructs absolute targets at inference.

**从基础操作到物体干扰 / Progressively harder manipulation scenes**

实验场景由抓取放置扩展到叠毛巾，再到存在易混淆物体的多目标操作。相应地检查示范覆盖、任务指令、视觉输入、动作时间对齐和推理输出，使场景难度的提升能对应到可诊断的数据与模型变化。

Scenes progress from pick and place to towel folding and manipulation among visually confusing objects. Demonstration coverage, instructions, visual inputs, action timing and predictions are inspected so changes in difficulty can be traced to data and model behavior.

**异步推理与 RTC 实时分块 / Asynchronous inference & real-time chunking**

对齐观测采样、推理返回与动作队列消费的时间关系；异步推理减少等待，RTC 以已承诺动作前缀引导新动作块，处理推理延迟与分块衔接。具体实现及 legacy／async／guided-RTC 对照工具位于 QSπ 部署代码，项目间说明保持一致，分割输入路线与 RGB RTC 路线分别验证。

Align observation sampling, inference completion and action-queue consumption. Async inference reduces waiting; RTC guides new chunks with the committed action prefix to handle inference delay and chunk transitions. Implementations and legacy/async/guided-RTC tools live in the QSπ deployment code. Segmented-input and RGB RTC routes retain separate validation scopes.

**部署校验与诊断闭环 / Deployment checks & diagnostic feedback**

部署端检查数据契约、观测形状、动作范围、反馈新鲜度及队列状态，保留底层保护。记录策略输出、发送目标与实测反馈，以区分模型问题、分块衔接问题和控制跟踪问题。离线对照、模型服务测试和真机任务评估分别记录。

Validate contracts, observation shapes, action bounds, feedback freshness and queue state while retaining low-level protections. Log predictions, issued targets and measured feedback to distinguish policy, chunk-transition and tracking issues. Keep offline comparisons, model-service tests and physical task evaluation separate.

</details>

**当前进展与结果口径 / Current progress & result scope**

已记录实验：在同观测离线对照中，RTC 相关策略目标的 jerk RMS 降低 9.4%。这是策略目标平滑性的对照指标，不等同于真机反馈 jerk、任务成功率或所有策略的提升；各模型的训练与真机验证范围按对应实验记录说明。

A recorded experiment shows a 9.4% reduction in policy-target jerk RMS in a matched-observation offline comparison involving RTC. This measures target smoothness, not measured robot jerk, task success or a universal improvement across policies. Training and physical-validation scope remains experiment-specific.

**后续尝试 / Further experiments**

固定数据划分、控制参数与评估预算，补充不同 IL／VLA 策略的任务成功、执行延迟及失败恢复对照。

Compare IL/VLA policies with fixed data splits, control settings and evaluation budgets, including task success, latency and failure recovery.

[代码 / Code](https://github.com/nnnn251111/r1arm-policy-learning) · [技术介绍 / Technical overview](https://nnnn251111.github.io/projects/policy-learning.html)

### QSπ — 语义锚定的机器人操作
*Semantically grounded manipulation*

**核心技术：终态锚定教师 · 逆向 episode 标签 · 候选 ID 选择 · SAM3 时序跟踪 · 前景保留与背景抑制**

**Core methods:** Terminal-state anchored teacher · Reverse-episode labels · Candidate-ID selection · SAM3 temporal tracking · Foreground preservation / background suppression

将任务语义转化为可跟踪的目标身份，通过候选分割、视觉语言选择与一致的视觉预处理，帮助策略在相似物体干扰下关注指定对象。

Turn task semantics into a trackable object identity through candidate segmentation, vision-language selection and consistent visual preprocessing for manipulation among similar-looking distractors.

**关键工作：SAM3 → Qwen3-VL 候选 ID 选择 → SAM3 跟踪 → 前景保留／背景压暗 → π₀.₅ 执行。**

Key work: SAM3 → Qwen3-VL candidate-ID selection → SAM3 tracking → foreground preservation/background dimming → π₀.₅ execution.

![QSπ 中英文技术路线 / Bilingual technical route](assets/diagrams/qspi.png)

<details>
<summary>技术方案与关键实现 / Technical approach & key implementation</summary>

**从候选区域到明确目标身份 / From candidate regions to target identity**

面向“小圆红苹果”等易被蛇果、番茄干扰的目标，先用 SAM3 提出苹果与黑盘候选，再由任务指令和目标参考图驱动 Qwen3-VL 选择候选 ID。对 Qwen3-VL-4B 候选选择器进行 LoRA 微调，将辨识结果约束为实例身份，便于审计与后续跟踪。

For a small round red apple among snake-apple and tomato distractors, SAM3 proposes apple and black-plate candidates. Task instructions and a target reference guide Qwen3-VL candidate-ID selection. LoRA fine-tuning of Qwen3-VL-4B constrains the decision to instance identity for auditing and tracking.

**动态跟踪与训练部署一致性 / Tracking & train/deploy consistency**

SAM3 前向跟踪选中目标和目的地，检查可见性与重关联唯一性。头部图像保留目标及目的地像素，将背景亮度乘以 0.1，腕部相机保持原始 RGB。数据构建与部署共享预处理实现，并检查配方指纹及 checkpoint 契约。

SAM3 tracks the selected target and destination forward with visibility and unique-reassociation checks. Preserve target/destination pixels in the head view and multiply background brightness by 0.1; keep wrist RGB unchanged. Dataset preparation and deployment share preprocessing, recipe fingerprints and checkpoint-contract checks.

**终态锚定教师与逆向 episode 标签 / Terminal-state anchored teachers & reverse-episode labels**

利用逆向 episode 与演示终态信息构建离线教师标签，帮助确定目标身份和跟踪监督。部署端仅使用首帧、任务指令与可用参考信息完成选择，不将未来观测泄漏给在线选择器；教师监督与在线输入的边界保持明确。

Use reverse-episode and terminal-state information to build offline teacher labels for identity and tracking. At deployment, selection uses the initial frame, task and available reference information; future observations are not supplied to the online selector. Teacher supervision and online inputs remain distinct.

**分割策略与执行时间约定 / Segmented policy & execution timing**

当前分割观测按 2 Hz 更新，动作块为 30 Hz 时间线上的 50 步，底层控制为 90 Hz，分割异步部署使用 15 步执行节奏。低频视觉更新与连续控制分别管理，并在丢失身份、预处理不匹配、动作无效或队列失效时停止。

Segmented observations update at 2 Hz; chunks contain 50 steps on a 30 Hz policy timeline, with 90 Hz low-level control and a 15-step segmented async cadence. Manage visual updates separately from continuous control, stopping for identity loss, preprocessing mismatch, invalid actions or queue failure.

**独立的 RGB RTC 对照路线 / Separate RGB RTC comparison route**

代码还提供 RGB 策略下同步、普通异步与 guided-RTC 的日志对照，使用独立的 10 步重规划约定。RTC 通过已承诺前缀处理推理延迟；分割感知路线与 RTC 的组合仍需进一步实验，不能直接视为已验证的统一部署方案。

The code also compares synchronous, ordinary async and guided-RTC RGB-policy execution with a separate 10-step replanning contract. RTC uses committed prefixes to handle inference delay. Combining the segmented frontend with RTC remains an additional experiment rather than an already validated unified deployment.

</details>

**当前进展与结果口径 / Current progress & result scope**

已构建候选选择、跟踪、离线监督、训练预处理与部署工具链；展示重点是目标身份与输入契约的可诊断性。实际任务成功率以及分割前端与 RTC 的联合收益需独立评估，当前不作量化声明。

Candidate selection, tracking, offline supervision, training preprocessing and deployment tooling are implemented. The emphasis is diagnosable target identity and input contracts. Physical task success and joint benefits from segmented perception plus RTC require separate evaluation and are not quantified here.

**后续尝试 / Further experiments**

在相似物体、遮挡和重关联场景下对照目标选择、跟踪与策略执行，再评估分割输入与 RTC 的联合方案。

Evaluate selection, tracking and execution under similar-object distractors, occlusion and reassociation, then study segmented-input integration with RTC.

[代码 / Code](https://github.com/nnnn251111/QSpi) · [技术介绍 / Technical overview](https://nnnn251111.github.io/projects/qspi.html)

### GeoBridge — 几何教师辅助的操作学习
*Geometry-guided manipulation learning*

**核心技术：几何／视频教师蒸馏 · LoRA／FSDP 适配 · MoGe-2 深度先验 · LingBot-Depth 深度细化**

**Core methods:** Geometry/video teacher distillation · LoRA/FSDP adaptation · MoGe-2 depth priors · LingBot-Depth refinement

面向将眉笔放入透明亚克力盒第二层的操作任务，开展 LingBot-VLA v2 的 R1Arm 适配与教师辅助训练，并建立独立的深度估计及细化分析链路。

Adapt LingBot-VLA v2 to R1Arm for placing an eyebrow pencil into the second tier of a transparent acrylic box, with teacher-assisted training and an independent depth-estimation/refinement workflow.

**关键工作：机器人与相机映射、LoRA／FSDP、既有几何／视频教师蒸馏，以及冻结 MoGe-2 → LingBot-Depth-v0.5 分析。**

Key work: embodiment/camera mapping, LoRA/FSDP, existing geometry/video distillation, and frozen MoGe-2 → LingBot-Depth-v0.5 analysis.

![GeoBridge 中英文技术路线 / Bilingual technical route](assets/diagrams/lingbot.png)

<details>
<summary>技术方案与关键实现 / Technical approach & key implementation</summary>

**透明任务的数据审计 / Data auditing for transparent-scene tasks**

整理 30 条示范、14,262 帧的 30 Hz 数据，使用实测关节／夹爪状态，以及 q_motor_target 与 hand_cmd 动作标签。检查标量一致性和图像解码，将数据完整性、训练可用性与实际任务成功分开判断。

Audit 30 demonstrations and 14,262 frames at 30 Hz, using measured joint/gripper state and q_motor_target plus hand_cmd action labels. Check scalar parity and image decoding, separating integrity, training usability and task success.

**机器人槽位与视觉角色适配 / Embodiment slots & camera roles**

将右臂七关节与夹爪映射到 LingBot 具身槽位，头部视图对应 camera_top，右腕对应 camera_wrist_right。未记录的自由度和缺失视角以 mask 处理，避免将占位数值作为真实观测。

Map seven right-arm joints and the gripper into LingBot embodiment slots, with head RGB as camera_top and the right wrist as camera_wrist_right. Mask unrecorded degrees of freedom and missing views instead of treating placeholders as measurements.

**既有几何／视频教师蒸馏 / Existing geometry/video teacher distillation**

保留 LingBot-VLA 原有冻结几何与视频教师，配置注意力层 LoRA 和所需可训练路由参数，准备双卡 FSDP 训练。通过短程教师损失、学习率核对和适配器精确重载检查训练链路，避免仅凭训练启动就判断方法有效。

Retain LingBot-VLA’s original frozen geometry/video teachers, configure attention LoRA and required trainable router parameters, and prepare two-GPU FSDP training. Short teacher-loss runs, learning-rate checks and exact adapter reload validate the training path; successful startup alone does not establish efficacy.

**独立深度估计与细化 / Independent depth estimation & refinement**

冻结 MoGe-2 产生深度先验，再由 LingBot-Depth-v0.5 细化，用于头部与腕部视图的几何分析。当前输出是模型估计而非透明表面真值，也未替换原始训练教师。将该深度输入策略或用于额外蒸馏监督，作为后续进一步尝试。

Frozen MoGe-2 produces a depth prior refined by LingBot-Depth-v0.5 for head/wrist geometry analysis. Outputs are model estimates, not transparent-surface ground truth, and do not replace the original training teachers. Policy inputs or extra distillation supervision from this route remain future experiments.

</details>

**当前进展与结果口径 / Current progress & result scope**

未完待续：当前已完成数据审计、适配配置、教师辅助训练链路检查及独立深度分析；尚不宣称收敛策略、透明操作成功率或新增深度输入带来的收益。演示视频见个人网站。

To be continued: data auditing, adaptation recipes, teacher-assisted training-path checks and independent depth analysis are available. A converged policy, transparent-task success rate and gains from new depth inputs are not claimed. See the personal website for supplied demonstration footage.

**后续尝试 / Further experiments**

完成更充分的策略训练与任务评估；在匹配数据和预算下，对照 RGB／既有教师与新增深度输入或监督的收益。

Complete fuller policy training and task evaluation; compare RGB/existing-teacher baselines against new depth inputs or supervision with matched data and budgets.

[代码 / Code](https://github.com/nnnn251111/r1arm-lingbot) · [技术介绍 / Technical overview](https://nnnn251111.github.io/projects/lingbot.html)

### SimFoundry — 面向策略学习的仿真基础
*Simulation foundations for policy learning*

**核心技术：LIBERO 源场景重建 · 资产与坐标解析 · Panda TCP 标定 · 数据采集与导出接口**

**Core methods:** LIBERO source-scene reconstruction · Asset / frame resolution · Panda TCP calibration · Collection / export interfaces

围绕 SIM-VLA-RUA 建立 LIBERO 源场景重建、资产解析、Panda 坐标标定与采集导出基础，为仿真中的 IL／VLA 基线及后续 RUA 尝试准备环境和数据。

Build LIBERO source-scene reconstruction, asset resolution, Panda frame calibration and collection/export foundations in SIM-VLA-RUA for simulation IL/VLA baselines and later RUA studies.

**关键工作：保留源任务、动作与坐标语义，将场景重建、可执行迁移、策略训练和 RUA 评估分阶段推进。**

Key work: preserve source task, action and frame semantics while staging reconstruction, executable migration, policy training and RUA evaluation.

![SimFoundry 中英文技术路线 / Bilingual technical route](assets/diagrams/simulation.png)

<details>
<summary>技术方案与关键实现 / Technical approach & key implementation</summary>

**任务与示范数据基础 / Task & demonstration foundations**

选取五个 LIBERO 任务，保留每个任务 50 条原始示范，共 250 个源 episode，审计任务身份与数据结构。保留源 20 Hz、7 维相对 OSC_POSE 动作语义，不直接将其重命名为 R1Arm 绝对关节目标或 ManiSkill 控制量。

Retain 50 original demonstrations for each of five LIBERO tasks, totaling 250 source episodes, and audit task identity and structure. Preserve the source 20 Hz, 7-D relative OSC_POSE semantics rather than relabeling them as R1Arm absolute joint targets or ManiSkill actions.

**源场景与资产重建 / Source-scene & asset reconstruction**

解析示范内嵌 MuJoCo XML、网格与纹理，恢复物体初始位姿及几何关系。抽屉等关节物体的运动副、接触几何与任务约束须在后续 SAPIEN／ManiSkill 迁移中显式处理；可视化相似不等于物理行为等价。

Parse embedded MuJoCo XML, meshes and textures to reconstruct initial poses and geometry. Articulated objects such as drawers require explicit joint, contact and task handling during SAPIEN/ManiSkill migration; visual similarity does not establish physical equivalence.

**跨仿真器 Panda 坐标标定 / Cross-simulator Panda frame calibration**

在匹配关节样本下比较源 Panda 与 ManiSkill Panda 的 TCP 正运动学，记录逐任务坐标变换与残差。该步骤解决坐标对齐，为后续迁移和采集提供基础；碰撞、接触与成功条件仍需独立验证。

Compare source and ManiSkill Panda TCP forward kinematics on matched joint samples, recording per-task transforms and residuals. This establishes frame alignment for migration and collection; collision, contact and success conditions require separate validation.

**采集导出与模型实验边界 / Collection/export & model experiment scope**

准备 Panda 规划／交互采集及轨迹转 LeRobot 的入口，保留原始动作与元数据以便复核。可执行任务迁移、规划器稳定采集、基础 IL／VLA 训练及 rollout 评估分阶段验证，随后再开展 RUA；当前主要展示已完成的场景与数据准备。

Prepare Panda planning/interactive collection and trajectory-to-LeRobot entry points, retaining source actions and metadata. Validate executable tasks, reliable planner collection, IL/VLA training and rollouts in stages before RUA. The current presentation emphasizes completed scene and data preparation.

</details>

**当前进展与结果口径 / Current progress & result scope**

未完待续：已完成源场景／资产解析与 Panda 坐标标定等基础工作；五任务完整 SAPIEN 迁移、接触碰撞验证、稳定采集、匹配基线训练与 RUA 评估尚未完成。视频后续补充。

To be continued: source-scene/asset reconstruction and Panda frame calibration are available. Full five-task SAPIEN migration, contact/collision validation, reliable collection, matched baseline training and RUA evaluation remain incomplete. Video will follow.

**后续尝试 / Further experiments**

完成可执行场景、碰撞接触及成功条件验证，再构建可复现的数据集、IL／VLA 基线与 RUA 对照。

Validate executable scenes, contacts/collisions and success conditions, then build reproducible datasets, IL/VLA baselines and RUA comparisons.

[代码 / Code](https://github.com/nnnn251111/SIM-VLA-RUA) · [技术介绍 / Technical overview](https://nnnn251111.github.io/projects/simulation.html)
