## rfriends3 for RaspebrryPiの使用方法（OSイメージ編）
  
  
### １．rfriends3のシステムイメージをダウンロードする。   

下記のリンクを右クリックして「名前をつけてリンク先を保存する」。   
「安全でないダウンロードがブロックされました」と表示されたら「保存」をクリックする。（約1.3GB）  
  
http://rfbuddy.s296.xrea.com/storage/rfriends3_1.1.2-a06_raspios_bullseye_lighttpd_20241105.zip
http://rfbuddy.s296.xrea.com/storage/wpa_supplicant.conf
  
### ２．イメージをmicroSDに書く。
  
zipファイルを解凍しimgファイルを抽出する。（約8GB）  
imgファイルをmicroSDに書く。
  
### ３．wifiアクセス情報を追加する。
  
wpa_supplicant.confに自環境に合わせてssid,passwdを設定し、microSDに追加する。  
  
ctrl_interface=/var/run/wpa_supplicant Group=netdev  
update_config=1  
country=JP  
network={  
ssid="SSID"  
psk="password"  
}  
  
### ４．RaspberryPiにmicroSDをセットし起動する。
  
### ５．rfriedns3にアクセスする。  
  
Webサーバ（lighttpd）が自動で起動しているので、任意ブラウザでアクセスする。  
http://rfriends3:8000  
又はPC等を使用してIPアドレスを調べてアクセスする。  
  
### ６．microSDの領域拡張を行う。  
  
管理-メンテナンス-ラズパイ専用-領域拡張で、microSDの領域拡張を行う。  
  
### ７．rfriends3を最新にする。  
  
ヘルプ - システム更新でfriends3を最新にする。  
  
以上


