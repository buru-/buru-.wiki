
Raspberry Pi 3を買ったのでVPNサーバーを立ててみた。

Raspberry Pi 3上にVPNサーバーを立てる方法はすでにブログなどにまとめられているが、

OSMCを使った方法は探しても出てこなかった。（探し方が悪いのか・・・）

いろいろと調べるうちに、OSMCではネットワークの管理にconnmanを使っているようで、

Raspbianのように'/etc/network/interface'にブリッジ設定を書き込む方法が使えない。

connmanを使ってブリッジを建てられないかとも考えたが、面倒そうだし、できるかどうかもわからないので

結局、ipコマンドを使って起動スクリプト内で直接ブリッジを作成するようにした。

# Softether Vpn Server のインストール
まずは、インストールから。

下記サイトなどを参考にしてインストール(まるなげ)

[http://qiita.com/neronplex/items/84162ec1de520bb75a11](http://qiita.com/neronplex/items/84162ec1de520bb75a11)

また、インストール終了後にwindowsなどからサーバー管理ソフトを使い、ローカルブリッジとして、tapインターフェースを作成しておく。

(参考：[http://xn--u9j0md1592aqmt715c.net/raspberry-pi2-vpnserver-part2/](http://xn--u9j0md1592aqmt715c.net/raspberry-pi2-vpnserver-part2/))
# 起動スクリプトの作成
インストールが終わったら、次は起動スクリプト。

スクリプト内でipコマンドを使用しているので、インストールしておく

`$ sudo apt-get install iproute`

ついでにスクリプト起動用にchkconfigもインストール。

`$ sudo apt-get install chkconfig`


下記のスクリプトを'/etc/init.d/vpnserver'に保存する。

```
#!/bin/sh
### BEGIN INIT INFO
# Provides:                 vpnserver
# Required-Start:           $local_fs $network
# Required-Stop:            $local_fs $network
# Default-Start:            2 3 4 5
# Default-Stop:             0 1 6
# Short-Description:        SoftEther VPN RTM
# Description:              Start vpnserver daemon SoftEther VPN Server
### END INIT INFO

# softether vpnを設置したpath
DAEMON=/usr/local/vpnserver/vpnserver
LOCK=/var/lock/vpnserver

vpn_start() {
    log_daemon_msg "Starting SoftEther VPN Server" "vpnserver"
    $DAEMON start >/dev/null 2>&1
}
 
vpn_stop() {
    log_daemon_msg "Stopping SoftEther VPN Server" "vpnserver"
    $DAEMON stop >/dev/null 2>&1
}

init_br() {
br="br0"
dev="eth0"
wlan="wlan0"

log_daemon_msg "init br0 interface" "vpnserver"
# find the IPs on $dev and the default route
ip4=$(ip addr show dev $dev | sed -e "s/ \+/ /g" -e "s/^ //g" | grep "^inet " | cut -d ' ' -f 2)
ip6=$(ip addr show dev $dev | sed -e "s/ \+/ /g" -e "s/^ //g" | grep "^inet6 " | cut -d ' ' -f 2)
rt=$(ip route show | sed -e "s/ \+/ /g" -e "s/^ //g" | grep ^default | grep " dev $dev")

if [ -z "$ip4" -a -z "$ip6" ]
then
		log_warning_msg " Cannot find either IPv4 or IPv6 IP on eth0." "vpnserver"
        exit 1
fi

#echo "Adding the $br bridge..."
ip link add $br type bridge || exit 1

for ip in $ip4
do
        #echo "Adding IPv4 IP $ip to the $br bridge..."
        ip -4 addr add $ip dev $br || exit 1
done

for ip in $ip6
do
        #echo "Adding IPv6 IP $ip to the $br bridge..."
        ip -6 addr add $ip dev $br || exit 1
done

#echo "Bringing the $br bridge UP..."
ip link set dev $br up || exit 1

#echo "Adding $dev to the $br bridge..."
ip link set $dev master $br || exit 1

for ip in $ip4
do
        #echo "Deleting IPv4 IP $ip from $dev..."
        ip -4 addr del $ip dev $dev
done

for ip in $ip6
do
        #echo "Deleting IPv6 IP $ip from $dev..."
        ip -6 addr del $ip dev $dev
done

if [ ! -z "$rt" ]
then
        rt=$(echo " $rt " | sed "s/ dev $dev / dev $br /g")
        #echo "Adding default gateway: $rt..."
        ip route add $rt || ip route replace $rt
fi
tap=`/sbin/ifconfig -a| awk '$1 ~ /^tap/ {print $1}'`
ip link set $tap master $br || exit 1
}
# tun/tapモジュールのロード
sudo modprobe tun

. /lib/lsb/init-functions
if [ ! -x $DAEMON ]
then
		log_warning_msg " Cannot find "$DAEMON" folder." "vpnserver"
		exit 1
fi

case "$1" in
start)
sleep 3
vpn_start
touch $LOCK
sleep 3
# ブリッジが無いときは作る
br=`/sbin/ifconfig -a| awk '$1 ~ /^br0/ {print $1}'`
if [ -z "$br" ]
then
	init_br
fi
;;

stop)
vpn_stop
rm $LOCK
sleep 2
;;

restart)
vpn_stop
sleep 2
vpn_start
sleep 5
;;

status)
    if [ -e $LOCK ]
    then
        echo "vpnserver is running."
    else
        echo "vpnserver is not running."
    fi
;;
*)

echo "Usage: $0 {start|stop|restart|status}"
exit 1
esac
exit 0
```

# 起動スクリプトの登録
スクリプトを作成したら、登録する。

`$ sudo chkconfig --add /etc/init.d/vpnserver`

そして再起動

`$ reboot`

正常に起動していることを確認。

`$ systemctl status vpnserver.service`

エラーが無ければOK

# おわりに
早足で駆けたが、一応はこんなところ。

あとはルータのポートを開放するなりで外部からもVPN接続できるようになる。




### 参考サイト:
* [http://xn--u9j0md1592aqmt715c.net/raspberry-pi2-vpnserver-part1/](http://xn--u9j0md1592aqmt715c.net/raspberry-pi2-vpnserver-part1/)
* [http://qiita.com/neronplex/items/84162ec1de520bb75a11](http://qiita.com/neronplex/items/84162ec1de520bb75a11)
* [https://discourse.osmc.tv/t/osmc-alpha-4-nfs-root-and-hostapd-in-bridge-mode/1560](https://discourse.osmc.tv/t/osmc-alpha-4-nfs-root-and-hostapd-in-bridge-mode/1560)