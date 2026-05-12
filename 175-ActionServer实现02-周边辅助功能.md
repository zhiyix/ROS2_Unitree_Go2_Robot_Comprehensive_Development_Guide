# Go2 导航 ActionServer 实现（二）：周边辅助功能

## 1. 概述

上一节已完成 ActionServer 框架搭建，本节补充两个关键的周边辅助功能：

- **订阅里程计消息**：实时获取机器人当前坐标；
- **发布速度指令**：驱动机器狗沿指定方向运动。

## 2. 里程计消息订阅

### 2.1 导入依赖

```python
from geometry_msgs.msg import Point
from nav_msgs.msg import Odometry
```

### 2.2 声明当前坐标与起点坐标

```python
self._current_point = Point()   # 机器人当前坐标
self._start_point = Point()     # 运动起始点坐标
```

### 2.3 订阅里程计话题

```python
self._odom_sub = self.create_subscription(
    Odometry,
    '/robot_gazebo/odom',      # 里程计话题名
    self._odom_callback,       # 里程计回调函数
    10
)
```

### 2.4 里程计回调函数实现

每当收到里程计消息时，从中提取机器人当前的三维坐标：

```python
def _odom_callback(self, msg: Odometry):
    self._current_point.x = msg.pose.pose.position.x
    self._current_point.y = msg.pose.pose.position.y
    self._current_point.z = msg.pose.pose.position.z
```

## 3. 速度指令发布

### 3.1 导入运动控制相关模块

```python
from go2_robot_interface.srv import RobotSpot
from go2_robot_interface.msg import Request as SpotRequest
import json
```

### 3.2 实例化速度指令发布者

```python
self._spot_pub = self.create_publisher(
    SpotRequest,
    '/spot/request',           # 运动控制话题
    10
)
```

### 3.3 创建定时器回调

使用定时器周期性下发速度指令，保证机器狗持续运动：

```python
self._timer = self.create_timer(0.1, self._on_timer)
```

> 定时器周期设为 0.1 秒（10Hz），即每秒发送 10 次速度指令。

### 3.4 定时器回调函数

```python
def _on_timer(self):
    msg = SpotRequest()
    msg.header.stamp = self.get_clock().now().to_msg()
    msg.header.frame_id = 'body'

    request = json.dumps({
        'api_id': self._current_api_id,
        'params': {
            'x': self._linear_x,
            'y': 0.0,
            'z': 0.0
        }
    })
    msg.request = request
    self._spot_pub.publish(msg)
```

### 3.5 运动控制接口

| 接口类型 | API ID | 说明 |
|---------|--------|------|
| 前进/后退/转向 | `mo` | 带速度参数的移动指令 |
| 停止运动 | `stop_move` | 立即停止机器狗 |

> **注意**：速度指令必须包含 x、y、z 三个分量，不能只设置 x 分量，否则指令会被 Gazebo 拒绝。