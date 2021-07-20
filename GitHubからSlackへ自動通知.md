### できること
issue, prなどの操作があった時、自動的にSlackにメッセージが飛ぶようにする

## 手順、やりかた

1. slackとgithubをアプリ連携させる（実行済み）
2. githubコマンドで、サインインする

`/github signin`

3. githubコマンドで、対象リポジトリを登録する

`/github subscribe RikiishiSuzunosuke/AIspeaker_yosie`

4. デフォルトだけでなく、全項目を通知させるには、もう一回コマンド

`/github subscribe RikiishiSuzunosuke/AIspeaker_yosie reviews,comments,branches,commits:*`


## リンク、情報源
[slackとgithubの連携](https://qiita.com/unsoluble_sugar/items/e42ac352400598a24915)

#github #slack