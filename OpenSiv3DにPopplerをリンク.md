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
![追加のインクルードディレクトリ](https://github.com/eightgamedev/Poppler-Siv3D/assets/47023171/1afda578-cd41-4bfd-8079-1dabb565bd73)

7. [Debug]で[リンカー]の[全般]の[追加のライブラリディレクトリ]に以下を追加
```
$(ProjectDir)lib\Debug
```
![追加のライブラリディレクトリ_Debug](https://github.com/eightgamedev/Poppler-Siv3D/assets/47023171/30d17fd1-1c85-47a1-81b4-da0569d402e1)

8. [Release]で[リンカー]の[全般]の[追加のライブラリディレクトリ]に以下を追加
```
$(ProjectDir)lib\Release
```
![追加のライブラリディレクトリ_Release](https://github.com/eightgamedev/Poppler-Siv3D/assets/47023171/0ff7cb49-ec0d-4685-b45d-086d8dc967ed)

9. [全ての構成]で[リンカー]の[入力]の[追加の依存ファイル]に以下を追加
```
poppler.lib;poppler-cpp.lib;
```
![追加の依存ファイル](https://github.com/eightgamedev/Poppler-Siv3D/assets/47023171/dd6fdc18-f705-4f74-a4f6-3765f7b8c006)

10. [全ての構成]で[構成プロパティ]の[vcpkg]の以下の項目を設定する。  
ここの設定についてはあまり詳しく理解していないので間違っていれば教えてください。
(Use Vcpkgを有効にするとinclude のとき推論でプロジェクトディレクトリのヘッダーファイルとvcpkgフォルダのヘッダーファイルの両方が表示されてしまうので
いいえのほうがいい？)

- [Use Vcpkg] はい
[Use Vcpkg Manifest] いいえ
- [Install Vcpkg Dependencies] はい
- [Use AutoLink] はい
- [App-local deploy DLLs] はい
- [Use built-in app-local deployment] いいえ
- [Use Static Libraries] はい

![vcpkg](https://github.com/eightgamedev/Poppler-Siv3D/assets/47023171/6931499a-80dc-42aa-a62a-d6a006ba8452)

