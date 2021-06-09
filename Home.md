# 環境構築
[DockerでDjangoの開発環境を再構築！！！！](https://qiita.com/nokonoko_1203/items/e345f899ac9ac700d6a8)<br>

# pipenvがなかったのでインストール
1. ```pip install pipenv```
[Pipenvを使ったPython開発まとめ](https://qiita.com/y-tsutsu/items/54c10e0b2c6b565c887a)<br>
アクセス権がないのか、失敗する<br>
--userをつけろと言われたのでつけて実行<br>
[Python：pip における管理者権限と user install](https://pyteyon.hatenablog.com/entry/2019/05/24/003924)<br>
2. 全てのpipコマンドでエラーが発生する<br>
```pip --version```もできなくなる<br>
再起動しても直らないので入れ直す<br>
[pipコマンドが壊れた件](https://qiita.com/n_kats_/items/b8f770491e7489549cc8)<br>
[Windows10 でpip をupgrade したら「ModuleNotFoundError: No module named 'pip'」が発生するようになった](https://qiita.com/yasthon/items/954dc1aef9752838a0f0)<br>
3. ```pip install --user pipenv```をする<br>
成功した<br>
4. パスを通す<br>
パスが通っていなかったので、パスを通して完了

# 指定バージョン違いのエラー
```
$ pipenv install
Warning: Python 3.8.2 was not found on your system...
Neither 'pyenv' nor 'asdf' could be found to install Python.
You can specify specific versions of Python with:
$ pipenv --python path\to\python
```
Pipfileで指定していたpythonのバージョンが手元に入っているものと異なっていたために発生<br>
ファイルのバージョンを手元あるものと書き換えて完了

# バージョン違いの警告
```python --version```で出たのが```Python 3.6.6rc1```だったのでPipefileでこれを指定したが以下の警告が出た<br>
```
Warning: Your Pipfile requires python_version 3.6.6rc1, but you are using 3.6.6
$ pipenv --rm and rebuilding the virtual environment may resolve the issue.
```
原因不明だが、バージョンを```3.6.6```にすると成功した

# docker build
docker tool box を立ち上げていなかったのでエラーが発生した
```
A connection attempt failed because the connected party did not properly respond after a period of time, or established connection failed because connected host has failed to respond.
```
