# Ubuntu で `apt update` や `apt upgrade` が timeout を起こす場合

キャッシュがおかしくなっている場合があるので、キャッシュを一旦全削除してからやり直したほうが成功しやすいっぽい。

```console
$ sudo rm -rf /var/lib/apt/lists/*
```
