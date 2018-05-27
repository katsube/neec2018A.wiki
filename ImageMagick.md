## 目次
1. [主要なコマンド](#主要なコマンド)
    1. [identify](#identify)
    1. [convert](#convert)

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

