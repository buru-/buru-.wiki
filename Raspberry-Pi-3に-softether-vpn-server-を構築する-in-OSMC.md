Raspberry Pi 3を買ったのでVPNサーバーを立ててみた。時のメモ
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

# 起動スクリプトの作成
インストールが終わったら、次は起動スクリプト。
おそらく、ここが一番他とは違うところ。
スクリプト内でipコマンドを使用しているので、インストールしておく
`$ sudo apt-get install iproute`
ついでにスクリプト起動用にchkconfigもインストール。
`$ sudo apt-get install chkconfig`

下記のスクリプトを'/etc/init.d/vpnserver'にviなどで保存する。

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
重要なのは起動スクリプトでブリッジを作ってしまえばこっちもの。
あとはルータのポートを開放するなりで外部からもVPN接続できるようになる。



### 参考にさせていただいたサイト:
* [http://xn--u9j0md1592aqmt715c.net/raspberry-pi2-vpnserver-part1/](http://xn--u9j0md1592aqmt715c.net/raspberry-pi2-vpnserver-part1/)
* [http://qiita.com/neronplex/items/84162ec1de520bb75a11](http://qiita.com/neronplex/items/84162ec1de520bb75a11)
* [https://discourse.osmc.tv/t/osmc-alpha-4-nfs-root-and-hostapd-in-bridge-mode/1560](https://discourse.osmc.tv/t/osmc-alpha-4-nfs-root-and-hostapd-in-bridge-mode/1560)