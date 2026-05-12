# Go2 导航 ActionClient 实现（二）：服务端连接

## 1. 概述

本节实现客户端的**连接功能**，包括 ActionClient 实例化和服务端连接逻辑。

## 2. ActionClient 实例化

### 2.1 导入 ActionClient 类型

```python
from rclpy.action import ActionClient
from go2_robot_interface.msg import NavigateAction
```

### 2.2 创建 ActionClient 对象

```python
self._action_client = ActionClient(
    self,           # 第一个参数：当前节点
    NavigateAction, # action 类型（必须与服务端完全一致）
    'nav'           # action 名称（必须与服务端完全一致）
)
```

> 特别注意：`action type` 和 `action name` 必须与服务端保持一致，否则通信无法建立。

## 3. 连接服务端

### 3.1 连接逻辑

使用 `wait_for_server` 方法等待服务端就绪，支持超时机制：

```python
def connect_server(self) -> bool:
    """
    连接 ActionServer，返回连接是否成功
    超时时间设为 10 秒
    """
    self.get_logger().info('服务连接中...')

    # wait_for_server 返回 True 表示连接成功，False 表示超时
    if not self._action_client.wait_for_server(timeout_sec=10.0):
        self.get_logger().error('服务连接失败')
        return False

    self.get_logger().info('服务连接成功')
    return True
```

### 3.2 完整连接流程

```python
def main():
    rclpy.init()
    node = Go2NavClient()

    if not node.connect_server():
        rclpy.shutdown()
        return

    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

## 4. 功能测试

### 4.1 启动服务端

```bash
ros2 launch go2_nav nav.launch.py
```

### 4.2 测试连接成功

```bash
source install/setup.bash
ros2 run go2_nav go2_nav_client 1.0
# 输出：服务连接中...
# 输出：服务连接成功
```

### 4.3 测试连接失败

关闭服务端，仅启动客户端：

```bash
# 不启动服务端，直接运行客户端
ros2 run go2_nav go2_nav_client 1.0
# 输出：服务连接中...
# 输出：服务连接失败
# 客户端随后退出
```

## 5. 小结

连接功能已实现。客户端能够正确检测服务端的可用性，并在超时后给出明确的错误提示。下一节将实现**目标发送**和**连续反馈处理**逻辑。