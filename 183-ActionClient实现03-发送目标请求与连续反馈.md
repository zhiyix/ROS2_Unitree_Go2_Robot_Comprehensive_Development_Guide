# Go2 导航 ActionClient 实现（三）：发送目标请求与连续反馈处理

## 1. 概述

本节实现客户端的**目标发送**功能，包括构造请求数据、异步发送、处理服务端推送的连续反馈。

## 2. 发送目标请求

### 2.1 构造请求数据

```python
def send_goal(self, distance: float):
    """发送前进目标请求"""
    goal_msg = NavigateGoal()
    goal_msg.goal.distance = distance
    self.get_logger().info(f'连接成功，准备发送前进目标：{distance} 米')
    self._action_client.send_goal_async(
        goal_msg,
        feedback_callback=self._feedback_callback
    )
```

> `send_goal_async` 为异步发送方法，立即返回 `Future` 对象，不会阻塞当前线程。

### 2.2 连续反馈回调函数

当服务端推送连续反馈时，客户端通过 `feedback_callback` 进行处理：

```python
def _feedback_callback(self, feedback_message):
    """处理服务端推送的连续反馈"""
    feedback = feedback_message.feedback
    distance = feedback.distance
    self.get_logger().info(f'连续反馈：距离目标点 {distance:.2f} 米')
```

## 3. 功能测试

### 3.1 启动服务端

```bash
ros2 launch go2_nav nav.launch.py
```

### 3.2 测试非法参数

```bash
ros2 run go2_nav go2_nav_client -1.0
# 输出：提交的数据非法（服务端拒绝）
# 输出：目标请求被拒绝
```

### 3.3 测试合法参数

```bash
ros2 run go2_nav go2_nav_client 0.8
```

**预期行为**：

1. 客户端打印"连接成功，准备发送前进目标：0.8 米"；
2. 服务端接收目标，机器狗开始向前移动；
3. 客户端实时接收并打印连续反馈，例如：
   - `连续反馈：距离目标点 0.80 米`
   - `连续反馈：距离目标点 0.75 米`
   - `连续反馈：距离目标点 0.70 米`
   - ...
4. 机器人接近目标点（误差 < 0.2 米）后停止。

## 4. 小结

本节实现了目标请求的发送与连续反馈的处理。客户端能够正确将前进距离发送给服务端，并实时显示服务端的反馈数据。下一节将继续处理**目标接收结果**和**最终执行结果**的回调逻辑。