10/15(金)
MeCabをWindowsにインストールした際の手順を記します
1.[こちらのサイト](https://self-development.info/mecab%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%97%E3%81%A6python%E3%81%A7%E4%BD%BF%E3%81%86%E3%80%90windows%E3%80%91/)からGitHubに飛んで、64bit版をダウンロード
2.環境変数の設定がよくわからないため、cmd直接パスを指定して、mecabを実行
3.anacondaでpip install ipykernel
4.pip install mecab-python-windowsを実行した際、エラー発生。
解決策として、Microsoft C++ Build Tools - Visual Studioをインストール
5.上記が功を奏したかは不明だが、pip install mecabをanacondaで実行したら、すんなり動いた
6．サンプルコードは無事動いた
`import MeCab
 
mecab = MeCab.Tagger()
target_str = "DOS窓では、基本的には日本語がアウトです"
print(mecab.parse(target_str))`