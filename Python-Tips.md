基本的に `import os` の指定が必要。

## 指定したフォルダ直下のファイルとフォルダの名前の一覧を取得する

`os.listdir(path)`

```py
_current_dir = '.\\'
for _child in os.listdir(_current_dir):
    print(f'"{_child}"')
```

## パスを結合する

`os.path.join(path, *paths)`

```py
_current_dir = '.\\'
_file_name = 'aaa.txt'
print(f'"{os.path.join(_current_dir, _file_name )}"')
```

## パスがフォルダであることを判定する

`os.path.isdir(path)`

## Windows の DOS コマンドを実行する

`subprocess.Popen(command, shell)`

```py
import subprocess

_command = 'echo Hello World!'
subprocess.Popen(_command, shell=True)
```