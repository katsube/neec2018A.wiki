## 目次
1. 共通
    1. [Node.js](#node.js)
    1. [npm](#npm)
    1. [Visual C++ Build Tools](#visual-c-build-tools)
    1. [Python](#python)
    1. [npmの設定変更](#npmの設定変更)
1. Electron
    1. [ElectronのWindows環境構築](#electronのwindows環境構築)
    1. [Electronのサンプルを実行する](#electronのサンプルを実行する)
1. Cordova
    1. [GoogleChromeのインストール](#googlechromeのインストール)
    1. [Androidのビルド環境](#androidのビルド環境)
    1. [CordovaのWindows環境構築](#cordovaのwindows環境構築)
    1. [Cordovaのサンプルを実行する](#cordovaのサンプルを実行する)

## 共通
ElectronもCordovaもNode.js環境を必要とするため、まずはNodeが動作する環境を構築する。  
※[こちらのページ](http://qiita.com/okamoai/items/a875b26abab7f18da7d1)を参考にしている

### Node.js
1. [公式サイト](https://nodejs.org/en/)からLTS版をダウンロードする。
    * LTSはLongTermSupportの略称
1. ダウンロードしたmsiファイルをダブルクリックし、画面の指示に従う（基本的にデフォルトのままで良い）
1. PowerShellから `node --version` と叩き、結果が返ってくれば成功
```
PS C:\Users\katsube> node --version
v6.10.3
```

### npm
1. node.jsのインストールが正常に終了していれば、npmも同時に入っている。
1. PowerShellから `npm --version` と叩き、確認する。
1. PowerShellのウィンドウを閉じる
```
PS C:\Users\katsube> npm --version
3.10.10
```

### Visual C++ Build Tools
1. [公式サイト](http://landinghub.visualstudio.com/visual-cpp-build-tools)から「Download Visual C++ Build Tools 2015」をクリックしダウンロードする。
1. ダウンロードしたexeファイルをダブルクリックし、画面の指示に従う（基本的にデフォルトのままで良い）

### Python
1. [公式サイト](https://www.python.org/downloads/)から、2.7系をダウンロードする。
1. ダウンロードしたmsiファイルをダブルクリックし、画面の指示に従う
    * 途中、`Add python.exe to Path` で 「Will be installed on local hard drive」 を選択する
    * その他はデフォルトのままで良い
1. PowerShellで `python --version` と叩き、結果が返ってくれば成功
1. PowerShellのウィンドウを閉じる
```
PS C:\Users\katsube> python --version
Python 2.7.13
```

### npmの設定変更
1. PowerShellから次のコマンドを叩く。
    1. 実行しても特に何も表示されたりはしない。それで正常。
1. PowerShellのウィンドウを閉じる
```
npm config set python python2.7
npm config set msvs_version 2015
```

## Electron
### ElectronのWindows環境構築
1. PowerShellで次のコマンドを叩く
    1. `npm -g install electron`
    1. `npm -g install electron-packager`
1. `electron --version`と叩き、結果が返ってくれば成功

```
PS C:\Users\katsube> npm -g install electron
C:\Users\katsube\AppData\Roaming\npm\electron -> C:\Users\katsube\AppData\Roaming\npm\node_modules\electron\cli.js

> electron@1.6.6 postinstall C:\Users\katsube\AppData\Roaming\npm\node_modules\electron
> node install.js

C:\Users\katsube\AppData\Roaming\npm
`-- electron@1.6.6
  +-- electron-download@3.3.0
  | +-- debug@2.6.6
  | | `-- ms@0.7.3
  | +-- fs-extra@0.30.0
  | | +-- graceful-fs@4.1.11
  | | +-- jsonfile@2.4.0
  | | +-- klaw@1.3.1
  | | +-- path-is-absolute@1.0.1
  | | `-- rimraf@2.6.1
(以下略)

PS C:\Users\katsube> electron --version
v1.6.6
```

```
PS C:\Users\katsube> npm -g install electron-packager
C:\Users\katsube\AppData\Roaming\npm\electron-packager -> C:\Users\katsube\AppData\Roaming\npm\node_modules\electron-pac
kager\cli.js
C:\Users\katsube\AppData\Roaming\npm
`-- electron-packager@8.7.0
  +-- asar@0.13.0
  | +-- chromium-pickle-js@0.2.0
  | +-- commander@2.9.0
  | | `-- graceful-readlink@1.0.1
  | +-- cuint@0.2.2
  | +-- glob@6.0.4
  | | +-- inflight@1.0.6
  | | | `-- wrappy@1.0.2
  | | +-- inherits@2.0.3
  | | +-- once@1.4.0
  | | `-- path-is-absolute@1.0.1
(中略)
```



### Electronのサンプルを実行する
チュートリアルを行いたい場合は、公式サイトの[Quick Start](https://electron.atom.io/docs/tutorial/quick-start/)を実施する。
```
# Clone the repository
$ git clone https://github.com/electron/electron-quick-start

# Go into the repository
$ cd electron-quick-start

# Install dependencies
$ npm install

# Run the app
$ npm start
```

electron-packagerでexeファイルを作成する。上記チュートリアルで作成したフォルダに移動し`electron-packager . sample --platform=win32 --arch=x64 --electron-version`とコマンドを叩くと、sample-win32-x64フォルダが生成される。中にあるsample.exeをダブルクリックするとアプリケーションとして実行される。
```
PS C:\Users\katsube\develop\electron-quick-start> electron-packager . sample --platform=win32 --arch=x64 --electron-version
Packaging app for platform win32 x64 using electron v1.6.6
Wrote new app to C:\Users\katsube\develop\electron-quick-start\sample-win32-x64
```


## Cordova
### GoogleChromeのインストール
1. [公式サイト](https://www.google.co.jp/chrome/browser/desktop/)から最新版をダウンロードする
1. ダウンロードしたexeファイルをダブルクリックし、画面の指示に従う。

* すでにインストール済みの場合、本項目はスキップして良い

### Androidのビルド環境
#### JDK
1. [公式サイト](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)から、Java SE Development Kit 8をダウンロードする。「Windows x64」の横にある**jdk-8u131-windows-x64.exe**のリンクを押下。
1. ダウンロードしたexeファイルをダブルクリックし、画面の指示に従う（原則としてデフォルトのままで良い）
1. JDKをインストールしたフォルダ `C:\Program Files\Java\jdk1.8.0_131\bin`
    1. パスを通す
        1. スタートメニュー＞設定(歯車アイコン)＞テキストボックスに「環境変数」などと入力し検索
        1. 「システム環境変数を編集」を選択。「システムのプロパティ」ウィンドウが表示される。
        1. ボタン「環境変数」を押下
        1. 「システム環境変数」内の「Path」を選択し、「編集」ボタンを押下
        1. 「新規」ボタンを押下し、`C:¥Program Files¥Java¥jdk1.8.0_131¥bin`と入力
        1. OKボタンを押下し続け、開いたウィンドウを閉じる
    1. JAVA_HOMEの設定
        1. スタートメニュー＞設定(歯車アイコン)＞テキストボックスに「環境変数」などと入力し検索
        1. 「システム環境変数を編集」を選択。「システムのプロパティ」ウィンドウが表示される。
        1. ボタン「環境変数」を押下
        1. 「システム環境変数」の下部にある「新規」ボタンを押下
        1. 変数名に**JAVA_HOME**、変数値に**C:¥Program Files¥Java¥jdk1.8.0_131¥bin**と入力
        1. OKボタンを押下し続け、開いたウィンドウを閉じる
1. PowerShellで `javac -version` などと叩き、結果が返ってくれば成功
```
PS C:\Users\katsube> javac -version
javac 1.8.0_131
```

#### Android SDK
1. [公式サイト](https://developer.android.com/studio/index.html)の「コマンドライン ツールのみ入手する」から、**tools_r25.2.3-windows.zip**をダウンロードする
    1. 本講義ではAndroidStudioは使用しない予定
    1. AndroidStudioがすでにインストールされ、必要な設定が完了している場合は本項目をスキップする
1. Cドライブの直下に `android-sdk` という名前のフォルダを作成 (名前は何でも良い)
1. ダウンロードしたZipファイルを解凍し、C:¥android-sdkの下にコピーなどする
    1. C:¥android-sdk¥tools¥(各種ファイル) という構成になる
1. C:¥android-sdk¥tools¥android.batをダブルクリック、又はPowerShellから実行すると、**Android SDK Manager**が起動するので、次の項目にチェックをし「install 6 packages...」ボタンを押下する
    * Tools
        * Android SDK Tools
        * Android SDK Platform-tools
        * Android SDK Build-tools
    * Android7.1.1(API25)
        * SDK Platform
        * Google APIs Intel x86 Atom System Image
    * Extra/Google USB Driver
    * その他必要な物があればチェックする (チェックしすぎると莫大な容量になるので注意)
1. Android SDK Managerのウィンドウを閉じる
1. パスを通す
    1. スタートメニュー＞設定(歯車アイコン)＞テキストボックスに「環境変数」などと入力し検索
    1. 「システム環境変数を編集」を選択。「システムのプロパティ」ウィンドウが表示される。
    1. ボタン「環境変数」を押下
    1. 「システム環境変数」内の「Path」を選択し、「編集」ボタンを押下
    1. 「新規」ボタンを押下し、`C:¥android-sdk¥tools`と入力
    1. 「新規」ボタンを押下し、`C:¥android-sdk¥platform-tools`と入力
    1. OKボタンを押下し続け、開いたウィンドウを閉じる
1. ANDROID_HOMEを設定
    1. スタートメニュー＞設定(歯車アイコン)＞テキストボックスに「環境変数」などと入力し検索
    1. 「システム環境変数を編集」を選択。「システムのプロパティ」ウィンドウが表示される。
    1. ボタン「環境変数」を押下
    1. 「システム環境変数」の下部にある「新規」ボタンを押下
    1. 変数名に`ANDROID_HOME`、変数値に`C:¥android-sdk`と入力
    1. OKボタンを押下し続け、開いたウィンドウを閉じる
1. PowerShellで`adb version` などと叩き、結果が返ってくれば成功
```
PS C:\Users\katsube> adb version
Android Debug Bridge version 1.0.39
Revision 3db08f2c6889-android
Installed as C:\android-sdk\platform-tools\adb.exe
```


### CordovaのWindows環境構築
1. PowerShellで `npm install -g cordova` と叩く
1. PowerShellで `cordova --version`などと叩き、結果が返ってくれば成功
```
PS C:\Users\katsube> npm install -g cordova
npm WARN deprecated node-uuid@1.4.8: Use uuid module instead
C:\Users\katsube\AppData\Roaming\npm\cordova -> C:\Users\katsube\AppData\Roaming\npm\node_modules\cordova\bin\cordova
C:\Users\katsube\AppData\Roaming\npm
`-- cordova@6.5.0
  +-- cordova-common@2.0.0
  | +-- ansi@0.3.1
  | +-- bplist-parser@0.1.1
  | | `-- big-integer@1.6.22
  | +-- cordova-registry-mapper@1.1.15
  | +-- elementtree@0.1.7
  | | `-- sax@1.1.4
  | +-- glob@5.0.15
  | | +-- inflight@1.0.6
  | | | `-- wrappy@1.0.2
  | | +-- inherits@2.0.3
  | | +-- once@1.4.0
  | | `-- path-is-absolute@1.0.1
(中略)

PS C:\Users\katsube> cordova --version
? May Cordova anonymously report usage statistics to improve the tool over time? Yes

Thanks for opting into telemetry to help us improve cordova.
6.5.0
```

### Cordovaのサンプルを実行する
初回のビルドはやたら時間がかかるので、授業開始までに必ず行っておくこと。
1. PowerShellで次のようにコマンドを実行する
    1. `cordova create myApp`
    1. `cd myApp`
    1. `cordova platform add android`
    1. `cordova platform add browser`
    1. `cordova build android`
1. buildを実行し、最終的に **BUILD SUCCESSFUL** と表示されれば成功
1. Android端末を所有している場合は、PCにUSBなどで接続した後に、`cordova run android`とコマンドを叩くと、Android端末にAPKが自動的に転送され、実行される。
1. Android端末を所有していない場合は、`cordova run browser`とコマンドを叩くとGoogleChromeが起動し、実行結果が表示される。
```
PS C:\Users\katsube\develop\myApp> cordova build android
ANDROID_HOME=C:\android-sdk
JAVA_HOME=C:\Program Files\Java\jdk1.8.0_131
Subproject Path: CordovaLib
Incremental java compilation is an incubating feature.
:preBuild UP-TO-DATE
:preDebugBuild UP-TO-DATE
:checkDebugManifest
:CordovaLib:preBuild UP-TO-DATE
:CordovaLib:preDebugBuild UP-TO-DATE
:CordovaLib:checkDebugManifest
:CordovaLib:prepareDebugDependencies
:CordovaLib:compileDebugAidl UP-TO-DATE
:CordovaLib:compileDebugNdk UP-TO-DATE
:CordovaLib:compileLint UP-TO-DATE
:CordovaLib:copyDebugLint UP-TO-DATE
:CordovaLib:mergeDebugShaders UP-TO-DATE
:CordovaLib:compileDebugShaders UP-TO-DATE
:CordovaLib:generateDebugAssets UP-TO-DATE
:CordovaLib:mergeDebugAssets UP-TO-DATE
:CordovaLib:mergeDebugProguardFiles UP-TO-DATE
:CordovaLib:packageDebugRenderscript UP-TO-DATE
:CordovaLib:compileDebugRenderscript UP-TO-DATE
:CordovaLib:generateDebugResValues UP-TO-DATE
:CordovaLib:generateDebugResources UP-TO-DATE
:CordovaLib:packageDebugResources UP-TO-DATE
:CordovaLib:processDebugManifest UP-TO-DATE
:CordovaLib:generateDebugBuildConfig UP-TO-DATE
:CordovaLib:processDebugResources UP-TO-DATE
:CordovaLib:generateDebugSources UP-TO-DATE
:CordovaLib:incrementalDebugJavaCompilationSafeguard UP-TO-DATE
:CordovaLib:compileDebugJavaWithJavac UP-TO-DATE
:CordovaLib:processDebugJavaRes UP-TO-DATE
:CordovaLib:transformResourcesWithMergeJavaResForDebug UP-TO-DATE
:CordovaLib:transformClassesAndResourcesWithSyncLibJarsForDebug UP-TO-DATE
:CordovaLib:mergeDebugJniLibFolders UP-TO-DATE
:CordovaLib:transformNative_libsWithMergeJniLibsForDebug UP-TO-DATE
:CordovaLib:transformNative_libsWithSyncJniLibsForDebug UP-TO-DATE
:CordovaLib:bundleDebug UP-TO-DATE
:prepareAndroidCordovaLibUnspecifiedDebugLibrary UP-TO-DATE
:prepareDebugDependencies
:compileDebugAidl UP-TO-DATE
:compileDebugRenderscript UP-TO-DATE
:generateDebugBuildConfig UP-TO-DATE
:generateDebugResValues UP-TO-DATE
:generateDebugResources UP-TO-DATE
:mergeDebugResources UP-TO-DATE
:processDebugManifest UP-TO-DATE
:processDebugResources UP-TO-DATE
:generateDebugSources UP-TO-DATE
:incrementalDebugJavaCompilationSafeguard UP-TO-DATE
:compileDebugJavaWithJavac UP-TO-DATE
:compileDebugNdk UP-TO-DATE
:compileDebugSources UP-TO-DATE
:mergeDebugShaders UP-TO-DATE
:compileDebugShaders UP-TO-DATE
:generateDebugAssets UP-TO-DATE
:mergeDebugAssets UP-TO-DATE
:transformClassesWithDexForDebug UP-TO-DATE
:mergeDebugJniLibFolders UP-TO-DATE
:transformNative_libsWithMergeJniLibsForDebug UP-TO-DATE
:processDebugJavaRes UP-TO-DATE
:transformResourcesWithMergeJavaResForDebug UP-TO-DATE
:validateSigningDebug
:packageDebug UP-TO-DATE
:assembleDebug UP-TO-DATE
:cdvBuildDebug UP-TO-DATE

BUILD SUCCESSFUL

Total time: 6.626 secs
Built the following apk(s):
        C:/Users/katsube/develop/myApp/platforms/android/build/outputs/apk/android-debug.apk
```

最後にAPKの場所が表示されるので、Android SDKの機能で入れることもできる。またこのファイルはそのまま配布することも可能。
```
adb install C:/Users/katsube/develop/myApp/platforms/android/build/outputs/apk/android-debug.apk
```