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

### 依存関係ツリーが破壊される場合

何がきっかけかわからないが `apt upgrade` やその他の apt コマンドが失敗するようになった。

```console
murachi@maha:~/github/static-cms/proto/cpp$ sudo apt upgrade
パッケージリストを読み込んでいます... 完了
依存関係ツリーを作成しています                
状態情報を読み取っています... 完了
これらを直すためには 'apt --fix-broken install' を実行する必要があるかもしれません。
以下のパッケージには満たせない依存関係があります:
 libglib2.0-dev : 依存: libglib2.0-dev-bin (= 2.56.4-0ubuntu0.18.04.6)
E: 未解決の依存関係です。'apt --fix-broken install' を実行してみてください (または解法を明示してください)。
murachi@maha:~/github/static-cms/proto/cpp$ 
```

メッセージの指示通り `apt --fix-broken install` を試してみるが、どうやら `python3-lib2to3` および `python3-distutils` に依存するらしい。これらは python3.8 インストールを強行するために消してしまっている。

```console
murachi@maha:~/github/static-cms/proto/cpp$ sudo apt --fix-broken install
パッケージリストを読み込んでいます... 完了
依存関係ツリーを作成しています                
状態情報を読み取っています... 完了
依存関係を解決しています ... 完了
以下のパッケージが自動でインストールされましたが、もう必要とされていません:
  efibootmgr gconf2 ghc gir1.2-geocodeglib-1.0 libappindicator1 libbsd-dev libc-ares2 libegl1-mesa libffi-dev libfwup1
  libghc-text-dev libgmp-dev libgmpxx4ldbl libhttp-parser2.7.1 libindicator7 libllvm8 libncurses5-dev libpython3-dev
  libpython3.6-dev libtinfo-dev nodejs-doc python-pip-whl python3-wheel python3.6-dev ubuntu-web-launchers
これを削除するには 'sudo apt autoremove' を利用してください。
以下の追加パッケージがインストールされます:
  python3-distutils python3-lib2to3
以下のパッケージが新たにインストールされます:
  python3-distutils python3-lib2to3
アップグレード: 0 個、新規インストール: 2 個、削除: 0 個、保留: 84 個。
24 個のパッケージが完全にインストールまたは削除されていません。
222 kB 中 0 B のアーカイブを取得する必要があります。
この操作後に追加で 3,143 kB のディスク容量が消費されます。
続行しますか? [Y/n] Y
(データベースを読み込んでいます ... 現在 247466 個のファイルとディレクトリがインストールされています。)
.../python3-lib2to3_3.6.9-1~18.04_all.deb を展開する準備をしています ...
python3-lib2to3 (3.6.9-1~18.04) を展開しています...
dpkg: アーカイブ /var/cache/apt/archives/python3-lib2to3_3.6.9-1~18.04_all.deb の処理中にエラーが発生しました (--unpack):
 '/usr/lib/python3.8/lib2to3/Grammar.txt' を上書きしようとしています。これはパッケージ python3.8-lib2to3 3.8.0-1+bionic2 にも存在します
.../python3-distutils_3.6.9-1~18.04_all.deb を展開する準備をしています ...
python3-distutils (3.6.9-1~18.04) を展開しています...
dpkg: アーカイブ /var/cache/apt/archives/python3-distutils_3.6.9-1~18.04_all.deb の処理中にエラーが発生しました (--unpack):
 '/usr/lib/python3.8/distutils/README' を上書きしようとしています。これはパッケージ python3.8-distutils 3.8.0-1+bionic2 にも存在します
処理中にエラーが発生しました:
 /var/cache/apt/archives/python3-lib2to3_3.6.9-1~18.04_all.deb
 /var/cache/apt/archives/python3-distutils_3.6.9-1~18.04_all.deb
E: Sub-process /usr/bin/dpkg returned an error code (1)
murachi@maha:~/github/static-cms/proto/cpp$ 
```

同様の問題にぶち当たっている人のやり取りを見つけた。

