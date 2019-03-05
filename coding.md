# 码农杂项知识

**目录**

<!-- vim-markdown-toc GFM -->

- [RFC 3339 Date and Time on the Internet: Timestamps](#rfc-3339-date-and-time-on-the-internet-timestamps)
- [流式接口（Fluent interface）](#流式接口fluent-interface)

<!-- vim-markdown-toc -->

## RFC 3339 Date and Time on the Internet: Timestamps

* <https://tools.ietf.org/html/rfc3339>

## 流式接口（Fluent interface）

* 软件工程中面向对象API的一种实现方式，以提供更为可读的源代码
* 最早由Eric Evans与Martin Flowler与2005年提出
* 事实上提供了一种DSL
* 一般通过``方法链式调用``（``method chaining``）实现``方法瀑布调用``（``method cascading``）
  - 每个方法返回``this``/``self``
* ``std::iostream``是一个典型的例子
