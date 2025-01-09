## rfriends3 for RaspebrryPiの使用方法（OSイメージ編）
  
  
## ０．準備   

### 動作確認機種

・Raspberry Pi 
・Raspberry Pi 2
・Raspberry Pi 3 Model B
・Raspberry Pi Zero W/Zero 2W

### Network環境  
  
１）WAN,LAN  
当然ですが、常時外部ネットワークにつながる環境が必要です。ルータ、DHCP等、わかりやすく言えばスマホがWiFi接続できる環境  
  
２）PC  
WindowsPCまたはLinuxPCが必要です。Macでも可能だと思います。Androidでもできないかと試してみましたが、microSDへの書き込みが無理でした。  
稼働後は大丈夫ですが。以下は主にwindowsPCでの操作を記述しています。   
   
### Raspberry pi 一式  
  
・Raspberry Pi 3 Model B または Raspberry Pi Zero W/Zero 2W  
・5V/2.5A ACアダプタ （Zeroの場合は2A）  
注意：低アンペアのアダプタでも動作しますが不安定になる可能性があります。  
・LANケーブル（有線接続の場合）  
・microSDカード Class10 UHS-I（8GB以上、できれば32GB,64GB,128GB）  
・microSDリーダ  
  
必要に応じて  
  
・Raspberry Pi ケース  
・ヒートシンク  
  
### SDカード用ツール  
  
１）SDメモリーカードフォーマッター  
  
SDメモリカードをフォーマットします。  
https://www.sdcard.org/ja/downloads-2/formatter-2/  
  
２）Win32DiskImager  
  
イメージをSDメモリカードに書き込みます。  
https://ja.osdn.net/projects/sfnet_win32diskimager/releases/  
  
### ssh,smb,ftpクライアント  
  
WindowsPC環境では、sshはteraterm、smbはPCのエクスプローラ、ftpはfilezilla がおすすめ。  
LinuxPC環境では標準ツールが使えます。  
Android環境では、sshはConnectBot(Kenny Root)、smbはファイルマネージャ＋(flashlihgt+clock)、ftpはFtpCafe(Droidware UK) がおすすめ。  
他の環境の方は、ssh,smb,ftpで検索してください。  
  
### １．rfriends3のシステムイメージをダウンロードする。   

イメージはraspios(Raspios GNU/Linux 11 bullseye lite)上にrfriends3をインストールし各種設定を行ったものです。

下記のリンクを右クリックして「名前をつけてリンク先を保存する」。   
「安全でないダウンロードがブロックされました」と表示されたら「保存」をクリックする。（約1.3GB）  
  
http://rfbuddy.s296.xrea.com/storage/rfriends3_1.1.2-a06_raspios_bullseye_lighttpd_20241105.zip
http://rfbuddy.s296.xrea.com/storage/wpa_supplicant.conf
  
### ２．イメージをmicroSDに書く。
  
zipファイルを解凍しimgファイルを抽出する。（約8GB）  
Win32DiskImagerを使って、imgファイルをmicroSDに書く。
  
### ３．wifiアクセス情報を追加する。
  
有線LAN接続の場合、この設定は不要です。

wpa_supplicant.confに自環境に合わせてssid,passwdを設定し、microSDに追加する。  
  
```
ctrl_interface=/var/run/wpa_supplicant Group=netdev  
update_config=1  
country=JP  
network={  
ssid="SSID"  
psk="password"  
}
```
（参考）パスワードの暗号化
```
　$ wpa_passphrase "SSID" "password"
```  
  
### ４．RaspberryPiにmicroSDをセットし起動する。  
  
注意：一度起動すると、wpa_supplicant.conf は　/etc/wpa_supplicantディレクトリに移動し、boot領域からは削除されます。  
設定を間違った場合などで再設定する場合は、wpa_supplicant.conf を再度、boot領域にコピーしてください。  
  
### ５．rfriedns3にアクセスする。  
  
Webサーバ（lighttpd）が自動で起動しているので、任意ブラウザでアクセスする。  
http://rfriends3:8000  
  
又はPC等を使用してIPアドレスを調べてアクセスする。  
RaspberrypiはDHCPで動作しています。IPアドレスの確認方法は、下記のようなIP scanner ソフトを使うと便利です。  
android, iPhoneでは、”Fing(無料版)”というアプリがお勧めです。  
  
Advanced IP Scanner  
http://www.advanced-ip-scanner.com  
  
スキャン結果より、RFRIENDS3 のものを探してください。(ラズベリーアイコンが表示されているもの)
```
RFRIENDS3 192.168.1.*** Raspberry Pi Foundation B8:27:EB:**:**:**
```
こんな感じで見つかると思います。
  
### ６．microSDの領域拡張を行う。  
  
提供イメージは領域が縮小されているため、microSD全体を使用するように領域を拡張する必要があります。  
  
メニューより管理-メンテナンス-ラズパイ専用-領域拡張で、microSDの領域拡張を行います。  
一旦再起動します。  
再起動後は領域拡張を行うのでmicroSDのサイズによっては時間がかかります。緑のランプが点滅から点灯になるのを待ってください。  
  
注意：この操作をしないと大容量のmicroSDを使用していても4GB弱しか認識されません。  
再起動後、領域が拡張されたことを確認してください。
```
$ df -h
```
  
### ７．rfriends3を最新にする。  
  
ヘルプ - システム更新でfriends3を最新にする。  
  
以上