- [Python 3.8 conflicts with 3.6 on ubuntu 18:04 - deadsnakes/issues #98](https://github.com/deadsnakes/issues/issues/98)

この中では Python3.8 の再インストールまでやって問題が解決しているようだが、手元の環境では以下のコマンド実行までで解決できた。

```console
murachi@maha:~/github/static-cms/proto/cpp$ sudo dpkg --install --force-depends /var/cache/apt/archives/python3-lib2to3_3.6.9-1~18.04_all.deb
murachi@maha:~/github/static-cms/proto/cpp$ sudo dpkg --install --force-depends /var/cache/apt/archives/python3-distutils_3.6.9-1~18.04_all.deb
murachi@maha:~/github/static-cms/proto/cpp$ sudo apt upgrade
```

## pip でパッケージインストール時に `Python.h` が見つからないというエラーを返す場合

PostgreSQL 使いたくて `psycopg2` インストールしようとしたときに再現。

```console
$ sudo pip3.8 install psycopg2
WARNING: The directory '/home/murachi/.cache/pip/http' or its parent directory is not owned by the current user and the cache has been disabled. Please check the permissions and owner of that directory. If executing pip with sudo, you may want sudo's -H flag.
WARNING: The directory '/home/murachi/.cache/pip' or its parent directory is not owned by the current user and caching wheels has been disabled. check the permissions and owner of that directory. If executing pip with sudo, you may want sudo's -H flag.
Collecting psycopg2
  Downloading https://files.pythonhosted.org/packages/84/d7/6a93c99b5ba4d4d22daa3928b983cec66df4536ca50b22ce5dcac65e4e71/psycopg2-2.8.4.tar.gz (377kB)
     |████████████████████████████████| 378kB 1.8MB/s 
Building wheels for collected packages: psycopg2
  Building wheel for psycopg2 (setup.py) ... error
  ERROR: Command errored out with exit status 1:
   command: /usr/bin/python3.8 -u -c 'import sys, setuptools, tokenize; sys.argv[0] = '"'"'/tmp/pip-install-bphqbk0a/psycopg2/setup.py'"'"'; __file__='"'"'/tmp/pip-install-bphqbk0a/psycopg2/setup.py'"'"';f=getattr(tokenize, '"'"'open'"'"', open)(__file__);code=f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' bdist_wheel -d /tmp/pip-wheel-iysnv964 --python-tag cp38
       cwd: /tmp/pip-install-bphqbk0a/psycopg2/
  Complete output (40 lines):
  running bdist_wheel
  running build
  running build_py
  creating build
  creating build/lib.linux-x86_64-3.8
  creating build/lib.linux-x86_64-3.8/psycopg2
  copying lib/_ipaddress.py -> build/lib.linux-x86_64-3.8/psycopg2
  copying lib/_json.py -> build/lib.linux-x86_64-3.8/psycopg2
  copying lib/extras.py -> build/lib.linux-x86_64-3.8/psycopg2
  copying lib/_range.py -> build/lib.linux-x86_64-3.8/psycopg2
  copying lib/compat.py -> build/lib.linux-x86_64-3.8/psycopg2
  copying lib/_lru_cache.py -> build/lib.linux-x86_64-3.8/psycopg2
  copying lib/__init__.py -> build/lib.linux-x86_64-3.8/psycopg2
  copying lib/errorcodes.py -> build/lib.linux-x86_64-3.8/psycopg2
  copying lib/tz.py -> build/lib.linux-x86_64-3.8/psycopg2
  copying lib/errors.py -> build/lib.linux-x86_64-3.8/psycopg2
  copying lib/pool.py -> build/lib.linux-x86_64-3.8/psycopg2
  copying lib/extensions.py -> build/lib.linux-x86_64-3.8/psycopg2
  copying lib/sql.py -> build/lib.linux-x86_64-3.8/psycopg2
  running build_ext
  building 'psycopg2._psycopg' extension
  creating build/temp.linux-x86_64-3.8
  creating build/temp.linux-x86_64-3.8/psycopg
  x86_64-linux-gnu-gcc -pthread -Wno-unused-result -Wsign-compare -DNDEBUG -g -fwrapv -O2 -Wall -g -fstack-protector-strong -Wformat -Werror=format-security -g -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2 -fPIC -DPSYCOPG_VERSION=2.8.4 (dt dec pq3 ext lo64) -DPG_VERSION_NUM=100010 -DHAVE_LO64=1 -I/usr/include/python3.8 -I. -I/usr/include/postgresql -I/usr/include/postgresql/10/server -c psycopg/psycopgmodule.c -o build/temp.linux-x86_64-3.8/psycopg/psycopgmodule.o -Wdeclaration-after-statement
  In file included from psycopg/psycopgmodule.c:27:0:
  ./psycopg/psycopg.h:34:10: fatal error: Python.h: そのようなファイルやディレクトリはありません
   #include <Python.h>
            ^~~~~~~~~~
  compilation terminated.
  
  It appears you are missing some prerequisite to build the package from source.
  
  You may install a binary package by installing 'psycopg2-binary' from PyPI.
  If you want to install psycopg2 from source, please install the packages
  required for the build and try again.
  
  For further information please check the 'doc/src/install.rst' file (also at
  <http://initd.org/psycopg/docs/install.html>).
  
  error: command 'x86_64-linux-gnu-gcc' failed with exit status 1
  ----------------------------------------
  ERROR: Failed building wheel for psycopg2
  Running setup.py clean for psycopg2
Failed to build psycopg2
Installing collected packages: psycopg2
    Running setup.py install for psycopg2 ... error
    ERROR: Command errored out with exit status 1:
     command: /usr/bin/python3.8 -u -c 'import sys, setuptools, tokenize; sys.argv[0] = '"'"'/tmp/pip-install-bphqbk0a/psycopg2/setup.py'"'"'; __file__='"'"'/tmp/pip-install-bphqbk0a/psycopg2/setup.py'"'"';f=getattr(tokenize, '"'"'open'"'"', open)(__file__);code=f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' install --record /tmp/pip-record-g65k6l0h/install-record.txt --single-version-externally-managed --compile
         cwd: /tmp/pip-install-bphqbk0a/psycopg2/
    Complete output (40 lines):
    running install
    running build
    running build_py
    creating build
    creating build/lib.linux-x86_64-3.8
    creating build/lib.linux-x86_64-3.8/psycopg2
    copying lib/_ipaddress.py -> build/lib.linux-x86_64-3.8/psycopg2
    copying lib/_json.py -> build/lib.linux-x86_64-3.8/psycopg2
    copying lib/extras.py -> build/lib.linux-x86_64-3.8/psycopg2
    copying lib/_range.py -> build/lib.linux-x86_64-3.8/psycopg2
    copying lib/compat.py -> build/lib.linux-x86_64-3.8/psycopg2
    copying lib/_lru_cache.py -> build/lib.linux-x86_64-3.8/psycopg2
    copying lib/__init__.py -> build/lib.linux-x86_64-3.8/psycopg2
    copying lib/errorcodes.py -> build/lib.linux-x86_64-3.8/psycopg2
    copying lib/tz.py -> build/lib.linux-x86_64-3.8/psycopg2
    copying lib/errors.py -> build/lib.linux-x86_64-3.8/psycopg2
    copying lib/pool.py -> build/lib.linux-x86_64-3.8/psycopg2
    copying lib/extensions.py -> build/lib.linux-x86_64-3.8/psycopg2
    copying lib/sql.py -> build/lib.linux-x86_64-3.8/psycopg2
    running build_ext
    building 'psycopg2._psycopg' extension
    creating build/temp.linux-x86_64-3.8
    creating build/temp.linux-x86_64-3.8/psycopg
    x86_64-linux-gnu-gcc -pthread -Wno-unused-result -Wsign-compare -DNDEBUG -g -fwrapv -O2 -Wall -g -fstack-protector-strong -Wformat -Werror=format-security -g -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2 -fPIC -DPSYCOPG_VERSION=2.8.4 (dt dec pq3 ext lo64) -DPG_VERSION_NUM=100010 -DHAVE_LO64=1 -I/usr/include/python3.8 -I. -I/usr/include/postgresql -I/usr/include/postgresql/10/server -c psycopg/psycopgmodule.c -o build/temp.linux-x86_64-3.8/psycopg/psycopgmodule.o -Wdeclaration-after-statement
    In file included from psycopg/psycopgmodule.c:27:0:
    ./psycopg/psycopg.h:34:10: fatal error: Python.h: そのようなファイルやディレクトリはありません
     #include <Python.h>
              ^~~~~~~~~~
    compilation terminated.
    
    It appears you are missing some prerequisite to build the package from source.
    
    You may install a binary package by installing 'psycopg2-binary' from PyPI.
    If you want to install psycopg2 from source, please install the packages
    required for the build and try again.
    
    For further information please check the 'doc/src/install.rst' file (also at
    <http://initd.org/psycopg/docs/install.html>).
    
    error: command 'x86_64-linux-gnu-gcc' failed with exit status 1
    ----------------------------------------
ERROR: Command errored out with exit status 1: /usr/bin/python3.8 -u -c 'import sys, setuptools, tokenize; sys.argv[0] = '"'"'/tmp/pip-install-bphqbk0a/psycopg2/setup.py'"'"'; __file__='"'"'/tmp/pip-install-bphqbk0a/psycopg2/setup.py'"'"';f=getattr(tokenize, '"'"'open'"'"', open)(__file__);code=f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' install --record /tmp/pip-record-g65k6l0h/install-record.txt --single-version-externally-managed --compile Check the logs for full command output.
$ 
```

`Python.h` 自体は C から Python を呼び出す際に使用するヘッダーファイルで、これを使用するには `python3-dev` をインストールしておく必要がある。 deadsnakes PPA であれば `python3.8-dev` というのもあるようなので、これをインストールすることで解決した。

```console
$ sudo apt install python3.8-dev
$ sudo pip3.8 install psycopg2
```

ちなみに `psycopg2` の場合は `sudo apt install postgresql-server-dev-10` も必要でした…。
