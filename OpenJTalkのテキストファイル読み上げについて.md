OpenJTalkの.shファイルに、テキストファイルを設定するとテキストファイルの中身を読み上げてくれる。  
ただし、改行には対応していない。  
```
#!/bin/bash
tempfile=`tempfile
option="-m /usr/share/hts-voice/mei/mei_happy.htsvoice \
-x /var/lib/mecab/dic/open-jtalk/naist-jdic \
-r 1.3 \
-a 0.55 \
-ow $tempfile **text.txt**"

echo "$1" | open_jtalk $option
aplay -q $tempfile
rm $tempfile
```