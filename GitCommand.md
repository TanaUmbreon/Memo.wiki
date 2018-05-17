# Git コマンド

特に注釈が無い限り、作業を行うフォルダで bash を開くことを前提としている。

## ベア リポジトリを作成する

```
git init --bare --shared
```

## クローンを作成する

```
git clone [リポジトリのアドレス]
```

## アーカイブを作成する

`.gitignore` で指定している無視するファイルや `.git` フォルダを除外して zip にする。

```
git archive HEAD --output="archive.zip"
```