# Niu Tao

**Teleoperation, robot learning and manipulation in real and simulated environments.**

I build the connection between human demonstrations and robot behavior: calibrated teleoperation, traceable data pipelines, IL/VLA policy training and deployment, visual target selection, and simulation/data foundations.

[Email](mailto:18896938258@163.com) · [Personal website](https://nnnn251111.github.io/) · [GitHub projects](https://github.com/nnnn251111?tab=repositories)

## Research & engineering

| Project | Focus & contribution |
| --- | --- |
| **[R1Arm Teleoperation](https://github.com/unitreerobotics/R1-7A)** | A shared single- and dual-arm workflow for controlling R1Arm, collecting synchronized demonstrations and replaying recorded motion. **Key work:** Developed robot-specific teleoperation, recording and replay workflows around PICO/XR inputs, multi-camera observations, calibrated joint mappings and hardware diagnostics. |
| **[R1Arm IL and VLA Policy Training & Deployment](https://github.com/nnnn251111/r1arm-policy-learning)** | R1Arm-specific data conversion, training configurations and deployment adapters for imitation-learning and vision-language-action policies. **Key work:** Built the R1Arm data and deployment interfaces: camera/state/action mappings, strict dataset conversion, π0.5 delta-action conventions and ACT/π0.5 execution adapters. General model implementations are reused from compatible upstream versions. |
| **[QSπ — Target-Aware Manipulation](https://github.com/nnnn251111/QSpi)** | Target selection and tracking for a small round red apple among snake-apple and tomato distractors, paired with π0.5 policy learning and continuous-execution tooling. **Key work:** Integrated SAM3 candidate generation, fine-tuned Qwen3-VL candidate-ID selection, forward tracking and shared train/deploy image preprocessing. Added a separate RGB-policy legacy/async/guided-RTC comparison and logging path. |
| **[LingBot Geometry-Aware Manipulation](https://github.com/nnnn251111/r1arm-lingbot)** | A teacher-assisted LingBot-VLA training workflow for placing an eyebrow pencil into the second tier of a transparent acrylic box. **Key work:** Prepared the R1Arm slot/camera mapping, final-motor-target data contract, LoRA/FSDP recipe, learning-rate checks and adapter-reload validation. Built an independent frozen MoGe-2 + LingBot-Depth-v0.5 depth-analysis path. |
| **[SIM-VLA-RUA](https://github.com/nnnn251111/SIM-VLA-RUA)** | Scene reconstruction, dataset preparation and coordinate calibration for Panda manipulation, with VLA baselines and RUA as the next research stages. **Key work:** Audited selected LIBERO data, reconstructed embedded source scenes, resolved assets and compared source/ManiSkill Panda TCP kinematics. Prepared collection and export entry points without treating source reconstruction as a completed simulator migration. |

![Connected technical workflow](assets/diagrams/overview.png)

## Selected project details

### [R1Arm: teleoperation to demonstrations](https://github.com/unitreerobotics/R1-7A)

Reliable robot learning starts before a model is trained. The demonstration pipeline must preserve the relationship between what the operator intended, what the controller commanded and what the robot actually measured.

**Contribution.** Developed robot-specific teleoperation, recording and replay workflows around PICO/XR inputs, multi-camera observations, calibrated joint mappings and hardware diagnostics.

**Technical emphasis.** The data contract is part of the controller: intent, final command and measured state are recorded separately.

<details>
<summary>Technical route and current scope</summary>

![R1Arm Teleoperation technical route](assets/diagrams/teleoperation.png)

- **Relative XR control:** PICO/XR controller motion is anchored relative to an engaged reference pose and mapped into the robot frame. Inverse kinematics produces joint-space intent; single-arm and dual-arm modes share the recording and robot interfaces. The development work includes a Placo baseline and an experimental CasADi/IPOPT constrained-IK route.
- **Timing and label semantics:** The R1Arm learning pipeline records observations on a 30 Hz timeline while control runs at 90 Hz. Measured joint/gripper state remains distinct from commanded action. Recording versions retain diagnostic fields so q_purpose, final motor targets and measured feedback can be checked rather than treated as aliases.
- **Calibrated physical execution:** Per-arm zero calibration, model/SDK coordinate conventions and gripper units are part of the hardware contract. Communication prechecks, feedback freshness, bounded commands and explicit motion confirmation remain in the execution path.
- **Record, inspect, replay:** MCAP captures multi-camera images, measured state, commanded action and timing/diagnostic information. Offline inspection and simulation replay help check a recording before an explicitly enabled physical replay. Pause boundaries remain separate segments instead of silently joining unrelated actions.

**Current scope.** The public R1-7A project provides single/dual-arm teleoperation, recording and replay entry points. Physical operation depends on the installed SDK, camera roles and calibration for the actual rig; a source release does not establish performance for another robot.

**Further experiments.** Extend repeatable timing and tracking diagnostics across collection sessions. Evaluate constrained-IK behavior under matched operator motions and controller settings.

</details>

[Code](https://github.com/unitreerobotics/R1-7A) · [Technical overview](https://nnnn251111.github.io/projects/teleoperation.html)

### [ACT & π0.5: demonstrations to manipulation](https://github.com/nnnn251111/r1arm-policy-learning)

The central engineering problem is preserving one robot meaning across recording, dataset conversion, model transforms and live execution. A tensor with the right shape is only useful when its joints, cameras, units and timing still mean the same thing.

**Contribution.** Built the R1Arm data and deployment interfaces: camera/state/action mappings, strict dataset conversion, π0.5 delta-action conventions and ACT/π0.5 execution adapters. General model implementations are reused from compatible upstream versions.

**Technical emphasis.** Preserve physical semantics end to end: camera roles, joint order, gripper units, transforms and time alignment.

<details>
<summary>Technical route and current scope</summary>

![R1Arm IL and VLA Policy Training & Deployment technical route](assets/diagrams/policy-learning.png)

- **One explicit robot contract:** Single-right-arm policies use 8 dimensions: seven joints and one gripper. Dual-arm policies use 16 dimensions in right-arm-first order, with three camera roles. Separate presets prevent accidental reuse of normalization or camera mappings across embodiments.
- **ACT and π0.5 use different transforms:** ACT operates on native absolute joint targets. The π0.5 transform converts joint targets to deltas relative to observed state, while keeping the gripper dimensions absolute. Inference reconstructs physical absolute targets before robot execution; normalization is computed after the training transform.
- **Upstream models, focused adaptations:** Compatible OpenPI and LeRobot sources supply the generic architectures and trainers. The project keeps robot-specific converters, training recipes, mapping modules and small integration patches. Pinned revisions make the dependency boundary explicit.
- **Train, inspect, deploy:** ACT and π0.5 have dedicated deployment entry points, with offline data/checkpoint inspection separated from hardware execution. The robot runtime validates observations and actions, keeps low-level protection and records predictions, issued targets and feedback for diagnosis.

**Current scope.** The source work includes conversion checks, ACT smoke training and π0.5 mapping/normalization checks. The publication uses an upstream ACT trainer; matched long-run training and task-level success rates across all scenes are not claimed here.

**Further experiments.** Run matched ACT and π0.5 evaluations with fixed task splits and controller settings. Document task-level success, failure recovery and deployment timing for the three scene families.

</details>

[Code](https://github.com/nnnn251111/r1arm-policy-learning) · [Technical overview](https://nnnn251111.github.io/projects/policy-learning.html)

### [QSπ: select the right object, keep moving](https://github.com/nnnn251111/QSpi)

Similar-looking objects expose a gap between a task instruction and the pixels a policy attends to. QSπ makes target selection explicit, preserves that identity over time and uses the same visual transformation during policy training and deployment.

**Contribution.** Integrated SAM3 candidate generation, fine-tuned Qwen3-VL candidate-ID selection, forward tracking and shared train/deploy image preprocessing. Added a separate RGB-policy legacy/async/guided-RTC comparison and logging path.

**Technical emphasis.** Target identity must stay causal, and the policy must see the same visual preprocessing at training and deployment.

<details>
<summary>Technical route and current scope</summary>

![QSπ — Target-Aware Manipulation technical route](assets/diagrams/qspi.png)

- **SAM → Qwen → SAM:** SAM3 proposes apple and black-plate candidates. Qwen3-VL-4B compares the candidates using the task and target reference, returning instance IDs rather than an unconstrained pixel location. Frozen SAM3 then tracks the selected target and destination forward, with visibility and unique-reassociation checks.
- **Foreground-preserving visual input:** The head view keeps the target and destination pixels unchanged and multiplies the background by 0.1. The right-wrist view remains original RGB. The same paint/preprocessing implementation is shared by dataset preparation and live inference; a recipe fingerprint checks compatibility with the checkpoint.
- **Causal selection, offline teachers:** Terminal-state identity and teacher tracking support offline labels and auditing. Future observations are not provided to the deployed first-frame selector. Segmented observations update at 2 Hz, while predicted action chunks retain 50 steps on a 30 Hz timeline and the controller runs at 90 Hz.
- **A separate RGB RTC comparison:** The RGB-policy route compares synchronous chunks, ordinary asynchronous execution and guided real-time chunking. RTC guides new chunks using the committed action prefix to account for inference delay. The existing segmented deployment uses a 15-step async cadence; the RGB RTC baseline uses its own 10-step replanning contract. Their combination remains an additional experiment.
- **Reject uncertain or stale execution:** Frontend initialization acknowledges readiness without returning actions; inference then uses a fresh observation. Lost identity, mismatched preprocessing, invalid actions, transport failure, stale responses and queue underruns remain reasons to stop rather than replay old commands indefinitely.

**Current scope.** Source checks cover candidate selection/tracking, prepared RGB integrity and train/deploy preprocessing. RTC includes offline and no-hardware service-path checks. These establish component behavior, not a paired real-robot task-success improvement or unseen-scene recognition accuracy.

**Further experiments.** Measure target-selection accuracy separately from complete grasp-and-place success. Run matched legacy/async/RTC robot trials and evaluate a combined segmented-policy + RTC route after validating cadence and contracts.

</details>

[Code](https://github.com/nnnn251111/QSpi) · [Technical overview](https://nnnn251111.github.io/projects/qspi.html)

### [LingBot: geometry for transparent-object tasks](https://github.com/nnnn251111/r1arm-lingbot)

Transparent structures are difficult visual targets, but a compelling depth visualization alone does not show that a policy learned useful geometry. This project separates the model’s existing teacher-assisted training route from an independent depth-analysis route.

**Contribution.** Prepared the R1Arm slot/camera mapping, final-motor-target data contract, LoRA/FSDP recipe, learning-rate checks and adapter-reload validation. Built an independent frozen MoGe-2 + LingBot-Depth-v0.5 depth-analysis path.

**Technical emphasis.** Keep the original training teacher distinct from independent depth refinement; measure policy benefit before claiming it.

<details>
<summary>Technical route and current scope</summary>

![LingBot Geometry-Aware Manipulation technical route](assets/diagrams/lingbot.png)

- **Audited R1Arm demonstrations:** The source task contains 30 episodes and 14,262 frames at 30 Hz. State uses measured joints/gripper, and action uses q_motor_target plus hand_cmd. Full scalar parity and sampled image decoding were checked; the recorded outcome field is unknown, so integrity is not automatically labeled task success.
- **Robot slots and camera roles:** Seven right-arm joints and the gripper map into the LingBot embodiment slots. Head RGB maps to camera_top and the right wrist to camera_wrist_right; missing views and unrecorded degrees of freedom remain masked instead of invented.
- **Existing geometry/video distillation:** The current recipe keeps the original LingBot-VLA frozen geometry and video teachers. LoRA adapts attention layers while selected router weights remain trainable. The prepared two-GPU FSDP recipe uses rank 16 / alpha 32, with short-run teacher-loss and exact adapter-reload checks.
- **Independent depth analysis:** Frozen MoGe-2 estimates a depth prior and LingBot-Depth-v0.5 refines it for head/wrist comparison. These are model estimates, not calibrated transparent-surface ground truth. The independent v0.5 result does not replace the original training teacher and is not currently an action-policy input.

**Current scope.** Completed work emphasizes data auditing, training preparation, short runs, learning-rate parity and exact reload of 612 adapter tensors. No converged policy result or transparent-target physical success rate is claimed in this presentation.

**Further experiments.** Explore MoGe-2 + LingBot-Depth-v0.5 outputs as policy inputs or additional supervision. Compare against RGB/existing-teacher baselines under matched data and evaluation budgets.

</details>

[Code](https://github.com/nnnn251111/r1arm-lingbot) · [Technical overview](https://nnnn251111.github.io/projects/lingbot.html)

### [SIM-VLA-RUA: source scenes to simulation](https://github.com/nnnn251111/SIM-VLA-RUA)

Moving demonstrations between simulators requires more than converting file formats. Object articulations, contact geometry, robot frames, controller semantics and success conditions must all survive the transfer.

**Contribution.** Audited selected LIBERO data, reconstructed embedded source scenes, resolved assets and compared source/ManiSkill Panda TCP kinematics. Prepared collection and export entry points without treating source reconstruction as a completed simulator migration.

**Technical emphasis.** Frame calibration is necessary for migration, but articulated objects, contacts and success conditions still need validation.

<details>
<summary>Technical route and current scope</summary>

![SIM-VLA-RUA technical route](assets/diagrams/simulation.png)

- **Select and audit source demonstrations:** Five LIBERO tasks retain all 50 original demonstrations each, for 250 source episodes. Task identities and integrity reports remain explicit. The source 20 Hz, 7-D relative OSC_POSE commands are not relabeled as R1Arm absolute joint targets or ManiSkill actions.
- **Reconstruct source geometry:** The pipeline parses MuJoCo XML embedded in the demonstrations, resolves original meshes/textures and records initial body/geometry poses. Articulated objects such as drawers require their joint semantics to be preserved during a later SAPIEN migration.
- **Calibrate the Panda frames:** Source Panda TCP forward kinematics is compared with ManiSkill Panda using matched joint samples. Per-task transforms and residuals are stored in manifests. These fits establish a coordinate comparison, not dynamic equivalence or correct contact behavior.
- **Collection and model boundaries:** ManiSkill Panda planning/interactive collection and trajectory-to-LeRobot export entry points are included. Planner-dependent collection must pass its own smoke test. LeRobot-to-Dexbotic references preserve source actions and do not by themselves make the imported task executable in ManiSkill.

**Current scope.** Source reports document asset resolution and Panda frame calibration. Runnable SAPIEN migration of the five tasks, contact/collision parity, reliable planner-based collection, matched model baselines and RUA evaluation remain incomplete.

**Further experiments.** Complete executable scene/task migration and validate contacts, collisions and task success. Build baseline training/rollout evaluations before further RUA experiments.

</details>

[Code](https://github.com/nnnn251111/SIM-VLA-RUA) · [Technical overview](https://nnnn251111.github.io/projects/simulation.html)

## Working principles

- Keep measured state distinct from commanded action; preserve joint, camera, unit and timing conventions.
- Reuse established model implementations and make robot-specific changes explicit.
- Separate component validation, offline/service checks and physical-task evidence.
- Present untried geometry, simulator-transfer and RUA ideas as further experiments.
