[Webサイトを作った](https://prog-g.github.io/2018/03/30/Web%E3%82%B5%E3%82%A4%E3%83%88%E3%82%92%E4%BD%9C%E3%81%A3%E3%81%9F.html) には書いてないことを紹介していきます  
編集歓迎！


## ページ内リンク
できたHTMLを確認すると分かりますが、各見出しには勝手にid属性がつくので、これをurlに指定するとページ内リンクを張れます
```markdown
# 見出し
[見出し に移動する](#見出し)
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
[このページ](https://support.google.com/docs/answer/37579) を見ながら埋め込み用のコードを取得して、そのままMarkdownに貼るだけです  
- サイズは 中
- スライドについてのちょっとした [バグ](https://github.com/prog-g/prog-g.github.io/issues/7)


## 数式をいれる
LaTeXの記法で数式が書けます
```latex
$$a^2 + b^2 = c^2$$
```
