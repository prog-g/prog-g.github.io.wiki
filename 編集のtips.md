[Web サイトを作った](https://prog-g.github.io/2018/03/30/Web%E3%82%B5%E3%82%A4%E3%83%88%E3%82%92%E4%BD%9C%E3%81%A3%E3%81%9F.html) や [Jekyll のドキュメント](https://jekyllrb.com/docs) には書いてないことを紹介しています。

## タイトルを上書きする

ページのタイトルはファイル名で決まりますが、これには勝手に [capitalize](https://shopify.github.io/liquid/filters/capitalize/) がかかるようで、最初に出現する英単語の先頭は大文字になってしまいます。
例えば _2018-04-12-第1回LT.md_ の場合、タイトルは「第1回lT」となり実際の url ともずれが生じます。
このような場合は、明示的に `title` 変数を宣言してタイトルを上書きしてしまいましょう。

```md
---
layout: post
title: 第1回LT
tag: [LT]
---
```

## ページ内リンク

できた HTML を確認すると分かりますが、各見出しには勝手に `id` 属性がつくので、これを url に指定するとページ内リンクが張れます。

```markdown
# 見出し

[見出し に移動する](#見出し)
```

## 脚注をつける

Jekyll は [kramdown](https://kramdown.gettalong.org) を使うので注釈が書けます。

```markdown
こんな感じで脚注をつけられる。[^1]

[^1]: 注釈内容を書く。脚注とは番号で対応している。
```

## 画像をいれる

<https://jekyllrb.com/docs/posts/#including-images-and-resources>

_assets/_ 以下に分かりやすい名前で配置しましょう。
普通 Markdown で画像をいれる場合は

```markdown
![新歓のチラシ](/assets/2018/新歓のチラシ.png)
```

のようにしますが、 **必ず** 以下のように書いてください。

```markdown
![新歓のチラシ]({{ "/assets/2018/新歓のチラシ.png" | relative_url }})
```

- リソースが外部のサーバーにある場合は普通の書き方で ok です

```markdown
![example](http://example.com/example.jpg)
```

- サイズは 1MB 以下が望ましい
- 人が写っている場合は、許可をとるなりモザイクをかけるなりしてください

## Google スライドを埋め込む

16:9 でスライドを作り、[このページ](https://support.google.com/docs/answer/183965?hl=ja) を見ながら埋め込み用のコードを取得して貼り付けます。

- サイズは 640 x 390 にしてください
  - [関連するコメント](https://github.com/prog-g/prog-g.github.io/pull/55#discussion_r287200373)
- `slide` クラスを付与した `div` 要素で包んでください

```html
<div class="slide">
  <iframe ... width="640" height="390" ...></iframe>
</div>
```

- スライドについてのちょっとした [バグ](https://github.com/prog-g/prog-g.github.io/issues/7)

## 数式をいれる

LaTeX の記法で数式が書けます。

```latex
$$ a^2 + b^2 = c^2 $$
```
