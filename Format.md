[[Home]] > [[JPEG 形式|Format]]

# JPEG 形式

JPEG ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_JPEG で読みたい人は「レベル 3」から読んでください。
IO_JPEG での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | JPEG を使ったことがある人 | JPEG とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | マーカーの見分け方と、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | マーカーの全一覧と IO_JPEG での扱い、符号化方式と SOF、各セグメントのフィールド、パラメータの値の範囲、ハフマンテーブルの決まり、特別な値、圧縮データの区切り方、APPn ごとの中身 (Exif, XMP, ICC, MPF, Ducky, IPTC など) |
| 4. 実務 | 実際のファイルを扱う人 | 読む順序、プログレッシブ、色空間、落とし穴、安全、実装の癖と脆弱性、道具、うんちく |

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

1. SOI (Start Of Image): ファイルの始まり。
2. テーブル類とフレームヘッダ: 量子化テーブル (DQT)、ハフマンテーブル (DHT)、画像の大きさと色成分 (SOF)、メタデータ (APPn) など。
3. スキャン: スキャンヘッダ (SOS) と、その後に続く圧縮データ。
4. EOI (End Of Image): ファイルの終わり。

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
ここに無いマーカーも含めた一覧は、レベル 3 の「マーカーの一覧」にあります。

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

## マーカーの一覧

マーカーの 2 バイト目の割り当ては、次の図のとおりです (T.81 の表 B.1 と、その後の拡張)。

![マーカーの 2 バイト目の割り当て](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG/images/jpeg-markers.svg)

| マーカー | 名前 | 長さ | 内容 | 規格 | IO_JPEG での扱い |
|---|---|---|---|---|---|
| `FF 00` | (マーカーではない) | | 圧縮データの中の 0xFF のエスケープ | T.81 | 圧縮データの一部として読む |
| `FF 01` | TEM | 無し | 算術符号の中で一時的に使う | T.81 | 名前は無く `0x01`。ほかと同じく長さを読むので、本物の TEM が来ると読み違える |
| `FF 02`〜`FF BF` | RES | | 予約 | T.81 | 名前は無く `0x02` など。長さで読み飛ばす |
| `FF C0`〜`FF C3` | SOF0〜SOF3 | 有り | フレームヘッダ (ハフマン、非差分) | T.81 | 値に直す |
| `FF C4` | DHT | 有り | ハフマンテーブル | T.81 | 値に直す |
| `FF C5`〜`FF C7` | SOF5〜SOF7 | 有り | フレームヘッダ (ハフマン、差分) | T.81 | 値に直す |
| `FF C8` | JPG | | JPEG の拡張用に予約 | T.81 | バイト列のまま |
| `FF C9`〜`FF CB` | SOF9〜SOF11 | 有り | フレームヘッダ (算術、非差分) | T.81 | バイト列のまま |
| `FF CC` | DAC | 有り | 算術符号の条件 | T.81 | バイト列のまま |
| `FF CD`〜`FF CF` | SOF13〜SOF15 | 有り | フレームヘッダ (算術、差分) | T.81 | バイト列のまま |
| `FF D0`〜`FF D7` | RST0〜RST7 | 無し | リスタート (圧縮データの区切り) | T.81 | 次のマーカーまでの圧縮データを持つ |
| `FF D8` | SOI | 無し | 画像の始まり | T.81 | 長さ無しで読む |
| `FF D9` | EOI | 無し | 画像の終わり | T.81 | 長さ無しで読む。`parse()` は既定でここで止まる |
| `FF DA` | SOS | 有り | スキャンヘッダ (後に圧縮データ) | T.81 | 値に直す。圧縮データまで 1 つのセグメントにする |
| `FF DB` | DQT | 有り | 量子化テーブル | T.81 | 値に直す |
| `FF DC` | DNL | 有り | 行数 (SOF の高さが 0 のとき) | T.81 | バイト列のまま |
| `FF DD` | DRI | 有り | リスタート間隔 | T.81 | 値に直す |
| `FF DE` | DHP | 有り | 階層方式の全体の大きさ | T.81 | バイト列のまま |
| `FF DF` | EXP | 有り | 階層方式の参照成分の拡大 | T.81 | バイト列のまま |
| `FF E0` | APP0 | 有り | JFIF, JFXX など | T.81, T.871 | 値に直す (JFIF, JFXX) |
| `FF E1`〜`FF ED` | APP1〜APP13 | 有り | アプリケーション用 (下の「APPn の使われ方」) | T.81 | バイト列のまま |
| `FF EE` | APP14 | 有り | Adobe の色変換など | T.81, T.872 | 値に直す (Adobe) |
| `FF EF` | APP15 | 有り | アプリケーション用 | T.81 | バイト列のまま |
| `FF F0`〜`FF F6` | VER, DTI, DTT, SRF, SRS, DCR, DQS | 有り | JPEG の拡張 (タイル、選択的な精細化など) | T.84 | 名前付きでバイト列のまま |
| `FF F7` | SOF55 | 有り | JPEG-LS のフレームヘッダ | T.87 | `JPG7` という名前でバイト列のまま |
| `FF F8` | LSE | 有り | JPEG-LS のパラメータ | T.87 | `JPG8` という名前でバイト列のまま |
| `FF F9`〜`FF FD` | JPG9〜JPG13 | | JPEG の拡張用に予約 | T.81 | 名前付きでバイト列のまま |
| `FF FE` | COM | 有り | コメント | T.81 | バイト列のまま |
| `FF FF` | (マーカーではない) | | fill byte | T.81 | `fillLength` に数を持つ |

