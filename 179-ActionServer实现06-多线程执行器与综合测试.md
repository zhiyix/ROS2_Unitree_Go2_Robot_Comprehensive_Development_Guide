# Go2 导航 ActionServer 实现（六）：多线程执行器与综合测试

## 1. 问题分析：主循环阻塞定时器

### 1.1 问题现象

在 `_execute_callback` 主逻辑中使用 `while rclpy.ok():` 循环时，配合 `time.sleep(0.5)` 休眠，主线程被完全占用。这导致同一进程中的**定时器回调**（`on_timer`）无法获得执行机会，机器狗实际上不会运动。

具体表现为：连续反馈数据持续返回（说明主逻辑在运行），但 `on_timer` 中的速度指令从未发出（`api_id` 停止打印），机器狗静止不动。

### 1.2 根本原因

ROS2 默认使用**单线程执行器**（Default Executor），在同一时刻只能有一个回调在执行。`while` 循环长期占用主线程，阻塞了所有其他回调（包括定时器回调），导致速度指令无法发送。

### 1.3 解决方案

使用**多线程执行器**（`MultiThreadedExecutor`）替代默认执行器，为不同回调分配独立的执行线程，从根本上消除阻塞问题。

## 2. 多线程执行器配置

### 2.1 导入多线程执行器

```python
from rclpy.executors import MultiThreadedExecutor
```

### 2.2 修改节点启动方式

不使用 `rclpy.spin(node)`，而是手动创建多线程执行器并将节点添加进去：

```python
rclpy.init()
node = Go2NavServer()

# 创建多线程执行器
executor = MultiThreadedExecutor()

# 将节点添加到执行器
executor.add_node(node)

# 使用执行器自旋
executor.spin()

# 资源清理
node.destroy_node()
rclpy.shutdown()
```

> `MultiThreadedExecutor` 会为每个回调自动分配工作线程，定时器回调与主逻辑循环可以**真正并行**执行。

## 3. 综合功能测试

### 3.1 启动导航服务端

```bash
colcon build --packages-select go2_nav
source install/setup.bash
ros2 launch go2_nav nav.launch.py
```

### 3.2 发送合法目标

```bash
ros2 action send_goal --feedback /nav go2_mini_real_interfaces/action/NavNavigate '{goal: {distance: 1.0}}'
```

**测试结果**：

| 指标 | 预期行为 | 实际结果 |
|------|---------|---------|
| 机器狗运动 | 向前行走 | 正常向前行走 |
| 连续反馈 | 实时返回剩余距离 | 持续收到递减的距离反馈 |
| 到达目标 | 停止运动，返回坐标 | 接近目标后停止，输出 success |
| 最终坐标 | 返回停止位置坐标 | 正确输出 x, y 坐标值 |

### 3.3 测试取消任务

在机器狗前进过程中（目标为 1 米，行进约 0.5 米时）手动中断客户端：

```bash
# 终端1：启动服务端
ros2 launch go2_nav nav.launch.py

# 终端2：发送目标后立即 Ctrl+C 中断
ros2 action send_goal --feedback /nav go2_mini_real_interfaces/action/NavNavigate '{goal: {distance: 1.0}}'
```

**预期结果**：机器狗在收到取消请求后立即停止，不撞墙；服务端打印"收到取消任务请求，正在停止机器人运动"。

**问题现象**（已修复）：若 `cancel_callback` 函数签名缺少必需的参数，ROS2 会抛出 `takes 1 positional argument but 2 were given` 异常。

**修复方案**：

```python
def _cancel_callback(self, goal_handle):
    """取消回调需要接收 goal_handle 参数"""
    self._current_api_id = 'stop_move'
    return CancelResponse.ACCEPT
```

## 4. 调试技巧

### 4.1 打印 API ID

在 `on_timer` 中添加日志，便于观察速度指令是否正常发送：

```python
def _on_timer(self):
    self.get_logger().info(f'API ID = {self._current_api_id}')
    # ... 速度指令发送逻辑
```

执行时观察到 API ID 持续打印，说明定时器正常运行；若在发送目标后 API ID 停止打印，则说明主逻辑阻塞了定时器（此时需要使用多线程执行器）。

### 4.2 快速定位阻塞

1. 在定时器中添加 `get_logger().info()`；
2. 发送目标请求后观察 API ID 是否持续打印；
3. 若停止打印 → 说明存在阻塞 → 引入 `MultiThreadedExecutor`。

## 5. 小结

通过引入多线程执行器，ActionServer 的主逻辑循环与定时器回调可以并行执行，速度指令正常下发。服务端完整实现已全部完成，后续章节将转向客户端（ActionClient）的实现。