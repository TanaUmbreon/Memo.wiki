特に注釈が無い限り、作業を行うフォルダで bash を開くことを前提としている。

## ベア リポジトリを作成する

```sh
git init --bare --shared
```

## クローンを作成する

```sh
git clone [リポジトリのアドレス]
```

## アーカイブを作成する

`.gitignore` で指定している無視するファイルや `.git` フォルダを除外して zip にする。

```sh
git archive HEAD --output="archive.zip"
```

## 作業ディレクトリと指定したコミットで変更のあったファイルの一覧をテキスト出力する

```sh
git diff [比較対象のコミットやブランチ名] --name-only>diff.txt
```

以下、一例

```sh
git diff HEAD --name-only>diff.txt
git diff master --name-only>diff.txt
```
