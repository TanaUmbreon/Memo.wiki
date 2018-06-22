## .gitignore

GitHub でリポジトリを作成しない場合は以下のリポジトリで公開されているファイルを使う。

* [github/gitignore](https://github.com/github/gitignore)

## .gitattributes

`git archive` コマンドで除外したいファイルやフォルダを指定する。

```sh
# バージョン管理対象に含めるが、 git archive コマンドでは除外するファイルやフォルダを指定する。
.gitignore export-ignore
.gitattributes export-ignore
```

## アーカイブ簡素化

WinBatch & PowerShell で実装。  
ZIP ファイルの名前に親フォルダの名前を使用したかったので、簡潔に実装できる PowerShell を使用。

archive.ps1 から直接実行すると、設定されている実行ポリシーによっては実行できないので、それを解消する archive.bat から実行すること。

### archive.bat

```bat
@echo off

cd /d %~dp0

powershell -NoProfile -ExecutionPolicy Unrestricted .\archive.ps1

timeout /t 5
exit /b
```

### archive.ps1

```powershell
Write-Output "現在の HEAD をアーカイブします。"

# 親フォルダと同名のZIPファイルでアーカイブ
$outputName = GetCurrentDirectoryName
$outputName = $outputName + ".zip"
git archive HEAD --output="${outputName}"

<#
.SYNOPSIS
GetCurrentDirectoryName
.DESCRIPTION
カレントフォルダのフォルダ名を取得します。
#>
function GetCurrentDirectoryName()
{
    return Convert-Path "." | Split-Path -Leaf
}

<#
.SYNOPSIS
Get7ZipPath
.DESCRIPTION
この端末にインストールされた 7-Zip の実行ファイルのパスを返します。
#>
function Get7ZipPath()
{
    $path = Join-Path ${env:ProgramFiles} "7-Zip\7z.exe"
    if (Test-Path ${path}) { return $path }

    $path = Join-Path ${env:ProgramFiles(x86)} "7-Zip\7z.exe"
    if (Test-Path ${path}) { return $path }

    throw "7-Zip が見つかりません。"
}
```
