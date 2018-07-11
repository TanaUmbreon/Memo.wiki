## バッチ ファイルが格納されたフォルダーをカレント フォルダーにする

```bat
cd /d %~dp0
```

## 直前のコマンドでエラーが発生した場合にバッチを中断する

```bat
if errorlevel 1 exit /b
```

`errorlevel 1` の `1` はエラーかどうかを判断するコマンドの終了コード。  
コマンドによっては 1 以上がエラーであるとは限らないので適宜指定する。  
(例: robocopy コマンドは終了コードがビット フラグで表現されているので扱いが特殊)

## データのバックアップを自動化

`robocopy` コマンドを活用するとスマートなバックアップタスクを作成する事ができる。  
実装未記述。

## ビルド自動化

.NET Frameworkに付属しているビルドツールでビルドを行う。
Visual Studioの環境が無くてもビルドが可能となる。

```bat
@echo off

echo ビルドを開始します。

:: NuGet パッケージを復元するソリューション ファイル
set TargetSolution=XXX.sln
:: ビルドするプロジェクト ファイル
set TargetProject=XXX\XXX.vbproj
:: ビルド生成物の出力先フォルダ (※ %TargetProject% が起点)
set OutputPath=..\bin\XXX

:: NuGet パッケージ復元で使用するクライアント ツール
set NuGet=nuget.exe
:: .NET Framework 4.x のコンパイラ
set Compiler=%SystemRoot%\Microsoft.NET\Framework\v4.0.30319\MSBuild.exe

cd /d %~dp0

if not exist "%NuGet%" (
	echo.
	echo NuGet パッケージのクライアント ツールが見つかりません。

	goto BREAK
)

if not exist "%Compiler%" (
	echo.
	echo .NET Framework 4.x のコンパイラが見つかりません。

	goto BREAK
)

echo.
echo NuGet パッケージを復元します。
echo.
"%NuGet%" restore "%TargetSolution%"

echo.
echo プロジェクトをビルドします。
echo.
"%Compiler%" "%TargetProject%" /p:Configuration=Release;OutputPath="%OutputPath%";PostBuildEvent="del /q *.xml"
:: Releaseビルド、出力先指定、ビルド後に.xmlファイルを全て削除している

echo.
pause
goto EOF

:BREAK
echo.
echo ビルドを中断しました。
pause
```