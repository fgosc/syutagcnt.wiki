# 新フリクエと新アイテム追加フロー
## 変更が必要なファイル
* item.csv
* freequest.csv
***
# item.csv

item.py は単純に短縮名称と正式名称、使われそうな他の短縮名称をいれればよい

# freequest.csv

* クエストの順番は絆ポイント昇順で並べる
* クエストのドロップ内容は fgosccalc で戦利品スクショから作成すると間違いが無い  
img2str.py でローカルのスクショ、calctweet.py でTwitterに投稿されたスクショからドロップ情報がとれるのでコピペして利用すること

`$ python img2str.py -d スクショファイル名`  
`$ python calctweet.py -d tweet_url`
