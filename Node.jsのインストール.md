Ubnutu16.04を想定しています。
Windowsの人は [WSLを入れて](https://prog-g.github.io/2018/05/06/n%E5%88%86%E3%81%A7%E3%81%A7%E3%81%8D%E3%82%8BWSL%E5%B0%8E%E5%85%A5.html) ください。

`apt` で入るものは古いので、 [nvm](https://github.com/creationix/nvm) を利用します。
URLは [README](https://github.com/creationix/nvm#install-script) のものを指定してください。
```sh
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
source .bashrc
nvm install --lts
```

どうしても `apt` で入れたい場合は [リポジトリを追加](https://nodejs.org/ja/download/package-manager/#debian-and-ubuntu-based-linux-distributions-debian-ubuntu-linux) するといいでしょう。
[n](https://github.com/tj/n) で入れてもいいと思います。
