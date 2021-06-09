# 1
docker tool box を立ち上げていなかったのでエラーが発生した
```
A connection attempt failed because the connected party did not properly respond after a period of time, or established connection failed because connected host has failed to respond.
```

# 2
```
debconf: delaying package configuration, since apt-utils is not installed
```
これは無視しても大丈夫らしい
[Dockerビルド時のエラーメッセージ debconf: delaying package configuration, since apt-utils is not installed](https://kaki-note-02.netlify.app/2020/06/20/)

```
E: Unable to locate package python3.6.6
E: Couldn't find any package by glob 'python3.6.6'
E: Couldn't find any package by regex 'python3.6.6'
E: Unable to locate package python3.6.6-dev
E: Couldn't find any package by glob 'python3.6.6-dev'
E: Couldn't find any package by regex 'python3.6.6-dev'
The command '/bin/bash -c apt-get update -y     && apt-get upgrade -y     && apt-get install -y python3.6.6 python3.6.6-dev     && source ~/.bashrc     && apt-get -y install vim' returned a non-zero code: 100
```
以下で発生している
```Dockerfile
apt-get install -y python3.6.6 python3.6.6-dev
```
[Why can't I install python3.6-dev on Ubuntu16.04](https://stackoverflow.com/questions/43621584/why-cant-i-install-python3-6-dev-on-ubuntu16-04)
16.04だが、おそらく20.04でも同じ？
[Ubuntu 20.04 で Python3.6](https://qiita.com/nanbuwks/items/eee37ce3e56a95301668)
