// vim: set filetype=asciidoc fileencoding=utf-8:
= 梅林固件
:numbered:
:encoding: UTF-8
:toc: macro
:toc-title: 目录
:icons: font
:data-uri:

toc::[]


== 科学net

离线安装包：

* https://github.com/hq450/fancyss
  - 如果提示检测到离线安装包名有非法关键词，开启路由器的SSH功能，登录并输入以下命令后，再进行离线安装。(arm380/X7.x版本固件需要请将软件中心更新到1.4.8及以上)
    ```
    sed -i 's/\tdetect_package/\t# detect_package/g' /koolshare/scripts/ks_tar_install.sh
    ```
  - AC86U用这个： https://github.com/hq450/fancyss/tree/master/fancyss_hnd
  - 这里的是经常更新列表的版本： https://github.com/moetaku/fancyss
* [基于 V2Ray 的路由器透明代理配置 | Y&Y](https://yuanmomo.net/2019/11/03/router-v2ray-transparent-proxy/)
* [通过命令行直接在华硕路由器上安装V2Ray - Blanker's Blog](https://blog.isaaclin.cn/posts/setup-v2ray-on-asus-router/)

== /jffs/scripts

./jffs/scripts/ddns-start
[source,sh]
----
#!/bin/sh
wget -q -O - 'http://{username}:{password}@members.3322.org/dyndns/update?hostname={hostname}'

if [ $? -eq 0 ]; then
    /sbin/ddns_custom_updated 1
else
    /sbin/ddns_custom_updated 0
fi
----

./jffs/scripts/nat-start
[source,sh]
----
#!/bin/sh
/koolshare/bin/ks-nat-start.sh start_nat

/usr/sbin/iptables -t nat -A PREROUTING -p tcp --dport 110 -j REDIRECT --to-ports 1194
/usr/sbin/iptables -t nat -A PREROUTING -p tcp --dport 993 -j REDIRECT --to-ports 1194
----

== tcpdump

. 下载tcpdump
+
[source,sh]
----
curl https://firmware.koolshare.cn/binary/tcpdump/tcpdump > tcpdump
----

. 为每个端口抓包10秒
+
[source,sh]
----
ifconfig | grep -o '^[^ ]\+' | xargs -n 1 -I{} sh -c './tcpdump -vvv -i {} -w /tmp/tcpdump/{}.pcap & pi
d=$!; sleep 10s; kill "$pid"'
----

