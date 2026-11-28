[[Home]] > [[機能|API]]

# 機能

クラスごとのメソッドとプロパティの一覧です。値に直したプロパティ (`X`, `Q` など) は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_JPEG

| メソッド | 内容 |
|---|---|
| `parse($jpegdata, $eoiFinish = true, $sosScan = true)` | JPEG のデータを読み、`_jpegChunk` に積む。`$eoiFinish` が真なら EOI で止める。`$sosScan` が偽なら SOS 以降を 1 つのセグメントにする |
| `dump($opts)` | 構造を表示する。`detail` が真なら中身も、`hexdump` が真なら 16 進ダンプも出す。引数は省けない。セグメントが無ければ `Exception` |
| `build($opts = [])` | `_jpegChunk` から JPEG のデータを作って echo する (返り値は無い)。セグメントが無ければ `Exception`。`$opts` は使わない |

| プロパティ | 内容 |
|---|---|
| `_jpegChunk` | `IO_JPEG_Chunk` の配列 |
| `_jpegdata` | `parse()` に渡したデータ (16 進ダンプに使う) |

## IO_JPEG_Editor (IO_JPEG を継承)

| メソッド | 内容 |
|---|---|
| `rebuild()` | 作り直せる種類のセグメントを値に直し、`data` を `null` にする (次の `build()` で作り直される) |
| `updateOrAppendChunkBetween($chunk, $beforeChunk, $afterChunk)` | `$chunk` と同じマーカーのセグメントがあれば、最初のものを差し替える。無ければ、マーカー `$beforeChunk` のセグメントの後ろか、マーカー `$afterChunk` のセグメントの前に入れる。両方を指定すると、`$beforeChunk` より後ろにある最初の `$afterChunk` の前に入れる。入れられなければ `false`。両方 `null` なら `Exception` |
| `removeChunk($marker)` | そのマーカーのセグメントをすべて消す |

## IO_JPEG_Chunk

| メソッド | 内容 |
|---|---|
| `parse($bitin, $sosScan = true)` | `IO_Bit` の現在の位置からセグメントを 1 個読む (`IO_JPEG::parse()` の中で使う) |
| `build($bit)` | セグメントを `IO_Bit` に書く。`data` が `null` なら先に `_buildChunkDetail()` で作る |
| `dump($opts = [])` | セグメントを表示する (`IO_JPEG::dump()` から呼ばれる) |
| `_parseChunkDetail()` | `data` を値に直してプロパティに入れる。2 回目以降は何もしない |
| `_buildChunkDetail()` | プロパティから `data` を作る |
| `dumpChunkDetail()` | 値に直した中身を表示する |
| `get_marker_name($marker = null)` | マーカーの名前 (`SOI`, `APP1`, `SOF0` など)。省くとそのセグメントのマーカー。表に無ければ `0xB0` の形 |

| プロパティ | 内容 |
|---|---|
| `marker` | マーカーの 2 バイト目 |
| `data` | 中身のバイト列 (長さのフィールドを除く) |
| `length` | 長さのフィールドの値。長さを持たないセグメントでは `null` |
| `startOffset` | ファイル中の位置 |
| `fillLength` | マーカーの前の fill byte (0xFF) の数 |
| `marker_name_table` | マーカーと名前の表 |
| `SOF_description_table` | SOFn の説明 (`Baseline DCT` など) |

## よく使うマーカー

| マーカー | 名前 | マーカー | 名前 |
|---|---|---|---|
| `0xD8` | SOI | `0xC4` | DHT |
| `0xD9` | EOI | `0xDB` | DQT |
| `0xE0` | APP0 (JFIF) | `0xDA` | SOS |
| `0xE1` | APP1 (Exif, XMP) | `0xDD` | DRI |
| `0xE2` | APP2 (ICC プロファイル) | `0xD0`〜`0xD7` | RST0〜7 |
| `0xEE` | APP14 (Adobe) | `0xFE` | COM |
| `0xC0`〜`0xC2` | SOF0〜2 (Baseline, Extended, Progressive) | | |
