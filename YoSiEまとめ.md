# YoSiE動作確認
起動時、自動実行ファイル（pi/.config/autostartに以下のファイルを自動実行するプログラム）  
・pi/AIspeaker_yosie/yosie.sh（スクレイピング・音声ファイル作成・function.py実行）  
・pi/grammar/julius-g-que.sh（julius moduleモードサーバ立ち上げ）  
・pi/AIspeaker_yosie/cron.py（定時スクレイピングプログラム）  

手動で実行する場合は、juliusサーバ立ち上げ後にyosie.shを起動すること  

実行に必要なデバイス：マイク、スピーカー  
操作に必要なデバイス：キーボード、マウス、モニター  

WindowsからRaspberry Piにアクセスする手段：[WinSCP](https://forest.watch.impress.co.jp/library/software/winscp/)  
※IPアドレスは随時変更されるので、ラズビアンのデスクトップで確認して入力  

Raspberry Piのセットアップは[こちら](https://github.com/RikiishiSuzunosuke/AIspeaker_yosie/wiki/Raspberry-Pi%E3%81%AE%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E6%89%8B%E9%A0%86)

## Raspberry Piにインストールしたもの  
### Pythonライブラリ
・Beautifulsoup4  
・MeCab  
・fastText  
　　インストール手順  
　　$ git clone https://github.com/facebookresearch/fastText.git  
　　$ cd fastText  
　　$ python setup.py install  
・lxml  
・numpy  
・random  
・re  
・requests  
### OSS
・Julius 4.6  
　　追加の細かいものはこちらのページを参照　[ラズパイ4でjulius 4.6をセットアップ](https://qiita.com/en129/items/534781cd3616d87ede78)  
・OpenJtalk  
　　[参考サイト](https://monomonotech.jp/kurage/raspberrypi/raspi_speech_synthesis.html)  


### Juliusの辞書ファイルについて
pi/grammarに保存  
testはテスト用辞書ファイル  
queは実行用辞書ファイル

## 主要ファイルの説明
### AIspeaker_yosie
+ 音声ファイル
+ fastTextフォルダ
+ スクレイピングプログラム
+ スクレイピング結果テキストファイル
+ 各種シェルスクリプト
+ 各種Pythonコード
### grammar
+ 辞書ファイル
+ 辞書ファイル作成時のコンパイル用シェルスクリプト
+ Juliusサーバ立ち上げ用シェルスクリプト
### .config/autostart
+ yosie.sh自動実行ファイル
+ Juliusサーバ自動実行ファイル
+ cron.py自動実行ファイル