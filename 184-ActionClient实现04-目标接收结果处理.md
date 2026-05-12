# Go2 导航 ActionClient 实现（四）：目标接收结果处理

## 1. 概述

本节实现**目标接收结果**的处理，即判断服务端是否接受了客户端提交的目标请求。

## 2. 目标接收结果的获取

### 2.1 `send_goal_async` 的返回值

`send_goal_async` 方法返回一个 `rclpy.task.Future` 对象，代表一个异步操作的状态。通过为该 `Future` 添加完成回调，可以获知目标是否被服务端接受：

```python
future = self._action_client.send_goal_async(goal_msg, feedback_callback=self._feedback_callback)
future.add_done_callback(self._goal_response_callback)
```

### 2.2 处理目标响应

`_goal_response_callback` 接收 `Future` 对象，通过其 `result()` 方法获取 `ClientGoalHandle`，进而判断 `accepted` 属性：

```python
def _goal_response_callback(self, future: rclpy.task.Future):
    """处理目标请求的响应结果（服务端是否接受该目标）"""
    goal_handle = future.result()

    if goal_handle.accepted:
        self.get_logger().info('目标请求被接受，任务开始执行')
    else:
        self.get_logger().error('目标请求被拒绝，任务无法执行')
        return
```

> `goal_handle.accepted` 为 `True` 表示服务端接受目标请求，任务开始执行；为 `False` 表示服务端拒绝目标请求（如数据非法）。

### 2.3 目标处理句柄类型

`goal_handle` 的类型为 `rclpy.action.ClientGoalHandle`，包含以下常用属性：

| 属性 | 类型 | 说明 |
|------|------|------|
| `accepted` | `bool` | 服务端是否接受该目标 |
| `goal_id` | `GoalUUID` | 目标的唯一标识 |
| `stamp` | `Time` | 目标的时间戳 |

## 3. 功能测试

### 3.1 测试非法参数

```bash
ros2 run go2_nav go2_nav_client -0.1
```

**预期输出**：

```
连接成功，准备发送前进目标：-0.1 米
目标请求被拒绝，任务无法执行
```

### 3.2 测试合法参数

```bash
ros2 run go2_nav go2_nav_client 0.3
```

**预期输出**：

```
连接成功，准备发送前进目标：0.3 米
目标请求被接受，任务开始执行
连续反馈：距离目标点 0.30 米
连续反馈：距离目标点 0.25 米
...
```

## 4. 小结

本节实现了对服务端目标接收结果的判断逻辑。客户端能够根据服务端的反馈决定后续操作。下一节将实现**最终执行结果**的异步获取与处理，从而完整地完成整个 Action 通信流程。