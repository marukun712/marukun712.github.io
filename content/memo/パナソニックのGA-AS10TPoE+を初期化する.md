PoE+が出せる小さめのスイッチが欲しかったので、パナソニックのGA-AS10TPoE+をヤフオクで落とした。

いざ初期化の方法を調べてみると、IPを確認したり設定するにはZEQUO assist Plusというアプリケーションがいるらしい。

https://panasonic.co.jp/ew/pewnw/product/appli/z_assist.html

しかし、このアプリケーションはWindowsのみ対応であるし、ダウンロード時にいろいろな個人情報を要求されてとても面倒。

どうにかする方法はないものかと公式ページを見ていると、こんな記述を発見
> IPアドレス簡単設定機能  
> Panasonic製ネットワークカメラとスイッチのIPアドレスを一括で設定可能です。 

気になったのでClaudeに聞いてみると、パナソニックのネットワークカメラはEasy IPという独自プロトコルで設定できるらしく、Easy IPはGitHubに解析実装がいくつかあるとのこと。

ググってみたら、仕様まとめのようなものがあった。

https://github.com/dPro-Software/PanasonicEasyIPsetupCore/blob/master/Protocol.rtf

255.255.255.255:10670にUDPパケットをブロードキャストすると自分のIPを教えてくれるらしい。

Claudeに仕様書、送信側MAC、IPアドレスを渡し、ペイロードを書かせた。

socatで投げてみる
```bash
sudo socat -u FILE:pana.bin UDP4-SENDTO:255.255.255.255:10670,broadcast,sourceport=10669,so-bindtodevice=enp4s0
```

帰ってきた！
```bash
sudo tcpdump -ni enp4s0 -X 'udp port 10669 or udp port 10670'
20:00:36.804016 IP 192.168.1.1.10669 > 255.255.255.255.10670: UDP, length 94
省略...
20:00:36.857511 IP 192.168.10.100.10670 > 255.255.255.255.10669: UDP, length 213
省略...
```

あとはアクセスして管理画面でリセットすれば完了