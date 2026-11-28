[[Home]] > [[利用方|Usage]]

# 利用方

メソッドとプロパティの一覧は [[機能|API]]、セグメントの持ち方は [[設計|Design]]、コマンドラインのツールは [[サンプル一覧|Samples]] にあります。

例の `input.jpg` は、640x480 のデジタルカメラの画像 (Exif, ICC プロファイル, RST マーカーを含む) です。

## セグメントの一覧と画像の大きさ

```php
require_once 'IO/JPEG.php';

$jpeg = new IO_JPEG();
$jpeg->parse(file_get_contents('input.jpg'));
foreach ($jpeg->_jpegChunk as $chunk) {
    $name = $chunk->get_marker_name();
    if ($chunk->marker === 0xC0) {  // SOF0
        $chunk->_parseChunkDetail();
        echo "$name {$chunk->X}x{$chunk->Y} components:{$chunk->Nf}\n";
    } elseif (! is_null($chunk->length)) {
        echo "$name length:{$chunk->length}\n";
    }
}
```

```
APP0 length:16
APP1 length:354
APP1 length:2580
APP13 length:56
APP2 length:3160
SOF0 640x480 components:3
DHT length:31
DHT length:181
DHT length:31
DHT length:181
DQT length:67
DQT length:67
DRI length:4
```

## 構造のダンプ

```php
$jpeg->dump(['detail' => true]);                    // jpegdump.php -f input.jpg と同じ
$jpeg->dump([]);                                    // jpegdump.php -D -f input.jpg と同じ (1 セグメント 1 行)
$jpeg->dump(['detail' => true, 'hexdump' => true]); // 元のバイト列の 16 進ダンプも出す
```

`dump()` の引数は省けません。出力の例は [[サンプル一覧|Samples]] の jpegdump.php にあります。

## メタデータを消して COM を足す

`IO_JPEG_Editor` で APP1 (Exif, XMP) と APP13 を消し、APP0 の直後に COM を入れます。
`build()` は結果を echo するので、`ob_start()` で受けてファイルに書きます。

```php
require_once 'IO/JPEG/Editor.php';

$jpeg = new IO_JPEG_Editor();
$jpeg->parse(file_get_contents('input.jpg'));
$jpeg->removeChunk(0xE1);   // APP1 (Exif, XMP)
$jpeg->removeChunk(0xED);   // APP13 (Photoshop)

$com = new IO_JPEG_Chunk();
$com->marker = 0xFE;        // COM
$com->data = "made by IO_JPEG";
$jpeg->updateOrAppendChunkBetween($com, 0xE0, null);  // APP0 の直後に入れる

ob_start();
$jpeg->build();             // build() は結果を echo する
file_put_contents('output.jpg', ob_get_clean());
```

```
% php sample/jpegdump.php -D -f output.jpg
SOI:
APP0: length=16
COM: length=17
APP2: length=3160
SOF0: length=17
(omit)
```

画素は変わりません。同じマーカーのセグメントが既にあると、`updateOrAppendChunkBetween()` は挿入せずに最初のものを差し替えます。

## 値を変えて書き戻す

値に直したプロパティを変えたら、`data` を `null` にします。`build()` がそのセグメントだけプロパティから作り直します。
SOF0 の色成分 ID を `R` `G` `B` にする例です (`jpegcolor.php -c RGB` と同じ。SOS の `Cs` も揃えます)。

```php
require_once 'IO/JPEG/Editor.php';

$jpeg = new IO_JPEG_Editor();
$jpeg->parse(file_get_contents('input.jpg'));
$ids = [ord('R'), ord('G'), ord('B')];
foreach ($jpeg->_jpegChunk as $chunk) {
    if ($chunk->marker === 0xC0) {  // SOF0
        $chunk->_parseChunkDetail();
        $chunk->C = $ids;
        $chunk->data = null;
    } elseif ($chunk->marker === 0xDA) {  // SOS
        $chunk->_parseChunkDetail();
        $chunk->Cs = $ids;
        $chunk->data = null;
    }
}
ob_start();
$jpeg->build();
file_put_contents('rgb.jpg', ob_get_clean());
```

```
% php sample/jpegcolor.php -f rgb.jpg
APP0:
	identifier:JFIF 
	version:1.01
	U:1 Xd:72 Yd:72 Xt:0 Yt:0 RGB(size:0)
SOF0:
	ComponentID: 82(R) 71(G) 66(B) 
```

## SOS 以降をまとめて読む

`parse()` の 3 つ目の引数を `false` にすると、SOS からデータの終わりまでが 1 つのセグメントになります。圧縮データを丸ごと扱うときに使います。

```php
$jpeg = new IO_JPEG();
$jpeg->parse(file_get_contents('input.jpg'), true, false);
```
