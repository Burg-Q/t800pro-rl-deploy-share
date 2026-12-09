# 真机证据索引

本目录只保留体积小、可直接阅读的脱敏日志与配置。完整 bag、逐帧 CSV 与手柄回放 JSON 含绝对时刻和主机路径，**不随本分享包分发**，仅在受控环境保留。

## 三轮真机（model_15000）

| 轮次 | 内容 | 本目录文件 |
|---|---|---|
| `run_a_hold` | 吊架下位置保持 | `hold.log`、`config.yaml` |
| `run_b_zero_speed` | 零速策略接管 | `policy.log`、`config.yaml` |
| `run_c_forward_walk` | 正向走行与回中 | `policy.log`、`config.yaml` |

完整目录（受控环境）包含：`bag/`、`policy.csv` 或 `hold.csv`、`policy.log` 或 `hold.log`、`config.yaml`。

关键日志行：

```text
策略加载成功: model_15000.mnn (backend=mnn, in=1128, out=23, dt=0.01)
手柄映射（下标/符号）: vx=2(+1), vy=3(+1), wz=5(+1)
节点就绪: 门控状态=joint_bridge, hold=0.0s, transition=0.3s, ...
通用单帧参考角限幅: 0.600 rad
J04/J10 单帧参考角限幅: 1.000 rad
开始接管: ... entry_limit_delta=0.0000 rad, g_proj=[...], |w|=0.003
支撑衔接 J00–J11: ... 样本年龄=16.2 ms
过渡完成，策略全量输出
[stats] phase=POLICY cmd=(+0.50,+0.00,+0.00) ...
motion_state: joint_bridge -> pd_stand
已离开透传态，复位节点并停止发布
```

> 日志中的 `[INFO]` 时间戳、主机路径与运行目录名已移除；事件顺序和数值保持不变。

## 旧版停车失稳（model_19999，反例）

| 文件 | 内容 |
|---|---|
| `run_d_stop_fault/policy_fault.log` | 脱敏终端日志：接管、走行、回中、第二次前推、手动急停 |

事件顺序：

1. 第一次策略速度归零；
2. 第二段正向杆量，持续约 3.1 s，峰值 0.355 m/s；
3. 第二次归零；
4. 第二次归零后约 1.2 s，膝踝速度放大；
5. J04 已发布参考角单帧 `+0.464 → −0.536 rad`；
6. 操作者手动 `joint_bridge → idle`（急停）。

该轮的逐帧 CSV 与手柄回放 JSON 含绝对时刻，未随包分发；关键数值已写入 `calibration/10_real_robot_metrics.md`。

## 使用说明

- 日志中的 ROS 时间戳已移除；`joint_state`/`imu_info` 的 `header.stamp` 恒为 0，不要用 header 对齐。
- 这些证据只覆盖“单台机器人、单次现场、吊架保护”的工况；不能外推为全速度/全方向/受载结论。
- 本目录不含人员、单位、内网地址、主机路径或绝对日期/时刻。
