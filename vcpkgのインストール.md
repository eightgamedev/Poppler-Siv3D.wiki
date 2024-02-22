ここでは vcpkg というWindows用のC++パッケージマネージャーをWindowsにインストールする方法を説明します。
既にインストールしている場合はこの手順をスキップしてください。

1. vcpkgをインストールしたいディレクトリに移動する。

例：c:ドライブ直下にインストールする場合
```shell
cd /c
```

2. vcpkgのソースコードをクローンする
```shell
git clone https://github.com/Microsoft/vcpkg
```

3. bootstrap-vcpkg.batの実行(これによってvcpkg.exeが生成される)
```shell
bootstrap-vcpkg.bat
```

4. コマンドプロンプトを管理者権限で起動し以下のコマンドを実行。(これによってvcpkgとVisual Studioが統合される)  
パスを通していない場合はvcpkg.exeと同じディレクトリで実行。
```cmd
vcpkg integrate install
```