## 目次
1. [主要なコマンド](#主要なコマンド)
    1. [identify](#identify)
    1. [convert](#convert)
        1. [ファイル形式を変更](#ファイル形式を変更)
        1. [ファイルの解像度を変更](#ファイルの解像度を変更)
        1. [新規に画像を作成する](#新規に画像を作成する)
        1. [画像の背景色を透過させる](#画像の背景色を透過させる)
        1. [画像に文字を挿入する](#画像に文字を挿入する)
    1. [composite](#composite)

## 主要なコマンド
### identify
画像の解像度やファイルサイズなどを表示します。
```bash
$ identify food.png 
food.png PNG 194x129 194x129+0+0 8-bit DirectClass 46.3KB 0.000u 0:00.000
```
`-verbose`オプションをつけると更に詳細な情報が得られます。

### convert
ファイル形式の変換や、拡大縮小、画像の編集など様々なことが行えるコマンドです。

#### ファイル形式を変更
PNGファイルをJPEG形式へ変換します。これはImageMagickがファイル名の拡張子を見て自動的に判定してくれます。逆に言えば拡張子が必須となります。
```bash
$ convert food.png food.jpg

# identifyコマンドで確認するとJPEG形式であることがわかる
$ identify food.jpg
food.jpg JPEG 194x129 194x129+0+0 8-bit DirectClass 12.8KB 0.000u 0:00.000
```

#### ファイルの解像度を変更
次のコマンドで横幅を100pixにリサイズできます（縦はアスペクト比に応じて自動的に）。
```bash
$ convert food.png -resize 100x food2.png

$ identify food2.png 
food2.png PNG 100x66 100x66+0+0 8-bit DirectClass 13.9KB 0.000u 0:00.000
```

| オプション | 意味     |
|:-------:|-----------|
| 100x    | 横を100pix, 縦は自動|
| x100    | 横は自動, 縦は100pix|
| 200x100 | 横は200pix, 縦は100pix|

#### 新規に画像を作成する
以下のコマンドで横幅300pix、高さ200pix、背景色が青色の画像を作成できます。色名にはRGB値を指定することも可能。
```bash
$ convert -size 300x200 xc:blue blue.png
```

#### 画像に図形を描写する
直線を引きます。`-stroke`オプションで色を、`-strokewidth`で先の太さを指定できます。
```bash
# ベースとなる真っ白な画像を作成
$ convert -size 300x200 xc:white base.png

# 直線を描画
$ convert -draw 'line 0,0 50,50' base.png out.png
```
`-draw`の部分を
* `rectangle`で四角形
* `circle`で円（中心座標と円周上の座標を指定）

#### 画像の背景色を透過させる
```bash
# ベースとなる真っ白な画像を作成
$ convert -size 300x300 xc:white base.png

# 円を描画
$ convert -draw 'circle 80,80 100,100' base.png out.png

# 透過させる
$ convert -transparent white out.png out2.png 
```


#### 画像に文字を挿入する
以下のコマンドで、`hello.png`に「こんにちは」という文字列を書き込むことができます。
```bash
$ convert -font (フォントの場所) -size 300x200 -pointsize 30 label:'こんにちは' hello.png
```

今回の環境ではフォントは`/usr/share/fonts/`配下に保存されています。

* 日本語フォント
    * ゴシック /usr/share/fonts/ipa-gothic/ipag.ttf
    * 明朝体 /usr/share/fonts/ipa-mincho/ipam.ttf


### composite
2つ以上の画像を重ね合わせ、1つの画像に合成することができます。
```bash
$ composite -compose over (ファイル1) (ファイル2) ... (ファイルn) (出力先ファイル)
```
* `-watermark`オプションにパーセンテージを指定すると、透明度を指定できます


