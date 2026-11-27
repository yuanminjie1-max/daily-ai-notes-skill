---
date: 2026-01-15
category: Python
sources: [Gemini, DeepSeek]
tags: [AI笔记, 每日复盘, Python]
---

# 2026-01-15 Python AI 对话精选笔记

## 1. Python 闭包延迟绑定与可变默认参数解析
- **来源平台**：Gemini
- **核心问题**：梳理列表推导式生成 `lambda` 时的延迟绑定现象，以及默认参数使用可变对象时的持久化副作用。
- **最终方案/结论**：
  1. 闭包在**调用时**才查找自由变量，可用默认参数（`lambda x=x: ...`）在定义瞬间捕获当前值。
  2. 函数默认参数在 `def` 执行时仅求值一次并存入 `__defaults__`，应使用 `None` 作为占位符并在函数体内初始化列表/字典。
- **关键细节与代码**：

  ```python
  # 正确捕获循环变量
  funcs = [lambda x=x: x ** 2 for x in range(5)]
  assert funcs[3]() == 9

  # 避免可变默认参数污染
  def append_item(item, container=None):
      if container is None:
          container = []
      container.append(item)
      return container
  ```

## 2. asyncio 任务并发与异常处理最佳实践
- **来源平台**：DeepSeek
- **核心问题**：对比 `asyncio.gather` 与 Python 3.11+ `asyncio.TaskGroup` 在并发取消与异常传播上的差异。
- **最终方案/结论**：
  1. `TaskGroup` 提供结构化并发保证：任一子任务异常会自动取消其余同组任务并抛出 `ExceptionGroup`。
  2. 需要“部分失败不影响其他结果”时，使用 `asyncio.gather(..., return_exceptions=True)`。
- **关键细节与代码**：

  ```python
  import asyncio

  async def main():
      async with asyncio.TaskGroup() as tg:
          t1 = tg.create_task(asyncio.sleep(0.1, result="ok-1"))
          t2 = tg.create_task(asyncio.sleep(0.2, result="ok-2"))
      print(t1.result(), t2.result())
  ```
