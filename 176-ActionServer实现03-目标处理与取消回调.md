# Go2 导航 ActionServer 实现（三）：目标处理与取消回调

## 1. 概述

本节实现 ActionServer 的两个关键回调函数：

- `_goal_callback`：对客户端提交的目标请求进行合法性校验；
- `_cancel_callback`：处理客户端发送的取消任务请求。

## 2. 目标处理回调 `_goal_callback`

### 2.1 需求分析

客户端提交的目标值是一个浮点数（前进距离），需要判断其是否大于零：

- 大于零：合法，接受目标，开始执行运动任务；
- 小于等于零：非法，拒绝目标，终止后续流程。

### 2.2 导入响应类型

```python
from rclpy.action import CancelResponse, GoalResponse
```

### 2.3 实现目标处理回调

```python
def _goal_callback(self, goal_request: NavigateGoal):
    """判断客户端提交的前进距离是否合法，合法则接受，否则拒绝"""
    if goal_request.goal.distance > 0.0:
        self.get_logger().info(f'提交的数据合法，机器人开始运动（前进距离: {goal_request.goal.distance} 米）')
        return GoalResponse.ACCEPT
    else:
        self.get_logger().error('提交的数据非法（距离必须大于零），拒绝本次目标请求')
        return GoalResponse.REJECT
```

> **设计思路**：将数据校验逻辑放在回调函数中，而非在主逻辑里处理，能够尽早拦截非法请求，提升系统响应效率。

### 2.4 与默认实现的区别

ActionServer 默认的 `goal_callback` 实现为**无条件接受**所有目标请求。本节将其改为**有条件接受**，以满足前进距离大于零的合法性约束。

## 3. 取消任务回调 `_cancel_callback`

### 3.1 需求分析

当客户端在运动过程中发送取消请求时，服务端应**无条件接受取消**，立即让机器狗停止运动，并将状态通知客户端。

### 3.2 导入取消响应类型

```python
from rclpy.action import CancelResponse
```

### 3.3 实现取消回调

```python
def _cancel_callback(self, goal_handle):
    """无条件接受客户端的取消请求，停止机器狗运动"""
    self.get_logger().info('收到取消任务请求，正在停止机器人运动')
    self._current_api_id = 'stop_move'   # 切换为停止指令
    return CancelResponse.ACCEPT
```

> `CancelResponse.ACCEPT` 表示服务端同意取消任务，此后目标状态将被标记为取消；`CancelResponse.REJECT` 表示拒绝取消。

### 3.4 默认实现行为对比

- **默认 `_cancel_callback`**：无条件拒绝取消请求（`CancelResponse.REJECT`），客户端无法中断正在执行的任务；
- **本节实现**：无条件接受取消请求（`CancelResponse.ACCEPT`），允许客户端随时中断任务。

## 4. 测试步骤

### 4.1 编译功能包

```bash
colcon build --packages-select go2_nav
source install/setup.bash
```

### 4.2 启动导航服务

```bash
ros2 launch go2_nav nav.launch.py
```

### 4.3 发送测试目标

```bash
# 测试非法数据（应被拒绝）
ros2 action send_goal --feedback /nav go2_mini_real_interfaces/action/NavNavigate '{goal: {distance: -1.0}}'

# 测试合法数据（应开始运动）
ros2 action send_goal --feedback /nav go2_mini_real_interfaces/action/NavNavigate '{goal: {distance: 1.0}}'
```

### 4.4 验证要点

| 测试场景 | 预期行为 |
|---------|---------|
| 提交 `-1.0` 米 | 服务端打印"数据非法"，目标被拒绝，机器狗不动 |
| 提交 `1.0` 米 | 服务端打印"机器人开始运动"，机器狗向前行走 |
| 运行中按 Ctrl+C | 发送取消请求，机器狗立即停止 |

> 以上测试完成后，下一步将进入 `_execute_callback` 主逻辑的实现。