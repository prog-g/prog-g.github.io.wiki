[Webサイトを作った](https://prog-g.github.io/2018/03/30/Web%E3%82%B5%E3%82%A4%E3%83%88%E3%82%92%E4%BD%9C%E3%81%A3%E3%81%9F.html) や [Jekyllのドキュメント](https://jekyllrb.com/docs) には書いてないことを紹介しています


## タイトルを上書きする
ページのタイトルはファイル名で決まりますが、これには勝手に [capitalize](https://shopify.github.io/liquid/filters/capitalize/) がかかるようで、最初に出現する英単語の先頭が大文字になってしまいます  
例えば *2018-04-12-第1回LT.md* の場合、タイトルは 「第1回lT」 となり実際のurlともずれが生じています  
このような場合は、明示的に `title` 変数を宣言してタイトルを上書きしてしまいましょう
```md
---
layout: post
title: 第1回LT
tag: [ LT ]
---
```


## ページ内リンク
できたHTMLを確認すると分かりますが、各見出しには勝手にid属性がつくので、これをurlに指定するとページ内リンクが張れます
```markdown
# 見出し
[見出し に移動する](#見出し)
```


## 脚注をつける
Jekyllは [kramdown](https://kramdown.gettalong.org) を使うので注釈が書けます
```markdown
こんな感じで脚注をつけられる。[^1]

[^1]: 注釈内容を書く。脚注とは番号で対応している。
```


## 画像をいれる
<https://jekyllrb.com/docs/posts/#including-images-and-resources>

*assets/* 以下に分かりやすい名前で配置しましょう  
普通Markdownで画像をいれる場合は
```markdown
![新歓のチラシ](/assets/2018/新歓のチラシ.png)
```

のようにしますが、 **必ず** 以下のように書きなおしてください
```markdown
![新歓のチラシ]({{ "/assets/2018/新歓のチラシ.png" | relative_url }})
```

- リソースが外部のサーバーにある場合は普通の書き方でokです
```markdown
![example](http://example.com/example.jpg)
```

- サイズは1MB以下が望ましい
- 人が写っている場合は、許可をとるなりモザイクをかけるなりしてください


## Googleスライドを埋め込む
[このページ](https://support.google.com/docs/answer/183965?hl=en) を見ながら埋め込み用のコードを取得して、そのままMarkdownに貼るだけです

- サイズは 小(480x299)
- スライドについてのちょっとした [バグ](https://github.com/prog-g/prog-g.github.io/issues/7)


## 数式をいれる
LaTeXの記法で数式が書けます
```latex
$$ a^2 + b^2 = c^2 $$
```
