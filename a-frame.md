## 目次
1. [参考ページ](#参考ページ)
1. [インストール](#インストール)
1. [クイックスタート](#クイックスタート)
    1. [PCブラウザで動作確認](#pcブラウザで動作確認)
    1. [スマホアプリで動作確認](#スマホアプリで動作確認)
1. [基礎知識](#基礎知識)
    1. [回転させる](#回転させる)
    1. [テクスチャ](#テクスチャ)
    1. [背景画像](#背景画像)
    1. [地面](#地面)
    1. [光源](#光源)
    1. [アニメーション](#アニメーション)
    1. [カーソル](#カーソル)
    1. [イベント](#イベント)
    1. [サウンド](#サウンド)
    1. [テキスト](#テキスト)
1. [応用](#応用)
    1. [動画再生](#動画再生)
    1. [3Dモデル](#3dモデル)
    1. [物理エンジン](#物理エンジン)
    1. [ビジュアルエディター](#ビジュアルエディター)
1. [VRをやめる](vrをやめる)
    1. [VRボタンを非表示](#vrボタンを非表示) 
    1. [カメラを固定](#カメラを固定)
    1. [カメラ位置をコントロール](#カメラ位置をコントロール)
1. [サンプル](#サンプル)
    1. [360度イメージギャラリー](#360度イメージギャラリー)

## 参考ページ
* 公式サイト https://aframe.io/
  * ドキュメント　https://aframe.io/docs/0.5.0/introduction/

## インストール
公式サイトから[JavaScriptのファイル](https://aframe.io/releases/0.5.0/aframe.min.js)をダウンロードすればOK。  
https://aframe.io/docs/0.5.0/introduction/installation.html#include-the-js-build
  * 「Include the JS Build」の段落にある「Production version」をクリック

## クイックスタート
### PCブラウザで動作確認
以下のようにファイルを設置し、ブラウザでindex.htmlを開いてみてください。
<pre>
sampleaframe/
├── index.html
└── js/
     └── aframe.min.js
</pre>

index.html
```html
<!DOCTYPE html>
<html>
  <head>
    <script src="js/aframe.min.js"></script>
  </head>
  <body>
    <a-scene>
      <a-box position="-1 0.5 -3" rotation="0 45 0" color="#4CC3D9"></a-box>
      <a-sphere position="0 1.25 -5" radius="1.25" color="#EF2D5E"></a-sphere>
      <a-cylinder position="1 0.75 -3" radius="0.5" height="1.5" color="#FFC65D"></a-cylinder>
      <a-plane position="0 0 -4" rotation="-90 0 0" width="4" height="4" color="#7BC8A4"></a-plane>
      <a-sky color="#ECECEC"></a-sky>
    </a-scene>
  </body>
</html>
```

通常、GoogleChromeなどのPCのWebブラウザでそのまま表示しただけだとVRモードにならず、WebGLで3Dモデルが描画されます。

マウスをドラッグして視点移動、  
キーボードの矢印キーの左右でX軸の移動、上下でZ軸の移動ができます(WASDでも同様)。


### スマホアプリで動作確認
[[Cordovaの使い方]]を参考にし、Androidアプリ化し実行してみます。

```bash
$ cordova create aframe
$ cd aframe
$ cordova platform add android
```

次のようにwwwフォルダの下に先ほどのファイルを配置します。wwwフォルダ内に最初から存在していたファイルはそのままでかまいません(最初にあったindex.htmlはリネームするなどしてどこかに取っておいても良いでしょう)
<pre>
aframe/
├── config.xml
├── hooks/
├── platforms/
├── plugins/
└── www/
     ├── index.html    ★追加
     └── js/
         └── aframe.min.js ★追加
</pre>

ここまで準備できたら実機で実行してみます。
```bash
$ cordova run android
```
スマホを横にしてみましょう。以下のような画面が表示されたでしょうか？ スマホの設定で縦画面に固定(ロック)している場合は解除する必要があります。
<img src="/katsube/neec2017A/wiki/image/aframe_android1.png">


#### cordova run時にエラーが出たら
もしも以下のようなエラーが出た場合、config.xmlを編集すると解決する場合があります。
```bash
Error: adb: Command failed with exit code 1 Error output:
Failed to install /Users/katsube/Desktop/aframe/platforms/android/build/outputs/apk/android-debug.apk:
Failure [INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package io.cordova.hellocordova signatures do not match
the previously installed version; ignoring!]
```

`config.xml`をテキストエディタなどで開き、冒頭2行目にある`<widget id="io.cordova.hellocordova"`の部分を他のアプリと重複しないと思われる文字列に変更してみてください。ここでは`net.katsubemakito.aframeexample`にしています。
```xml
<?xml version='1.0' encoding='utf-8'?>
<widget id="net.katsubemakito.aframeexample" version="1.0.0" xmlns="http://www.w3.org/ns/widgets" xmlns:cdv="http://cordova.apache.org/ns/1.0">
    <name>HelloCordova</name>
```


## 基礎知識
以下は公式ドキュメントの「[Building a Basic Scene](https://aframe.io/docs/0.5.0/guides/building-a-basic-scene.html)」の内容を参考にしています。

### 回転させる
rotation属性を使用します。
```html
<a-cylinder position="1 0.75 -3" rotation="0 45 45" radius="0.5" height="1.5" color="#FFC65D"></a-cylinder>
```

### テクスチャ
src属性を使用します。
```html
<a-cylinder src="https://i.imgur.com/mYmmbrp.jpg" position="1 0.75 -3" radius="0.5" height="1.5"></a-cylinder>
```

ただし、通常はAssetManagementSystemを利用するとパフォーマンスが向上します。AssetManagementSystemはレンダリング前にすべてのアセットを取得するとともに、ブラウザのキャッシュ機能が有効に作用します。
```html
<a-scene>
  <a-assets>
    <img id="boxTexture" src="https://i.imgur.com/mYmmbrp.jpg">
  </a-assets>

  <a-box src="#boxTexture" position="0 2 -5" rotation="0 45 45" scale="2 2 2"></a-box>
</a-scene>
```

### 背景画像
a-skyタグにsrc属性で背景を設定することが可能です。ここでもAssetManagementSystemを利用しています。全天球画像を用意すれば自動的に３６０度貼り付けてくれます。
```html
<a-scene>
  <a-assets>
    <img id="boxTexture" src="https://i.imgur.com/mYmmbrp.jpg">
    <img id="skyTexture"
      src="https://cdn.aframe.io/360-image-gallery-boilerplate/img/sechelt.jpg">
  </a-assets>

  <a-box src="#boxTexture" position="0 2 -5" rotation="0 45 45" scale="2 2 2"></a-box>
  <a-sky src="#skyTexture"></a-sky>
</a-scene>
```

### 地面
地面の設定はa-planeタグの担当です。width, heightで縦横のサイズの指定ができ、rotation属性で回転させることも可能です。
```html
<a-scene>
  <a-assets>
    <img id="groundTexture" src="https://cdn.aframe.io/a-painter/images/floor.jpg">
  </a-assets>
  <a-plane src="#groundTexture" rotation="-90 0 0" width="30" height="30"></a-plane>
</a-scene>
```
またrepeat属性を使用すると、テクスチャをタイルのように指定サイズで埋めることができます。
```html
  <a-plane src="#groundTexture" repeat="10 10" rotation="-90 0 0" width="30" height="30"></a-plane>
```

### 光源
光源の設定にはa-lightタグを使用します。
```html
<a-scene>
  <a-light type="ambient" color="#445451"></a-light>
  <a-light type="point" intensity="2" position="2 4 4"></a-light>
</a-scene>
```
ambientはすべてのエンティティに作用、pointは電球。typeで指定できるのは次の５つ。詳しくは[ドキュメント](https://aframe.io/docs/0.5.0/components/light.html)を参照。
* ambient
* directional
* hemisphere
* point
* spot

### アニメーション
a-animationタグによりアニメーションを行うことができます。アニメーションを行いたいエンティティ内に記述します。
```html
<a-scene>
  <a-box position="0 2 -5" rotation="0 45 45" scale="2 2 2" color="#EF2D5E">
    <a-animation attribute="position" to="0 2.2 -5" direction="alternate" dur="2000" repeat="indefinite">
    </a-animation>
  </a-box>
</a-scene>
```

上記の例だと、以下のような意味になります。
* 位置を変更するアニメーション (attribute="position")
* 座標`0 2 -5`〜`0 2.2 -5`を交互に移動する (to="0 2.2 -5" direction="alternate")
* 2000ミリ秒で (dur="2000")
* 永遠に (repeat="indefinite")

詳細は[ドキュメント](https://aframe.io/docs/0.5.0/core/animations.html)を参照。


### カーソル
VRでは視点を一定時間エンティティに合わせると選択するUI/UXがよく見かけられます。A-FRAME内部にもこのカーソルの仕組みが実装されており、後述するイベント処理と組み合わせることで様々な処理が可能です。
```html
<a-scene>
  <a-box position="0 2 -5" rotation="0 45 45" scale="2 2 2" color="#EF2D5E">
  </a-box>

  <a-camera>
    <a-cursor></a-cursor>
  </a-camera>
</a-scene>
```

### イベント
通常のHTML(JavaScript)と同様に`document.querySelector()`で対象を特定し、`addEventListener()`でイベントの設定を行うことができます。
```html
<a-scene>
  <a-box position="0 5 -5" rotation="0 45 45" scale="2 2 2" color="#EF2D5E">
    <a-animation attribute="position" to="0 -4 -5" direction="alternate" dur="3000"
      repeat="indefinite"></a-animation>
  </a-box>

  <a-camera>
    <a-cursor></a-cursor>
  </a-camera>
</a-scene>

<script>
  var boxEl = document.querySelector('a-box');

  // カーソルがぶつかったら拡大
  boxEl.addEventListener('mouseenter', function () {
    boxEl.setAttribute('scale', {x: 5, y: 5, z: 5});
    console.log("mouseenter");
  });

  // カーソルが離れたら元にもどす
  boxEl.addEventListener('mouseleave', function () {
    boxEl.setAttribute('scale', {x: 2, y: 2, z: 2});
    console.log("mouseleave");
  });
</script>
```
※setAttribute()にはA-FRAMEの手が入っているため、上記のような値の指定が可能になっているそうです。


### a-animationでイベント指定
前述の動作を、JavaScriptを使用せずに、`a-animation`タグのみで実現することもできます。以下では`begin`属性で、アニメーションを開始するイベントを指定しています。
```html
<a-scene>
  <a-box position="0 5 -5" rotation="0 45 45" scale="2 2 2" color="#EF2D5E">
    <a-animation attribute="position" to="0 -4 -5" direction="alternate" dur="3000"
      repeat="indefinite"></a-animation>

    <a-animation attribute="scale" begin="mouseenter" dur="300" to="5 5 5"></a-animation>
    <a-animation attribute="scale" begin="mouseleave" dur="300" to="2 2 2"></a-animation>
  </a-box>

  <a-camera>
    <a-cursor></a-cursor>
  </a-camera>
</a-scene>
```

### サウンド
BGMなど音声ファイルの再生も可能です。
```html
<a-scene>
  <a-assets>
    <audio src="background.mp3" autoplay preload></audio>
  </a-assets>
</a-scene>
```

※ToDo: a-soundが動作しない。

### テキスト
テキストも貼り付けることができます。
```html
<a-text value="Hello, A-Frame!" color="#BBB"
        position="-0.9 0.2 -3" scale="1.5 1.5 1.5"></a-text>
```

## 応用


### 動画再生
3D空間に浮かぶ平面の板の上で動画を再生する。
```html
<a-scene>
  <a-assets>
    <video id="penguin-sledding" autoplay loop="true" src="penguin-sledding.mp4"></video>
  </a-assets>

  <a-video src="#penguin-sledding" width="16" height="9" position="0 0 -20"></a-video>
</a-scene>
```

360度動画(全天球動画)の場合は`a-videosphere`を用いると、背景全体に動画を再生することができる。
```html
<a-scene>
  <a-assets>
    <video id="antarctica" autoplay loop="true" src="antarctica.mp4">
  </a-assets>

  <a-videosphere src="#antarctica"></a-videosphere>
</a-scene>
```


### 3Dモデル
BlenderやMayaなど外部のモデリングツールで制作した3Dモデルを読み込むことも可能。  
※[サンプルのCOLLADAファイル](https://github.com/aframevr/aframe/tree/master/examples/showcase/shopping/man)がA-FRAMEのリポジトリに。

```html
<a-scene>
  <a-assets>
    <a-asset-item id="man" src="man/man.dae"></a-asset-item>
  </a-assets>

  <a-collada-model src="#man"></a-collada-model>
</a-scene>
```

| ファイル形式 | タグ |
| --------- | ---- |
| [glTF](https://www.khronos.org/gltf) | &lt;a-gltf-model src="〜. gltf"&gt; |
| [COLLADA](https://ja.wikipedia.org/wiki/COLLADA) | &lt;a-collada-model src="〜.dae"&gt; |
| [OBJ](https://ja.wikipedia.org/wiki/Wavefront_.obj%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB) | &lt;a-obj-model src="〜.obj" mtl="〜.mtl"&gt; |

詳細は[公式ドキュメント](https://aframe.io/docs/0.5.0/introduction/models.html)を。


### 物理エンジン
A-FRAMEには最初から物理エンジンは搭載されていないので、別途ライブラリを読み込む必要がある。ここでは「[aframe-physics-system](https://github.com/donmccurdy/aframe-physics-system)」を利用する。

動かしたいエンティティに`dynamic-body`を、静止させておきたいエンティティに`static-body`をつければとりあえず動きます。
```html
<!DOCTYPE html>
<html>
  <head>
    <script src="js/aframe.min.js"></script>
    <script src="js/aframe-physics-system.min.js"></script>
  </head>
  <body>
    <a-scene physics="debug: false;">
      <a-box dynamic-body position="0 3 -3" rotation="0 45 0" color="#4CC3D9"></a-box>
      <a-plane static-body position="0 0 -4" rotation="-90 0 0" width="4" height="4" color="#7BC8A4"></a-plane>

      <a-sky color="#ECECEC"></a-sky>
    </a-scene>
</body>
</html>
```

### ビジュアルエディター
HTMLを書いてエンティティの座標を調整するのはさすがに気が遠くなるため、視覚的に編集が行えるツール「[A-Frame Inspector](https://aframe.io/docs/master/introduction/visual-inspector-and-dev-tools.html)」が用意されています。[デモ](https://aframe.io/aframe-inspector/example/)で実際の動きを確認できる。編集が終わったら最終的にソースコードをダウンロードすることも可能（左上にあるダウンロードボタンをクリックする）
![Inspector](https://cloud.githubusercontent.com/assets/674727/17754902/b9f6f09a-648b-11e6-8319-a4344744fed7.png)
使用するには`a-scene`にinspector属性を追加し、ライブラリを読み込むだけで良い。  起動はキーボードの `ctrl`+`alt`+`i`  （macOSは `ctrl`+`option`+`i`） を押下する。
```html
<a-scene inspector="url: https://aframe.io/releases/0.3.0/aframe-inspector.min.js">
  <!-- ここに内容 -->
</a-scene>
```

## VRをやめる
以下の設定を施すことでVRではない3D(2D)風のゲームを開発することもできる。A-FRAMEを完全にthree.jsのラッパーとして使用する。

### VRボタンを非表示
右下に表示されるメガネのようなボタンを表示したくない場合は`vr-mode-ui`属性の設定を行う。
```html
<a-scene vr-mode-ui="enabled: false"></a-scene>
```

### カメラを固定
VRは視線とカメラを連動させるものだが、`a-camera`の`look-controls-enabled`属性をfalseにすると固定させることができる。
```html
<a-camera look-controls-enabled="false">
</a-camera>
```
上記の状態でもキーボードの矢印キーやWASDで視点を移動できるが、これも`wasd-controls-enabled`属性をfalseにすると防ぐことができる。
```html
<a-camera look-controls-enabled="false" wasd-controls-enabled="false">
</a-camera>
```

### カメラ位置をコントロール
カメラの位置を指定するには、`a-camera`ではなくその外に`a-entity`タグを用意しそこで指定する。
```html
<a-entity position="0 0 5">
  <a-camera></a-camera>
</a-entity>
```

例えばズームアップしたい場合など、アングル(カメラ位置)をアニメーションさせたい場合は`a-animation`で実現できる。
```html
<a-entity position="0 0 5">
  <a-camera></a-camera>
  <a-animation attribute="position" to="0 0 0" direction="alternate" dur="2000" repeat="indefinite">
  </a-animation>
</a-entity>
```


## サンプル
### 360度イメージギャラリー
```html
<!DOCTYPE html>
<html>
<head>
  <script src="js/aframe.min.js"></script>
</head>
<body>

<a-scene>
  <a-assets>
    <audio id="seclick" src="https://cdn.aframe.io/360-image-gallery-boilerplate/audio/click.ogg" preload></audio>
    <img id="citybg" src="https://cdn.aframe.io/360-image-gallery-boilerplate/img/city.jpg">
    <img id="cubesbg" src="https://cdn.aframe.io/360-image-gallery-boilerplate/img/cubes.jpg">
    <img id="secheltbg" src="https://cdn.aframe.io/360-image-gallery-boilerplate/img/sechelt.jpg">
  </a-assets>

  <a-box      id="box"      class="btn-selector" position="-1 0.5 -3" rotation="0 45 0" color="#4CC3D9"></a-box>
  <a-sphere   id="sphere"   class="btn-selector" position="0 1.25 -5" radius="1.25" color="#EF2D5E"></a-sphere>
  <a-cylinder id="cylinder" class="btn-selector" position="1 0.75 -3" radius="0.5" height="1.5" color="#FFC65D"></a-cylinder>

  <a-sky id="sky" src="#citybg"></a-sky>

  <a-camera>
    <a-cursor id="cursor" fuse="true" fuseTimeout="1500"></a-cursor>
  </a-camera>
</a-scene>

<script>
  var currentbg = "sphere";

  var btnEl     = document.querySelectorAll('.btn-selector');
  var skyEl     = document.querySelector('#sky');
  var cursorEl  = document.querySelector('#cursor');
  var seclickEl = document.querySelector('#seclick');

  /**
   * カーソルの色とサイズを変更する
   */
  var changeRing = function(color, opt_size){
    var size = opt_size || "normal";
    var geometrys = {
            "normal": "primitive: ring; radiusInner: 0.02; radiusOuter: 0.03"
          , "big": "primitive: ring; radiusInner: 0.03; radiusOuter: 0.04"
    };

    cursorEl.setAttribute("material", "color: "+ color);   //色変更
    cursorEl.setAttribute("geometry", geometrys[size]);    //サイズ変更
  };
  
  /**
   * 背景画像を変更する
   */
  var changeBG = function(id){
    skyEl.setAttribute('src', id);
    seclickEl.play();
  };

  //-------------------------------------
  // イベント定義
  //-------------------------------------
  with(btnEl){
    //-------------------
    // クリック (選択)
    //-------------------
    addEventListener('click', function (e) {
      var id = e.target.id;

      // 現在の背景と異なる場合のみ変更する
      if( id !== currentbg ){
          if(id === "box") changeBG("#cubesbg");
          else if(id === "sphere")   changeBG("#citybg");
          else if(id === "cylinder") changeBG("#secheltbg");

          changeRing("green", "big");
          currentbg = id;
      }
    });
    //-------------------
    // カーソルが乗った
    //-------------------
    addEventListener('mouseenter', function () {
      changeRing("red", "big");
    });
    //-------------------
    // カーソルが離れた
    //-------------------
    addEventListener('mouseleave', function () {
      changeRing("black", "normal");
    });
  }
</script>

</body>
</html>
```


※公式ドキュメントの「[Building a 360° Image Gallery](https://aframe.io/docs/0.5.0/guides/building-a-360-image-gallery.html)」とは異なる方法で再現しています。