- 「長さ無し」は SOI, EOI, RST0〜7, TEM の 4 種類だけです。それ以外は、マーカーの後に 2 バイトの長さが続きます。知らないマーカーも、長さで読み飛ばせます。
- `FF 00` はマーカーではありません。圧縮データの中の 0xFF のエスケープです (下の「圧縮データの区切り方」)。
- `FF FF` もマーカーではありません。マーカーの前の fill byte です。
- IO_JPEG のマーカーの名前の表 (`$marker_name_table`) は、この割り当てに従っています。ただし `FF F7` と `FF F8` は `JPG7`, `JPG8` という名前で、TEM と RES は表に無く `0x01` のように番号で出ます。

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

![T.81 の符号化方式と SOF マーカー](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG/images/jpeg-processes.svg)

SOF4, SOF8, SOF12 はありません。`C4` は DHT、`C8` は JPG (予約)、`CC` は DAC に使われています。
1 つの画像 (SOI〜EOI) に SOF は 1 つです (階層方式だけは DHP の後に複数のフレームが続きます)。libjpeg は SOF が 2 つあると `Invalid JPEG file structure: two SOF markers` で止まります。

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

## パラメータの値の範囲

T.81 の表 B.2〜B.5 と B.7 が、方式ごとにパラメータの取れる値を決めています。デコーダが検査すべき範囲でもあります。

| パラメータ | ベースライン | 拡張シーケンシャル | プログレッシブ | ロスレス |
|---|---|---|---|---|
| P (SOF。標本の精度) | 8 | 8, 12 | 8, 12 | 2〜16 |
| Y (SOF。高さ) | 0〜65535 | 同左 | 同左 | 同左 |
| X (SOF。幅) | 1〜65535 | 同左 | 同左 | 同左 |
| Nf (SOF。成分の数) | 1〜255 | 1〜255 | 1〜4 | 1〜255 |
| Hi, Vi (標本化係数) | 1〜4 | 同左 | 同左 | 同左 |
| Tqi (SOF。量子化テーブル番号) | 0〜3 | 0〜3 | 0〜3 | 0 |
| Ns (SOS。スキャンの成分の数) | 1〜4 | 同左 | 同左 | 同左 |
| Tdj, Taj (SOS。ハフマンテーブル番号) | 0, 1 | 0〜3 | 0〜3 | Td 0〜3, Ta 0 |
| Ss, Se (SOS) | 0, 63 | 0, 63 | Ss 0〜63, Se Ss〜63 (Ss が 0 なら Se も 0) | Ss 1〜7 (予測器の番号), Se 0 |
| Ah, Al (SOS) | 0, 0 | 0, 0 | 0〜13 | Ah 0, Al 0〜15 (点変換 Pt) |
| Pq (DQT。要素の精度) | 0 | 0, 1 | 0, 1 | (DQT を使わない) |
| Qk (DQT の要素) | 1〜255 | 1〜255, 1〜65535 | 同左 | (使わない) |
| Tc, Th (DHT) | Tc 0, 1 / Th 0, 1 | Tc 0, 1 / Th 0〜3 | Tc 0, 1 / Th 0〜3 | Tc 0 / Th 0〜3 |
| Ri (DRI) | 0〜65535 | 同左 | 同左 | MCU 行の数 × 1 行の MCU の数 |

- X は 0 になれませんが、Y は 0 になれます (下の「特別な値と決まり」)。
- 量子化テーブルの要素 Qk に 0 はありません。
- P が 8 のときは Pq も 0 でなければなりません (8 ビットの方式で 16 ビットの量子化テーブルは使えない)。
- 成分を 2 つ以上まとめたスキャンでは、成分ごとの Hj × Vj の合計が 10 以下でなければなりません。1 MCU は 8x8 ブロック 10 個までです。
- Csj は SOF の Ci のどれかで、並びも SOF の順に従います。Ci 同士、Csj 同士は重なってはいけません。

## ハフマンテーブルの決まり

![DHT のバイト配置と符号の割り当て](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG/images/jpeg-dht-huffman.svg)

DHT には符号そのものは書かれず、長さごとの符号の数 (BITS、L1〜L16) と、短い符号から順の値の並び (HUFFVAL) だけが入ります。符号は T.81 の Annex C の手順で決まります (いわゆる canonical Huffman 符号)。

- 符号の長さは 1〜16 ビットです。
- どの長さでも、全部が 1 の符号は使いません。より長い符号の頭のために取っておく決まりです。
- 同じ長さの中での値の並びは自由です。
- テーブルの値 (シンボル) は 8 ビットで、DC と AC で意味が違います。

| テーブル | シンボルの形 | 特別なシンボル |
|---|---|---|
| DC (Tc=0) | SSSS: 差分の大きさの区分 (category)。この後に SSSS ビットの値が続く | 0 は差分 0 |
| AC (Tc=1)、シーケンシャル | 上位 4 ビット RRRR (前に続く 0 の数)、下位 4 ビット SSSS (0 でない係数の大きさの区分) | `0x00` = EOB (ブロックの残りが全部 0)、`0xF0` = ZRL (0 が 16 個続く) |
| AC (Tc=1)、プログレッシブ | 同じ形 | SSSS が 0 で RRRR が 0〜14 のものは EOBn。EOBn は 2^n〜2^(n+1)−1 個のブロックに続けて EOB が来ること (EOB の連続、表 G.1)。`0xF0` は ZRL |
| ロスレス (Tc=0) | SSSS: 予測との差の区分 (0〜16) | SSSS = 16 は差が 32768 で、後に追加のビットが付かない |

