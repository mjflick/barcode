# barcode

QR codes (all 40 versions, levels L M Q H) and Code 128, GS1-128, Code 39,
EAN-13 and UPC-A for [Strada](https://github.com/strada-lang/strada-lang), as
SVG, PNG and text, and drawn on pages of Strada's `PDF` module. Pure Strada, no
libraries.

```bash
pacco add barcode
```

```strada
use lib "pacco_modules";
use Barcode;
use PDF;

func main() int {
    my $qr = Barcode::qrcode("https://example.org/", level => "Q");
    core::spew("link.svg", $qr->svg());
    core::spew("link.png", $qr->png(scale => 8));
    print($qr->text());

    core::spew("ean.svg", Barcode::ean13("400638133393")->svg());    # the check digit is added
    core::spew("part.png", Barcode::code128("AB-1234567890")->png(scale => 2, height => 40));
    core::spew("gs1.svg", Barcode::code128("(01)04012345678901(10)ABC123", gs1 => 1)->svg());

    my $pdf = PDF->new({});
    $qr->pdf($pdf->page(), 50, 50, width => 100);
    $pdf->save("label.pdf");
    return 0;
}
```

The comment at the top of `lib/Barcode.strada` is the reference
(`stradadoc lib/Barcode.strada`).

## Limits

- It writes codes and does not read them.
- No kanji mode (such text is stored as UTF-8), no Micro QR, no codes split
  over several symbols, no EAN supplements, no FNC2 to FNC4 in Code 128.
- UTF-8 text is stored without a mark, as most programs do. Some readers guess
  another character set for short texts; `eci => 1` marks it.
- PNG files of linear codes have no text below the bars; SVG and PDF do.

## Tested against

- The modules of 480 QR codes (every version, level and mode) are the same as
  those of the Python package qrcode.
- zbar 0.23 read 120 random codes of all kinds from the PNG, the SVG (drawn by
  Cairo) and the PDF (drawn by Poppler).
- Pillow read the PNG files at 144 combinations of size, scale and margin.

Not tested with a hand scanner.
