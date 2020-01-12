# PostgreSQL で特定のロールのみをパスワード認証するようにする

Linux ユーザーを作って peer 認証にするとアプリの実装が面倒になりそうな気がしたので、 Linux ユーザーを作らずに ID/password でログインできるようにする方法を調査した。

## ロールを作成

```sql
create role my_app LOGIN CREATEDB PASSWORD 'password...';
```

## 作成したロールから DB を作れるようにする

`pg_hba.conf` ファイルに設定を追加する。以下は Ubuntu 18.04 でサポート対象の PostgreSQL 10.5 を使用する場合。

```console
$ sudo vim /etc/postgresql/10/main/pg_hba.conf 
```

以下の行を追加する。 (`DATABASE` は一旦 `all` にしておく)

```
# TYPE  DATABASE        USER            ADDRESS                 METHOD
local   all             my_app                                  md5
```

PostgreSQL サーバーをリスタート。

```console
$ sudo service postgresql restart
```

## アプリ用の DB を作成

`-W` オプションはもしかしたら不要かも…。

```console
$ createdb -U my_app -W my_app
Password: 
```

## ログイン対象を作成した DB に限定する

```console
$ sudo vim /etc/postgresql/10/main/pg_hba.conf 
```

先程追加した行を、以下のとおりに修正する。

```
# TYPE  DATABASE        USER            ADDRESS                 METHOD
local   my_app          my_app                                  md5
```

再度 PostgreSQL サーバーをリスタート。

```console
$ sudo service postgresql restart
```

## ログイン確認

以下のコマンドでログインできるはず。

```console
$ psql -U my_app
Password: 
```
