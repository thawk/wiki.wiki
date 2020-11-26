# Standard ML

## 安装

* smlnj

  编译器。

  ```sh
  brew cask install smlnj
  ```

* mlton

  提供类型查找等编辑器用到的功能。

  ```sh
  brew install mlton
  ```

* vim

  使用``jez/vim-better-sml``插件

  - 设置自动生成def_use文件，以便查找符号定义

    ```python
    let g:sml_auto_create_def_use = always
    ```

## 语言

```sml
val v = 1
fun inc x = x + 1
```

```sml
let
  val a = 1
  fun helper x = x + 1
in
  helper a
end
```

```sml
val list1 = [1,2,3]
val list2 = 1::2::[]

case list1 of
     [] => false
   | x::xs => x > 0
```

```sml
val y = (g o h) x
```


