# Go2 导航 ActionClient 实现（一）：需求分析与框架搭建

## 1. 需求分析

客户端（ActionClient）负责向服务端（ActionServer）发送导航目标请求，并处理服务端的响应。整体流程与此前 C++ 实现一致，包含以下核心环节：

### 1.1 参数校验

程序执行时需要传入一个浮点数作为前进距离。若未传入参数或参数格式错误，客户端应输出错误提示并退出。

### 1.2 连接服务端

在发送目标请求前，必须先建立与 ActionServer 的连接。若连接超时或失败，客户端应退出。

### 1.3 发送目标请求并处理响应

目标请求包含一个浮点数（前进距离）。发送后，客户端需处理三类响应：

- **连续反馈**：服务端实时推送的剩余距离信息；
- **目标接收结果**：服务端判断目标是否被接受；
- **最终执行结果**：任务完成后服务端返回的最终坐标。

## 2. 实现步骤总览

```
第一步：参数个数校验
第二步：ROS2 初始化
第三步：创建 ActionClient 对象
第四步：连接服务端
第五步：发送目标请求并处理响应
第六步：调用 spin 处理回调
第七步：释放资源
```

## 3. 参数校验

```python
import sys

if len(sys.argv) != 2:
    node.get_logger().error('请提交一个浮点类型的参数（前进距离）')
    return
```

## 4. 创建 ActionClient 框架

```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
from go2_robot_interface.msg import NavigateAction, NavigateGoal

class Go2NavClient(Node):
    def __init__(self):
        super().__init__('go2_nav_client')
        self._action_client = ActionClient(
            self,
            NavigateAction,    # action 类型
            'nav'              # action 名称（与服务端一致）
        )

    def connect_server(self):
        """连接 ActionServer"""
        pass

    def send_goal(self, distance: float):
        """发送前进目标"""
        pass
```

> 此时客户端框架已搭建完成，下一步将逐步实现连接、发送和处理响应的具体逻辑。