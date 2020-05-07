# OGP イメージ作成メモ

## OGP の推奨サイズ

* Facebook, Twitter 1200x630 (1.91:1 に収まるように周囲をカット)
* はてブ 1200x840 (1.43:1 に収まるように右端/下端(?)をカット)
* Line 正方形に加工される(周囲をカット)

## 今回つくる OGP 画像の仕様（というか願望）

* サイズは 1200x840 ただし、中心 840x630 に主要な情報を入れる
* 中心に対象の本の表紙(500x800)を縮小して入れる（影もつける）
  * 縮小後のサイズは高さ600 -> (375x600)
* その左右の後ろ側（縦位置は中心より少し上）に別の本の表紙を縮小して入れる（処理順番としてはこっちのほうが先か？）
  * 縮小後のサイズは高さを 0.75 して 450 -> (281x450)
* 5冊分の表紙がそろったら、さらに左右に入れる

## 3 冊版の作成手順

ImageMagick を使用

```
convert -size 1200x840 tile:granite: \
  "(" soft.png -resize 281x450 -repage +272+170 ")" \
  "(" +clone -background black  -shadow 100x3+0+0 ")" +swap \
  "(" mngr.png -resize 281x450 -repage +646+170 ")" \
  "(" +clone -background black  -shadow 100x3+0+0 ")" +swap \
  "(" prog.png -resize 375x600 -repage +412+120 ")" \
  "(" +clone -background black  -shadow 100x3+0+0 ")" +swap \
  -layers merge out.png
```

## 5 冊版の作成手順

`soft.png` と `mngr.png` の位置が少し内側に寄っているので注意。

```
convert -size 1200x840 tile:granite: \
  "(" game1.png -resize 211x337 -repage +248+208 ")" \
  "(" +clone -background black  -shadow 100x3+0+0 ")" +swap \
  "(" game2.png -resize 211x337 -repage +740+208 ")" \
  "(" +clone -background black  -shadow 100x3+0+0 ")" +swap \
  "(" soft.png -resize 281x450 -repage +318+170 ")" \
  "(" +clone -background black  -shadow 100x3+0+0 ")" +swap \
  "(" mngr.png -resize 281x450 -repage +600+170 ")" \
  "(" +clone -background black  -shadow 100x3+0+0 ")" +swap \
  "(" prog.png -resize 375x600 -repage +412+120 ")" \
  "(" +clone -background black  -shadow 100x3+0+0 ")" +swap \
  -layers merge out.png
```

## GitHub の OGP

なぜか GitHub の OGP は 1280×640 らしい

サイズを 1280x640 にして、Xを +40 、 Y を -100 する。

```
#!/bin/bash

# required ImageMagick
# sudo apt install imagemagick

cd $(dirname $0)
cd ../docs/images

export LANG="ja_JP.UTF-8"

BASEDIR="../../src"

# usage: create_ogp_image top.png left.png right.png output.png
function create_ogp_image() {
    convert -size 1280x640 tile:granite: \
        "(" "$2" -resize 281x450 -repage +312+70 ")" \
        "(" +clone -background black  -shadow 100x3+0+0 ")" +swap \
        "(" "$3" -resize 281x450 -repage +686+70 ")" \
        "(" +clone -background black  -shadow 100x3+0+0 ")" +swap \
        "(" "$1" -resize 375x600 -repage +452+20 ")" \
        "(" +clone -background black  -shadow 100x3+0+0 ")" +swap \
        -layers merge "$4"
}

create_ogp_image "$BASEDIR/prog/prog.png" "$BASEDIR/soft/soft.png" "$BASEDIR/mngr/mngr.png" prog97_ghogp.png
```

できた画像をリポジトリの settings からアップロードする
