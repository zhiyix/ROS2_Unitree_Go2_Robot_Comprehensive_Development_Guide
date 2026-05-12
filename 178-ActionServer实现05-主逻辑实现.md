# Go2 导航 ActionServer 实现（五）：主逻辑（连续反馈与最终响应）

## 1. 概述

`_execute_callback` 是 ActionServer 的**主逻辑回调函数**，在整个目标执行期间被调用。本节实现两个核心功能：

1. **循环生成连续反馈**：实时计算并发布机器人与目标点之间的剩余距离；
2. **返回最终响应**：当机器人接近目标点时，发布最终的坐标结果。

## 2. 导入必要的模块

```python
import math
import time
from rclpy.action import ServerGoalHandle
from go2_robot_interface.msg import NavigateResult
```

## 3. 主逻辑框架

```python
def _execute_callback(self, goal_handle: ServerGoalHandle, result: NavigateResult):
    """
    执行目标的主逻辑：
    1. 记录起始点坐标
    2. 循环计算并发布剩余距离（连续反馈）
    3. 到达目标点时，发布最终坐标结果
    """
    pass
```

## 4. 记录起始点

在目标被接受后，首先将当前机器人位置记录为**起始点**，用于后续计算距离差：

```python
self._start_point = Point(
    x=self._current_point.x,
    y=self._current_point.y,
    z=self._current_point.z
)
```

## 5. 生成连续反馈

### 5.1 循环逻辑

使用 `rclpy` 中的循环机制，配合定时休眠实现周期性反馈：

```python
while rclpy.ok():
    time.sleep(0.5)   # 每 0.5 秒反馈一次

    # 计算当前点与起始点的距离差
    dx = self._current_point.x - self._start_point.x
    dy = self._current_point.y - self._start_point.y
    distance_diff = math.sqrt(math.pow(dx, 2) + math.pow(dy, 2))

    # 计算剩余距离 = 前进距离 - 已行进距离
    remaining_distance = goal_handle.request.goal.distance - distance_diff

    # 发布连续反馈
    feedback_msg = NavigateFeedback()
    feedback_msg.feedback.distance = remaining_distance
    goal_handle.publish_feedback(feedback_msg)

    # 判断是否到达目标点（误差容忍：0.2 米）
    if remaining_distance < 0.2:
        self.get_logger().info(f'机器人已到达目标附近，停止运动')
        self._current_api_id = 'stop_move'   # 下发停止指令
        break
```

### 5.2 剩余距离计算公式

```
distance_diff = sqrt((current_x - start_x)^2 + (current_y - start_y)^2)
remaining_distance = 前进距离 - distance_diff
```

### 5.3 反馈频率

反馈周期通过 `time.sleep(0.5)` 控制在约 2Hz，兼顾数据实时性与系统开销。

## 6. 返回最终结果

循环退出后，需要向客户端返回最终的执行结果：

```python
result = NavigateResult()
result.result.point = self._current_point   # 返回机器人当前的坐标点
return result
```

> **返回值类型**：`NavigateResult`，包含一个 `point` 字段用于携带机器人停止时的坐标。

## 7. 完整实现代码

```python
def _execute_callback(self, goal_handle: ServerGoalHandle, result: NavigateResult):
    # 记录起始点
    self._start_point = Point(
        x=self._current_point.x,
        y=self._current_point.y,
        z=self._current_point.z
    )
    self.get_logger().info('开始执行前进任务')

    # 循环生成连续反馈
    while rclpy.ok():
        time.sleep(0.5)

        # 计算距离差
        dx = self._current_point.x - self._start_point.x
        dy = self._current_point.y - self._start_point.y
        distance_diff = math.sqrt(math.pow(dx, 2) + math.pow(dy, 2))

        # 计算剩余距离
        remaining_distance = goal_handle.request.goal.distance - distance_diff

        # 发布反馈
        feedback_msg = NavigateFeedback()
        feedback_msg.feedback.distance = remaining_distance
        goal_handle.publish_feedback(feedback_msg)

        # 判断到达条件
        if remaining_distance < 0.2:
            self._current_api_id = 'stop_move'
            break

    # 返回最终结果
    result.result.point = self._current_point
    return result
```

## 8. 小结

本节实现了 ActionServer 的核心执行逻辑，包含连续反馈与最终响应两个环节。下一节将处理一个关键问题——**多线程执行器**，以避免主逻辑循环阻塞定时器回调。