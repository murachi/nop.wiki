# Python: `logging.config.fileConfig()` に使用する設定ファイルを `configparser` で出力する場合の注意点

[`logging.config.fileConfig()`](https://docs.python.org/ja/3.8/library/logging.config.html#logging.config.fileConfig) メソッドを使うと、いわゆる `.ini` 形式の設定ファイルとしてログ出力の設定を記述することが出来る。この `.ini` ファイルを、アプリケーションの初期設定時に設定したディレクトリにログファイルを出力するような内容で自動生成したいので、 [`configparser`](https://docs.python.org/ja/3.8/library/configparser.html) を使って設定ファイルを出力するということを行った。この際、いくつか躓きポイントがあったので以下にメモする。

## フォーマット指定に `%` 記号が使えない?

`formatter` の設定を記述する際、普通に作った `ConfigParser` オブジェクトに対して以下のように記述した場合、

```python
conf["formatter_file"] = {
    "format": "%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    "datefmt": "%Y-%m-%d %H:%M:%S",
}
```

この代入操作の時点で `ValueError` 例外が送出されてしまう。

```python
>>> conf = configparser.ConfigParser()
>>> conf["formatter_file"] = {
...   "format": "%(asctime)s [%(levelname)s] %(name)s: %(message)s",
...   "datefmt": "%Y-%m-%d %H:%M:%S",
... }
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/usr/lib/python3.8/configparser.py", line 974, in __setitem__
    self.read_dict({key: value})
  File "/usr/lib/python3.8/configparser.py", line 754, in read_dict
    self.set(section, key, value)
  File "/usr/lib/python3.8/configparser.py", line 1201, in set
    super().set(section, option, value)
  File "/usr/lib/python3.8/configparser.py", line 894, in set
    value = self._interpolation.before_set(self, section, option,
  File "/usr/lib/python3.8/configparser.py", line 402, in before_set
    raise ValueError("invalid interpolation syntax in %r at "
ValueError: invalid interpolation syntax in '%Y-%m-%d %H:%M:%S' at position 0
>>> 
```

ここで、 [`fileconfig valueerror invalid interpolation syntax` とかでググる](https://www.google.com/search?q=fileconfig%20valueerror%20invalid%20interpolation%20syntax)と、「`%` が入っているとエラーになるから `%%` に置換してから代入してあげるといいよ」といった内容のブログ記事がいくつか hit する。そこで、その通りにしてファイルに出力してみると、

```python
>>> conf["formatter_file"] = {
...   "format": "%%(asctime)s [%%(levelname)s] %%(name)s: %%(message)s",
...   "datefmt": "%%Y-%%m-%%d %%H:%%M:%%S",
... }
>>> conf["formatter_file"]["format"]
'%(asctime)s [%(levelname)s] %(name)s: %(message)s'
>>> conf["formatter_file"]["datefmt"]
'%Y-%m-%d %H:%M:%S'
>>> import sys
>>> conf.write(sys.stdout)
[formatter_file]
format = %%(asctime)s [%%(levelname)s] %%(name)s: %%(message)s
datefmt = %%Y-%%m-%%d %%H:%%M:%%S

>>> 
```

なるほど代入した値の `%%` はオブジェクトに格納された値としては `%` にエスケープされているようだが、実際にファイルに出力される値を見ると `%%` のままになっている。

### 設定ファイル中のフォーマット指定に `%%` は使えない

実際この出力結果を `logging.config.fileConfig()` に食わせた場合、ログには `%%` が `%` にエスケープされただけの文字列が延々出力され続けることになる。

