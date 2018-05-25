# Git

## コマンド

特に注釈が無い限り、作業を行うフォルダで bash を開くことを前提としている。

### ベア リポジトリを作成する

```
git init --bare --shared
```

### クローンを作成する

```
git clone [リポジトリのアドレス]
```

### アーカイブを作成する

`.gitignore` で指定している無視するファイルや `.git` フォルダを除外して zip にする。

```
git archive HEAD --output="archive.zip"
```

----

## 運用

### .gitignore

GitHub でリポジトリを作成しない場合は以下のリポジトリで公開されているファイルを使う。

* [github/gitignore](https://github.com/github/gitignore)

### .gitattributes

`git archive` コマンドで除外したいファイルやフォルダを指定する。

```
# バージョン管理対象に含めるが、 git archive コマンドでは除外するファイルやフォルダを指定する。
.gitignore export-ignore
.gitattributes export-ignore
```

### アーカイブ簡素化 (#1)

バッチファイルで記述する。

```bat
@echo off

echo 現在の HEAD をアーカイブします。

git archive HEAD --output="archive.zip"
if errorlevel 1 exit /b

timeout /t 5
```