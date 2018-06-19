# Git

## コマンド

特に注釈が無い限り、作業を行うフォルダで bash を開くことを前提としている。

### ベア リポジトリを作成する

```sh
git init --bare --shared
```

### クローンを作成する

```sh
git clone [リポジトリのアドレス]
```

### アーカイブを作成する

`.gitignore` で指定している無視するファイルや `.git` フォルダを除外して zip にする。

```sh
git archive HEAD --output="archive.zip"
```

### 作業ディレクトリと指定したコミットで変更のあったファイルの一覧をテキスト出力する

```sh
git diff [比較対象のコミットやブランチ名] --name-only>diff.txt
```

以下、一例

```sh
git diff HEAD --name-only>diff.txt
git diff master --name-only>diff.txt
```

------------------------------------------------------------

## 運用

### .gitignore

GitHub でリポジトリを作成しない場合は以下のリポジトリで公開されているファイルを使う。

* [github/gitignore](https://github.com/github/gitignore)

### .gitattributes

`git archive` コマンドで除外したいファイルやフォルダを指定する。

```sh
# バージョン管理対象に含めるが、 git archive コマンドでは除外するファイルやフォルダを指定する。
.gitignore export-ignore
.gitattributes export-ignore
```

### アーカイブ簡素化

WinBatch & PowerShell で実装。  
ZIP ファイルの名前に親フォルダの名前を使用したかったので、簡潔に実装できる PowerShell を使用。

archive.ps1 から直接実行すると、設定されている実行ポリシーによっては実行できないので、それを解消する archive.bat から実行すること。

#### archive.bat

```bat
@echo off

cd /d %~dp0

powershell -NoProfile -ExecutionPolicy Unrestricted .\archive.ps1

timeout /t 5
exit /b
```

#### archive.ps1

```powershell
Write-Output "現在の HEAD をアーカイブします。"

# 親フォルダ名をアーカイブするZIPファイルの名前にする
$current = Convert-Path .
$dirName = Split-Path "$current" -Leaf

git archive HEAD --output="$($dirName).zip"
```