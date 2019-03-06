# 码农杂项知识

**目录**

<!-- vim-markdown-toc GFM -->

- [RFC 3339 Date and Time on the Internet: Timestamps](#rfc-3339-date-and-time-on-the-internet-timestamps)
- [方法链式调用（method chaining）](#方法链式调用method-chaining)
- [方法瀑布调用（method cascading）](#方法瀑布调用method-cascading)
- [流式接口（Fluent interface）](#流式接口fluent-interface)
- [Domain Object分类](#domain-object分类)

<!-- vim-markdown-toc -->

## RFC 3339 Date and Time on the Internet: Timestamps

* <https://tools.ietf.org/html/rfc3339>

## 方法链式调用（method chaining）

* 一种语法糖（syntactic suger）
  - 可以少声明一个局部变量
* 也被称为``命名参数惯用法``（``named parameter idiom``）
  - <https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms/Named_Parameter>
* 例子
  - C++
    ```cpp
    std::cout << X::create().setA(10).setB('Z') << std::endl;
    ```

## 方法瀑布调用（method cascading）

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

## 流式接口（Fluent interface）

* <https://en.wikipedia.org/wiki/Fluent_interface>
* <https://martinfowler.com/bliki/FluentInterface.html>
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

## Domain Object分类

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

