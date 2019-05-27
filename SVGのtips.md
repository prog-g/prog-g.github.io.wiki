[GIMP](http://www.gimp.org) を使った SVG 画像の作り方とその最適化について。

## パスの書き方

_.png_ などの画像ファイルをエンコードして埋め込む方法では、サイズが小さくならないしスケールしない。
サイズの小さい SVG を作るには、図形自体をパスで描く必要がある。
パスは GIMP なら [パスツール](https://docs.gimp.org/ja/gimp-tool-path.html) で書ける。

パスは [パスダイアログ](https://docs.gimp.org/ja/gimp-path-dialog.html) の右クリックで出るメニューにある「パスをエクスポート」で、レイヤー毎に SVG として出力できる。

## 色をつける

出力された SVG にはパスの情報しかないため、画像としては黒い線だけになっている。
この SVG をテキストエディタで開き、 `fill="none" stroke="black"` を例えば `fill="red"` のように書き換えると、パスを赤で塗りつぶせる。

各 SVG は、 `<path ... />` の部分を別の SVG の末尾に追記することで合成できる。
パーツごとに色を変えたい場合は、そのパーツをあらかじめ別のレイヤーで描いて別の SVG として出力し、色を指定してから合成すればよい。

## SVG の最適化

GIMP が出力する SVG は無駄が多いため、 [svgo](https://github.com/svg/svgo) でサイズを小さくする。

```sh
svgo test.svg -o test.min.svg
```

で _test.svg_ を最適化した _test.min.svg_ が得られる。

## 最適化された SVG を編集する

svgo で最適化した後の SVG は人間には読めないが、エクスポートと同様に「パスをインポート」すれば GIMP 上で編集できる。

## 小ネタ

- 座標の小数点以下を四捨五入して整数にすると、かなりサイズを小さくできる
- [選択範囲をパスに](https://docs.gimp.org/ja/gimp-selection-to-path.html) を使うとある程度簡単に画像からパスが得られる
