[[Home]] > [[サンプル一覧|Samples]]

# サンプル一覧

`sample/` にあるスクリプトです。composer で入れた場合は `vendor/yoya/io_jpeg/sample/` にあります。
JPEG を出力するものは、結果を標準出力に書くのでリダイレクトして使います。

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `jpegdump.php` | `[-h] [-D] [-S] -f <jpeg>` | 構造を表示する。`-D` で中身の解釈を省いて 1 セグメント 1 行、`-h` で 16 進ダンプを加える、`-S` で SOS 以降を 1 つのセグメントとして読む |
| `jpegdelmeta.php` | `-f <jpeg>` | SOI, APP0, DQT, SOFn, DHT, DRI, SOS, RSTn, EOI 以外のセグメントを消した JPEG を出力する (APP14 と APP2 も消える) |
| `jpegchunk.php` | `-f <jpeg> -s [-c] [-S]` | セグメントごとに `NN_<名前>.jc` に書き出す。`-c` では、先頭からそのセグメントまでをつないだものを `NN_<名前>.jpg` に書き出す |
| `jpegcat.php` | `<jc> [<jc2> ...]` | `.jc` を連結して出力する。長さのフィールドは中身から計算し直す |
| `jpegcolor.php` | `-f <jpeg> [-j] [-J] [-a <coltrans>] [-A] [-c <id...>]` | JFIF (APP0)、Adobe (APP14)、SOFn の色成分 ID を表示する。オプションを付けると書き換えた JPEG を出力する (下表) |
| `jpegrebuild.php` | `<jpeg>` | `IO_JPEG_Editor::rebuild()` で作り直せるセグメントを作り直して出力する |
| `jpegrepair.php` | `[-S] -f <jpeg>` | SOS の圧縮データの中で、後ろに 0x00 が続かない 0xFF に 0x00 を補う (制限は [設計](https://github.com/yoya/IO_JPEG/wiki/Design) の「既知の制限」) |

jpegcolor.php のオプションです。

| オプション | 内容 |
|---|---|
| `-j` | JFIF マーカー (APP0) が無ければ SOI の直後に足す |
| `-J` | JFIF マーカーを消す |
| `-a <coltrans>` | Adobe マーカー (APP14) を ColorTransform `<coltrans>` (0: RGB か CMYK, 1: YCbCr, 2: YCCK) で足すか差し替える。無ければ DQT の手前に入れる |
| `-A` | Adobe マーカーを消す |
| `-c <id...>` | SOFn と SOS の色成分 ID を変える。成分数と同じ長さの文字列 (`RGB`, `CMYK`) なら各文字のコード、そうでなければ `,` 区切りの数値 (`3,1,2`) |

## jpegdump.php

```
% php sample/jpegdump.php -f input.jpg
SOI:
	Start Of Image
APP0: length=16
	identifier:JFIF 
	verison:1.01
	U:1 Xd:72 Yd:72 Xt:0 Yt:0 RGB(size:0)
APP1: length=354
APP1: length=2580
APP13: length=56
APP2: length=3160
SOF0: length=17
	(Baseline DCT)
	P:8 Y:480 X:640 Nf:3
	[i=1]: C:1 H:2 V:2 Tq:0
	[i=2]: C:2 H:1 V:1 Tq:1
	[i=3]: C:3 H:1 V:1 Tq:1
DHT: length=31
	Tc:0(DC) Th:0
	Li:0 1 5 1 1 1 1 1 1 0 0 0 0 0 0 0
	Vij[i=1]:00
	Vij[i=2]:01 02 03 04 05
(omit)
DQT: length=67
	Pq:0(8-bit) Tq:0
	Q[k=0x00]:02 02 02 02 02 02 03 02
	Q[k=0x08]:02 03 05 03 03 03 05 06
(omit)
DRI: length=4
	Lr:4 Ri:40
SOS: length=(null)
	Ls:12 Ns:3
	[i=1] Cs:1 Td:0 Ta:0
	[i=2] Cs:2 Td:1 Ta:1
	[i=3] Cs:3 Td:1 Ta:1
	Ss:0 Se:63 Ah:0 Al:0
	(Huffman Encoded Data len:2121)
RST0: length=(null)
	(Huffman Encoded Data len:)2081
(omit)
EOI:
	End Of Image
```

## メタデータの削除

```
% php sample/jpegdelmeta.php -f input.jpg > output.jpg
% php sample/jpegdump.php -D -f output.jpg
SOI:
APP0: length=16
SOF0: length=17
DHT: length=31
(omit)
```

## 分割と連結

```
% php sample/jpegchunk.php -s -f input.jpg
% ls
00_SOI.jc	08_DHT.jc	16_RST1.jc	24_RST1.jc	32_RST1.jc	40_RST1.jc
01_APP0.jc	09_DHT.jc	17_RST2.jc	25_RST2.jc	33_RST2.jc	41_RST2.jc
02_APP1.jc	10_DHT.jc	18_RST3.jc	26_RST3.jc	34_RST3.jc	42_RST3.jc
(omit)
% php sample/jpegcat.php *.jc > output.jpg   # 元と同じバイト列になる
```

## 色の情報

```
% php sample/jpegcolor.php -f input.jpg
APP0:
	identifier:JFIF 
	verison:1.01
	U:1 Xd:72 Yd:72 Xt:0 Yt:0 RGB(size:0)
SOF0:
	ComponentID: 1 2 3 
% php sample/jpegcolor.php -f input.jpg -a 0 > output.jpg
% php sample/jpegcolor.php -f output.jpg
APP0:
	identifier:JFIF 
	verison:1.01
	U:1 Xd:72 Yd:72 Xt:0 Yt:0 RGB(size:0)
APP14:
	ID:Adobe Version:100 Flag0:0x4000 Flag1:0x0000 ColorTransform:0(RGB or CMYK)
SOF0:
	ComponentID: 1 2 3 
```

## 作り直し

```
% php sample/jpegrebuild.php input.jpg > output.jpg   # 元と同じバイト列になる
```
