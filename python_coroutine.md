# Python协程

* https://docs.python.org/3/library/asyncio-task.html

## Coroutines

3种运行方式

* 用``asyncio.run()``函数运行顶层的协程入口``main()``函数
* ``await``一个协程
* 用``asyncio.create_task()``把协程包装成任务以便并发执行

## Awaitables

* ``awaitable object``：可以在``await``中使用的对象
* 分为三种``awaitable object``

  * Coroutine

    - ``coroutine function``：``async def``
    - coroutine对象

    ```python
    async def nested():
        return 42

    async def main():
        print(await nested())  # will print "42".

    asyncio.run(main())
    ```

  * Task

    - 用于并发（concurrent）调度协程
    - 当一个协程被``asyncio.create_task()``等方法包装为任务时，协程将很快就被自动运行

    ```python
    import asyncio

    async def nested():
        return 42

    async def main():
        task = asyncio.create_task(nested())

        await task

    asyncio.run(main())
    ```

  * Future

    - 代表异步操作最终结果的底层对象
    - 在需要对基于回调的代码进行``async/await``时需要用到future
    - 在应用代码中通常不需要自行创建future对象

    ```python
    async def main():
      await function_that_returns_a_future_object()

      # this is also valid:
      await asyncio.gather(
          function_that_returns_a_future_object(),
          some_python_coroutine()
      )
    ```
    
## 运行asyncio程序

``asyncio.run(coro, *, debug=False)``

* 自动创建新的事件循环并在最后进行销毁
* 自动管理线程池
* 应该作为asyncio程序的主入口，最好只调用一次

```python
async def main():
    await asyncio.sleep(1)
    print('hello')

asyncio.run(main())
```

## Creating Tasks

``asyncio.create_task(coro, *, name=None)``

* 在低于python 3.7的版本使用``asyncio.ensure_future()``
* 在``get_running_loop()``返回的事件循环中执行，如果当前线程没有正在运行的事件循环则抛出``RuntimeError``异常

```python
async def coro():
    ...

# In Python 3.7+
task = asyncio.create_task(coro())
...

# This works in all Python versions but is less readable
task = asyncio.ensure_future(coro())
```

## 其他
### Sleeping
### Running Tasks Concurrently
### Shielding From Cancellation
### Timeouts
### Waiting Primitives
### Running in Threads
### Scheduling From Other Threads
### Introspection
### Task Object

## 多线程

几乎所有``asyncio``对象都不是线程安全的，所以如果要在其他线程进行相关操作，需要使用特定的方法。

* 从其他OS线程调度一个callback（在事件线程中执行）

  ```python
  loop.call_soon_threadsafe(callback, *args)
  ```

* 从其他OS线程执行一个``asyncio``对象上的方法

  ```python
  loop.call_soon_threadsafe(fut.cancel)
  ```

* 从其他OS线程调度一个协程（在非事件循环中发起一个异步操作，并可以等待结果）

  ```python
  future = asyncio.run_coroutine_threadsafe(coro, loop)
  ```

* 在其他线程/进程执行阻塞操作

  在事件循环执行阻塞操作会影响整个事件循环，导致所有协程都一起阻塞。此时可以通过``awaitable loop.run_in_executor(executor, func, *args)``在其他``concurrent.futures.Executor``（可以是线程池、进程池）执行。

  被执行的可以是普通方法，不需要是协程。

# Async IO in Python: A Complete Walkthrough

* [Async IO in Python: A Complete Walkthrough](https://realpython.com/async-io-python/)
* [How the heck does async/await work in Python 3.5?](https://snarky.ca/how-the-heck-does-async-await-work-in-python-3-5/)
* [Cooperative Multitasking with Coroutines](https://realpython.com/async-io-python/)
* [A Curious Course on Coroutines and Concurrency](http://www.dabeaz.com/coroutines/)
