# 手柄标定（F710，实测）

## 1. 结论先行

本机（现场实测，三轮沿用）的 Logitech F710 映射为：

| 功能 | `GamepadKeys.analog_states` 下标 | 符号 | 说明 |
|---|---:|---:|---|
| 前/后（vx） | 2 | +1 | 前推为正，后拉为负 |
| 左/右（vy） | 3 | +1 | 左推为正，右推为负（本部署 `vy` 恒为 0） |
| 左转/右转（wz） | 5 | +1 | 左推为正（本部署 `wz` 恒为 0） |
| 左扳机 LT | 0 | — | 未用于速度 |
| 右扳机 RT | 1 | — | 未用于速度 |
| 右杆前后 | 4 | — | 本部署未使用 |
| 右杆左右 | 5 | — | 与 wz 共用，见上 |

部署配置：

```yaml
gamepad_map: {vx: 2, vy: 3, wz: 5}
gamepad_sign: {vx: 1, vy: 1, wz: 1}
command_deadband: 0.10
gamepad_timeout: 0.25          # 秒；超时按斜坡减到零
command_scale: [0.50, 0.0, 0.0] # 满杆 vx=+0.50 m/s
command_range: {vx: [-0.30, 0.50], vy: [0.0, 0.0], wz: [0.0, 0.0]}
command_slew_limit: [0.4, 0.4, 0.4]  # m/s²（或 rad/s²）
```

## 2. 为什么这一项必须先测

随包默认值曾经是 `{vx: 3, vy: 2, wz: 4}`，与本机固件不符。按默认值上机的实际后果：

- **前推左摇杆完全没反应**：index 2 被当成 `vy`，而 `command_scale[1]=0`。
- **左推左摇杆反而前进 +0.8 m/s**：index 3 被当成 `vx`。
- **前推右摇杆变成左转**：index 4 被当成 `wz`。

这不是“手感不对”，是进入 `joint_bridge` 后会直接产生错误速度指令。历史上这一条被列为 P0 交付缺陷。

> 注：当前 `model_15000` 配置已带 `gamepad_sign`，可处理单轴反向；但**轴号错**只能改 `gamepad_map`，符号错才改 `gamepad_sign`。两者不要混。

## 3. 现场核对步骤（必须）

机器人保持 `pd_stand`，不要进透传。

```bash
# 终端 C，每个终端先 source config/orin_env.bash 并设 CYCLONEDDS_URI
timeout -s INT 8s ros2 topic echo /hardware/gamepad_keys \
  --qos-reliability best_effort --field hardware_connected

timeout -s INT 20s ros2 topic echo /hardware/gamepad_keys \
  --qos-reliability best_effort --field analog_states
```

操作与判据：

| 操作 | 预期 |
|---|---|
| 双杆回中 | 6 轴都在 ±0.10 内，`hardware_connected: true` |
| 左杆缓慢前推 | `analog_states[2]` 从 0 向 +1 变化 |
| 左杆缓慢后拉 | `analog_states[2]` 向 −1 变化 |
| 左杆左推 | `analog_states[3]` 向 +1 变化 |
| 右杆左/右 | `analog_states[5]` 向 +1 / −1 变化 |

再核对节点实际入模速度：

```bash
# 终端 B 启动策略后，前推约两成
# 日志应出现 cmd=(+0.10,+0.00,+0.00) 左右
grep '\[stats\]' "$RUN/policy.log" | tail
```

## 4. 失败处理

| 现象 | 处理 |
|---|---|
| 前推没反应 | 先确认 `gamepad_map.vx` 是否为 2；再看 `command_scale[0]` 是否非零 |
| 左推变前进 | `vx/vy` 轴号互换，改 `gamepad_map`，不要改符号 |
| 前推变后退 | 只改 `gamepad_sign.vx: -1` |
| 回中仍有 0.1–0.2 的残留 | 检查死区；本机死区 0.10，若硬件漂移更大需现场评估，不能直接放大死区掩盖 |
| `hardware_connected: false` | 查接收器、电池、配对；不要进透传 |
| 手柄 0.25 s 不更新 | 节点按斜坡把指令降到零；确认不是接收器掉线 |

## 5. 验收条件

- [ ] 双杆回中，6 轴均在 ±0.10 内。
- [ ] 前推左杆 → `analog_states[2]` 为正。
- [ ] 左推左杆 → `analog_states[3]` 为正。
- [ ] 右杆左右 → `analog_states[5]` 变化。
- [ ] 节点日志打印 `手柄映射（下标/符号）: vx=2(+1), vy=3(+1), wz=5(+1)`。
- [ ] 前推两成，`[stats] cmd` 约为 `+0.10`；回中后约 0.25 s 内降到 0。

未全部通过，不得进入第 3.8 节“起步状态”。
