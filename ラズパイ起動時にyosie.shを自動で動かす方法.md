ラズパイを起動したら、自動でyosie.shを動かしたい。  

シェルスクリプトを自動で動かす方法として、初めに/etc/rc.localに実行シェルを書くという方法を選んだ。  
しかし、フォルダの位置やらパスの書き方やらを試行錯誤しても動くことはなかった。  

可能性としては、  
1.動いているけど、ターミナルが立ち上がらないがために実行が確認できない  
2.そもそも動いてない  
が考えられた。  
  
そこで、次はターミナルを自動起動&シェルスクリプトを自動実行する方法を検討した。  
参考にしたサイトは[こちら](https://qiita.com/tonosamart/items/f59daa481f90c85a8a99) 
手順としては、  
```
cd .config
mkdir autostart
autostart
```  
そして、autostartの中に、yosie_start.desktopというファイルを生成。これに設定を書くと、自動でターミナルが動くらしい。  
中身がこちら↓
```
[Desktop Entry] #デスクトップが立ち上がったら実行、かな？
Exec=lxterminal -e /home/pi/AIspeaker_yosie/yosie.sh　#ターミナルを立ち上げ + 実行したいファイルをフルパスで書く
Type=Application　#ここはこのまま書けばいいらしい
Name=yosie_start　#名前はなんでもいいとのこと
Terminal=true　#ここはこのまま書けばいいらしい
```
これで、ラズパイ起動時にターミナルが自動的に立ち上がって、コマンドが実行されるらしい。  
が、しかし動かなかった。  
原因は、サイトに書いてあったのですぐに分かった。  
実行するシェルスクリプトの最初に、パスを指定して該当フォルダに入る必要があるらしい。  
実行するのは~/AIspeaker_yosie/yosie.shだからcdする必要ないと思っていたけど、書かないと動かないらしい。  
なので、yosie.shをきちんと書き換えた。  
```
#!/bin/bash
python3 scraping.py
./jtalk.sh
```
　↓  
```
#!/bin/bash
cd ~/AIspeaker_yosie
python3 scraping.py
./jtalk.sh
```
書き換えた後に実行したら、無事ターミナルが起動&yosie.shが実行！  

成功かと思ったら、一回スクレイピングの結果を読み上げさせたら勝手にターミナルが閉じてしまった。これでは意味がない。  
設定ファイルを書き換える方法も考えたが、もっと単純に、yosie.shの処理を無限ループさせればいいのでは？と思ったので、早速挑戦。  
while文でscraping.pyとjtalk.shを無限ループさせる。  
```
#!/bin/bash
cd ~/AIspeaker_yosie
python3 scraping.py
./jtalk.sh
```
　↓  
```
#!/bin/bash
cd ~/AIspeaker_yosie
while :
do
  python3 scraping.py
  ./jtalk.sh
done
```
これで自動実行&何度も実行可能になった。