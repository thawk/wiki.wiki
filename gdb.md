# GDB

**目录**

<!-- vim-markdown-toc GFM -->

- [命令](#命令)
  - [查看结构](#查看结构)
- [调用约定（calling conventions）](#调用约定calling-conventions)
  - [x86_64](#x86_64)

<!-- vim-markdown-toc -->

## 命令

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
