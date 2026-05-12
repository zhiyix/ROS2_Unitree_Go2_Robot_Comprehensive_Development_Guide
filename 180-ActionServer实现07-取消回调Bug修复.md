# Go2 导航 ActionServer 实现（七）：取消回调 Bug 修复

## 1. Bug 描述

在测试取消任务功能时，客户端在机器狗前进过程中发送取消请求，服务端崩溃并抛出以下异常：

```
TypeError: cancel_callback takes 1 positional argument but 2 were given
```

## 2. 原因分析

ActionServer 在调用 `cancel_callback` 时，会自动传入 `goal_handle` 作为参数。而此前编写的回调函数只声明了 `self` 参数，导致参数个数不匹配。

## 3. 修复方案

为 `cancel_callback` 添加 `goal_handle` 参数，即便该参数在函数体内未被使用：

```python
def _cancel_callback(self, goal_handle):
    """取消任务回调：接收 goal_handle 参数后，无条件接受取消"""
    self.get_logger().info('收到取消任务请求，正在停止机器人运动')
    self._current_api_id = 'stop_move'
    return CancelResponse.ACCEPT
```

## 4. 完整测试验证

### 4.1 测试步骤

1. 启动导航服务端（launch 文件）；
2. 启动客户端，发送前进 1 米的目标；
3. 待机器狗行进了约 0.5 米时，手动中断客户端（Ctrl+C）；
4. 观察服务端日志与机器狗状态。

### 4.2 预期结果

- 机器狗在收到取消请求后立即停止，未撞墙；
- 服务端日志输出"收到取消任务请求，正在停止机器人运动"；
- 无异常抛出，目标状态正常结束。

### 4.3 测试结论

取消回调修复后，服务端能够正确处理客户端的取消请求，实现完整的任务中断能力。

至此，ActionServer 的全部功能已实现并测试通过。