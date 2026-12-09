# T800 Pro RL 行走策略真机部署分享（材料包）

面向准备参与真机部署的工程师与新人，基于现场三轮真机验收，以及此前 `model_19999` 的故障复盘。

保密处理：已移除绝对日期/时刻、人员/单位名称、内网地址、账号与主机路径；保留相对时长、频率与数值。文件名已统一为英文，Markdown 内部链接已同步。

完整性校验（分发前/接收后）：

```bash
shasum -a 256 -c SHA256SUMS
```

## 怎么用这份材料

| 场景 | 建议阅读 |
|---|---|
| 30–40 分钟团队分享 | 主文档第 0–2 节 + 第 3.2/3.5/3.7/3.8 节 + 第 4.2/4.3/4.4 节 + 第 5 节 |
| 新人入职第一周 | 主文档全文 → `calibration/README.md` → `OFFLINE_DEPLOY.md` |
| 上机前 10 分钟 | `field_checklist.md` |
| 查某个数 | `calibration/03/07/08/09/10` |
| 复现/回放数据 | `evidence/` + 主文档附录 B |

## 文件

| 文件 | 内容 |
|---|---|
| [T800Pro_RL_Walking_Deployment_Review.md](T800Pro_RL_Walking_Deployment_Review.md) | 主文档：架构、原则、流程、安全、新人建议 |
| [field_checklist.md](field_checklist.md) | 可打印的逐项检查表 |
| [calibration/README.md](calibration/README.md) | 标定数据索引、可信度边界、换机复核清单 |
| [calibration/03_joint_calibration_43dof.md](calibration/03_joint_calibration_43dof.md) | 43 轴默认角/增益/限位/验证状态 |
| [calibration/07_gamepad_calibration_measured.md](calibration/07_gamepad_calibration_measured.md) | F710 六轴映射与核对命令 |
| [calibration/08_imu_observation_alignment_measured.md](calibration/08_imu_observation_alignment_measured.md) | IMU 静止值、`header.stamp=0`、观测拼装 |
| [calibration/09_dds_qos_measured.md](calibration/09_dds_qos_measured.md) | 域 69、CycloneDDS、图检查、时序 |
| [calibration/10_real_robot_metrics.md](calibration/10_real_robot_metrics.md) | 三轮帧数/时长/速度段/交还边沿/未测项 |
| `evidence/` | 三轮日志与配置、旧版停车 CSV、手柄回放 |

## 一页纸数字

- 平台：T800 Pro，43 DoF = 29 本体 + 14 手；策略控 23 轴（12 腿 + 1 腰 + 10 臂）。
- 策略：1128 维观测 = 15×75+3；23 维动作；100 Hz（10 ms）；MNN。
- 真机三轮：6,269 帧；位置保持 1,114 帧/11.2 s；零速 1,269 帧/12.8 s；走行 3,886 帧/39.2 s。
- 走行速度：+0.358 / +0.160 / +0.500 / +0.280 m/s 四段；0.50 平台约 5.07 s。
- 回放：5,155 帧 ONNX vs 现场 MNN，最大差 1.84e-05。
- 时序：发布周期 P50/P95/P99 = 10.0/12.4/17.8 ms；最大 60.1 ms。
- 交还：走行轮首个 CLASSIC 反馈早于模式回执 185.8 ms；其间 18 帧外部 RL。
- 安全：软件只停发/限幅，不切模式、不断电；急停是人。
- 未做：后退/转向/受载/足底接触/温度/逐轴零偏。

## 分享提纲（40 分钟）

1. 5 min：我们落地到什么程度（第 0 节）——先讲边界，避免过度承诺。
2. 5 min：架构与 I/O（第 1 节）——一张链路图。
3. 5 min：六条原则与七个 Gate（第 2 节）。
4. 12 min：流程四个关键点（3.2 模式、3.5 标定、3.7 吊架、3.8 起步）。
5. 8 min：安全分层与“算法不自动断电”（第 4 节）。
6. 5 min：新人第一周与三个“绝对不要”（第 5 节）。

## 重要声明

- 本材料中的数值均来自工程内文件、现场日志/bag 或厂商文档；没有编造。
- 配置值不等于实测值；未验证项在每份文件末尾单列。
- 换机器人、换固件、拆装关节后，必须重新做 `calibration/README.md` 的“换机最小复核清单”。
- 本项目真机结论仅覆盖：吊架保护下、正向直行 0–0.50 m/s、零速站立、回中停车、遥控交还。
