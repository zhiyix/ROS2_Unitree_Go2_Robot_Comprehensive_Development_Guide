# Go2 导航 ActionServer 实现（一）：需求分析与框架搭建

## 1. 需求分析

本章继续在 Go2 导航案例中实现动作通信的服务端（ActionServer）。需求与此前 C++ 实现完全一致，包含以下三个核心功能点：

### 1.1 处理客户端前进请求

客户端提交的请求数据为 `float` 类型的**前进距离**。服务端需要对数据进行合法性校验：

- 若距离值大于零，则接受请求，控制机器狗向前运动；
- 若距离值小于等于零，则认为数据非法，直接拒绝该请求。

### 1.2 处理客户端取消任务请求

在机器狗运动过程中，客户端可能发送取消任务的请求。服务端收到取消请求后，必须立即让机器狗**停止运动**。

### 1.3 产生连续反馈与最终响应

机器狗前进过程中，需要持续向客户端反馈其与目标位置之间的**剩余距离**；当到达目标点附近时，还需要将机器人当前的**坐标位置**作为最终结果反馈给客户端。

## 2. 实现步骤总览

整体实现分为以下三个主要环节：

1. 创建 ActionServer 服务端，通过该服务端执行运动控制相关操作；
2. 发布速度指令（而非使用 `go_to_ctrl` 参数注入），驱动机器狗运动；
3. 订阅里程计（Odometry）消息，实时获取机器人坐标，用于计算剩余距离和最终坐标。

## 3. 创建 ActionServer 框架

### 3.1 导入依赖模块

```python
from rclpy.node import Node
from rclpy.action import ActionServer, CancelResponse, GoalResponse
from geometry_msgs.msg import Point
from nav_msgs.msg import Odometry
from go2_robot_interface.msg import NavigateAction, NavigateGoal, NavigateFeedback, NavigateResult
```

### 3.2 实例化 ActionServer

```python
self._action_server = ActionServer(
    self,                    # 第一个参数：当前节点（self）
    NavigateAction,          # action 类型：使用自定义的 NavigateAction 接口
    'nav',                   # action 名称：服务端与客户端必须保持一致
    execute_callback=self._execute_callback,  # 主逻辑回调函数
    goal_callback=self._goal_callback,         # 目标请求处理回调
    cancel_callback=self._cancel_callback      # 取消任务回调
)
```

> **说明**：ActionServer 的参数中，`goal_callback` 对应无条件接收所有目标请求（默认实现）；`cancel_callback` 对应无条件拒绝所有取消请求（默认实现）。后续将根据需求重写这两个回调函数的逻辑。

### 3.3 声明回调函数框架

```python
def _goal_callback(self, goal_request):
    """目标请求处理回调（默认无条件接受，需重写为有条件判断）"""
    pass

def _cancel_callback(self, goal_handle):
    """取消任务回调（默认无条件拒绝，需重写为无条件取消）"""
    pass

def _execute_callback(self, goal_handle):
    """主逻辑回调函数（核心执行逻辑）"""
    pass
```

> 此时框架已搭建完毕，下一步将逐步实现各回调函数的具体逻辑。