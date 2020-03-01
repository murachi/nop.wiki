# DB 上での時間計算

ユーザーの時間制限付きログインセッションを実装するために DB 上で以下の機能を使用したい (これらがあれば DB 上でテーブル結合して時間計算ができ、セッションの有効判定が可能になる) (memcached とか使えとか言われるとぐうの音も出ないですが)。

- 時刻に時間 (分単位) を加算または減算する
- 時刻同士を比較する

## PostgreSQL

素直に `interval` 型を使いたいところですが、これを見越して ORM 使うと他の DBMS との兼ね合いで却って実装がごちゃごちゃになるので却下します…(´・_・`)

> ※ SQLalchemy の [`sqlalchemy.types.Interval` 型](https://docs.sqlalchemy.org/en/13/core/type_basics.html#sqlalchemy.types.Interval)を使うと、他の DBMS では epoch 基準の timestamp として扱われ、何も考えずに足し算したりすると予想とはかけ離れた結果になってしまうことがあるのです…(´；ω；｀)

PostgreSQL の場合、 `interval '15 minutes'` のように書けば interval 型を表現できて、これをそのまま timestamp に対して加算・減算が出来るのですが、整数値から interval 型に変換する関数は提供されていないようです ('A\`)=3 。そこで、

1. 時刻同士の差を取り (これは普通に引き算 `-` で可能)、
1. 得られた interval に対して [`EXTRACT()` 関数](https://www.postgresql.jp/document/11/html/functions-datetime.html#FUNCTIONS-DATETIME-EXTRACT) でフィールドとして `epoch` を指定することで秒数に変換し、
1. それを制限時間の分数 (に 60を掛けたもの) と比較する

というアプローチを使用します。

```sql
minimum=> select 'ok' where extract(epoch from now() - timestamp '2020-02-28 06:30:00') < 25 * 60;
 ?column? 
----------
(0 rows)

minimum=> select 'ok' where extract(epoch from now() - timestamp '2020-02-28 06:30:00') < 30 * 60;
 ?column? 
----------
 ok
(1 row)

minimum=> 
```

## MySQL (MariaDB)

[`TIMESTAMPDIFF()` 関数](https://dev.mysql.com/doc/refman/5.6/ja/date-and-time-functions.html#function_timestampdiff)を使えば、時刻の差を好みの単位の整数値で返してくれる。あとは整数値同士で比較すればおｋ。

```sql
MariaDB [minimum]> select 'ok' from dual where timestampdiff(minute, '2020-02-28 07:00:00', now()) < 9;
Empty set (0.00 sec)

MariaDB [minimum]> select 'ok' from dual where timestampdiff(minute, '2020-02-28 07:00:00', now()) < 10;
+----+
| ok |
+----+
| ok |
+----+
1 row in set (0.00 sec)

MariaDB [minimum]> 
```

## Transact-SQL (SQL Server)

時刻同士の比較は普通に演算子で可能。あとは [`DATEADD()` 関数](https://docs.microsoft.com/ja-jp/sql/t-sql/functions/dateadd-transact-sql?view=sql-server-ver15)で分単位で加算してあげれば ok 。以下のサンプルは未確認…

```sql
select 'ok' where dateadd(minute, 30, '2020-02-28 07:00:00') > getdate()
```

## Oracle

[日時および期間の演算](http://otndnld.oracle.co.jp/document/products/oracle11g/111/doc_dvd/server.111/E05750-03/sql_elements.htm#34565)の説明に従うなら以下の通りじゃないかな (未確認) (1440 = 24 * 60)。

```sql
select 'ok' from dual
where to_date('2020-02-28 07:00:00', 'YYYY-MM-DD HH24:MI:SS') + 30 / 1440 > sysdate
```

## SQLite

SQLite はそもそも日時に相当する型がないため、テーブル定義の方にも大きく手を入れる必要がある。

参考までに、やるとするなら、タイムスタンプは文字列で記録し、期限切れ判定には[日時計算を行う関数群](https://www.sqlite.org/lang_datefunc.html)から `strftime('%s', ...)` を用いればよいのではないかと思う。

```sql
sqlite> select 'ok' where strftime('%s', 'now', 'localtime') - strftime('%s', '2020-03-01 10:30:00') < 30 * 60;
ok
sqlite> select 'ok' where strftime('%s', 'now', 'localtime') - strftime('%s', '2020-03-01 10:30:00') < 15 * 60;
sqlite> 
```
