# 函数式编程

## 常用工具

* ``map``：``(a -> b) -> (E a) -> (E b)``
* ``return``：``a -> E a``
* ``bind``：``(a -> E b) -> (E a -> E b)``
* ``apply``：``(a -> b -> c) -> (E a -> E b -> E c)``

## 概念

### Effect

* 集合类型
  * ``List``
* 附加额外信息
  * ``Option``、``Result``
* 与外界交互
  * ``IO``、``Async``、``Task``、``Random``
* 携带状态
  * ``State``、``Parser``

### Functor - 函子

* 函子是范畴之间保持结构的映射。它们可以被看成以所有（小）范畴为成员的范畴中的态射。
* 是effect类型
* 有一个``map``函数（Haskell中``fmap``）
  * 把普通函数提升到Functor
  * ``(a -> b) -> (F a) -> (F b)``
* 不改变结构

### Applicative

* 是effect类型
* 有一个``return``函数
  * ``a -> M a``
* 有一个合并两个effect的函数（Haskell中``<*>``）
  * ``(a -> b) -> (F a) -> (F b)``
  * ``Haskell``中，``liftA2 :: (a -> b -> c) -> f a -> f b -> f c``组合了``<$>``和``<*>``
    ```haskell
    liftA2 f x y = f <$> x <*> y
    ```

### Monad

* 是effect类型
* 有一个``return``函数
  * ``a -> M a``
* 有一个``bind``函数
  * 把“对角线函数”（跨越不同层）变成“水平函数”
  * ``(a -> M b) -> (M a -> M b)``

## 语言

* [Haskell](haskell)
* [Scheme](scheme)
* [SML](sml)

## 参考资料

* [Functors, Applicatives, And Monads In Pictures](https://adit.io/posts/2013-04-17-functors,_applicatives,_and_monads_in_pictures.html)