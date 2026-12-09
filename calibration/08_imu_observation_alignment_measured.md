# IMU、状态估计与观测对齐（实测 + 未验证项）

## 1. 消息与坐标系

`/hardware/imu_info`（`interface_protocol/msg/ImuInfo.msg`）：

```text
std_msgs/Header header
geometry_msgs/Quaternion quaternion   # 姿态四元数
geometry_msgs/Vector3 rpy             # 欧拉角
geometry_msgs/Vector3 linear_acceleration
geometry_msgs/Vector3 angular_velocity
```

策略使用的两项：

- `base_ang_vel`：`ImuInfo.angular_velocity` 的 3 轴，直接进观测。
- `projected_gravity`：由四元数旋转得到，节点实现为 `g_proj = -R[2, :]`（机体系下的重力方向），归一化后使用。

## 2. 静止实测（`pd_stand`，机器人静止）

| 项 | 实测 | 判据 |
|---|---|---|
| `linear_acceleration.z` | ≈ +9.787 m/s² | 接近 +9.8，符号为正 |
| `angular_velocity` 三轴 | ≈ 0 | 静止无持续偏置 |
| 投影重力 | ≈ `[0, 0, -1]` | 与“重力指向机体 −z”一致 |
| `rpy` / yaw | yaw ≈ −0.325 rad | **只是初始朝向**，不是零位误差 |

走行轮接管瞬间的日志：

```text
g_proj=[ 0.0154  0.0007 -0.99988]  |w|=0.003
```

说明进入透传时姿态基本水平、角速度很小，观测没有明显异常。

## 3. 两个必须知道的坑

### 3.1 `header.stamp` 恒为 0

`/hardware/joint_state` 与 `/hardware/imu_info` 的 `header.stamp` **实测恒为 0**；`gamepad_keys` 和 `motion_state` 是真实时间。

- 节点按**接收时刻** `time.monotonic()` 判新鲜度，所以运行不受影响。
- **事后对齐不能用 header 时间戳**。要用 bag 的 `messages.timestamp`（UTC 接收时间）或 CSV 里的本地单调时钟列（`t`、`*_rx_t`）。
- 数据分析就是用 bag 接收时间 + CSV 本地时间建立的时钟对齐。

### 3.2 角速度轴向/符号未逐轴验证

厂商没有说明 `ImuInfo.angular_velocity` 的坐标系与训练 `base_ang_vel` 的对应关系。原计划“吊架下受控旋转核对轴向与符号”，截至本文档整理时**没有留下完整的逐轴旋转记录**。

已经能确认的是：

- 静止时投影重力方向正确；
- 站立、低速直行、回中过程中策略能保持平衡，说明 roll/pitch 投影和 yaw 角速度的主方向没有整体反号；
- 但 **三轴各自的符号、是否存在 IMU 安装旋转、角速度单位/尺度** 尚未用受控旋转逐项核对。

> 这是“未验证项”，不是“已验证”。在提高速度、增加转向或做受载任务前，必须补做：吊架悬空，分别绕 x/y/z 缓慢正反向旋转，记录 `angular_velocity` 与 `rpy`，和期望轴向逐项对照。

## 4. 观测拼装（与训练契约一致）

单帧 75 维：

```text
[joint_pos_rel(23), joint_vel(23), last_action(23), base_ang_vel(3), projected_gravity(3)]
```

- `joint_pos_rel`：43 维 `joint_state.position` 取 23 个策略轴，减去 `default_joint_q`。
- `joint_vel`：同一 23 轴的 `joint_state.velocity`，**不缩放**。
- `last_action`：上一帧 **未裁剪** 的 23 维原始动作；`feed_unclipped_action: true`。
- 15 帧历史按 **term-major、组内从旧到新** 排列。
- 末尾再拼当前 `velocity_commands(3)`，无历史。
- 总长：`15 × 75 + 3 = 1128`。

归一化内嵌在导出的 `.mnn/.onnx` 里，节点喂**原始观测**，不做任何 scale。这一点如果搞反（在节点里再归一化一次），策略会输出完全错误的动作。

## 5. 接管瞬间的历史预填

进入 `joint_bridge` 的第一帧：

- 15 帧观测历史全部预填为**当前实测帧**；
- 动作历史置零；
- 随后按 0.30 s 平滑过渡到策略全量输出；
- 支撑衔接用 `pd_stand` 的 J00–J11 实测力矩减去首帧 PD 力矩，得到前馈偏置，随 `alpha` 渐退到 0。

 走行轮日志：

```text
开始接管: hold=0.0s, transition=0.3s, entry_limit_delta=0.0000 rad,
          g_proj=[0.0154 0.0007 -0.99988], |w|=0.003
支撑衔接 J00–J11: 站立实测力矩=[2.96, 0.22, -10.34, 5.19, 10.12, -5.09,
                                4.94, -6.61, 7.25, 6.18, 10.29, 7.04] N·m,
                 样本年龄=16.2 ms
过渡完成，策略全量输出
```

`entry_limit_delta=0.0000` 表示接管目标与当前实测姿态一致，没有首帧跳变。

## 6. 回放对齐验收

 两轮 RL 共 **5,155 帧**：

- 用现场观测重建 15 帧历史；
- 输入部署 ONNX；
- 与现场 MNN 实际输出逐帧比较；
- **动作最大绝对差 ≈ 1.84e-05**。

离线自检的另一组数据：

- AI 单元 `verify_model.py --backend mnn`：24 帧 C++ 回放最大绝对差 **1.05e-05**（阈值 1e-4）；
- 开发机 MNN vs ONNX 256 组探针：最大绝对差 **3.81e-05**。

## 7. 未验证/假设清单

- [ ] IMU 角速度三轴符号与轴向（**未完成受控旋转**）。
- [ ] IMU 安装旋转矩阵是否为单位阵（厂商未给，未实测）。
- [ ] `joint_state.velocity` 是否经过任何滤波/减速比换算（按厂商消息语义直接使用，未独立辨识）。
- [ ] 关节零位偏置的逐轴误差（本工程不维护，依赖固件）。
- [ ] 足底接触/载荷（bag 无接触力，只有关节力矩）。
