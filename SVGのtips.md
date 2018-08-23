[GIMP](http://www.gimp.org) を使ったSVG画像の作り方とその最適化について

## パスの書き方
*.png* などの画像ファイルをエンコードして埋め込む方法では、サイズが小さくならないしスケールしない。
サイズの小さいSVGを作るには、図形自体をパスで描く必要がある。
パスはGIMPなら [パスツール](https://docs.gimp.org/ja/gimp-tool-path.html) で書ける。

パスは [パスダイアログ](https://docs.gimp.org/ja/gimp-path-dialog.html) の右クリックで出るメニューにある「パスをエクスポート」で、レイヤー毎にSVGとして出力できる。


## 色をつける
出力されたSVGにはパスの情報しかないため、画像としては黒い線だけになっている。
このSVGをテキストエディタで開き、 `fill="none" stroke="black"` を例えば `fill="red"` のように書き換えると、パスを赤で塗りつぶせる。

各SVGは、 `<path ... />` の部分を別のSVGの末尾に追記することで合成できる。
パーツごとに色を変えたい場合は、そのパーツをあらかじめ別のレイヤーで描いて別のSVGとして出力し、色を指定してから合成すればよい。


## SVGの最適化
GIMPが出力するSVGは無駄が多いため、 [svgo](https://github.com/svg/svgo) でサイズを小さくする。
```
svgo test.svg -o test.min.svg
```
で *test.svg* を最適化した *test.min.svg* が得られる。


## 最適化されたSVGを編集する
svgoで最適化した後のSVGは人間には読めないが、エクスポートと同様に「パスをインポート」すればGIMP上で編集できる。


## 小ネタ
- 座標の小数点以下を四捨五入して整数にすると、かなりサイズを小さくできる
- [選択範囲をパスに](https://docs.gimp.org/ja/gimp-selection-to-path.html) を使うとある程度簡単に画像からパスが得られる
