[:us:](https://github.com/ryotako/igor-GraphBoard/blob/master/README.md) :jp:
# igor-GraphBoard
GraphBoard.ipfはIgor Proの新しいグラフ選択インターフェイスです．

![screenshots](https://github.com/ryotako/igor-GraphBoard/blob/master/screenshots.png)

# 機能

- シンプルなインターフェイス
- 正規表現による検索機能
- 拡張可能なポップアップメニュー

# インストール

GraphBoard.ipfファイルをあなたの`Igor Procedures`フォルダまたは`User Procedures`フォルダに配置してください．
`User Procedures`フォルダを利用する場合は，Igor Proのプロシージャウィンドウに`#include "GraphBoard"`と書く必要があります．

GraphBoardは`Misc`メニュー(日本語版では`その他`メニュー)から利用可能です．

グラフ選択は頻繁に行う操作なので，以下のようにショートカットを設定することをおすすめします．
（割り当てるキーについては，好きな数字をお選びください）

```igorpro
Menu "Misc"
  "Graph Board/3", /Q, CreateGraphBoard()
End
```

# ポップアップメニューの項目を追加するには？

Wikiを準備中です．
