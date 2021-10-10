# 梅林固件

## 科学net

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

## /jffs/scripts

* /jffs/scripts/ddns-start
  ```sh
  #!/bin/sh
  wget -q -O - 'http://{username}:{password}@members.3322.org/dyndns/update?hostname={hostname}'

  if [ $? -eq 0 ]; then
      /sbin/ddns_custom_updated 1
  else
      /sbin/ddns_custom_updated 0
  fi
  ```

* /jffs/scripts/nat-start
  ```sh
  #!/bin/sh
  /koolshare/bin/ks-nat-start.sh start_nat

  /usr/sbin/iptables -t nat -A PREROUTING -p tcp --dport 110 -j REDIRECT --to-ports 1194
  /usr/sbin/iptables -t nat -A PREROUTING -p tcp --dport 993 -j REDIRECT --to-ports 1194
  ```

## tcpdump

* 下载tcpdump
  ```sh
  curl https://firmware.koolshare.cn/binary/tcpdump/tcpdump > tcpdump
  ```

* 为每个端口抓包10秒
  ```sh
  ifconfig | grep -o '^[^ ]\+' | xargs -n 1 -I{} sh -c './tcpdump -vvv -i {} -w /tmp/tcpdump/{}.pcap & pi
  d=$!; sleep 10s; kill "$pid"'
  ```

## IPTV

### AC86U的IPTV设置脚本

https://www.right.com.cn/forum/thread-398138-2-1.html

```sh
#!/bin/sh
pidfile='/var/run/wanconnect.pid'
testip='61.128.128.68'
logreceiver="http://192.168.8.88/tvlog/tvlogupload.php"
logfile='/jffs/wanconnect.log'

if [ -f $pidfile ]; then exit; fi
echo $ > $pidfile
ping -c 1 -w 1 $testip > /dev/null
while [ $? -ne 0 ]; do ping -c 1 -w 1 $testip ; done # 等待wan口ppp拔号成功
wangate=`ifconfig ppp0 | grep "P-t-P:" | awk '{ print $3}' | awk -F: '{print $2}'`
iptvgate=`ifconfig ppp1 | grep "P-t-P:" | awk '{ print $3}' | awk -F: '{print $2}'`
wanip=`ifconfig ppp0 | grep "inet addr" | awk '{ print $2}' | awk -F: '{ print $2 }'`
itvip=`ifconfig ppp1 | grep "inet addr" | awk '{ print $2}' | awk -F: '{ print $2 }'`
ip route change default via $wangate
wget -q -O- 'http://xxxx:xxxxxx@members.3322.org/dyndns/update?system=dyndns&hostname=xxxx.3322.org' #刷新3322.org DDNS记录
while [ `date +"%Y"` -eq 2015 ]; do : ; done #奇怪，时间同步服务生效之前，系统时间是2015年！
if [ -f $logfile ]; then
        lastline=`tail -n 1 $logfile`
        oldwanip=`echo $lastline | awk '{print $3}'|awk -F: '{print $2}'`
        olditvip=`echo $lastline | awk '{print $4}'|awk -F: '{print $2}'`
else
        oldwanip="1"
        olditvip="1"
fi
if test $wanip != $oldwanip -o $itvip != $olditvip ;  then
        echo `date +"%Y-%m-%d %H:%M:%S"` wanip:$wanip itvip:$itvip >> $logfile
        curl  -F "file=@$logfile;type=text/plain" $logreceiver >> /dev/null
fi

ip route add 235.254.0.0/16 via $iptvgate #重庆电信IPTV组播网段
ip route add 58.43.0.0/16 via $iptvgate #重庆电信IPTV内组播网段
ip route add 172.0.0.0/8 via $iptvgate #重庆电信IPTV内网网段
ip route add 173.0.0.0/8 via $iptvgate #重庆电信IPTV内网网段

killall -9 udpxy
udpxy -p 8888 -m ppp1

killall -9 igmpproxy
igmpproxy /jffs/igmpproxy.conf

killall -9 snooper
snooper -b br0 -s vlan1

rm -f $pidfile
```
