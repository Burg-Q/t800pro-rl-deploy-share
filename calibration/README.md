# 真机标定与配置文件汇总

本目录只汇总 **T800 Pro v7 / model_15000 真机部署实际使用或核对过** 的标定、配置与实测数据。文件分三类：

- **原样拷贝**：部署包或厂商仓库里的文件；数值与结构未改，仅为保密替换了单位/时间/路径标识。
- **整理表**：从原样文件交叉生成，便于阅读；生成口径写在该文件开头。
- **实测记录**：在真机或真机导出的 bag/CSV 上测到的结果；未测到的项明确写“未验证”。

> **重要边界：本工程没有做“逐关节零位 + 方向 + 减速比 + 连杆误差”的完整标定。**
> 关节零位与电机方向由运控单元固件和厂商配置（`motor/default.yaml`、`parallel_ankle/default.yaml`）决定；策略侧只消费 `joint_state` 的 43 维角度，并默认它已经在正确的关节坐标系下。真机验证到的是“按 `i = J{i}` 映射后整机站立与低速直行方向正确、J04 正向与 J10 正/反向小偏移有响应”，不是一套可复用的高精度标定参数；**没有**逐轴“只动 Jxx 看第 xx 位”的完整核对。
> 因此，换一台机器人、换固件、拆装过关节或更换电机后，**必须重新做第 3.5 节的零位/方向/限幅检查**，不能直接套用本目录的数值。

## 文件索引

| 文件 | 类型 | 来源 | 用途与状态 |
|---|---|---|---|
| `01_deploy_config_snapshot_t800pro_v7.yaml` | 原样拷贝 | `<deploy_dir>/config/t800pro_v7.yaml`（SHA-256 见部署包 `SHA256SUMS`） | 真机生效配置：模型、观测、23 轴映射、43 轴默认角/增益/限位、手柄、安全阈值。**这是部署基线，不是出厂标定文件。** |
| `02_model_contract_model_15000.contract.json` | 原样拷贝 | 同目录 `policies/model_15000.contract.json` | 训练侧契约：1128 维观测、23 维动作、15 帧历史、速度域、23 轴参考角。与 YAML 启动时交叉校验。 |
| `03_joint_calibration_43dof.md` | 整理表 | 由 01、02、04 与厂商 43 DoF URDF 交叉生成 | 43 轴逐行：电机 sign、零偏、默认角、kp/kd、动作比例、机械行程、PD 参考区间、验证状态。**逐行标注了哪些是配置值、哪些经过真机验证。** |
| `04_motor_sign_offset_default.yaml` | 原样拷贝 | 厂商 Native SDK 镜像 `assets/config/t800pro/motor/default.yaml` | 43 轴电机方向符号 `sign`、`default_position_offset`（全 0）、使能表。方向问题的第一手依据。 |
| `05_parallel_ankle_calibration_default.yaml` | 原样拷贝 | 厂商 SDK 镜像 `assets/config/t800pro/parallel_ankle/default.yaml` | 双踝并联解算参数：`joint_bias`（单位 deg，文件注释）、`joint_direction`、`euler_bias`、连杆几何。左踝 `joint_bias=[179.31, -4.1]`，右踝 `[184.1, 0.69]`。 |
| `06_pd_stand_factory_config.yaml` | 原样拷贝 | 厂商 SDK 镜像 `assets/config/t800pro/pd_stand/default.yaml` | 原厂 `pd_stand` 的 43 轴目标（全 0）、刚度/阻尼。**注意：原厂腿部刚度 1080/480/880/1000/800/100，与策略 kp 180/100/100/180/40/40 不是一套。** |
| `11_t800pro_43dof.urdf` | 原样拷贝 | 厂商 43 DoF URDF | 43 轴名称、顺序、关节行程的最终依据。 |
| `12_official_rl_walking_example_reference.yaml` | 原样拷贝 | 厂商 SDK 镜像 `assets/config/t800pro/rl_walking_example/default.yaml` | 厂商 72 维行走策略参考：关节顺序、默认角、kp/kd、动作比例、100 Hz、0.5 s 过渡。用于交叉核对，**不是本策略配置**。 |
| `07_gamepad_calibration_measured.md` | 实测记录 | 现场 + 运行日志 | F710 六轴下标、符号、死区、速度映射、核对命令。 |
| `08_imu_observation_alignment_measured.md` | 实测记录 | 静止测量 + 运行日志 | IMU 静止值、`header.stamp=0`、观测拼装与历史顺序、回放对齐误差。**角速度三轴符号未逐轴验证。** |
| `09_dds_qos_measured.md` | 实测记录 | 现场 | 域 69、CycloneDDS XML、节点/话题/QoS/频率、常见“ping 通但 DDS 不通”。 |
| `10_real_robot_metrics.md` | 实测记录 | 三轮 bag/CSV/日志 + 故障轮 | 三轮帧数、时长、速度段、回中、交还边沿、限幅/裁剪、时序分位数、未测项。 |

真机原始证据在 `../evidence/`：

| 目录 | 内容 |
|---|---|
| `run_a_hold/` | 吊架位置保持轮：`hold.log`、当轮 `config.yaml` |
| `run_b_zero_speed/` | 零速策略接管轮：`policy.log`、`config.yaml` |
| `run_c_forward_walk/` | 正向走行与回中轮：`policy.log`、`config.yaml` |
| `run_d_stop_fault/` | 旧版 `model_19999` 停车失稳轮：`policy_fault.log`（原始 CSV/JSON 含时间信息，未随包分发） |

完整 bag 与逐帧 CSV 体积较大（单轮 240–465 MB），保留在原机/导出机：

- `<local_workspace>/<runs_dir>/run_a_hold/`
- `<local_workspace>/<runs_dir>/run_b_zero_speed/`
- `<local_workspace>/<runs_dir>/run_c_forward_walk/`
- `<local_workspace>/<runs_dir>/run_d_stop_fault/`

## 换机/换固件后的最小复核清单（必须）

1. `ros2 topic echo /hardware/joint_state`：数组长度 43，顺序 J00…J42，`pd_stand` 下角度接近 0。
2. 吊架下 `--hold-position`：续发原厂 CLASSIC 43 轴目标，机身不前倾、不漂移；单轴 `--hold-offset <idx> 0.001` 检查 J04/J10 等关键轴方向。
3. 手柄：双杆回中在 ±0.10 内；左杆前推 → `analog_states[2]` 为正；左杆左推 → `[3]` 为正；右杆左右 → `[5]`。
4. IMU：静止时 `linear_acceleration.z ≈ +9.8`、角速度 ≈ 0、投影重力 ≈ `[0,0,-1]`；吊架下绕三轴受控旋转，核对 `angular_velocity` 与训练 `base_ang_vel` 的轴向/符号。
5. 双踝：并联解算下 J04/J10 与 J05/J11 的响应方向、幅度；确认 `parallel_ankle` 的 `joint_bias` 与本机固件一致。
6. 限位：`--hold-position --hold-offset` 仅在 ±0.05 rad 内做；逐步走行时观察 J04/J10 是否频繁触发 ±0.63068 rad 参考角裁剪。

以上任一项不通过，不要进入策略接管。

## 数据可信度标记

- **实测**：有现场命令输出、日志或 bag 数据支撑，文档中给出轮次或相对时间。
- **配置值**：来自部署 YAML、模型契约、厂商 SDK 配置或 URDF；不代表已在本机逐项测量。
- **未验证/假设**：明确写出，不用推测值填空。本文档中没有出现“大概”“应该是”的数值。
