# 码农杂项知识

**目录**

<!-- vim-markdown-toc GFM -->

- [标准](#标准)
  - [RFC 3339 Date and Time on the Internet: Timestamps](#rfc-3339-date-and-time-on-the-internet-timestamps)
- [模式](#模式)
  - [方法链式调用（method chaining）](#方法链式调用method-chaining)
  - [方法瀑布调用（method cascading）](#方法瀑布调用method-cascading)
  - [流式接口（Fluent interface）](#流式接口fluent-interface)
  - [Domain Object分类](#domain-object分类)
- [函数式编程](#函数式编程)

<!-- vim-markdown-toc -->

## 标准

### RFC 3339 Date and Time on the Internet: Timestamps

* <https://tools.ietf.org/html/rfc3339>

## 模式

### 方法链式调用（method chaining）

* 一种语法糖（syntactic suger）
  - 可以少声明一个局部变量
* 也被称为``命名参数惯用法``（``named parameter idiom``）
  - <https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms/Named_Parameter>
* 例子
  - C++
    ```cpp
    std::cout << X::create().setA(10).setB('Z') << std::endl;
    ```

### 方法瀑布调用（method cascading）

* 一种语法糖（syntactic suger）
* 允许在同一个对象上调用多个方法
* 例子
  - Dart
    ```dart
    a..b()
     ..c();
    ```
    相当于
    ```dart
    a.b();
    a.c();
    ```
  - Visual Basic
    * ``With``语句

### 流式接口（Fluent interface）

* 参考文章
  - [Fluent interface _at_ Wikipedia](https://en.wikipedia.org/wiki/Fluent_interface)
  - [Fluent Interface _by_ Martin Fowler](https://martinfowler.com/bliki/FluentInterface.html)
  - [Fluent Interface _at_ Java Design Patterns](https://java-design-patterns.com/patterns/fluentinterface/)
* 软件工程中**面向对象**API的一种实现方式，以提供更为可读的源代码
* 最早由Eric Evans与Martin Flowler与2005年提出
* 事实上提供了一种DSL
* 一般通过``方法链式调用``（``method chaining``）实现``方法瀑布调用``（``method cascading``）
  - 每个方法返回``this``/``self``
  - 最后一个方法可以没有返回值，中断调用
* 例子
  - C++:
    * ``std::iostream``
    * ```cpp
      customer.newOrder()
          .with(6, "TAL")
          .with(5, "HPK").skippable()
          .with(3, "LGV")
          .priorityRush();
      ```
  - C#: ``LINLQ``
  - Javascript: ``jQuery``
* 优缺点
  - 对用户友好，但对维护者不友好
* 缺点
  - [Fluent Interfaces Are Bad for Maintainability _by_ Yegor Bugayenko](https://www.yegor256.com/2018/03/13/fluent-interfaces.html)
    * 会为对象引入大量方法，或者丑陋的解决方法（如反射）
      - 替代方案
        * 用小的decorator
          
          - 对维护者友好，但对用户不友好
          - 符合[``OCP``](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle)原则

          - ```java
            String html = new BodyOfResponse(
              new ResponseAssertStatus(
                new RequestWithMethod(
                  new JdkRequest("https://www.google.com"),
                  "GET"
                ),
                200
              )
            ).toString();
            ```
  - [Fluent Interfaces are Evil _by_ Marco Pivetta](https://ocramius.github.io/blog/fluent-interfaces-are-evil/)
    * 破坏封装
      - 不知道返回的是自身还是一个新对象（immutable对象）
    * 破坏装饰器和组合
      - decorator对底层返回的值，应该返回当前decorator，还是新建一个decorator？
    * 很难mock
      - 所有流式接口的方法都要mock
      - 要知道实现的是流式接口还是新的immutable对象
    * diffs很难阅读
      - 在一串调用中，diff的上下文可能展示不了是哪个对象
    * 可读性差
      - 如果一串调用中间，有一个是更换了返回的对象，后面是针对新对象的流式调用，很难看出来
    * 破坏向后兼容（？）
      - 如果方法返回值一开始定义为void，后面改为其他值不影响已有代码
      - 如果定义为返回自身的引用，则无法修改返回值而不影响已有代码
    * 作者的观点：
      - 流式接口在**部分**场景下很有用
      - 不应在**所有**地方都使用流式接口
      - 在应用前应认真评估，在有很好的理由时才引入流式接口

### Domain Object分类

* <https://martinfowler.com/bliki/EvansClassification.html>
* 在Eric Evans的《Domain Driven Design》一书中，把domain object分为三类
  - ``Entity``: 在生命期内和不同表示形式中有唯一标识
    * 通常是``big things``
      - 顾客、船、租赁合同
    * 一般不会重载相等判断
      - 一般不会使用多个对象表示同一个实体

  - ``Value Object``: 仅仅是其属性组合的对象
    * 两个具有相同属性的对象可以认为是相等的
    * 通常是``little things``
      - 日期、金额、数据库查询
    * 一般会重载相等判断
      - 多个相同取值的对象可以认为是等价的
    * 一般是不可改变的（immutable）

  - ``Service Object``: 集合了若干``Service``的对象。``Service``则是在所在domain的上下文中的一个独立操作（A standalone operation within the context of your domain）
    * 通常每个``Service Object``只有一个实例
    * 一般提供对外部资源的访问
      - 数据库连接、消息网关
    * 经常通过全局变量、类成语、单件来实现
      - 多个线程可能分别有自己的对象

## 函数式编程

* [What are the best languages for learning functional programming?](https://www.slant.co/topics/485/~best-languages-for-learning-functional-programming)

## 编译原理

### 地址重定位

* 静态共享库（Static Shared Library）：早期某些系统采用的，固定共享库装载地址的方式，已被废弃。
* 应用装载地址
  - Linux：``0x08040000``
  - Windows：``0x0040000
* 链接时重定位（Link Time Relocation）：静态链接时使用
* 装载时重定位（Load Time Relocation）：Windows下又叫基址重置（Rebasing）
  - gcc：带``-shared``，不带``-fPIC``时使用本方式
  - 同一个共享库在不同进程可能定位到不同地址，因此不能复用内存
* 地址无关代码（PIC，Position-Independent Code）
  - 不同进程可以复用共享库的同一个内存副本
  - gcc：``-fPIC``或``-fpic``
  - 地址引用分类
    - 模块内部函数调用、跳转
      * 全局符号介入（Global Symbol Interposition）
    - 模块内部数据访问
    - 模块外部函数调用、跳转
    - 模块外部数据访问
      * 全局偏移表（Global Offset Table，GOT）：在ELF数据段中，指向其他模块全局变量或函数的指针数组
  - 以地址无关方式编译的可执行文件被叫做地址无关可执行文件（PIE，Position-Independent Executable）
    - gcc：``-fPIE或``-fpie``

### 地址无关代码造成全局变量多次析构问题

* [排错经历：全局变量被多次析构-weixiaobao7-ChinaUnix博客](http://blog.chinaunix.net/uid-30096468-id-4917835.html)
* [技巧：多共享动态库中同名对象重复析构问题的解决方法 - KimBing_Ng - 博客园](https://www.cnblogs.com/Kimbing-Ng/p/12833004.html)

  通过使用选项 -fpie或 -fPIE代替 -fpic或者 -fPIC，使得生成的共享库不会为静态成员变量或全局变量在 GOT中创建对应的条目，同时也就避免了针对同名静态对象“构造一次，析构两次”的不当操作。
