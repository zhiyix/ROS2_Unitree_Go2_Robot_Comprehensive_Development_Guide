# Go2 导航 ActionClient 实现（五）：最终执行结果处理

## 1. 概述

本节实现**最终执行结果**的获取与处理。当目标执行完成后（成功、失败或被取消），服务端会向客户端返回最终结果，其中包含机器人停止时的坐标位置。

## 2. 获取最终执行结果

### 2.1 异步获取机制

`ClientGoalHandle` 提供了 `get_result_async()` 方法，以异步方式获取最终执行结果：

```python
if goal_handle.accepted:
    self.get_logger().info('目标请求被接受，任务开始执行')
    result_future = goal_handle.get_result_async()
    result_future.add_done_callback(self._result_callback)
```

> `get_result_async()` 返回一个 `Future`，当结果就绪时触发回调函数。

### 2.2 处理最终结果回调

```python
def _result_callback(self, result_future: rclpy.task.Future):
    """处理最终执行结果"""
    result = result_future.result().result
    point = result.result.point
    self.get_logger().info(
        f'任务完成，机器人到达后坐标：({point.x:.2f}, {point.y:.2f})'
    )
```

### 2.3 结果数据结构

`NavigateResult` 中的 `result` 字段为 `Result` 类型，包含：

| 字段 | 类型 | 说明 |
|------|------|------|
| `point` | `Point` | 机器人到达目标后的坐标（x, y, z） |

## 3. 完整客户端流程

```python
def send_goal(self, distance: float):
    """发送目标请求的完整流程"""
    goal_msg = NavigateGoal()
    goal_msg.goal.distance = distance

    self.get_logger().info(f'连接成功，发送前进目标：{distance} 米')

    # 发送目标请求（带连续反馈回调）
    future = self._action_client.send_goal_async(
        goal_msg,
        feedback_callback=self._feedback_callback
    )
    # 添加目标响应回调
    future.add_done_callback(self._goal_response_callback)
```

**回调调用链**：

```
send_goal()
  ├── send_goal_async() → Future
  │     └── _goal_response_callback()   # 处理是否接受
  │           └── goal_handle.get_result_async() → Future
  │                 └── _result_callback()       # 处理最终结果
  └── _feedback_callback()             # 处理连续反馈（独立触发）
```

## 4. 功能测试

### 4.1 启动服务端

```bash
ros2 launch go2_nav nav.launch.py
```

### 4.2 运行客户端

```bash
ros2 run go2_nav go2_nav_client 0.5
```

### 4.3 完整输出示例

```
服务连接中...
服务连接成功
连接成功，发送前进目标：0.5 米
目标请求被接受，任务开始执行
连续反馈：距离目标点 0.50 米
连续反馈：距离目标点 0.45 米
连续反馈：距离目标点 0.40 米
...
连续反馈：距离目标点 0.21 米
任务完成，机器人到达后坐标：(0.48, 0.01)
```

> 机器人最终坐标 `(0.48, 0.01)` 与目标值 `0.5` 米非常接近，误差在容忍范围（0.2 米）内。

## 5. 小结

客户端的三个核心功能——**连续反馈**、**目标接收结果**和**最终执行结果**——均已实现并测试通过。Python 版 ActionClient 的整体流程与此前 C++ 实现保持一致，两者相互参照，有助于更深入地理解 ROS2 Action 通信机制。