# perf

* https://perf.wiki.kernel.org/index.php/Tutorial
* https://linux.die.net/man/1/perf

## 命令

### 记录

```sh
record -g dwarf -F 97 /path/to/my/program
```

* ``-g dwarf``


## 查看工具

* https://github.com/KDAB/hotspot

  基于Qt的C++ GUI程序。

* https://github.com/Netflix/flamescope

  基于Python的B/S程序。可以显示每秒内的细节，选择时间范围进行火焰图分析。

  有docker镜像。

