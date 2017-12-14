[:us:](https://github.com/ryotako/igor-GraphBoard/blob/master/README.md) :jp:

[IgorExchange](http://www.igorexchange.com/project/GraphBoard)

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

GraphBoardでは，右クリックで現れるポップアップメニューからグラフを操作できます．このポップアップメニューはユーザーがカスタマイズすることが可能です．

詳細は[wikiの該当ページ](https://github.com/ryotako/igor-GraphBoard/wiki/%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC%E3%82%92%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E3%81%99%E3%82%8B%E3%81%AB%E3%81%AF)を御覧ください．
