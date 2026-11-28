# 紹介

IO_JPEG は、JPEG ファイルをマーカーで区切ったセグメント (チャンク) 単位で解釈・ダンプ・編集する PHP ライブラリです。
セグメントの列を読み、量子化テーブルやハフマンテーブル、画像の大きさなどを必要になったときだけ値に直します。編集したセグメントの列は JPEG に書き戻せます。
バイト・ビット単位の読み書きに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.4 以降と IO_Bit (3.x か 4.x) が必要です。

```
% composer require yoya/io_jpeg
```

include_path に置く場合は、IO_Bit と一緒に `IO/` を置きます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_JPEG.git
% cp -r IO_Bit/IO IO_JPEG/IO <PHP_INCLUDE_DIR>/.
```

## できること

- セグメントの列を読む。SOS 以降の圧縮データは RST0〜7 ごとに分けるか、まとめて 1 つにするかを選べる
- APP0 (JFIF), APP14 (Adobe), SOF0〜7, DHT, DQT, SOS, DRI の中身を値に直す
- 編集していなければ元と同じバイト列に書き戻せる。値を変えたセグメントだけ作り直す
- セグメントの追加・差し替え・削除 (`IO_JPEG_Editor`)
- 構造のダンプ
- メタデータの削除、セグメントへの分割と連結、JFIF・Adobe マーカーや色成分 ID の書き換え ([[サンプル一覧|Samples]])

画素のデコードやエンコードはしません。

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_JPEG/wiki/Design) | クラスの構成、セグメントの持ち方と値に直したプロパティ、parse / build の流れ、実装の詳細、既知の制限 |
| [利用方](https://github.com/yoya/IO_JPEG/wiki/Usage) | 読む・メタデータを消す・セグメントを足す・値を変えて書き戻すコード例 |
| [機能](https://github.com/yoya/IO_JPEG/wiki/API) | クラスごとのメソッドとプロパティの一覧 |
| [サンプル一覧](https://github.com/yoya/IO_JPEG/wiki/Samples) | `sample/` のスクリプトの使い方 |
| [JPEG 形式](https://github.com/yoya/IO_JPEG/wiki/Format) | JPEG の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_Exif](https://github.com/yoya/IO_Exif/wiki) | APP1 に入る Exif |
| [IO_ICC](https://github.com/yoya/IO_ICC/wiki) | APP2 に入る ICC プロファイル |

ほかの画像の形式: [IO_PNG](https://github.com/yoya/IO_PNG/wiki), [IO_JPEGXR](https://github.com/yoya/IO_JPEGXR/wiki), [IO_JPEG2000](https://github.com/yoya/IO_JPEG2000/wiki), [IO_GIF](https://github.com/yoya/IO_GIF/wiki), [IO_TIFF](https://github.com/yoya/IO_TIFF/wiki), [IO_WebP](https://github.com/yoya/IO_WebP/wiki), [IO_HEIF](https://github.com/yoya/IO_HEIF/wiki), [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php tests/run.php
```

IO_Bit は vendor/ (composer install) か include_path から読みます。composer install していなければ `php -d include_path=.:../IO_Bit tests/run.php` のようにします。失敗すると終了コード 1 を返します。
