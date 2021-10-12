# GDB

**目录**

<!-- vim-markdown-toc GFM -->

- [GDB](#gdb)
  - [命令](#命令)
    - [指定反汇编的风格](#指定反汇编的风格)
    - [指定动态库的加载路径](#指定动态库的加载路径)
    - [查看结构](#查看结构)
    - [地址](#地址)
  - [gdbinit](#gdbinit)
    - [利用Python代码进行环境相关设置](#利用python代码进行环境相关设置)
    - [宏](#宏)
      - [offsetof](#offsetof)
  - [扩展](#扩展)
  - [调用约定（calling conventions）](#调用约定calling-conventions)
    - [x86_64](#x86_64)
  - [内存布局](#内存布局)
  - [参考资料](#参考资料)

<!-- vim-markdown-toc -->

## 命令

### 指定反汇编的风格

```
# 类似Windows风格，mov eax, DWORD PTR [ebp+0xc]
set disassembly-flavor intel
# Linux缺省风格，mov 0xc(%ebp),%eax)
set disassembly-flavor att
```

### 指定动态库的加载路径

很多时候coredump的服务器上的操作系统版本与开发机不一致，动态库对应不上，影响调试。

此时，应从服务器上把用到的so库下载下来，通过``set solib-absolute-prefix .``，把文件系统根目录``/``设置为当前目录，以当前目录为基础查找so文件。

### 查看结构

* ``ptype 结构名``

* 查看成员在结构中的偏移

  - 直接查看
    ```
    (gdb) print (int)&((struct A*)0)->a
    $1 = 0
    (gdb) print (int)&((struct A*)0)->b
    $2 = 4
    (gdb) print (int)&((struct A*)0)->c
    $3 = 6
    ```
  - 增加``offsets-of``命令

    * ``offsets.py``
      ```python
      import gdb

      class Offsets(gdb.Command):
          def __init__(self):
              super (Offsets, self).__init__ ('offsets-of', gdb.COMMAND_DATA)

          def invoke(self, arg, from_tty):
              argv = gdb.string_to_argv(arg)
              if len(argv) != 1:
                  raise gdb.GdbError('offsets-of takes exactly 1 argument.')

              stype = gdb.lookup_type(argv[0])

              print argv[0], '{'
              for field in stype.fields():
                  print '    %s => %d' % (field.name, field.bitpos//8)
              print '}'

      Offsets()
      ```

    * ``.gdbinit``加入
      ```python
      python
      sys.path.insert(0, '/path/to/script/dir')
      import offsets
      end
      ```

    * 在gdb中使用
      ```
      (gdb) offsets-of "struct A"
      struct A {
          a => 0
          b => 4
          c => 6
      }
      ```

### 地址

```
info symbol <地址>
```

```
info proc mappings
```

```
maintenance info sections
```


## gdbinit

### 利用Python代码进行环境相关设置

* ~/.gdbinit
  ```
  source ~/.gdbinit.py
  ```

* ~/.gdbinit.py
  ```python
  import os

  h = os.getenv("MY_ENV_VAR")
  if h:
    print "MY_ENV_VAR =", h
    gdb.execute("set history size 100")
    # Put other settings here ...
  else:
    print "MY_ENV_VAR is unset"
  ```

### 宏

#### offsetof

```gdb
macro define offsetof(t, f) &((t *) 0)->f
```

## 扩展

* GEF

  https://github.com/hugsy/gef

* GDB DashBoard

  https://github.com/cyrus-and/gdb-dashboard

* Gdbinit

  https://github.com/gdbinit/Gdbinit

* CGDB

  https://github.com/cgdb/cgdb

* pretty printer

  * 打印STL容器

    http://www.yolinux.com/TUTORIALS/src/dbinit_stl_views-1.03.txt

    提供了``pvector``等方法

  * 打印Boost容器

    https://github.com/ruediger/Boost-Pretty-Printer

    直接使用``p``命令查看

  * 管理printer

    ```gdb
    # show list of loaded boost printers (also shows which, if any, are disabled)
    info pretty-printer global boost
    # disable some printers
    disable pretty-printer global boost;boost::intrusive::list
    # re-enable all boost printers
    enable pretty-printer global boost;.*
    ```

## 调用约定（calling conventions）

### x86_64

<https://en.wikipedia.org/wiki/X86_calling_conventions#System_V_AMD64_ABI>

``Solaris``, ``Linux``, ``FreeBSD``, ``macOS``都沿用``System V AMD64 ABI``，这也是UNIX世界的事实上的标准。

* 参数
  * 前6个整数或指针参数：``RDI``, ``RSI``, ``RDX``, ``RCX``, ``R8``, ``R9``
  * 浮点参数使用：``XMM0``, ``XMM1``, ``XMM2``, ``XMM3``, ``XMM4``, ``XMM5``, ``XMM6`` and ``XMM7``
  * 在嵌套函数中，``R10``作为``static chain pointer``
* 返回值
  * 不超过64 bit的整形返回值放在``RAX``中，不超过128 bit的整形返回值通过``RAX``和``RDX``返回
  * 浮点数返回值通过``XMM0``和``XMM1``返回
* 寄存器保存
  * 被调方保存：``RBX``, ``RBP``, ``R12``–``R15``
  * 调用方保存：其他寄存器
* stack align：16字节
* The kernel interface uses ``RDI``, ``RSI``, ``RDX``, ``R10``, ``R8`` and ``R9``

## 内存布局

https://sourceware.org/glibc/wiki/MallocInternals

## 重要函数的签名

### glibc

#### _int_free

```cpp
static void _int_free (mstate av, mchunkptr p, int have_lock);
```

* ``RDI``: ``mstate av``
* ``RSI``: ``mchunkptr p``
* ``RDX``: ``int have_lock``

#### __libc_message

```cpp
/* Abort with an error message.  */
void
__libc_message (int do_abort, const char *fmt, ...)
```

* ``RDI``: ``int do_abort``
* ``RSI``: ``const char *fmt``

## 杂项

### Decode (demangle) low-level symbol names into user-level names

* 使用``binutils``中的``c++filt``
* 在``gdb``中
  - set print demangle on
  - set print asm-demangle on

## 参考资料

* https://en.wikibooks.org/wiki/Linux_Applications_Debugging_Techniques
* http://apoorvaj.io/hitchhikers-guide-to-the-gdb.html

* Python扩展命令
  - 死锁检测
    * https://github.com/xmementoit/gdb-automatic-deadlock-detector
  - GDB Enhanced Features for exploit devs & reversers
    * https://github.com/hugsy/gef
  - Heap Analyzer for Python
    * https://github.com/rogerhu/gdb-heap
  - Colourify backtrace output in GDB
    * https://github.com/daskol/gdb-colour-filter

## ELF相关信息

### objdump

#### 查看ELF文件中各段的信息

```sh
objdump -h a.out
```

* VMA: Virtual Memory Address，虚拟地址
* LMA: Load Memory Address，加载地址。正常情况下与VMA一样，但在有些嵌入式系统中，特别是程序放在ROM的系统中，两者可能不同。

#### 查看重定位表

```sh
objdump -r a.o
```

### DWARF

* [Dwarf Home](http://dwarfstd.org/)

#### objdump

* [hornang/struct-dump](https://github.com/hornang/struct-dump): Python script for extracting struct layouts from ELF files with DWARF debug info

### 检测是否加载了指定的库

```cpp
#include <string>
#include <fstream>
#include <iostream>

// Checks is specific SO loaded in current process.
bool is_so_loaded(const std::string& so_name)
{
    const std::string proc_path = "/proc/self/maps";
    std::ifstream proc(proc_path);

    std::string str;
    while (std::getline(proc, str))
    {
        if (str.find(so_name) != std::string::npos) return true;
    }

    return false;
}

int main()
{
    std::cout
        << "Running with OpenOnload: "
        << (is_so_loaded("/libonload.so") ? "Yes" : "No")
        << std::endl;
    return 0;
}
```
