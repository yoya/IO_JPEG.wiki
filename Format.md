[[Home]] > [[JPEG 形式|Format]]

# JPEG 形式

JPEG ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_JPEG で読みたい人は「レベル 3」から読んでください。
IO_JPEG での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | JPEG を使ったことがある人 | JPEG とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | マーカーの見分け方と、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | 各セグメントのフィールド、圧縮データの区切り方、APPn の中身 |
| 4. 実務 | 実際のファイルを扱う人 | 読む順序、プログレッシブ、色空間、落とし穴、安全、道具 |

例に使う `small.jpg` は、ImageMagick で作った 16x16 のグラデーション画像 (653 バイト、ベースライン、4:2:0) です。
`rst.jpg` は、32x16 の画像を libjpeg-turbo の `cjpeg -quality 75 -restart 1B` で、1 MCU ごとに RST マーカーを入れて作ったもの (689 バイト) です。

# レベル 1: 入門

## JPEG とは

JPEG は、写真などの自然画像を、少しの劣化と引き換えに小さく圧縮する形式です。
名前は、規格を作った委員会 Joint Photographic Experts Group から来ています。規格は ITU-T T.81 (1992 年 9 月、CCITT 勧告) と、同じ内容の ISO/IEC 10918-1 です。

T.81 が決めているのは圧縮のしかたと、圧縮したデータの並び (マーカーとセグメント) です。
色空間や解像度は T.81 では決めていないので、ファイルとしてやりとりするための約束が別にあります。

