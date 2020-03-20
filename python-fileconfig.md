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
