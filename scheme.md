## Chez Scheme

### 包管理工具

* [Raven][]
* [Akku][]

### 手工库管理

* 库文件搜索路径

  ```scheme
  (library-directories)
  ; (("." . "."))
  ```

* 库文件扩展名

  ```scheme
  (library-extensions)
  ; ((".chezscheme.sls" . ".chezscheme.so")
  ; (".ss" . ".so")
  ; (".sls" . ".so")
  ; (".scm" . ".so")
  ; (".sch" . ".so"))
  ```

* 配置额外的库路径和库文件扩展名

  ```scheme
  export CHEZSCHEMELIBDIRS="/Users/username/scheme/lib:"
  export CHEZSCHEMELIBEXTS=".sc::.so:"
  ```

  结尾的``:``表示附加到原有配置下，没有``:``的话会替换原来的配置。


## 算术运算

* ``exact->inexact``：转换为浮点数

  ```scheme
  (exact->inexact (/ 29 3 7)) ; 1.380952380952381
  ```

* ``quotient``：商
* ``remainder``：余，可为负数，与``quotient``配对
* ``module``：余，正数
* ``sqrt``：平方根
* ``expt``：指数
* ``log``：对数

  ``(log a b)``为``b``为底，``a``的对数。``b``缺省为e

## 文件系统

* 当前路径

  ```scheme
  (current-directory)
  ```


[Raven]: http://ravensc.com/
[Akku]: https://akkuscm.org/
