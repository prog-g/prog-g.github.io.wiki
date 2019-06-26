## Linux or WSL

Ubnutu18.04 を想定しています。
Windows の人は [WSL を入れて](https://prog-g.github.io/2018/05/06/n%E5%88%86%E3%81%A7%E3%81%A7%E3%81%8D%E3%82%8BWSL%E5%B0%8E%E5%85%A5.html) ください。

`apt` で入るものは古いので、 [nvm](https://github.com/creationix/nvm) を利用します。
URL は [nvm の README](https://github.com/creationix/nvm#install-script) のものを指定してください。
大体は以下のような感じです。

```sh
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
source .bashrc
nvm install --lts
```

どうしても `apt` で入れたい場合は [リポジトリを追加](https://nodejs.org/ja/download/package-manager/#debian-and-ubuntu-based-linux-distributions-debian-ubuntu-linux) するといいでしょう。
[n](https://github.com/tj/n) で入れてもいいと思います。

## macOS

Homebrew で入ります。

```sh
brew update
brew install node
```

複数のバージョンを入れたい場合は [nodebrew](https://github.com/hokaccha/nodebrew) を使うといいでしょう。
