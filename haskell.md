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
  - [operator](#operator)
  - [类型](#类型)
- [库Library](#库library)
  - [``Parsec``](#parsec)
- [ghci](#ghci)

<!-- vim-markdown-toc -->

## 学习教程

### CheatSheet

* <http://cheatsheet.codeslower.com/>

### 参考书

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

* ```haskell
  fromIntegral :: (Integral a, Num b) => a -> b
  ```

* 组合多个``action``
  - ``>>`` if the actions don't return a value
  - ``>>=`` if you'll be immediately passing that value into the next action
  - ``do``-notation otherwise.

* ``do``块
  - 由多行组成
  - 每行有两种形式
    * ``name <- action1``
      - 把``action1``的结果绑定到``name``上
    * ``action2``
      - 执行``action2``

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

### 类型

* 数值
  - 基本类型
    * Int : 机器字长的整形。最小``2^29``
    * Integer : 无限大的整形
    * Double

  - ``/``只用于``Double``类型。对于整形可以使用``div``和``mod``

  - 不同类型不能混合运算，必须先进行转换
    * ``fromIntegral`` : 从整形（``Int``/``Integer``转换为其他数值类型）
    * ``round``, ``floor``, ``ceiling`` : 浮点转换为整形

  - 负数一般要用括号括起来
    * ``1 + (-2)``

* ``Either`` 可容纳两种类型的数据
  - Left，很多时候用于返回错误
  - Right

* ``data`` 可容纳多种类型的数据

  ```haskell
  data LispVal = Atom String
               | List [LispVal]
               | DottedList [LispVal] LispVal
               | Number Integer
               | String String
               | Bool Bool### 内置action
  ```

* ``getArgs`` 把命令行参数解析为字符串列表

* ``putStrLn`` 输出字符串
  - 接受一个字符串
  - 创建一个把字符串写到控制台的action

* ``read`` 将字符串转换为数字

* ``show`` 将数字等转换为字符串

* ``readLine`` 从控制台读取一行，返回字符串

## 库Library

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

* \
  - ``oneOf``
  - ``letter``
  - ``digit``

## ghci

* ``:module``
* ``:info``
  - 可以查看运算符的优先级和结合性
    ```haskell
    :info (+)
    ```
