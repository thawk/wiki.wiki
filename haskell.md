# Haskell技巧

## 环境搭建

### haskell-ide-engine (hie)

从源代码开始搭建

1.  下载

    ```sh
    git clone https://github.com/haskell/haskell-ide-engine --recurse-submodules
    cd haskell-ide-engine
    ```

1.  构建

    * 列出可以构建的目标

      ```sh
      stack ./install.hs help
      ```

    * 构建需要的版本

      ```sh
      stack ./install.hs hie-8.6.5
      stack ./install.hs build-doc
      ```

## 新建项目

```sh
stack new my-project
cd my-project
stack steup
stack build
stack exec my-project-exe
```

可以在目录下放一个``.project_alt.json``文件，内容如下，在``SpaceVim``中可以用``:A``跳转到单元测试。

```json
{
  "src/*.hs": {"alternate": "test/{}Spec.hs"},
  "test/*Spec.hs": {"alternate": "src/{}.hs"}
}
```

## 编译

```sh
ghc --make 程序名
```

## IO

### 基本

* ``<-``：从Action中提取Pure值

* 组合多个``action``
  - ``(>>) :: (Monad m) => m a -> m b -> m b``
    * 把两个操作串联在一起：第一个操作先运行，然后是第二个
    * 丢弃第一个``action``的结果，返回第二个``action``的结果

	```haskell
	putStrLn "line 1" >> putStrLn "line 2"
	```

  - ``(>>=) :: (Monad m) => m a -> (a -> m b) -> m b``
    * 运行一个操作，然后把它的结果传递给第二个函数，返回第二操作的结果

    ```haskell
	getLine >>= putStrLn  -- 从键盘读取一行，然后显示出来
	```

  - ``do`` notation otherwise.
	* ``do``块
	  - 由多行组成
	  - 每行有两种形式
		* ``name <- action``
		  - 把``action``的结果绑定到``name``上
		  - 从``IO``中提取``Pure``的值
		* ``action``
		  - 执行``action``

* ``return :: Monad m => a -> m a``：把Pure值变成一个动作（Action）

### IO函数

```haskell
import System.IO
```

#### 普通变换

* ``mapM_ :: (Monad m) => (a -> m b) -> [a] -> m ()``：对a中每项执行指定的IO操作，丢弃结果
* ``mapM :: (Monad m) => (a -> m b) -> [a] -> m [b]``：对a中每项执行指定的IO操作，保留结果

#### 命令行处理

* ``getArgs``：把命令行参数解析为字符串列表

  ```haskell
  inpStr <- getLine
  ```

#### 标准句柄

* ``stdin``
* ``stdout``
* ``stderr``

#### 输入/输出

每个不带句柄的函数都有带h的对应函数

* ``putStrLn``：输出字符串
  - 接受一个字符串
  - 创建一个把字符串写到控制台的action

* ``hPutStrLn :: Handle -> String -> IO ()``

* ``print :: Show a => a -> IO ()``

* ``hPrint :: Show a => Handle -> a -> IO ()``

* ``readLine``：从控制台读取一行，返回字符串

* ``hGetLine :: Handle -> IO String``

* ``hGetContents :: Handle -> IO String``：读入整个文件。惰性求值，因此用于大文件也没有问题

* ``interact :: (String -> String) -> IO ()``：从标准输入读取内容，变换后输出到标准输出

#### 文件IO

* ``openFile :: FilePath -> IOMode -> IO Handle``
  - ``data IOMode = ReadMode | WriteMode | AppendMode | ReadWriteMode``

* ``hClose :: Handle -> IO ()``

* ``hTell :: Handle -> IO Integer``

* ``hIsSeekable :: Handle -> IO Bool``

* ``hSeek :: Handle -> SeekMode -> Integer -> IO ()``
  - ``data SeekMode = AbsoluteSeek | RelativeSeek | SeekFromEnd<Paste>``

* ``hIsEOF :: Handle -> IO Bool``

* ``readFile :: FilePath -> IO String``：读取文件的内容

* ``writeFile :: FilePath -> String -> IO ()``：把字符串写入文件

#### 缓冲区

Haskell中有3种不同的缓冲区模式，它们定义成``BufferMode``：

* ``NoBuffering``
  - 没有缓冲区
  - 通常性能很差，不适用于一般目的的使用

* ``LineBuffering``
  - 当换行符输出的时候会让输出缓冲区写入，或者当缓冲区太大的时候
  - 在输入上，它通常试图去读取块上所有可用的字符，直到它首次遇到换行符
  - 当从终端读取的时候，每次按下回车之后它会立即返回数据
  - 这个模式经常是默认模式

* ``BlockBuffering``
  - 在可能的时候以一个固定的块大小读取或者写入数据
  - 在批处理大量数据的时候是性能最好的，就算数据是以行存储的也是一样
  - 对于交互程序不能用，因为它会阻塞输入直到一整块数据被读取
  - ``BlockBuffering``接受一个``Maybe``类型的参数
    * 如果是``Nothing`` ， 它会使用一个自定的缓冲区大小
    * 可以使用一个像``Just 4096``的设定，设置缓冲区大小为4096个字节

