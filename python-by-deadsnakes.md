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
