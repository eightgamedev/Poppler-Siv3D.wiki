ここでは静的ビルドされたPopplerのファイルをOpenSiv3Dにリンクする方法を説明します。

1. ここではOpenSiv3Dのプロジェクトファイルのフォルダ構成を以下の構成として説明します。
(ここは個人によってフォルダ構成の好みがあると思うので各自のフォルダ構成に置き換えて読んでください)
```
MyProject/
├── App
├── intermediate
├── include/
│   └── poppler
└── lib/
    ├── Debug
    └── Release
```

2. (vcpkgのインストール先)/vcpkg/installed/x64-windows-static/include/poppler/cpp にあるヘッダファイル全てをコピーして、
MyProject/include/poppler に貼り付ける。

3. (vcpkgのインストール先)/vcpkg/installed/x64-windows-static/lib にある以下のファイルを
- poppler.lib
- poppler-cpp.lib
をコピーし、MyProject/lib/Release に貼り付ける

4. (vcpkgのインストール先)/vcpkg/installed/x64-windows-static/debug/lib にある
- poppler.lib
- poppler-cpp.lib
をコピーし、MyProject/lib/Debug に貼り付ける

5. MyProject.slnをVisualStudioで開き、プロジェクト->プロパティでプロパティを開く。

6. [C/C++]項目の[全ての構成]で[追加のインクルードディレクトリ]に 
```
$(ProjectDir)include;
```
を追加


7. 
