[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、メソッドとプロパティの一覧は [[機能|API]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_JPEG` | JPEG 全体。`parse()` でセグメント (`IO_JPEG_Chunk`) の配列 `_jpegChunk` を作り、`dump()` / `build()` する |
| `IO_JPEG_Chunk` | セグメント 1 個。マーカーと中身のバイト列を持ち、必要になったときだけ中身を値に直す |
| `IO_JPEG_Editor` | `IO_JPEG` を継承。セグメントの作り直し (`rebuild()`)、追加・差し替え (`updateOrAppendChunkBetween()`)、削除 (`removeChunk()`) |
| `IO_Bit` (別パッケージ) | バイト・ビット単位の読み書き |

## セグメントの持ち方

`IO_JPEG_Chunk` の基本のプロパティです。

| プロパティ | 内容 |
|---|---|
| `marker` | マーカーの 2 バイト目 (`0xD8` なら SOI) |
| `data` | 中身のバイト列 (長さのフィールドは含まない)。SOI と EOI では `null` |
| `length` | 長さのフィールドの値 (長さのフィールド自身の 2 バイトを含む)。長さを持たない SOI, EOI, SOS, RST0〜7 では `null` |
| `startOffset` | ファイル中の、マーカーの先頭の位置 |
| `fillLength` | マーカーの前にある fill byte (0xFF) の数。build で書き戻す |

SOS と RST0〜7 は長さを持たないものとして扱い、次のマーカーの手前までを `data` にします。SOS の `data` には、スキャンのヘッダ (Ls から Al まで) と圧縮データが入ります。

## 値に直したプロパティ

`_parseChunkDetail()` を呼ぶと、マーカーに応じて次のプロパティに値が入ります。1 つのセグメントで 1 回だけ解釈します。

| セグメント | プロパティ |
|---|---|
| APP0 | `identifier` (5 バイト)。`"JFIF\0"` なら `version` (`"1.01"` の形の文字列) `U` `Xd` `Yd` `Xt` `Yt` `RGB` (サムネイル)、それ以外なら `extension_code` `extension_data` |
| SOF0〜3, SOF5〜7 | `P` (精度) `Y` (高さ) `X` (幅) `Nf` (成分数)、成分ごとの配列 `C` `H` `V` `Tq` |
| DQT | テーブルごとの配列 `Pq` (0: 8 ビット, 1: 16 ビット) `Tq` と `Q` (64 個の値の配列) |
| DHT | テーブルごとの配列 `Tc` (0: DC, 1: AC) `Th`、`L` (16 個の符号の数)、`V` (`L` が 0 でない位置にだけ値の配列) |
| SOS | `Ls` `Ns`、成分ごとの配列 `Cs` `Td` `Ta`、`Ss` `Se` `Ah` `Al`、圧縮データ `huffmanData` |
| DRI | `Lr` (`length` と同じ) `Ri` |
| RST0〜7 | `huffmanData` |
| APP14 (Adobe) | `ID` (`"Adobe"`) `Version` `Flag0` `Flag1` `ColorTransform` (0: RGB か CMYK, 1: YCbCr, 2: YCCK) |

## parse / build の流れ

- `IO_JPEG::parse($jpegdata, $eoiFinish = true, $sosScan = true)` は、セグメントを 1 個ずつ読んで `_jpegChunk` に積みます。
  - `$eoiFinish` が真なら EOI で止めます。偽ならデータの終わりまで読みます。
  - `$sosScan` が真なら、SOS 以降の圧縮データを次のマーカー (0xFF のあとが 0x00 でないもの) で切るので、RST0〜7 が別々のセグメントになります。偽なら、SOS からデータの終わり (末尾が EOI ならその手前) までを 1 つのセグメントにします。
  - SOI, EOI, SOS, RST0〜7 以外は、長さのフィールドを読んでその分を `data` にします。長さが 2 未満 (長さのフィールド自身より短い) なら例外を投げます。
- `build()` は、各セグメントについて `0xFF`、fill byte、マーカーを書き、`data` があればそれを (長さを持つものは長さを付けて) 書きます。
  `data` が `null` のセグメントだけ、値に直したプロパティから中身を作り直します。
- 編集していなければ、`parse()` → `build()` で元と同じバイト列になります。
- `IO_JPEG_Editor::rebuild()` は、作り直せる種類 (APP0, SOF0〜3, SOF5〜7, DQT, DHT, SOS, DRI, RST0〜7, APP14) のセグメントを値に直して `data` を `null` にします。それ以外 (APP1 などのメタデータや COM) はバイト列のまま残します。

# 実装詳細

## 読み込み

- 各ファイルは、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` などを読みます。
- マーカーの位置に 0xFF 以外のバイトがあると、`WARNING: parse marker1=0x.. offset:0x..` を標準エラーに出して読み飛ばします。
- データが途中で切れていると、IO_Bit の `IO_Bit_Exception` がそのまま出ます。それまでに読んだセグメントは `_jpegChunk` に残ります。
- 表に無いマーカーの名前は `0xB0` のような 16 進で表します。

## 書き込み

- `build()` は結果を返さずに echo します。ファイルに書くときは `ob_start()` で受けます ([[利用方|Usage]] に例があります)。
- `_buildChunkDetail()` が作り直せない種類のセグメントで `data` を `null` にすると、空のセグメントになります。
- 圧縮データ (`huffmanData`) は 0xFF のエスケープを確かめずにそのまま書きます。

## ダンプ

`dump()` は 1 セグメント 1 行 (`APP0: length=16`) で、`detail` が真なら値に直した中身を、`hexdump` が真なら元のバイト列の 16 進ダンプを加えます。
`data` が `null` のセグメント (SOI, EOI と、作り直す前のセグメント) は `APP0:` のように長さ無しで、長さを持たないセグメントは `length=(null)` と出ます。fill byte があれば ` fill=N` が付きます。

# 既知の制限

- `build()` は結果を返さずに echo する。
- 同じオブジェクトで `parse()` を 2 回呼ぶと、セグメントの配列が後ろに足される。
- SOF9〜15 (算術符号) と DNL, COM などは値に直さない (バイト列のままなら読み書きできる)。
- APP14 は Adobe の形と決めて解釈する。12 バイトより短い APP14 があると、詳細表示の `dump()` が `IO_Bit_Exception` を投げる。ColorTransform が 0〜2 以外だと Undefined array key の Warning が出る。
- `jpegdelmeta.php` は APP14 (Adobe) と APP2 (ICC プロファイル) も消すので、色の解釈が変わることがある。
- `jpegrepair.php` が 0x00 を補うのは SOS の `data` の中だけ。既定では SOS が次のマーカーで切られるので補う所が無く、エスケープされていない 0xFF があると `parse()` の段階で失敗する。`-S` を付けると SOS 以降が 1 つになるが、RST マーカーにも 0x00 を補うので、RST を含む JPEG は壊れる。
- ダンプの表記: RST の `(Huffman Encoded Data len:)N` は書かれたとおりに出る。
- ライブラリが警告を `STDERR` に書くので、CLI 以外では使えない場合がある。
