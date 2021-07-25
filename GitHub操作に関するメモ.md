# プルリクエストのやり方
1. リポジトリを更新する
### cloneからの場合
`git clone https://github.com/RIkiishiSuzunosuke/AIspeaker_yosie.git`
### 二回目以降の場合
`git pull`

2. ブランチを作る(あるなら作らなくていい)<br>
`git checkout -b ブランチ名`

3. ブランチを移動<br>
`git checkout ブランチ名`

4. 内容を更新
````
git add ファイル名
git commit -m "コメント"
````

5. pushする<br>
`git push origin ブランチ名`

6. githubに移動してリポジトリを確認 create new pullrequestを押す
 + 見当たらない場合は、Pull request → create new pullrequest → ブランチを指定
7. コメントを記入してプルリク送信

【追記】
+ pullが反映されない場合<br>
　→ コミットされていない作業が残ってしまっているため、add, commitの操作をしてから、改めてpullする