Annex K には、輝度と色差の DC・AC の「典型的な」テーブルが載っています (表 K.3〜K.6)。T.81 は既定のテーブルを持たないので、これを使うときも DHT に書きます。Motion JPEG のように DHT を省く形式は、外の約束でこの表を使うことにしています (上の「APP0 のそのほかの識別子」)。

## 特別な値と決まり

| 値・場所 | 意味 |
|---|---|
| `FF 00` (圧縮データの中) | 0xFF 1 バイト。エンコーダは 0xFF を出したら必ず 0x00 を足す (バイトスタッフィング) |
| `FF FF …` (マーカーの前) | fill byte。何個でも置ける |
| 圧縮データの最後のバイトの余り | ハフマン符号では 1 のビットで埋める。埋めた結果が 0xFF になったら、その後にも 0x00 を足す |
| SOF の Y = 0 | 高さは最初のスキャンの直後の DNL で決まる |
| DRI の Ri = 0 | リスタートを使わない。SOI もリスタートを止め、使うには 0 でない Ri の DRI がいる |
| RSTm の m | 0〜7 を順に繰り返す (8 で割った余り)。RST の後は DC の予測 (PRED) を 0 に戻す。プログレッシブでは EOBRUN も 0 に戻す |
| DQT・DHT の再定義 | 同じ番号に後から定義すると置き換わる。ただし SOF で指した量子化テーブルは、その成分のスキャンが全部終わるまで変えてはいけない |
| 長さ (2 バイト) | 長さのフィールド自身を含み、マーカーを含まない。最小は 2 (中身が空)、最大は 65535 |
| SOS の Ls | 6 + 2 × Ns。圧縮データは含まない |
| APPn | T.81 は中身を決めず、アプリケーションの間でやりとりするときは取り除くべきだとしている |

T.81 には「省略形式 (abbreviated format)」もあります。テーブルの一部または全部を含まない画像のデータと、テーブルだけのデータ (SOI とテーブルと EOI) を分けて送る形です。デコーダは前に受け取ったテーブルを使います。

## あまり使われないセグメント

今のファイルではほとんど見かけませんが、T.81 は次のセグメントも決めています。IO_JPEG はどれもバイト列 (`data`) のまま持ちます。

| マーカー | 中身 (長さの後) | 使う場面 |
|---|---|---|
| DNL | NL: 行数 (2 バイト) | SOF の高さ Y を 0 にしたとき、最初のスキャンの直後に置く。書き出しながら行数が決まる機器 (スキャナなど) 向け |
| DAC | Tc・Tb (4 ビットずつ) と Cs (1 バイト) の組の繰り返し | 算術符号 (SOF9〜15) の条件 |
| DHP | SOF と同じ形 (Tq は 0) | 階層方式 (SOF5〜7, 13〜15) の最初のフレームの前に 1 つ |
| EXP | Eh・Ev (4 ビットずつ) | 階層方式で、参照する成分を縦横 2 倍に広げるか |

## COM (コメント)

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 長さ − 2 | コメントのバイト列 (文字コードは決まっていない) |

画質に関わらないので、どこに置いても、いくつ置いてもかまいません。古いソフトが著作権表示などを入れることがあります。

## 圧縮データの区切り方

圧縮データは長さを持たないので、0xFF の次のバイトを見て終わりを探します。

![スキャンの中の圧縮データ、バイトスタッフィング、RST マーカー](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG/images/jpeg-scan.svg)

- バイトスタッフィング: 圧縮データの中に 0xFF ができたら、エンコーダはその後に 0x00 を足します。デコーダは `FF 00` を 0xFF 1 バイトとして読みます。
- RST マーカー: DRI で間隔を決めると、その数の MCU ごとに RST0, RST1, …, RST7, RST0, … と順に入ります。RST の後は予測 (DC 成分の差分) をやり直すので、途中でデータが壊れても次の RST から復帰できます。
- fill byte: マーカーの前には 0xFF をいくつでも置けます。値に意味の無い詰め物で、デコーダは読み飛ばします。

IO_JPEG は、既定では RST ごとに別のセグメント (`RST0` など) にし、`parse()` の 3 つ目の引数を `false` (`jpegdump.php -S`) にすると SOS から最後までを 1 つにします。

```
% php sample/jpegdump.php -D -f rst.jpg | tail -4
DRI: length=4
SOS: length=(null)
RST0: length=(null)
EOI:
```

fill byte の数は `fillLength` に持ち、書き出すときに同じ数だけ書き戻します。`jpegdump.php -D` では、fill byte のあるセグメントに `fill=` が付きます。

```
% php sample/jpegdump.php -D -f tests/data/restart.jpg | tail -7
RST3: length=(null) fill=1
RST4: length=(null)
RST5: length=(null)
RST6: length=(null)
RST7: length=(null)
RST0: length=(null)
EOI: fill=3
```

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

- JFIF では、この APP0 は SOI の直後に置きます。成分は 1 つ (グレー) か 3 つ (YCbCr。成分 ID は 1, 2, 3) です。
- 版は 1.00, 1.01, 1.02 があり、今もほとんどのソフトが `01 01` か `01 02` を書きます。JFIF 1.02 の文書は 1992 年のもので、2009 年に Ecma TR/98、2011 年に ITU-T T.871 になりました。
- 単位が 0 のとき、密度は縦横の比を表すだけです (`1, 1` は正方形の画素)。dpi として読むソフトもあるので、「72 dpi のつもりが 1 dpi」のような食い違いが起きます (レベル 4 の「解像度 (dpi)」)。

