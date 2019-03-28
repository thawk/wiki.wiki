# Haskell技巧

<!-- vim-markdown-toc GFM -->

- [学习教程](#学习教程)
  - [CheatSheet](#cheatsheet)
  - [参考书](#参考书)
  - [教程](#教程)
  - [课程](#课程)
- [安装](#安装)
- [语言](#语言)
  - [基本概念](#基本概念)
  - [命名规范](#命名规范)
  - [缩进与空白](#缩进与空白)
  - [表达式](#表达式)
  - [operator](#operator)
  - [类型](#类型)
    - [基本数值](#基本数值)
    - [列表（Lists）](#列表lists)
    - [元组](#元组)
  - [自定义类型](#自定义类型)
  - [函数](#函数)
    - [定义](#定义)
    - [参数多态](#参数多态)
    - [模式匹配](#模式匹配)
    - [使用守卫实现条件求值](#使用守卫实现条件求值)
  - [其他类型](#其他类型)
- [库Library](#库library)
  - [内置](#内置)
  - [``Parsec``](#parsec)
- [ghci](#ghci)
  - [命令](#命令)
  - [技巧](#技巧)

<!-- vim-markdown-toc -->

## 学习教程

### CheatSheet

* <http://cheatsheet.codeslower.com/>

### 参考书

* [Real World Haskell中文版](http://cnhaskell.com/)

* [Learn You a Haskell for Great Good!](http://learnyouahaskell.com/)

  [mobi格式下载](https://github.com/igstan/learn-you-a-haskell-kindle)

### 教程

* [Write Yourself a Scheme in 48 Hours](https://en.wikibooks.org/wiki/Write_Yourself_a_Scheme_in_48_Hours)
* [Write You A Scheme, Version 2](https://wespiser.com/writings/wyas/home.html)
* [Learning Haskell](http://learn.hfm.io/)
* [A Gentle Introduction To Haskell, version 98](https://www.haskell.org/tutorial/)

### 课程

* [CIS 194: Introduction to Haskell (Fall 2016)](https://www.seas.upenn.edu/~cis194/fall16/)
  - 使用一个在线编辑器
  - 图形化的例子，入门作业是直观的画图

## 安装

* MacOS

  ```sh
  brew install ghc cabal-install
  ```

* Windows
  - 通过``stack``安装

    <https://docs.haskellstack.org/en/stable/README/> 

* cabal

  - 基本使用

    ```haskell
    cabal update
    cabal list <模块名称>
    cabal install <模块名称>
    ```

  - 配置国内源
    * 执行``cabal update``，待生成``~/.cabal/config``后打断
    * 在``~/.cabal/config``中加入：
      ```
      repository mirrors.tuna.tsinghua.edu.cn
        url: http://mirrors.tuna.tsinghua.edu.cn/hackage
      ```

* stack

  <https://github.com/Originate/guide/blob/master/haskell/stack-tutorial.md>

  - 安装
    ```sh
    curl -sSL https://get.haskellstack.org/ | sh
    ```
    或者
    ```sh
    cabal install stack
    ```

  - 配置国内源
    
    ``~/.stack/config.yaml``:

    ```yaml
    package-indices:
      - name: Tsinghua
        download-prefix: http://mirrors.tuna.tsinghua.edu.cn/hackage/package/
        http: http://mirrors.tuna.tsinghua.edu.cn/hackage/00-index.tar.gz
    ```

    官方建议在配置文件末尾加入：

    ```yaml
    ###ADD THIS IF YOU LIVE IN CHINA
    setup-info: "http://mirrors.tuna.tsinghua.edu.cn/stackage/stack-setup.yaml"
    urls:
      latest-snapshot: http://mirrors.tuna.tsinghua.edu.cn/stackage/snapshots.json
      lts-build-plans: http://mirrors.tuna.tsinghua.edu.cn/stackage/lts-haskell/
      nightly-build-plans: http://mirrors.tuna.tsinghua.edu.cn/stackage/stackage-nightly/
    package-indices:
     - name: Tsinghua
       download-prefix: http://mirrors.tuna.tsinghua.edu.cn/hackage/package/
       http: http://mirrors.tuna.tsinghua.edu.cn/hackage/00-index.tar.gz
    ```

  - 基本使用
    ```sh
    stack new my-project
    cd my-project
    stack steup
    stack build
    stack exec my-project-exe
    ```

* vim
  - makeprg
    ```vim
    au FileType haskell setlocal makeprg=ghc\ -e\ :q\ %
    au FileType haskell setlocal errorformat=
                    \%-G,
                    \%-Z\ %#,
                    \%W%f:%l:%c:\ Warning:\ %m,
                    \%E%f:%l:%c:\ %m,
                    \%E%>%f:%l:%c:,
                    \%+C\ \ %#%m,
                    \%W%>%f:%l:%c:,
                    \%+C\ \ %#%tarning:\ %m,
    ```
  - [Vim + Haskell](http://silly-bytes.blogspot.com/2016/08/vim-haskell_11.html)

* haskell-ide-engine (lsp server)
  - 克隆源码
    ```sh
    git clone https://github.com/haskell/haskell-ide-engine --recurse-submodules
    cd haskell-ide-engine
    ```
  - 命令
    ```sh
    # 查看帮助
    stack install.hs help
    # 查看有哪些ghc版本
    stack install.hs cabal-ghcs
    ```
  - 安装
    ```sh
    stack ./install.hs hie-8.6.4
    ```

## 语言

### 基本概念

* Haskell语言的特点
  - 强类型
  - 静态类型
  - 自动类型推导

* Haskell非严格求值
  - 大体上等同于惰性求值，在需要时才进行计算

* 组合多个``action``
  - ``>>`` if the actions don't return a value
  - ``>>=`` if you'll be immediately passing that value into the next action
  - ``do``-notation otherwise.

* 以``_``作为函数参数，可以避免未使用变量的警告

* 注释
  - 单行
    ```haskel
    -- some comment
    ```
  - 多行
    ```haskel
    {- some comment
       continue
    -}
    ```

### 命名规范

* 类型名字以大写开头
* 变量名字以小写开头
  - 经常出现``(x:xs)``/``(d:ds)``之类，``s``表示元素的复数

### 缩进与空白

* 注释行视作空白行

* 缩进
  - 顶级声明（不算注释）
    * 首行可以从任意列开始
    * 后续**所有**顶级声明必须与首行保持相同缩进
  - 续行（视为当前行的延续）
    * 紧跟着的空白行
    * 比当前行缩进更深的行
    * ``let``与``where``区块
      - 以第一个标记（token）的位置为准
        * 空白行或更深缩进视作该token行的延续
        * 与token相同缩进视作区块内新的一行

* 显式语法（基本没人用）
  - 大括号``{``/``}``包含，分号``;``分隔语句
    ```haskell
    foo = let { a = 1;  b = 2;
            c = 3 }
          in a + b + c
    ```
    
### 表达式

* ``if``
  - ``then``和``else``后的表达式类型必须一致
  - 不能省略``else``

* ``do``块
  - 由多行组成
  - 每行有两种形式
    * ``name <- action1``
      - 把``action1``的结果绑定到``name``上
    * ``action2``
      - 执行``action2``

* ``case``
  - 支持模式匹配
  - 从上到下，返回第一个匹配的结果
  - 可以用通配符``_``作为最后一个被匹配的模式
  - 样例
    ```haskell
    fromMaybe defval wrapped =
        case wrapped of
          Nothing     -> defval
          Just value  -> value
    ```

* ``let``/``in``：引入局部变量
  - 局部变量绑定到**表达式**，用到的时候才求值
  - 局部变量可以在``let``块或者在紧跟着的``in``表达式中使用
  - 样例
    ```haskell
    lend amount balance = let reserve    = 100
                              newBalance = balance - amount
                          in if balance < reserve
                             then Nothing
                             else Just newBalance
    ```

* ``where``从句：定义在其所跟随的主句中生效的局部变量
  - 样例
    ```haskell
    lend2 amount balance = if amount < reserve * 0.5
                           then Just newBalance
                           else Nothing
        where reserve    = 100
              newBalance = balance - amount
    ```

### operator

* ``=``是定义，不是赋值
  - 不能重复定义

* ``>>=``

* ``>>``

* 在一个两参数函数前后加上`` ` ``，可以变成中缀运算符
  - ``1 `mod` 2``

* 用小括号``()``把二元运算符括起来，可以变成函数
  - ``(+) 2 3``

* 比较
  - ``==``、**``/=``**、``<``、``>``、``<=``、``>=``

* ``not``

* ``::``
  - 表示类型
    ```haskell
    fromIntegral :: (Integral a, Num b) => a -> b
    ```
  - 类型签名
    ```haskell
    'a' :: Char
    ```

### 类型

#### 基本数值

* 基本类型Number
  - Int : 机器字长的整形。最小``2^29``
  - Integer : 无限大的整形
  - Double

* ``/``只用于``Double``类型。对于整形可以使用``div``和``mod``

* ``^``的指数部分只能是整数，`**`的指数部分可以是浮点

* 不同类型不能混合运算，必须先进行转换
  - ``fromIntegral`` : 从整形（``Int``/``Integer``转换为其他数值类型）
  - ``round``, ``floor``, ``ceiling`` : 浮点转换为整形

* 负数一般要用括号括起来
  - ``1 + (-2)``

* 区分字符（``'a'``）与字符串（``"abc"``）
  - 字符串是字符的列表
  - ``""``与``[]``等价

#### 列表（Lists）

* 列表元素必须是相同类型
* 方括号括起，逗号分隔
  - ``[1,2,3]``
    * 实际上只是``(1:(2:(3:[])))``的一种简单的表示方式，其中``(:)``用于构造列表
    * 也等于``1:2:3:[]``
  - 空列表 ```[]```
  - 可以用列举（``..``）
    * ``[1..10]``：``[1,2,3,4,5,6,7,8,9,10]``
    * 前两项控制间隔：
      - ``[1,4..15]``：``[1,4,7,10,13]``
      - ``[10,9..1]``：``[10,9,8,7,6,5,4,3,2,1]``
    * 省略终点，可得到无穷数列
      - ``[1..]``
* 操作符
  - ``++``：列表连接
    * ``[1,2] ++ [3,4]``
  - ``:``：``cons``，在头部加入
    * ``1 : [2,3]``
* 函数
  - ``head :: [a] -> a``：返回第一个元素
  - ``last :: [a] -> a``：返回最后一个元素
  - ``tail :: [a] -> [a]``：返回除第一个元素的部分
  - ``take :: Int -> [a] -> [a]``：返回列表前N项
  - ``drop :: Int -> [a] -> [a]``：返回列表除前N项后的项目

#### 元组

* 各元素类型可以不同
* 圆括号括起，逗号分隔
  - ``(True, "hello")``
* 函数
  - ``fst :: (a, b) -> a``：返回二元组的第一个元素
  - ``snd :: (a, b) -> b``：返回二元组的第二个元素

### 自定义类型

* ``type``类型别名
  ```haskell
  type CustomerID = Int
  type ReviewBody = String
  
  data BetterReview = BetterReview BookInfo CustomerID ReviewBody
  ```
  
* ``data`` 可容纳多种类型的数据

  代数数据类型（algebraic data type）

  ```haskell
  data LispVal = Atom String
               | List [LispVal]
               | DottedList [LispVal] LispVal
               | Number Integer
               | String String
               | Bool Bool
  ```

  - ``LispVal``是``类型构造器``，首字母大写
  - ``Atom``/``List``等是``值构造器``，首字母大写
  - 不同类的值构造器不能重名
  - 可以有多个值构造器，使用``|``符号分割，读作“或者”

  - 使用``记录语法``可以自动提供对每个成分的访问器
    ```haskell
    data Customer = Customer {
          customerID      :: CustomerID
        , customerName    :: String
        , customerAddress :: Address
        } deriving (Show)
    ```
    相当于
    
    ```haskell
    data Customer = Customer Int String [String]
    customerID (Customer id _ _) = id
    customerName (Customer _ name _) = name
    customerAddress (Customer _ _ address) = address
    ```

### 函数

#### 定义

```haskell
add a b = a + b
```

#### 参数多态

* 如
  ```haskell
  last :: [a] -> a
  ```
* 如果函数的类型签名里包含类型变量，那么就表示这个函数的某些参数可以是任意类型，我们称这些函数是多态的。
* 参数化类型（parameterized type），表示代码并不在乎实际的类型是什么
  - 没有办法知道参数化类型的实际类型是什么，也不能操作这种类型的值；
  - 不能创建这种类型的值，也不能对这种类型的值进行探查（inspect）。

#### 模式匹配

```haskell
sumList (x:xs) = x + sumList xs
sumList []  = 0
```

```haskell
data BookInfo = Book Int String [String]

bookID      (Book id title authors) = id
bookTitle   (Book id title authors) = title
bookAuthors (Book id title authors) = authors

-- 使用通配符
nicerID      (Book id _     _      ) = id
nicerTitle   (Book _  title _      ) = title
nicerAuthors (Book _  _     authors) = authors
```

```haskell
tidySecond :: [a] -> Maybe a

-- 匹配至少两个元素的列表。后面的_可能是[]
tidySecond (_:x:_) = Just x
tidySecond _       = Nothing
```

#### 使用守卫实现条件求值

```haskell
niceDrop n xs | n <= 0 = xs
niceDrop _ []          = []
niceDrop n (_:xs)      = niceDrop (n - 1) xs
```

```haskell
lend3 amount balance
     | amount <= 0            = Nothing
     | amount > reserve * 0.5 = Nothing
     | otherwise              = Just newBalance
    where reserve    = 100
          newBalance = balance - amount
```

* 一个模式后面可以跟0到多个``Bool``类型的守卫
  - 用``|``符号来标识守卫的使用
  - 后面是守卫表达式
  - 再来一个等号``=``
  - 后面是守卫值为真时对应的函数体
* ``otherwise``是一个值为``True``的普通变量，用于提高可读性

### 其他类型

* ``Maybe``
  - ``Just a``
  - ``Nothing``

* ``Either`` 可容纳两种类型的数据
  - ``Left``，很多时候用于返回错误
  - ``Right``

## 库Library

### 内置

* 不纯（impure）函数的类型签名以``IO``开头
  ```haskell
  readFile :: FilePath -> IO String
  ```

* ``getArgs``：把命令行参数解析为字符串列表

* ``putStrLn``：输出字符串
  - 接受一个字符串
  - 创建一个把字符串写到控制台的action

* ``read``：将字符串转换为数字

* ``show``：将数字等转换为字符串

* ``readLine``：从控制台读取一行，返回字符串

* ```haskell
  fromIntegral :: (Integral a, Num b) => a -> b
  ```

* ``null :: [a] -> Bool``：判断列表是否为空

* ``error :: [Char] -> a``：报告错误，中止求值过程

### ``Parsec``

* <https://hackage.haskell.org/package/parsec>
* 安装
  ```sh
  cabal update
  cabal install parsec
  ```
* ```haskell
  import Text.ParserCombinators.Parsec hiding (spaces)
  ```

* predication
  - ``oneOf``
  - ``letter``
  - ``digit``

## ghci

### 命令

* ``:module``/``:m``：载入给定的模块

* ``:info``/``:i``：可以查看运算符的优先级和结合性
    ```haskell
    :info (+)
    ```
* ``:set``/``:unset``
  - ``:set +t``：打印结果的类型

* ``:type``/``:t``：打印值的类型
    
* ``:load``/``:l``：载入指定的文件

### 技巧

* ``it``：存放最后一次求值的结果
