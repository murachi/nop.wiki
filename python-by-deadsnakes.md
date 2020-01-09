# deadsnakes PPA を使って Ubuntu に任意バージョンの Python を導入する

Ubuntu 16.04 の鯖に新しめの Python3 を入れたかったので [deadsnakes の PPA](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa) を使って Python3.8 を導入してみました。その手順をメモします。

## PPA (Private Package Archive) を登録する

PPA を登録する為に `software-properties-common` というパッケージを導入する。この手順は 16.04 の鯖には必要だった。`apt-add-repository` というコマンドを使用するのだが、このコマンドは 18.04 のデスクトップには最初から入っていた。おそらく Ubuntu のバージョンというよりは、サーバー用の構成の場合に自分でインストールする必要があるのかもしれない。

```console
$ sudo apt update
$ sudo apt install software-properties-common
```

PPA を登録して再度 update する。

```console
$ sudo apt-add-repository ppa:deadsnakes/ppa
$ sudo apt update
```

## Python をインストール

このあと pip をインストールするのに distutils パッケージが必要になるので、それを一緒にインストールする。以下は Python 3.8 の場合。

```console
$ sudo apt install python3.8 python3.8-distutils
```

使用する場合のコマンドは `python3.8` などとなる。

## pip をインストール

インストールツールをダウンロードし、インストールしたバージョンの Python で実行すれば ok 。

```console
$ wget https://bootstrap.pypa.io/get-pip.py
$ sudo python3.8 get-pip.py
```

使用する場合のコマンドは `pip3.8` などとなる。

```console
$ pip3.8 --version
pip 19.3.1 from /usr/local/lib/python3.8/dist-packages/pip (python 3.8)
$ 
```

## 18.04 の場合

そのままだと `python3.8-distutils` のインストールで `python3-distutils` および `python3-lib2to3` と競合する。

pip のインストールには `python3-distutils` が入っていればそれでも十分、というかそもそも普通に導入していた `pip3` でも十分だったっぽいので、わざわざ `python3.8-distutils` を入れる必要はなかったのかもしれない。が、なんか気持ち悪いので頑張って入れてみた。

```console
$ sudo apt remove python3-distutils python3-lib2to3
$ sudo apt install python3.8-distutils
```

これをやってしまうとデフォルトで入っている Python 3.6 用の distutils が pip 共々消えてなくなり、 `pip3.6` コマンドは動かなくなる。で、 `pip3` コマンドは `pip3.8` コマンドのエイリアスとして機能するようになる。 `python3` が Python 3.6 のままなのでこれはこれでなんか微妙だがとりあえず良しとした。