### JFXX (JFIF の拡張)

識別子が `JFXX\0` の APP0 は、JFIF の APP0 の直後に置く拡張で、JFIF 1.02 から使えます。
IO_JPEG では、`identifier` の後の 1 バイトを `extension_code`、残りを `extension_data` に入れます。

| extension_code | 内容 |
|---|---|
| `0x10` | JPEG で符号化したサムネイル (SOI から EOI までの JPEG) |
| `0x11` | 1 画素 1 バイトのサムネイル (幅・高さ、256 色のパレット、画素) |
| `0x13` | 1 画素 3 バイト (RGB) のサムネイル (幅・高さ、画素) |

### APP0 のそのほかの識別子

JFIF の文書は、JFIF と JFXX の後なら、ほかのアプリケーションが APP0 を使ってよいとしています。

| 識別子 | 内容 |
|---|---|
| `AVI1` | AVI の Motion JPEG のフレーム (インタレースのどちらのフィールドか) |
| `CIFF` | Canon の古いカメラの情報 |

Motion JPEG のフレームは DHT を省くことがあります。そのときは T.81 の Annex K の標準のハフマンテーブルを使います。

## APPn の使われ方

APPn の番号は、規格では用途が決まっていません。中身は、長さの直後の識別子の文字列で見分けます。
よく見るものを、exiftool の対応表と pwiki の [JPEG/Chunk](https://pwiki.awm.jp/~yoya/?JPEG/Chunk) を元にまとめました。

| マーカー | 識別子 (先頭) | 内容 |
|---|---|---|
| APP0 | `JFIF\0`, `JFXX\0`, `AVI1`, `CIFF` | JFIF とその拡張、Motion JPEG、Canon (上の節) |
| APP1 | `Exif\0\0` | Exif (撮影情報。中は TIFF の形) |
| APP1 | `http://ns.adobe.com/xap/1.0/\0` | XMP |
| APP1 | `http://ns.adobe.com/xmp/extension/\0` | 拡張 XMP (XMP の続き) |
| APP2 | `ICC_PROFILE\0` | ICC プロファイル |
| APP2 | `FPXR\0` | FlashPix の拡張 (古いデジタルカメラ) |
| APP2 | `MPF\0` | マルチピクチャ (CIPA DC-007。3D 写真、HDR のゲインマップなど) |
| APP3 | `Meta`, `META` | Kodak のメタデータ (Exif に似た形) |
| APP3 | `_JPSJPS_` | ステレオ画像 (JPS) |
| APP6 | `NITF\0` | 米国の画像規格 NITF の情報 |
| APP8 | `SPIFF\0` | SPIFF (T.84 の付属のファイル形式。ほとんど使われない) |
| APP10 | (Nikon など) | カメラメーカーの独自の情報 |
| APP11 | `JP` | JPEG XT や JUMBF (ISO/IEC 19566) の箱 |
| APP12 | `Ducky` | Photoshop の「Web 用に保存」の画質など |
| APP12 | `[picture info]` | Agfa・Polaroid などの古いカメラの情報 (テキスト) |
| APP13 | `Photoshop 3.0\0` | Photoshop の画像リソース (8BIM)。IPTC はこの中 |
| APP13 | `Adobe_CM` | Adobe のカラーマネジメント (中身は未解明) |
| APP14 | `Adobe` | 色変換 (T.872) |
| APP15 | (独自の形) | GraphicConverter の画質 |

同じ番号を、違うアプリケーションが違う意味で使うことがあります。番号だけで中身を決めつけず、必ず識別子を確かめます。

![メタデータの APPn セグメントの中身](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG/images/jpeg-app-segments.svg)

例は、`small.jpg` に exiftool で Exif・XMP・IPTC・ICC プロファイル・Ducky・コメントを足した `meta.jpg` (6250 バイト) です。

```
% exiftool -icc_profile'<='v2-rgb.icc -XMP-dc:Title=Sample -IPTC:Keywords=jpeg \
    -Ducky:Quality=75 -Comment=hello -Make=Maker meta.jpg
```

## APP1 (Exif)

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 6 | `Exif\0\0` |
| 6 | 8 | TIFF ヘッダ (`II*\0` か `MM\0*` と、最初の IFD の位置) |
| 14 | | IFD0 (画像の情報)、Exif IFD (撮影条件)、GPS IFD、IFD1 (サムネイル) |

```
00000014: ffe1 0068 4578 6966 0000 4d4d 002a 0000  ...hExif..MM.*..
00000024: 0008 0005 010f 0002 0000 0006 0000 004a  ...............J
```

- `4d 4d 00 2a` はビッグエンディアンの TIFF ヘッダ、`00 00 00 08` は IFD0 の位置です。位置は TIFF ヘッダの先頭 (`4d` のバイト) から数えます。
- IFD0 のエントリは 5 個で、最初が 0x010F (Make) です。
- 中の読み方は [IO_Exif の Exif 形式](https://github.com/yoya/IO_Exif/wiki/Format) と [IO_TIFF の TIFF 形式](https://github.com/yoya/IO_TIFF/wiki/Format) にあります。
- Exif の規格は、APP1 を SOI の直後に置くとしています。JFIF の APP0 も SOI の直後なので、両方あるときは APP0、APP1 の順にするのが普通です。
- Exif の APP1 は 1 つのセグメントなので、64 KB を超えられません。大きなサムネイルを入れられないのはこのためです。

## APP1 (XMP と拡張 XMP)

XMP は XML で書いたメタデータです (Adobe の XMP 仕様 Part 3)。

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 29 | `http://ns.adobe.com/xap/1.0/\0` |
| 29 | 残り | XMP パケット (`<?xpacket begin=...?>` から `<?xpacket end=...?>` まで、UTF-8) |

1 つのセグメントに収まらない大きな XMP は、拡張 XMP として別の APP1 に分けます。

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 35 | `http://ns.adobe.com/xmp/extension/\0` |
| 35 | 32 | GUID (拡張部分の MD5 を 16 進の大文字で書いたもの) |
| 67 | 4 | 拡張部分の全体の長さ (ビッグエンディアン) |
| 71 | 4 | このセグメントの中身が、拡張部分のどの位置から始まるか |
| 75 | 残り | 拡張部分の一部 (1 つのセグメントに 65458 バイトまで) |

7 万文字の説明文を入れた `bigxmp.jpg` では、拡張 XMP が 2 つの APP1 に分かれました。

```
00000b4e: ffe1 ffff 6874 7470 3a2f 2f6e 732e 6164  ....http://ns.ad
00000b5e: 6f62 652e 636f 6d2f 786d 702f 6578 7465  obe.com/xmp/exte
00000b6e: 6e73 696f 6e2f 0031 4234 4241 3136 3145  nsion/.1B4BA161E
00000b7e: 4541 4238 4243 4637 4145 3836 3932 4646  EAB8BCF7AE8692FF
00000b8e: 3541 4144 3036 3500 0112 e000 0000 003c  5AAD065........<
```

全体の長さは `00 01 12 e0` (70368)、この位置は 0 です。2 つ目のセグメントの位置は `00 00 ff b2` (65458) でした。
最初の (普通の) XMP には `xmpNote:HasExtendedXMP` に同じ GUID が書かれ、読む側はこれで拡張部分を探します。

## APP2 (ICC プロファイル)

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 12 | `ICC_PROFILE\0` |
| 12 | 1 | 通し番号 (1 から) |
| 13 | 1 | 総数 |
| 14 | 残り | ICC プロファイルの一部 (1 つのセグメントに 65519 バイトまで) |

```
00000bf7: ffe2 09dc 4943 435f 5052 4f46 494c 4500  ....ICC_PROFILE.
00000c07: 0101 0000 09cc 696f 6963 0210 0000 6d6e  ......ioic....mn
```

番号 1、総数 1 で、その後の `00 00 09 cc` (2508) からが ICC プロファイルのヘッダです ([IO_ICC の ICC プロファイル形式](https://github.com/yoya/IO_ICC/wiki/Format))。
大きなプロファイルは複数の APP2 に分けます。つなぐときは、ファイルの中の順ではなく通し番号の順にします。

## APP2 (MPF)

`MPF\0` の後に、TIFF と同じ形 (バイト順、IFD) の MP インデックス IFD が続きます。位置は、この TIFF ヘッダの先頭から数えます。
MP インデックスには、ファイルに入っている画像ごとに、種類・大きさ・位置が書かれます。2 枚目以降の画像は、1 枚目の EOI の後ろに別の JPEG (SOI〜EOI) として付きます。
立体写真、パノラマ、HDR のゲインマップ (Google の Ultra HDR など) がこの形を使います。

## APP12 (Ducky)

Photoshop の「Web 用に保存」が書くセグメントです。

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 5 | `Ducky` |
| 5 | 2 | タグ (1: 画質, 2: コメント, 3: 著作権) |
| 7 | 2 | 値の長さ |
| 9 | 長さ | 値。画質は 4 バイトの整数、文字列は 4 バイトの文字数の後に UTF-16BE |
| | | 次のタグ … |
| | 2 | `00 00` (終わり) |

```
000015d5: ffec 0011 4475 636b 7900 0100 0400 0000  ....Ducky.......
000015e5: 4b00 00ff fe00 0768 656c 6c6f ffdb 0043  K......hello...C
```

タグ 1 (画質)、長さ 4、値 `00 00 00 4b` (75)、`00 00` で終わりです。続く `ff fe 00 07 68 65 6c 6c 6f` は COM で、中身は `hello` です。

## APP13 (Photoshop の画像リソースと IPTC)

`Photoshop 3.0\0` の後に、画像リソース (8BIM ブロック) が並びます。

| 大きさ | 内容 |
|---|---|
| 4 | `8BIM` |
| 2 | リソース ID (0x0404 が IPTC、0x0425 が IPTC の MD5、0x03ED が解像度など) |
| 可変 | 名前 (Pascal 文字列: 1 バイトの長さと文字。全体を偶数バイトに詰める。普通は空で `00 00`) |
| 4 | データの大きさ |
| 大きさ | データ (偶数バイトに詰める) |

IPTC (IPTC-IIM) のデータは、次のデータセットの繰り返しです。

| 大きさ | 内容 |
|---|---|
| 1 | `0x1C` (タグの印) |
| 1 | レコード番号 (2 が Application Record) |
| 1 | データセット番号 (2:25 がキーワード、2:05 が題名、2:116 が著作権など) |
| 2 | 値の長さ |
| 長さ | 値 |

```
0000007e: ffed 002c 5068 6f74 6f73 686f 7020 332e  ...,Photoshop 3.
0000008e: 3000 3842 494d 0404 0000 0000 0010 1c02  0.8BIM..........
0000009e: 1900 046a 7065 671c 0200 0002 0004 ffe1  ...jpeg.........
```

- `38 42 49 4d` (`8BIM`)、ID `04 04` (IPTC)、名前 `00 00` (空)、大きさ `00 00 00 10` (16) です。
- IPTC の 1 つ目は `1c 02 19 00 04 6a 70 65 67`: レコード 2、データセット 25 (0x19、キーワード)、長さ 4、`jpeg`。
- 2 つ目は `1c 02 00 00 02 00 04`: レコード 2、データセット 0 (レコードの版)、長さ 2、値 4。
- IPTC の文字コードは、レコード 1 のデータセット 90 で決めます。無いときは決まっておらず、古い日本語のファイルでは Shift_JIS のことがあります。

## APP14 (Adobe)

| 位置 | 大きさ | 内容 | IO_JPEG のキー |
|---|---|---|---|
| 0 | 5 | `Adobe` | `ID` |
| 5 | 2 | 版 | `Version` |
| 7 | 2 | フラグ 0 | `Flag0` |
| 9 | 2 | フラグ 1 | `Flag1` |
| 11 | 1 | 色変換 (0: 変換なし。3 成分なら RGB、4 成分なら CMYK / 1: YCbCr / 2: YCCK) | `ColorTransform` |

T.872 が決めているのは、先頭 6 バイトが `Adobe\0` であること (6 バイト目の 0 は版の上位バイトに当たります) と、12 バイト目 (位置 11) の色変換だけです。版とフラグの意味は決めておらず、読み飛ばしてよいとしています。

## 実際のファイルでのセグメントの並び

`meta.jpg` を IO_JPEG で見ると、メタデータのセグメントが SOI の後にまとまり、その後に画像のためのセグメントが続きます。

```
% php sample/jpegdump.php -D -f meta.jpg
SOI:
APP0: length=16
APP1: length=104
APP13: length=44
APP1: length=2889
APP2: length=2524
APP12: length=17
COM: length=7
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

- 1 つ目の APP1 (104 バイト) が Exif、2 つ目 (2889 バイト) が XMP です。
- 中身を値に直すのは APP0 と APP14 だけです。ほかの APPn は `-D` を付けなくても長さだけが出ます。中を見るには `-h` (16 進ダンプ) を使います。
- T.81 は、テーブル (DQT, DHT) をフレームヘッダ (SOF) の前に置くことも、スキャンの間に置くことも認めています。順番はエンコーダによって違います。

## JPEG の拡張と JPEG-LS

`FF F0`〜`FF FD` (JPGn) は、JPEG の拡張のために取ってあります。

- T.84 (JPEG の拡張): VER (版), DTI・DTT (タイル), SRF・SRS (選択的な精細化), DCR (成分の位置合わせ), DQS (量子化の倍率) を `FF F0`〜`FF F6` に割り当て、SPIFF (APP8) というファイル形式も決めています。対応したソフトはほとんどありません。
- JPEG-LS (T.87): 劣化の無い圧縮の別の方式で、SOF55 (`FF F7`) と LSE (`FF F8`) を使います。SOI, SOS, EOI などの形は JPEG と同じですが、圧縮データの中の 0xFF の扱い (0x00 ではなく、次のバイトの最上位ビットを 0 にする) が違います。医療画像 (DICOM) で使われます。

IO_JPEG はこれらのマーカーも長さで読み飛ばします。名前は VER〜DQS と JPG7〜JPG13 で (SOF55・LSE ではなく `JPG7`・`JPG8`)、中身はバイト列のままです。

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

![プログレッシブのスペクトル選択と逐次近似](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG/images/jpeg-progressive.svg)

T.81 の Annex G の決まりは次のとおりです。

- DC と AC は別のスキャンで送ります。成分ごとに、最初の DC のスキャンが AC のどのスキャンよりも先です。
- 複数の成分をまとめて (インターリーブして) よいのは DC のスキャンだけです。AC のスキャンは Ns = 1 です。
- 帯域 (Ss〜Se) の最初のスキャンは Ah = 0 で、精細化のスキャンでは Ah に前のスキャンの Al を入れます。1 回のスキャンで 1 ビットずつ精度を上げます。

`tests/data/progressive.jpg` は、この形を最小限で作ったものです。

```
% php sample/jpegdump.php -f tests/data/progressive.jpg | grep -a Ss
	Ss:0 Se:0 Ah:0 Al:1
	Ss:1 Se:63 Ah:0 Al:1
	Ss:1 Se:63 Ah:1 Al:0
```

libjpeg はこの決まりから外れた並びに `Inconsistent progression sequence for component %d coefficient %d` の警告を出します。

## 色空間の決まり方

T.81 は色空間を決めていないので、デコーダは次の順で推測するのが普通です。

- JFIF (APP0) があれば、1 成分はグレー、3 成分は YCbCr。
- Adobe (APP14) があれば、その色変換の値に従う (3 成分の 0 は RGB、4 成分の 0 は CMYK、2 は YCCK)。
- どちらも無ければ、成分 ID (`C`) が `R` `G` `B` (0x52 0x47 0x42) なら RGB と見る実装がある。それ以外の 3 成分は YCbCr と見るのが普通。

Adobe の CMYK JPEG は値を反転して入れていることが多いので、APP14 を消すと色が反転して見えることがあります。
`jpegdelmeta.php` は APP14 も ICC プロファイルの APP2 も消すので、このような色の変化に気を付けます ([[サンプル一覧|Samples]])。

## よくある落とし穴

- 向き: カメラの写真は、画素は横のまま入れ、Exif の Orientation で回転を指示することがあります。メタデータを消すと向きが変わって見えます。
- 画像の大きさ: 大きさは SOF にあります。SOF の Y が 0 のとき (DNL を使うとき) は、最初のスキャンの後まで高さが分かりません。
- APP の 64 KB 制限: 長さは 2 バイトなので、1 つのセグメントは 65535 バイトまでです。大きな ICC プロファイルや XMP は分けて入れます。
- 壊れた圧縮データ: エスケープされていない 0xFF があると、マーカーと区別できません。
- APP0 と APP1 の順番: JFIF も Exif も「SOI の直後」に置くことを求めます。両方あるファイルは APP0、APP1 の順が多く、厳しすぎるデコーダはどちらかを読み落とします。
- 解像度 (dpi): 解像度は JFIF (APP0 の `U`, `Xd`, `Yd`) と Exif (XResolution, YResolution, ResolutionUnit) の両方に書けます。食い違うときにどちらを使うかはソフトによって違います。JFIF の単位が 0 のときは縦横比だけなので、dpi として読んではいけません。
- 分割されたセグメントのつなぎ方: ICC プロファイルは通し番号の順に、拡張 XMP は GUID と位置でつなぎます。どれかが欠けていたら、全体を捨てます。
- EOI の後ろの画像: MPF の 2 枚目以降の画像や、スマートフォンのメーカーの独自データ (深度、動画など) は、EOI の後ろに付きます。メタデータを消す道具がこれを残すことも、消すこともあります。

## 安全

JPEG を読むプログラムでは、次の点に気を付けます。

- 大きさの検査: 幅・高さは最大 65535 なので、小さなファイルが巨大な画像に展開されることがあります。展開の前に画素数の上限を確かめます。
- 長さの検査: セグメントの長さが 2 未満のときや、ファイルの終わりを越えるときを扱います。
- テーブルの検査: ハフマンテーブルの符号の数の合計、量子化テーブルの番号、SOS が指す成分やテーブルが SOF・DHT と合っているかを確かめます。
- メタデータ: Exif には GPS の位置や機器の情報が入ります。公開する前に消すかを考えます。
- EOI の後ろ: EOI の後ろに別のファイル (ZIP など) を付けて、両方として読めるファイルを作れます。

## 実装の癖と有名な脆弱性

libjpeg (IJG 版と libjpeg-turbo) は、壊れたファイルでも止まらずに警告を出して読み進めることが多く、その警告の文言はよく見かけます (libjpeg-turbo の `jerror.h`)。

| 警告・エラー | 起きる場面 |
|---|---|
| `Corrupt JPEG data: %u extraneous bytes before marker 0x%02x` | マーカーの前に 0xFF でないゴミがある (fill byte は数えない) |
| `Premature end of JPEG file` | EOI の前でファイルが終わった。libjpeg は偽の EOI を足して、読めたところまでの画像を出す |
| `Corrupt JPEG data: premature end of data segment` | 圧縮データの途中でマーカーに当たった |
| `Corrupt JPEG data: found marker 0x%02x instead of RST%d` | RST の番号が飛んだ |
| `Not a JPEG file: starts with 0x%02x 0x%02x` | 先頭が SOI でない |
| `Bogus marker length` | SOF, SOS, DQT, DHT, DRI の長さが中身と合わない (例: DRI の長さが 4 でない、SOS の長さが 6 + 2 × Ns でない) |

libjpeg は TEM を RST と同じく長さ無しで読み、fill byte は「extraneous bytes」に数えません。IO_JPEG は、セグメントの長さが 2 未満なら例外を投げ、マーカーの前のゴミは `WARNING: parse marker1=...` を出して読み飛ばします。

有名な脆弱性には次のものがあります。

| CVE | 対象 | 中身 |
|---|---|---|
| CVE-2004-0200 | Microsoft GDI+ | JPEG の解析でのバッファオーバーフロー。細工した JPEG で任意のコードを実行される (MS04-028) |
| CVE-2013-6629 | libjpeg 6b、libjpeg-turbo 1.3.0 まで | `jdmarker.c` の `get_sos` が SOS の成分の重複を検査せず、初期化していないメモリの中身が漏れる (Chrome 31.0.1650.48 より前などに影響)。今の libjpeg-turbo は同じ Cs が 2 回出るとエラーにする |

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
- 中身を値に直すのは APP0 (JFIF・JFXX), APP14 (Adobe), SOF0〜3, SOF5〜7, DHT, DQT, SOS, DRI, RST0〜7 です。SOF9〜15 (算術符号), DAC, DNL, DHP, EXP, COM, APP1〜13, APP15, JPGn はバイト列のままです。
- Exif の中は [IO_Exif](https://github.com/yoya/IO_Exif)、ICC プロファイルの中は [IO_ICC](https://github.com/yoya/IO_ICC) で読めます。
- 画素のデコード・エンコードはしません。

そのほかの制限は [[設計|Design]] の「既知の制限」にあります。

## スキャン中の FF は次の 1 バイトで読み分ける

tests/data の `restart.jpg` は、生成コードで DRI に 1 を入れ、スキャンの途中に `RST0`〜`RST7` と、もう一度 `RST0` を置いています。RST の番号は 3 ビット分 (0〜7) で一周します。DRI の単位は MCU なので、次のマーカーの位置を圧縮後のバイト数から計算できません。

ダンプで `FF 00` を見たら、圧縮データ (エントロピー符号化データ) の中に 0xFF が 1 バイトあります。`FF D0` なら RST0 で、長さのフィールドを持ちません。生成例の `FF FF D3` では、最初の FF が fill byte、続く `FF D3` が RST3 です。このテストデータの圧縮データはマーカーの境界を検査するためのダミーなので、画質や MCU の復号結果の例には使えません。

```mermaid
flowchart TD
A["スキャンで FF を読む"] --> B{"次のバイト"}
B -->|00| C["データ FF を渡す"]
B -->|FF| A
B -->|D0〜D7| D["RST の区切り"]
B -->|D9| E["EOI"]
```

[テストデータ生成コード](https://github.com/yoya/IO_JPEG/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_JPEG/blob/master/tests/run.php)

## うんちく

- T.81 が CCITT で承認されたのは 1992 年 9 月 18 日です。同じ文書が ISO/IEC 10918-1:1993 になりました。
- T.81 は APPn について「アプリケーションごとに定義が違いうるので、別のアプリケーションの環境とやりとりするときは取り除くべき」としています。Exif や ICC プロファイルを APPn に入れる今の使い方とは逆の考えです。
- T.81 はファイル形式 (色空間など) を決めていないので、IJG の libjpeg は「JPEG ファイル」を JFIF の約束に従うものとして扱ってきました。IJG の README も、ふつう「JPEG ファイル」と言えば JFIF かその一部を指す、と書いています。
- 算術符号 (SOF9〜15) を使ったファイルはほとんど見かけません。IJG の libjpeg 6b (1998 年) の README は、算術符号の方式が IBM、AT&T、Mitsubishi の特許に触れるらしいとして、算術符号を入れていませんでした。libjpeg-turbo は 1.1 のベータ (1.0.90) で算術符号の読み書きに対応しました。
- Annex K の量子化テーブル (表 K.1, K.2) は規格の一部ではなく例で、心理視覚の実験から経験的に作ったものです。T.81 は、これを 2 で割ると元の画像とほとんど見分けがつかなくなる、とも書いています。libjpeg の `-quality` は、このテーブルを倍率で拡大・縮小します (`jcparam.c`。倍率は quality が 50 未満なら 5000 / quality %、50 以上なら 200 − 2 × quality % で、50 のときに表のまま)。
- Annex K のハフマンテーブル (表 K.3〜K.6) も、大量のビデオ画像の統計から作った例で、既定のテーブルではありません。

## 仕様

- [ITU-T T.81](https://www.itu.int/rec/T-REC-T.81) (JPEG 本体。ISO/IEC 10918-1)
- [ITU-T T.871](https://www.itu.int/rec/T-REC-T.871) (JFIF。ISO/IEC 10918-5)
- [ITU-T T.872](https://www.itu.int/rec/T-REC-T.872-201206-I) (APP14 の色変換。ISO/IEC 10918-6)
- [ITU-T T.84](https://www.itu.int/rec/T-REC-T.84-199607-I/en) (JPEG の拡張。マーカーの割り当ての追加)
- [JFIF 1.02](https://www.w3.org/Graphics/JPEG/jfif3.pdf) (Eric Hamilton による元の文書)
- [ITU-T T.87](https://www.itu.int/rec/T-REC-T.87) (JPEG-LS)
- [Adobe XMP 仕様 Part 3](https://github.com/adobe/XMP-Toolkit-SDK/tree/main/docs) (XMP と拡張 XMP の置き方)
- [IPTC Photo Metadata](https://www.iptc.org/standards/photo-metadata/) (IPTC-IIM)
- [exiftool の JPEG のタグ表](https://exiftool.org/TagNames/JPEG.html) (APPn の識別子の一覧)
- [IJG libjpeg 6b の README](https://github.com/libjpeg-turbo/libjpeg-turbo/blob/jpeg-6b/README) (1998 年。JFIF の扱い、算術符号と特許)
- [libjpeg-turbo の README.ijg](https://github.com/libjpeg-turbo/libjpeg-turbo/blob/main/README.ijg) と [jerror.h](https://github.com/libjpeg-turbo/libjpeg-turbo/blob/main/src/jerror.h) (警告とエラーの文言)、[jdmarker.c](https://github.com/libjpeg-turbo/libjpeg-turbo/blob/main/src/jdmarker.c)・[jdatasrc.c](https://github.com/libjpeg-turbo/libjpeg-turbo/blob/main/src/jdatasrc.c)・[jcparam.c](https://github.com/libjpeg-turbo/libjpeg-turbo/blob/main/src/jcparam.c) (マーカーの読み方、偽の EOI、画質の倍率)、[ChangeLog](https://github.com/libjpeg-turbo/libjpeg-turbo/blob/main/ChangeLog.md) (算術符号の対応)
- [CVE-2004-0200](https://www.cve.org/CVERecord?id=CVE-2004-0200) と [MS04-028](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2004/ms04-028) (GDI+ の JPEG)
- [CVE-2013-6629](https://www.cve.org/CVERecord?id=CVE-2013-6629) (libjpeg の get_sos)
- [pwiki の JPEG](https://pwiki.awm.jp/~yoya/?JPEG) と [JPEG/Chunk](https://pwiki.awm.jp/~yoya/?JPEG/Chunk) (資料のリンク集)
