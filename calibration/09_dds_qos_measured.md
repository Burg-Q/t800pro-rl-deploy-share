# 通信、DDS 与 QoS（实测）

## 1. 现场网络

| 角色 | 地址 | 说明 |
|---|---|---|
| AI 单元（策略运行） | `<AI_UNIT_IP>/24`（`eth1`） | 另有 `eno1=<AI_UNIT_ALT_IP>/24`、`docker0=<DOCKER_IP>` |
| 运控单元 | `<MOTION_UNIT_IP>` | SSH 用 `<user>@<MOTION_UNIT_IP>`，不是 AI 单元的 `<user>` |
| 路由 | `ip route get <MOTION_UNIT_IP>` → `dev eth1` | ping 实测 0.4 ms、0 丢包 |

> **ping 通不等于 DDS 通。** DDS 可能绑在另一块网卡（`eno1` / `docker0` / `veth`）或只走 peers 单播。唯一判据是 `ros2 topic info` 里能否看到对端的发布者/订阅者。

## 2. 厂商节点实际环境（从运行进程读出）

```bash
tr '\0' '\n' < /proc/$(pgrep -f robot_manager | head -1)/environ \
  | grep -E '^(ROS_|RMW_|CYCLONE)'
```

实测值：

```text
ROS_DOMAIN_ID=69
ROS_LOCALHOST_ONLY=0
RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
CYCLONEDDS_URI=file:///app/applications/install/bringup/cyclonedds.xml
```

XML 内容（关键部分）：

```xml
<CycloneDDS>
  <Domain id="any">
    <General>
      <Interfaces><NetworkInterface name="eth1" /></Interfaces>
      <AllowMulticast>true</AllowMulticast>
    </General>
    <Discovery>
      <Peers><Peer address="<MOTION_UNIT_IP>" /></Peers>
    </Discovery>
  </Domain>
</CycloneDDS>
```

即：**只绑 `eth1`，并单播指定 运控单元**。这不是优化项，是本机跨机通信的必要条件。

## 3. 每个终端必须做的三件事

```bash
cd "$HOME/<deploy_dir>"
export T800PRO_CYCLONEDDS_URI=file:///app/applications/install/bringup/cyclonedds.xml
test -r "${T800PRO_CYCLONEDDS_URI#file://}"
source config/orin_env.bash
```

`config/orin_env.bash` 只设域 69 / localhost=0 / RMW，**不设 `CYCLONEDDS_URI`**。漏掉它的典型症状：

- AI 单元本地节点看得见（`robot_manager`、`dashboard_node`、`data_recorder`）；
- 运控单元侧节点全部不可见；
- `/hardware/*` 的 `Publisher count: 0`；
- `/hardware/joint_command`、`/motion/set_motion_state` 显示 `Unknown topic`；
- `/motion/motion_state` echo 超时。

补上后 10 秒内 `ros2 node list` 从 12 个涨到 19 个，5 个关键端点全部出现。

**策略终端、`switch_motion.py` 终端、录包终端都要设。** 缺一个就静默看不到运控，且录包会缺话题。

## 4. 健康图判据

| 检查 | 期望 |
|---|---|
| `ros2 node list` | 19 个节点；含运控单元侧 `hardware_interface_node`、`joint_node`、`locomotion_interface_node`、`manager_node`、`common_data_node`、`data_monitor_node`、`bucket_head_readonly` |
| `/hardware/joint_state` | 1 个发布者（`hardware_interface_node`） |
| `/hardware/gamepad_keys` | 1 个发布者 |
| `/motion/motion_state` | 1 个发布者（`locomotion_interface_node`） |
| `/hardware/joint_command` | **1 个订阅者（`joint_node`）；发布者为 0 是正常的**（策略还没启动） |
| `/motion/set_motion_state` | **1 个订阅者；发布者为 0 是正常的**（切换脚本还没启动） |
| `current_motion_task` | `pd_stand`，可切换目标含 `joint_bridge` |

`/heartbeat` 的发布者全是 AI 单元本地节点，**不能**当跨机连通证据。

## 5. QoS 与频率

| 话题 | 方向 | QoS | 实测频率/备注 |
|---|---|---|---|
| `/hardware/joint_state` | 订 | Best Effort / Volatile，depth 3 | ≈ 496 Hz，43 维 |
| `/hardware/imu_info` | 订 | Best Effort / Volatile | — |
| `/hardware/gamepad_keys` | 订 | Best Effort / Volatile | ≈ 50 Hz |
| `/motion/motion_state` | 订 | Reliable 发布 + Best Effort 订阅 | 状态变化时更新 |
| `/hardware/joint_command` | 发 | Best Effort / Volatile，depth 3 | 策略 100 Hz |
| `/hardware/joint_command_feedback` | 订 | Best Effort | 运控回显 |

说明：

- **RELIABLE 发布 + BEST_EFFORT 订阅是兼容的**（`/motion/motion_state` 就是这种组合），不要误判成 QoS 不匹配。
- `ros2 topic info` 里出现的 `rosbag2_recorder` 很可能是机器人**自带的自动录包**（`data_recorder`），它只订阅 5 个话题、不含 `/hardware/joint_command`；不要把它当成自己启动的 recorder，也不要用它反推话题是否正常。
- `ros2 topic hz` 被 `timeout` 掐停时报 `failed to initialize wait set` 是无害的收尾错误。
- 域 69 对应 UDP 24650；如果运控单元上只看到 7400，说明它在域 0。可用 `ss -lunp | grep -E ':7400|:24650'` 粗查。

## 6. 策略节点的时序实测

走行轮（`run_c_forward_walk`）：

| 指标 | 数值 |
|---|---|
| 发布周期 P50 / P95 / P99 | 10.0 / 12.4 / 17.8 ms |
| 最大发布间隔 | 60.1 ms（出现在零速段） |
| 命令与 bag 接收差中位数 | 2.1 ms |
| 命令与 bag 接收差 P95 | 4.0 ms |
| MNN 单帧推理 | 约 1–4 ms（`infer_max` 多数 < 5 ms，偶发 11.9 ms） |

100 Hz 的 10 ms 预算里，推理占 1–4 ms，剩余给 DDS 和调度。P99 17.8 ms 说明偶发超时，但策略能继续；最大 60.1 ms 出现在零速段，是需要在提高速度前关注的风险点。

## 7. 录包话题（必须完整）

```bash
ros2 bag record -o "$RUN/bag" \
  /motion/motion_state /hardware/gamepad_keys /hardware/power_info \
  /hardware/joint_state /hardware/imu_info /hardware/motor_command \
  /hardware/joint_command /hardware/joint_command_feedback
```

进透传前应看到已订阅模式、手柄、关节状态、IMU、运控反馈；策略启动后再出现 `/hardware/joint_command` 的订阅。

需要分析电机实测或驱动码时，短轮次可加 `/hardware/motor_state`、`/hardware/motor_debug`，先用 `ros2 topic info -v` 确认当前固件是否发布。

## 8. 验收条件

- [ ] `ros2 node list` 含运控单元侧 7 个节点。
- [ ] 上述 5 个关键端点方向/数量符合第 4 节。
- [ ] `current_motion_task=pd_stand`，`joint_bridge` 在可切换列表。
- [ ] `joint_state` 43 维、≈496 Hz；IMU 有有效四元数与角速度。
- [ ] 没有旧策略节点残留（`pgrep -af 'rl_policy_node[.]py'` 为空）。
- [ ] 策略启动后 `/hardware/joint_command` 出现 1 个发布者（本节点）。
