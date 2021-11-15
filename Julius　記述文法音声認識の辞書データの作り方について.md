# 辞書データの作り方
検索して出てくる方法とやり方が若干異なるため、今回のやり方の記録を残します。  
1. 読みファイル(.yomi)を作成する
2. 読みファイルを変換して音素ファイル(.dic or .phone)を作成する。この際に問題が発生していた。 
+ 変換に使うyomi2voca.plの使い方がよくわからない  
　→ 検索して出てくるのは、utf-8に変換して行うもの。しかし、最新版のJuliusはutf-8に対応しているので、その動作の必要はなし。  
　　その対処法として出てきたコードが  
　　`presentation.yomi | /home/pi/julius-4.5/gramtools/yomi2voca/yomi2voca.pl > presentation.phone`  
　　と書いてあったが、これも動かない  
　　juliusのGitHubリポジトリのyomi2vocaのフォルダのReadMeに、  
　　`yomi2voca.pl  入力ファイル名  >  出力ファイル名`  
　　と記載されていた。
+ yomi2voca.plの中身が空になってしまっていた。  
　→ 上記と同じくyomi2vocaのフォルダに、yomi2voca.pl.inというものがあったので、それを拝借
3. 辞書ファイルをコピーして語彙ファイル(.voca)を作成  
　→ `cp test.dic test.voca`  
　　語彙ファイルの記述方法は検索して出てくる通り。  
4. 語彙ファイルを参照しながら、構文ファイル(.grammar)を作成  
5. コンパイルして実行