| 約束 | 置き場所 | 内容 |
|---|---|---|
| JFIF (JPEG File Interchange Format) | APP0 | 色空間 (YCbCr かグレー)、解像度、サムネイル。1992 年に C-Cube Microsystems の Eric Hamilton がまとめ、2011 年に ITU-T T.871 になった |
| Exif | APP1 | デジタルカメラの撮影情報。中は TIFF の形 ([IO_Exif の Exif 形式](https://github.com/yoya/IO_Exif/wiki/Format)) |
| ICC プロファイル | APP2 | 色の解釈 ([IO_ICC の ICC 形式](https://github.com/yoya/IO_ICC/wiki/Format)) |
| Adobe | APP14 | 色変換の有無 (RGB・CMYK を YCbCr・YCCK にしたか)。ITU-T T.872 |

## 全体の形

JPEG は、「マーカー」で始まる部品 (セグメント) の列です。

![JPEG ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG/images/jpeg-overview.svg)

1. **SOI** (Start Of Image): ファイルの始まり。
2. **テーブル類とフレームヘッダ**: 量子化テーブル (DQT)、ハフマンテーブル (DHT)、画像の大きさと色成分 (SOF)、メタデータ (APPn) など。
3. **スキャン**: スキャンヘッダ (SOS) と、その後に続く圧縮データ。
4. **EOI** (End Of Image): ファイルの終わり。

圧縮データには長さが書かれていません。次のマーカーが来たところで終わります。

# レベル 2: 基礎

## マーカーは 0xFF で始まる

マーカーは 2 バイトで、1 バイト目は必ず 0xFF、2 バイト目が種類を表します (0x00 と 0xFF 以外)。

| マーカー | 名前 | 長さを持つか | 内容 |
|---|---|---|---|
| `FF D8` | SOI | 持たない | 画像の始まり |
| `FF E0`〜`FF EF` | APP0〜APP15 | 持つ | アプリケーション用 (JFIF, Exif, ICC など) |
| `FF FE` | COM | 持つ | コメント |
| `FF DB` | DQT | 持つ | 量子化テーブル |
| `FF C4` | DHT | 持つ | ハフマンテーブル |
| `FF C0`〜`FF CF` (C4, C8, CC を除く) | SOF0〜SOF15 | 持つ | フレームヘッダ (大きさ、成分、符号化方式) |
| `FF DD` | DRI | 持つ | リスタート間隔 |
| `FF DA` | SOS | 持つ (ヘッダの分だけ) | スキャンヘッダ。この後に圧縮データが続く |
| `FF D0`〜`FF D7` | RST0〜RST7 | 持たない | 圧縮データの区切り |
| `FF D9` | EOI | 持たない | 画像の終わり |

長さを持つマーカーの後には、2 バイトの長さと中身が続きます。これを「マーカーセグメント」と呼びます。

## 数はビッグエンディアン

2 バイトの数は、上の桁のバイトが先に来ます (ビッグエンディアン)。たとえば `00 11` は 17 です。
長さは、長さのフィールド自身の 2 バイトを含み、マーカーの 2 バイトは含みません。

## 実際のバイト列

`small.jpg` を `xxd` で見ると、先頭はこうなっています。

```
00000000: ffd8 ffe0 0010 4a46 4946 0001 0100 0001  ......JFIF......
00000010: 0001 0000 ffdb 0043 0008 0606 0706 0508  .......C........
```

- `ff d8` が SOI です。
- `ff e0` が APP0 で、長さ `00 10` (16) の中身は `JFIF\0`、版 1.01、単位 0、密度 1x1、サムネイル 0x0 です。
- 20 (0x14) バイト目の `ff db` が DQT で、長さは `00 43` (67) です。

ファイルの最後はスキャンです。

```
00000261: ffda 000c 0301 0002 1103 1100 3f00 e03e  ............?..>
00000271: d3ef 47da 7deb 1bed 5ef4 7dab debe 9bfd  ..G.}...^.}.....
00000281: 51fe e9f5 ff00 eb47 f78f ffd9            Q......G....
```

`ff da` (SOS) の長さ `00 0c` (12) のスキャンヘッダの後、`e0 3e` から 28 バイトが圧縮データで、最後の `ff d9` が EOI です。
圧縮データの中の `ff 00` はマーカーではありません (レベル 3 の「バイトスタッフィング」)。

## IO_JPEG で見る

`sample/jpegdump.php` は、セグメントを先頭から順に表示します ([[サンプル一覧|Samples]])。`-D` を付けると 1 セグメント 1 行です。

```
% php sample/jpegdump.php -D -f small.jpg
SOI:
APP0: length=16
DQT: length=67
DQT: length=67
SOF0: length=17
DHT: length=31
DHT: length=181
DHT: length=31
DHT: length=181
SOS: length=(null)
EOI:
```

`-D` を付けなければ中身も表示します。SOF0 の部分はこうなります。

```
SOF0: length=17
	(Baseline DCT)
	P:8 Y:16 X:16 Nf:3
	[i=1]: C:1 H:2 V:2 Tq:0
	[i=2]: C:2 H:1 V:1 Tq:1
	[i=3]: C:3 H:1 V:1 Tq:1
```

IO_JPEG は SOS と RST を長さを持たないものとして扱うので、`length=(null)` と出ます。

# レベル 3: 詳細

## マーカーセグメントと SOF0

![マーカーセグメントの形と SOF0 のバイト配置](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG/images/jpeg-sof0.svg)

IO_JPEG は、マーカーの 2 バイト目を `marker`、長さを `length`、長さの後ろの中身を `data` に持ちます ([[設計|Design]] の「セグメントの持ち方」)。
以下の表の位置は、長さのフィールドの直後 (`data` の先頭) を 0 とします。

## SOF0〜SOF15 (フレームヘッダ)

| 位置 | 大きさ | 内容 | IO_JPEG のキー |
|---|---|---|---|
| 0 | 1 | P: 標本の精度 (ビット数。ベースラインは 8) | `P` |
| 1 | 2 | Y: 高さ (行数)。0 なら最初のスキャンの後の DNL で決まる | `Y` |
| 3 | 2 | X: 幅 | `X` |
| 5 | 1 | Nf: 成分の数 | `Nf` |
| 6 | 3 × Nf | 成分ごとに、C (成分 ID) 1 バイト、H・V (標本化係数) 4 ビットずつ、Tq (量子化テーブル番号) 1 バイト | `C`, `H`, `V`, `Tq` (配列) |

SOF の番号は符号化方式を表します。

| マーカー | 方式 | ハフマン / 算術 |
|---|---|---|
| SOF0 | ベースライン DCT | ハフマン |
| SOF1 | 拡張シーケンシャル DCT (精度 12 ビットなど) | ハフマン |
| SOF2 | プログレッシブ DCT | ハフマン |
| SOF3 | ロスレス | ハフマン |
| SOF5〜7 | 階層方式 (差分) の SOF1〜3 | ハフマン |
| SOF9〜11 | SOF1〜3 と同じ | 算術 |
| SOF13〜15 | SOF5〜7 と同じ | 算術 |

今の JPEG ファイルのほとんどは SOF0 か SOF2 です。

H と V の比で、色差の間引き方が決まります。輝度 (成分 1) が `H:2 V:2`、色差が `H:1 V:1` なら、色差は縦横とも半分 (4:2:0) です。
複数の成分を 1 つのスキャンに入れるとき、MCU (最小符号化単位) は、成分ごとに H×V 個の 8x8 ブロックを集めたものです。`small.jpg` では輝度 4 個と色差 1 個ずつで、16x16 画素が 1 MCU です。

## DQT (量子化テーブル)

1 つのセグメントに、次の組をいくつも並べられます。

| 位置 | 大きさ | 内容 | IO_JPEG のキー |
|---|---|---|---|
| 0 | 4 ビット | Pq: 要素の精度 (0: 8 ビット, 1: 16 ビット) | `Pq` (配列) |
| 0 | 4 ビット | Tq: テーブル番号 (0〜3) | `Tq` (配列) |
| 1 | 64 または 128 | 64 個の要素。ジグザグ順 | `Q` (64 要素の配列の配列) |

要素はジグザグ順 (左上の直流成分から、斜めに高い周波数へ) に並んでいます。IO_JPEG の `Q` もファイルの順のままです。

## DHT (ハフマンテーブル)

| 位置 | 大きさ | 内容 | IO_JPEG のキー |
|---|---|---|---|
| 0 | 4 ビット | Tc: 種類 (0: DC, 1: AC) | `Tc` (配列) |
| 0 | 4 ビット | Th: テーブル番号 (0〜3) | `Th` (配列) |
| 1 | 16 | L1〜L16: 長さ 1〜16 ビットの符号の数 | `L` (配列の配列) |
| 17 | L1+…+L16 | 各符号に対応する値 (短い符号の分から順に) | `V` |

IO_JPEG の `L` と `V` の添字は 0 から数えます。ダンプの `Vij[i=1]` は、長さ 2 ビットの符号の値です。

## SOS (スキャンヘッダ)

| 位置 | 大きさ | 内容 | IO_JPEG のキー |
|---|---|---|---|
| 0 | 1 | Ns: このスキャンの成分の数 (1〜4) | `Ns` |
| 1 | 2 × Ns | 成分ごとに、Cs (成分 ID) 1 バイト、Td (DC テーブル番号)・Ta (AC テーブル番号) 4 ビットずつ | `Cs`, `Td`, `Ta` (配列) |
| 1+2Ns | 1 | Ss: スペクトル選択の始まり (シーケンシャルは 0) | `Ss` |
| 2+2Ns | 1 | Se: スペクトル選択の終わり (シーケンシャルは 63) | `Se` |
| 3+2Ns | 4 ビット | Ah: 逐次近似の上位ビット位置 | `Ah` |
| 3+2Ns | 4 ビット | Al: 逐次近似の下位ビット位置 | `Al` |

この後に、長さに含まれない圧縮データが続きます。
IO_JPEG では、SOS の `data` に長さのフィールド (`Ls`) から圧縮データの終わりまでが入り、`_parseChunkDetail()` で `Ls` 以下と `huffmanData` に分けます。

## DRI (リスタート間隔)

| 位置 | 大きさ | 内容 | IO_JPEG のキー |
|---|---|---|---|
| 0 | 2 | Ri: 何 MCU ごとに RST マーカーを入れるか (0 なら入れない) | `Ri` |

## 圧縮データの区切り方

圧縮データは長さを持たないので、0xFF の次のバイトを見て終わりを探します。

![スキャンの中の圧縮データ、バイトスタッフィング、RST マーカー](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG/images/jpeg-scan.svg)

- **バイトスタッフィング**: 圧縮データの中に 0xFF ができたら、エンコーダはその後に 0x00 を足します。デコーダは `FF 00` を 0xFF 1 バイトとして読みます。
- **RST マーカー**: DRI で間隔を決めると、その数の MCU ごとに RST0, RST1, …, RST7, RST0, … と順に入ります。RST の後は予測 (DC 成分の差分) をやり直すので、途中でデータが壊れても次の RST から復帰できます。
- **埋め草 (fill byte)**: マーカーの前には 0xFF をいくつでも置けます。

IO_JPEG は、既定では RST ごとに別のセグメント (`RST0` など) にし、`parse()` の 3 つ目の引数を `false` (`jpegdump.php -S`) にすると SOS から最後までを 1 つにします。

```
% php sample/jpegdump.php -D -f rst.jpg | tail -4
DRI: length=4
SOS: length=(null)
RST0: length=(null)
EOI:
```

埋め草の数は `fillLength` に持ち、書き出すときに同じ数だけ書き戻します。

## APP0 (JFIF)

| 位置 | 大きさ | 内容 | IO_JPEG のキー |
|---|---|---|---|
| 0 | 5 | `JFIF\0` | `identifier` |
| 5 | 2 | 版 (上位・下位 1 バイトずつ。`01 02` なら 1.02) | `version` (`"1.02"` の形の文字列) |
| 7 | 1 | 単位 (0: 縦横比だけ, 1: dpi, 2: dots/cm) | `U` |
| 8 | 2 | 横の密度 | `Xd` |
| 10 | 2 | 縦の密度 | `Yd` |
| 12 | 1 | サムネイルの幅 | `Xt` |
| 13 | 1 | サムネイルの高さ | `Yt` |
| 14 | 3 × Xt × Yt | サムネイルの RGB | `RGB` |

JFIF では、この APP0 は SOI の直後に置きます。識別子が `JFXX\0` の APP0 は JFIF の拡張 (JPEG などで符号化したサムネイル) で、IO_JPEG では `identifier` の後の 1 バイトを `extension_code`、残りを `extension_data` に入れます。

## APP14 (Adobe)

| 位置 | 大きさ | 内容 | IO_JPEG のキー |
|---|---|---|---|
| 0 | 5 | `Adobe` | `ID` |
| 5 | 2 | 版 | `Version` |
| 7 | 2 | フラグ 0 | `Flag0` |
| 9 | 2 | フラグ 1 | `Flag1` |
| 11 | 1 | 色変換 (0: 変換なし。3 成分なら RGB、4 成分なら CMYK / 1: YCbCr / 2: YCCK) | `ColorTransform` |

T.872 が決めているのは、先頭 6 バイトが `Adobe\0` であること (6 バイト目の 0 は版の上位バイトに当たります) と、12 バイト目 (位置 11) の色変換だけです。版とフラグの意味は決めておらず、読み飛ばしてよいとしています。

## そのほかの APPn

APPn の中身は、先頭の識別子で見分けます。IO_JPEG はこれらをバイト列 (`data`) のまま持ちます。

| マーカー | 先頭 | 内容 |
|---|---|---|
| APP1 | `Exif\0\0` | Exif。後ろは TIFF の形 ([IO_Exif の Exif 形式](https://github.com/yoya/IO_Exif/wiki/Format)) |
| APP1 | `http://ns.adobe.com/xap/1.0/\0` | XMP (XML のメタデータ) |
| APP2 | `ICC_PROFILE\0` | ICC プロファイル。続く 2 バイトが通し番号 (1 から) と総数で、64 KB を超えるプロファイルは複数の APP2 に分ける |
| APP2 | `MPF\0` | マルチピクチャ (CIPA DC-007) |
| APP13 | `Photoshop 3.0\0` | Photoshop の情報 (IPTC など) |

`exif.jpg` (`rst.jpg` に exiftool で Make・Model とコメントを足したもの) では、APP0 の後に APP1 と COM が入ります。

```
% php sample/jpegdump.php -D -f exif.jpg | head -5
SOI:
APP0: length=16
APP1: length=126
COM: length=7
DQT: length=67
```

# レベル 4: 実務

## 仕様どおりの読み方

1. SOI を確かめる。
2. マーカーを読み、長さを持つものは長さの分だけ読む (知らないマーカーも長さで読み飛ばせる)。
3. SOS の後は、0xFF の次が 0x00 でも RST0〜7 でもないところまでを圧縮データとして読む。
4. EOI で終わる。

EOI の後ろにデータが付いていることがあります (スマートフォンの写真に付く付加データなど)。
IO_JPEG の `parse()` は既定で EOI で止まり、2 つ目の引数を `false` にすると最後まで読みます。`jpegdump.php` は最後まで読むので、EOI の後ろの、0xFF でないバイトについて `WARNING: parse marker1=...` を出します。

## プログレッシブ JPEG

SOF2 のファイルは、スキャンが何回もあり、スキャンの間に DHT が入ります。
スキャンごとに Ss〜Se (どの係数か) と Ah・Al (何ビット目か) が変わり、粗い画像から順に細かくなります。

```
% cjpeg -quality 75 -progressive -outfile prog.jpg rgb.ppm
% php sample/jpegdump.php -D -f prog.jpg | tr '\n' ' '
SOI: APP0: length=16 DQT: length=67 DQT: length=67 SOF2: length=17 DHT: length=22 DHT: length=21 SOS: length=(null) DHT: length=21 SOS: length=(null) …
```

IO_JPEG は SOS を次のマーカーで切るので、スキャンが何回あっても読めます。

## 色空間の決まり方

T.81 は色空間を決めていないので、デコーダは次の順で推測するのが普通です。

- JFIF (APP0) があれば、1 成分はグレー、3 成分は YCbCr。
- Adobe (APP14) があれば、その色変換の値に従う (3 成分の 0 は RGB、4 成分の 0 は CMYK、2 は YCCK)。
- どちらも無ければ、成分 ID (`C`) が `R` `G` `B` (0x52 0x47 0x42) なら RGB と見る実装がある。それ以外の 3 成分は YCbCr と見るのが普通。

Adobe の CMYK JPEG は値を反転して入れていることが多いので、APP14 を消すと色が反転して見えることがあります。
`jpegdelmeta.php` は APP14 も ICC プロファイルの APP2 も消すので、このような色の変化に気を付けます ([[サンプル一覧|Samples]])。

## よくある落とし穴

- **向き**: カメラの写真は、画素は横のまま入れ、Exif の Orientation で回転を指示することがあります。メタデータを消すと向きが変わって見えます。
- **画像の大きさ**: 大きさは SOF にあります。SOF の Y が 0 のとき (DNL を使うとき) は、最初のスキャンの後まで高さが分かりません。
- **APP の 64 KB 制限**: 長さは 2 バイトなので、1 つのセグメントは 65535 バイトまでです。大きな ICC プロファイルや XMP は分けて入れます。
- **壊れた圧縮データ**: エスケープされていない 0xFF があると、マーカーと区別できません。

## 安全

JPEG を読むプログラムでは、次の点に気を付けます。

- **大きさの検査**: 幅・高さは最大 65535 なので、小さなファイルが巨大な画像に展開されることがあります。展開の前に画素数の上限を確かめます。
- **長さの検査**: セグメントの長さが 2 未満のときや、ファイルの終わりを越えるときを扱います。
- **テーブルの検査**: ハフマンテーブルの符号の数の合計、量子化テーブルの番号、SOS が指す成分やテーブルが SOF・DHT と合っているかを確かめます。
- **メタデータ**: Exif には GPS の位置や機器の情報が入ります。公開する前に消すかを考えます。
- **EOI の後ろ**: EOI の後ろに別のファイル (ZIP など) を付けて、両方として読めるファイルを作れます。

## 道具

| 道具 | 使い方 |
|---|---|
| `exiftool -v3 file.jpg` | セグメントの一覧と中身を 16 進付きで出す |
| `djpeg -verbose -verbose file.jpg > /dev/null` | libjpeg が読んだテーブルやフレームの情報を出す |
| `jpegtran -copy none file.jpg > out.jpg` | 画質を変えずにメタデータを消す |
| `jpegtran -progressive file.jpg > out.jpg` | 画質を変えずにプログレッシブにする |
| `magick identify -verbose file.jpg` | 大きさ、色空間、標本化係数、推定画質 |
| `xxd file.jpg` | バイト列をそのまま見る |
| `php sample/jpegdump.php -f file.jpg` | IO_JPEG でセグメントを先頭から順に出す (`-h` で 16 進ダンプ付き) |

## IO_JPEG でどこまで読めるか

- セグメントの列は、どのマーカーでも読めます (長さで読み飛ばす)。
- 中身を値に直すのは APP0 (JFIF・JFXX), APP14 (Adobe), SOF0〜3, SOF5〜7, DHT, DQT, SOS, DRI, RST0〜7 です。SOF9〜15 (算術符号), DAC, DNL, COM, APP1 などはバイト列のままです。
- 画素のデコード・エンコードはしません。

そのほかの制限は [[設計|Design]] の「既知の制限」にあります。

## 仕様

- [ITU-T T.81](https://www.itu.int/rec/T-REC-T.81) (JPEG 本体。ISO/IEC 10918-1)
- [ITU-T T.871](https://www.itu.int/rec/T-REC-T.871) (JFIF。ISO/IEC 10918-5)
- [ITU-T T.872](https://www.itu.int/rec/T-REC-T.872-201206-I) (APP14 の色変換。ISO/IEC 10918-6)
- [ITU-T T.84](https://www.itu.int/rec/T-REC-T.84-199607-I/en) (JPEG の拡張。マーカーの割り当ての追加)
- [JFIF 1.02](https://www.w3.org/Graphics/JPEG/jfif3.pdf) (Eric Hamilton による元の文書)
