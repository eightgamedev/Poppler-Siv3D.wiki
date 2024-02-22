ここではPopplerのvcpkgを使った静的ビルドの方法を説明します。   
これによってPopplerをC++で使うためのヘッダファイル、.libファイルを生成することができます。  

1. vcpkg.exeのあるディレクトリに移動する
2. vcpkgを使ってpopplerをインストールする
```cmd
vcpkg install poppler:x64-windows-static
```
3. その後OpenSiv3Dにリンクしてビルドしたところ以下のエラーが出たので、次の手順でPopplerではzlibを使わずに再インストールします。
(OpenSiv3Dのzlibと競合している？要検証)
```cpp
エラー LNK2005 deflate は既に zlibd.lib(zlibd1.dll) で定義されています。
```

4. vcpkg/ports/poppler/portfile.cmake をテキストエディタで編集する。  
以下のzlibに関する行をコメントアウトする。  
でも本当はこれは不適切な方法かもしれないので正しい方法がありましたら教えてください。

```cmake:vcpkg\ports\poppler\portfile.cmake
vcpkg_check_features(OUT_FEATURE_OPTIONS FEATURE_OPTIONS
    FEATURES
        cairo       WITH_Cairo
        cairo       CMAKE_REQUIRE_FIND_PACKAGE_CAIRO
        curl        ENABLE_LIBCURL
        curl        CMAKE_REQUIRE_FIND_PACKAGE_CURL
        private-api ENABLE_UNSTABLE_API_ABI_HEADERS
-       zlib        ENABLE_ZLIB
-       zlib        CMAKE_REQUIRE_FIND_PACKAGE_ZLIB
+       #zlib        ENABLE_ZLIB
+       #zlib        CMAKE_REQUIRE_FIND_PACKAGE_ZLIB
        glib        ENABLE_GLIB
        glib        CMAKE_REQUIRE_FIND_PACKAGE_GLIB
        qt          ENABLE_QT6
        qt          CMAKE_REQUIRE_FIND_PACKAGE_Qt6
        cms         CMAKE_REQUIRE_FIND_PACKAGE_LCMS2
        cms         ENABLE_LCMS
)
```

5. vcpkgを使ってpopplerをアンインストールする。
```cmd
vcpkg remove  poppler:x64-windows-static
```

6. vcpkgを使ってもう一度popplerをインストールする。
(--no-cacheオプションでキャッシュから復元されるのを防ぐ)
```cmd
vcpkg install poppler:x64-windows-static --no-cache
```