设置

* ``hSetBuffering :: Handle -> BufferMode -> IO ()``
* ``hGetBuffering :: Handle -> IO BufferMode``

可以强制刷新

* ``hFlush :: Handle -> IO ()``

#### 命令行参数

取命令行参数

* ``System.Environment.getProgName :: IO String``
* ``System.Environment.getArgs :: IO [String]``

``System.Console.GetOpt``

#### 环境变量

获取

* ``System.Environment.getEnv :: String -> IO String``：取特定环境变量，不存在则抛出异常
* ``System.Environment.getEnvironment :: IO [(String, String)]``：返回所有环境变量

设置环境变量没有采用跨平台的方式。在像Linux这样的POSIX平台上，你可以使用``System.Posix.Env``模块中的``putEnv``或者``setEnv``。环境设置在Windows下面没有定义。

#### 目录操作

* ``System.Directory.removeFile :: FilePath -> IO ()``
* ``System.Directory.renameFile :: FilePath -> FilePath -> IO ()``
* ``System.Directory.doesDirectoryExist :: FilePath -> IO Bool``
* ``System.Directory.doesFileExist :: FilePath -> IO Bool``
* ``System.Directory.getCurrentDirectory :: IO FilePath``
* ``System.Directory.getDirectoryContents :: FilePath -> IO [FilePath]``

#### System.FilePath（路径运算，非IO函数）

* ``(</>) :: FilePath -> FilePath -> FilePath``：组合两个路径
* ``dropTrailingPathSeparator :: FilePath -> FilePath``：去掉路径末尾的分隔符
* ``splitFileName :: FilePath -> (String, String)``：把路径从最后一个分隔符分为两部分（目录、文件名)


#### 临时文件

* ``System.IO.openTempFile :: FilePath -> String -> IO (FilePath, Handle)``
  - 参数
	* 第一个参数是创建文件的目录，如``.``或``getTemporaryDirectory``
	* 第二个参数是命名模板，会添加一些随机字符保证文件名唯一
  - 返回值
    * 文件路径
    * 以``ReadWriteMode``打开的文件句柄
  - 使用完毕，需要``hClose``文件并``removeFile``删除文件
    
* ``System.IO.openBinaryTempFile :: FilePath -> String -> IO (FilePath, Handle)``
* ``System.Directory.getTemporaryDirectory :: IO FilePath``

## 二进制和高效文件处理

* ``Data.ByteString.ByteString``：将文本或二进制数据用数组表示
  - 适用于不在意内存占用而且需要随机访问的数据
* ``Data.ByteString.Lazy.ByteString``：将文本或二进制数据用64K块的列表表示
  - 适用于大体积的文件流（几百MB至几TB）

这两个模块中都定义了``take``/``readFile``之类的函数。

* ``pack :: [Word8] -> ByteString``

  ```haskell
  import qualified Data.ByteString.Lazy as L

  hasElfMagic :: L.ByteString -> Bool
  hasElfMagic content = L.take 4 content == elfMagic
      where elfMagic = L.pack [0x7f, 0x45, 0x4c, 0x46]
  ```

* ``pack :: ByteString -> [Word8]``

* ``split :: Word8 -> ByteString -> [ByteString]``

## 其他库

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

### ``regex-posix``正则表达式

其中一种正则表达式实现。其他实现也暴露相同的接口。

* 安装

  ```sh
  cabal new-install regex-posix
  ```

  ```sh
  stack install regex-posix
  ```
  
