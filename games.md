# Nintendo Switch

* https://github.com/spacemeowx2/switch-lan-play

  Switch 虚拟局域网联机工具，能让你和远方的朋友像在局域网里一样联机。

* 韩国长安大学的DNS: 168.126.63.1 或 168.126.63.2

* [任天堂Switch DNS加速 · heartnn的自留地](https://www.heartnn.com/2019/11/08/switch-dns/)

  * 提供了一些能提升速率的DNS服务器
  * 最新版本： https://gist.github.com/heartnn/2e26041415c48120f255d20c617200ec/
    ```
    112.106.53.22   cache01-kcn.ic
    112.106.53.34   cache04-kcn.ic
    121.202.130.66  m121-202-130-66.smartone.com
    203.225.255.10  whcc.kolon.co.kr
    203.225.255.11
    211.111.172.71  a01.kuwoo.co.kr
    211.111.172.72  a02.kuwoo.co.kr
    219.84.192.250  219-84-192-250.STATIC.so-net.net.tw
    ```

## 翻墙规则

### 狂野飙车

进行了以下DNS查询：

```
eve.gameloft.com: type CNAME, class IN, cname eve-hdc.gameloft.com
eve-hdc.gameloft.com: type CNAME, class IN, cname eve-ap-northeast-2.xsilo-gold.gameloft.com
eve-ap-northeast-2.xsilo-gold.gameloft.com: type A, class IN, addr 52.78.58.186
eve-ap-northeast-2.xsilo-gold.gameloft.com: type A, class IN, addr 3.34.102.241
```

涉及以下三个域名：

```
eve.gameloft.com
eve-hdc.gameloft.com
eve-ap-northeast-2.xsilo-gold.gameloft.com
```
