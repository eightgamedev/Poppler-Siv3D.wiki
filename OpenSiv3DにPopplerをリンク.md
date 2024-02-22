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

3. (vcpkgのインストール先)/vcpkg/installed/x64-windows-static/debug/lib にある以下のファイルをコピーし、MyProject/lib/Debug に貼り付ける
- poppler.lib
- poppler-cpp.lib

4. (vcpkgのインストール先)/vcpkg/installed/x64-windows-static/lib にある以下のファイルをコピーし、MyProject/lib/Release に貼り付ける
- poppler.lib
- poppler-cpp.lib

5. MyProject.slnをVisualStudioで開き、プロジェクト->プロパティでプロパティを開く。

6. [全ての構成]で[C/C++]の[追加のインクルードディレクトリ]にに以下を追加
```
$(ProjectDir)include;
```

7. [Debug]で[リンカー]の[全般]の[追加のライブラリディレクトリ]に以下を追加
```
$(ProjectDir)lib\Debug
```

8. [Release]で[リンカー]の[全般]の[追加のライブラリディレクトリ]に以下を追加
```
$(ProjectDir)lib\Release
```

9. [全ての構成]で[リンカー]の[入力]の[追加の依存ファイル]に以下を追加
```
poppler.lib;poppler-cpp.lib;
```

10. [全ての構成]で[構成プロパティ]の[vcpkg]の以下の項目を設定する。

  ここの設定についてはあまり詳しく理解していないので間違っていれば教えてください。

- [Use Vcpkg] はい
[Use Vcpkg Manifest] いいえ
- [Install Vcpkg Dependencies] はい
- [Use AutoLink] はい
- [App-local deploy DLLs] はい
- [Use built-in app-local deployment] いいえ
- [Use Static Libraries] はい