* ``haskell
  Text.Regex.Posix
  ```

* ``=~``
  
  - ``=~``操作符的参数和返回值都使用了类型类

  - 参数

    对每个参数我们都可以使用 String 或者 ByteString

    * 第一个参数是要被匹配的文本
    * 第二个参数是准备匹配的正则表达式

  - 返回值

    返回类型是多态的``RegexContent``，支持多种类型，具体看``Text.Regex.Base.Context``的文档。不限于：

    * ``Bool``：是否匹配
    * ``Int``：匹配了多少次
    * ``String``：返回第一个匹配的子串，或者表示无匹配的空字符串
    * ``[[String]]``：返回由所有匹配的的字符串组成的列表
    * ``(String,String,String)``：获取字符串中首次匹配之前的部分，首次匹配的子串，和首次匹配之后的部分
      - 若匹配失败，整个字符串会作为 “首次匹配之前” 的部分返回，元组的其他两个元素将为空字符串。
    * ``(String,String,String,[String])``：前三项与三元组一样，第四项是所有分组的列表
    * ``(Int,Int)``：首次匹配在字符串中的偏移，以及匹配结果的长度。首元素为-1表示匹配失败
    * ``[(Int,Int)]``：所有匹配在字符串中的偏移，以及匹配结果的长度。空列表表示匹配失败

      ```haskell
      getAllMatches  ("i foobarbar a quux" =~ pat) :: [(Int,Int)]
      ```

### ``hspec``

#### 自动发现测试用例

在``Spec.hs``中只需要一行：

```haskell
{-# OPTIONS_GHC -F -pgmF hspec-discover #-}
```

#### expectations

<https://github.com/hspec/hspec-expectations>

* expectationFailure :: HasCallStack                 => String -> Expectation
* shouldBe           :: (HasCallStack, Show a, Eq a) => a -> a -> Expectation
* shouldSatisfy      :: (HasCallStack, Show a)       => a -> (a -> Bool) -> Expectation
* shouldStartWith    :: (HasCallStack, Show a, Eq a) => [a] -> [a] -> Expectation
* shouldEndWith      :: (HasCallStack, Show a, Eq a) => [a] -> [a] -> Expectation
* shouldContain      :: (HasCallStack, Show a, Eq a) => [a] -> [a] -> Expectation
* shouldMatchList    :: (HasCallStack, Show a, Eq a) => [a] -> [a] -> Expectation
* shouldReturn       :: (HasCallStack, Show a, Eq a) => IO a -> a -> Expectation
* shouldNotBe        :: (HasCallStack, Show a, Eq a) => a -> a -> Expectation
* shouldNotSatisfy   :: (HasCallStack, Show a)       => a -> (a -> Bool) -> Expectation
* shouldNotContain   :: (HasCallStack, Show a, Eq a) => [a] -> [a] -> Expectation
* shouldNotReturn    :: (HasCallStack, Show a, Eq a) => IO a -> a -> Expectation

#### 异常

* ``shouldThrow :: Exception e => IO a -> Selector e -> Expectation``：期待捕捉异常

* ``Control.Exception.evaluate :: a -> IO a``可以用于从``pure code``期待异常

  ```haskell
  import Control.Exception (evaluate)

  evaluate (head []) `shouldThrow` anyException
  evaluate (head []) `shouldThrow` errorCall "Prelude.head: empty list"
  ```

  - ``evaluate``在遇到第一个``constructor``时就会停止求值，可以用**``force``**遍历整个列表
    * 这样不会触发，在遇到``:``时就会停止求值

      ```haskell
      evaluate ('a' : undefined) `shouldThrow` anyErrorCall
      ```

    * 这样才行

      ```haskell
      import Control.DeepSeq (force)
      (evaluate . force) ('a' : undefined) `shouldThrow` anyErrorCall
      ```

* ``Selector``是断言函数，``type Selector a = a -> Bool``

  - 部分内置的``Selector``
    * ``anyException      :: Selector SomeException``
    * ``anyErrorCall      :: Selector ErrorCall``
    * ``anyIOException    :: Selector IOException``
    * ``anyArithException :: Selector ArithException``

  - 可以使用模式匹配

    ```haskell
    launchMissiles `shouldThrow` (== ExitFailure 1)
    ```

  - ``error``和``undefined``都会抛出``ErrorCall``异常
    * 由于``ErrorCall``没有实现``Eq``，所以不能通过模式匹配进行捕捉
    * 可以使用``errorCall :: String -> Selector ErrorCall``进行捕捉

      ```haskell
      evaluate (head []) `shouldThrow` errorCall "Prelude.head: empty list"
      ```
    
  - ``System.IO.Error``中暴露了一批用于判断是否特定异常的断言函数
    * ``isAlreadyExistsError :: IOError -> Bool``
    * ``isDoesNotExistError :: IOError -> Bool``
    * ``isAlreadyInUseError :: IOError -> Bool``
    * ``isFullError :: IOError -> Bool``
    * ``isEOFError :: IOError -> Bool``
    * ``isIllegalOperation :: IOError -> Bool``
    * ``isPermissionError :: IOError -> Bool``
    * ``isUserError :: IOError -> Bool``

    ```haskell
    launchMissiles `shouldThrow` isPermissionError
    ```

#### 浮点数比较

在Codewars上提供了用于浮点数比较的``shouldbeApprox``/``shouldBeApproxPrec``

<https://github.com/Codewars/hspec-codewars/blob/master/src/Test/Hspec/Codewars.hs>

```haskell
-- | Create approximately equal expectation with margin.
--
-- > shouldBeApprox' = shouldBeApproxPrec 1e-9
shouldBeApproxPrec :: (Fractional a, Ord a, Show a) => a -> a -> a -> Expectation
shouldBeApproxPrec margin actual expected =
  if abs (actual - expected) < abs margin * max 1 (abs expected)
    then return ()
    else expectationFailure message
  where
    message = concat [
      "Test Failed\nexpected: ", show expected,
      " within margin of ", show margin,
      "\n but got: ", show actual]

infix 1 `shouldBeApprox`

-- | Predefined approximately equal expectation.
-- @actual \`shouldBeApprox\` expected@ sets the expectation that @actual@ is
-- approximately equal to @expected@ within the margin of @1e-6@.
--
-- > sqrt 2.0 `shouldBeApprox` (1.4142135 :: Double)
shouldBeApprox :: (Fractional a, Ord a, Show a) => a -> a -> Expectation
shouldBeApprox = shouldBeApproxPrec 1e-6
```

<!-- vim-markdown-toc GFM -->

<!-- vim-markdown-toc -->
