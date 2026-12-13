# pdf

PDF files written from [Sharp](https://github.com/AndroDevcd/Sharp): pages, text in the 14 standard fonts (measured,
wrapped, aligned), lines and shapes, PNG and JPEG images, links, and the document's information. A port of
[pdfkit](https://github.com/foliojs/pdfkit) (MIT): the same decisions about where a line breaks and the same
operators in the file, with the API in Sharp's shape. Writes PDF 1.7; reads nothing. Written entirely in Sharp.

## Install

```
hone install github.com/androdevcd/pdf
```

```
import ( pdf )
```

Needs Sharp 0.7.6 or newer.

## Use

```
import ( std.io, pdf )

def main() {
    long_text := io_strings.repeat("Sharp writes PDF files with text that is measured and wrapped, shapes, images and links. ", 4);
    pdf.document {
        title("Invoice 42"); author("Sharp");
        page {
            text("Invoice 42").at(72, 720).font(helvetica_bold, 18);
            text(long_text).at(72, 680).width(468).align(justify).font(times, 11);
            line(72, 560, 540, 560).width(0.5).stroke(grey);
            rect(72, 400, 200, 100).fill(rgb(0.9, 0.95, 1.0));
            rounded_rect(300, 400, 240, 100, 12).fill(white).stroke(color("steelblue"));
            circle(420, 450, 30).fill(color("tomato"), 0.5);
            image(new file("bee.png")).at(440, 690).width(100);
            text("example.org").at(72, 380).color(color("blue")).underline().link("https://example.org");
        }
        page(a4).margins(50) { text("Second page, A4 with margins of 50 points.") }
    }.save(new file("invoice.pdf"));

    bytes := pdf.document { page { text("Hello") } }.to_bytes();
}
```

Coordinates are points with the origin at the bottom left of the page, as PDF has it: `at(x, y)` of a text is the
top of its first line, of a rectangle, image or link its bottom left corner. `from_top()` in the document block
switches to pdfkit's way, y measured down from the top. A text or image without `at` flows: it starts where the one
before ended, inside the margins, and goes on to a new page when the page is full (`gap(points)` and
`font(times, 10)` move and change the flow).

The words of a page: `text`, `line`, `rect`, `rounded_rect`, `circle`, `ellipse`, `polygon`, `path` (an SVG path),
`image` (a file, bytes, or a `pdf_image`), `link`, `link_to_page`, `go_to` (to an anchor set with
`text(...).anchor("name")`), `gap`, `font`. What is chained after them: for a text `width`, `height`, `align`
(`left`, `right`, `center`, `justify`), `font(which, size)`, `color`, `line_gap`, `word_spacing`,
`character_spacing`, `indent`, `columns(count, gap)`, `continued()`, `ellipsis()`, `underline()`, `strike()`,
`link(url)`, `break_at_whitespace()`, `no_wrap()`, `oblique()`, `rotation(degrees)`; for a shape `width` (the line
width), `stroke(colour)`, `fill(colour)`, `fill(colour, opacity)`, `dash(on, off)`, `cap`, `join`, `opacity`,
`rotate`; for an image `width`, `height`, `scale`, `fit(w, h)`, `cover(w, h)`, `scale_down(w, h)`, `align`,
`valign`, `flip_horizontal()`, `flip_vertical()`, `opacity`, `link`. The words of a document: `title`, `author`,
`subject`, `keywords`, `creator`, `created(moment)`, `compress(false)`, `from_top()`, `default_font`, `line_gap`,
and `page { }`, `page(a4) { }`, `page(a4).landscape().margins(50) { }`, `page(width, height) { }`.

Fonts are the enum `standard_font`, also as the words `helvetica`, `helvetica_bold`, `helvetica_oblique`,
`helvetica_bold_oblique`, `times`, `times_bold`, `times_italic`, `times_bold_italic`, `courier` (and its three),
`symbol`, `zapf_dingbats`. Colours: `rgb(r, g, b)` and `cmyk(c, m, y, k)` with fractions, `pdf_color.grey(level)`,
`color("#6F6FEF")`, `color("cornflowerblue")` (the 147 CSS names), and the words `black`, `white`, `grey`,
`light_grey`. Paper: `a3`, `a4`, `a5`, `letter`, `legal`, `tabloid`, and `paper.b5`, `paper.of_name("A6")`,
`paper.of_size(w, h)`.

Under the blocks is pdfkit's model, for drawing operator by operator:

```
doc := new pdf_document();
doc.add_page(new page_options());
doc.canvas.font(standard_font.times, 11).text("A paragraph.", new text_options().width(300).align(text_align.justify));
doc.canvas.move_to(72, 100).line_to(300, 100).line_width(2).stroke(pdf_color.parse("red"));
doc.canvas.image(pdf_image.of_file(new file("bee.png")), 72, 150, new image_options().width(120));
doc.canvas.link(72, 300, 200, 14, "https://example.org");
doc.save(new file("drawn.pdf"));
```

`pdf_document.canvas` works in pdfkit's coordinates (y down from the top); `pdf.width_of(text, font, size)` and
`doc.canvas.height_of(text, options)` measure without drawing.

## What is written

PDF 1.7 with a classic cross-reference table and trailer; content streams deflated (zlib) unless `compress(false)`;
the information dictionary (Producer, Creator, CreationDate, and what you set) and an XMP metadata stream; a file
identifier made from the information, so the same input gives the same bytes. Text is written in the 14 standard
fonts with their AFM metrics (Adobe's files, carried in `src/data`) and WinAnsiEncoding; Symbol and ZapfDingbats
through their own encodings; a character WinAnsi has no byte for is written as `.notdef`. Line breaking follows
pdfkit: the Unicode rules for the characters a document holds (after blanks, hyphens and slashes, soft hyphens,
zero-width spaces; required at line ends), kerning across words, the 32-bit arithmetic pdfkit measures in, so a text
wraps where pdfkit wraps it. PNG: a file without an alpha channel keeps its deflated scanlines (FlateDecode with a
PNG predictor); one with alpha, or with transparency in its palette, is decoded and split into colour data and a
soft mask; interlaced files are decoded. JPEG: DCTDecode as it is, size and depth from the SOF header, EXIF
orientation applied when drawn. Links to URLs, pages and named destinations are Link annotations.

## Tests

```
sharpc -P <this folder> -tests -run
```

155 tests in the groups `pdf.objects`, `pdf.fonts`, `pdf.wrapping`, `pdf.text`, `pdf.vector`, `pdf.color`,
`pdf.images`, `pdf.annotations` and `pdf.document`: pdfkit's unit tests (`tests/unit`: object, reference, afm,
standard_font, line_wrapper, text, vector, path, color, png, image, annotations, trailer, metadata_info, document,
page) ported as named rows, with the test images from pdfkit under `tests/data`, and the structure of the written
file checked whole: the xref offsets point at `N 0 obj`, the count and the trailer are right, the file ends with
`%%EOF`, every reference is defined. The sample above is written by the tests to `build/sample.pdf`; Windows'
PDF renderer draws both pages as intended.

## What is not here

- Embedded fonts: no TrueType or OpenType, only the 14 standard fonts. Text outside WinAnsi (Cyrillic, Greek, CJK,
  emoji) is written as the missing glyph, as pdfkit does with a standard font.
- Outlines (bookmarks), forms (AcroForm), encryption, attachments, page labels, tagged PDF (PDF/UA), PDF/A, object
  streams, named JavaScript, the `list()` of pdfkit, and its `table` feature.
- Gradients, tiling patterns and spot colours; a colour is grey, RGB or CMYK.
- Annotations other than links and a sticky note (no highlights, lines, squares, free text, file attachments).
- Text features: the shaping and OpenType features of embedded fonts, right-to-left scripts; `columns` and `ellipsis`
  are there, the text baselines (`text_baseline`) too, but no list bullets or numbering.
- Line breaking: the rules a document in a Latin script meets; CJK text is not broken between its characters, and
  the finer classes of UAX #14 (combining marks, quotation marks, the break-before dashes) are not told apart.
- Fonts set on `add_page` options and page `UserUnit` are written, but not every page option of pdfkit (`layout`
  by name, `pdfVersion`, `displayTitle`, `pageLayout`, `lang`).
- Images: PNG files with a bit depth below 8 are read, but their soft mask for a palette with transparency takes one
  byte per pixel; 16-bit PNGs with alpha keep their high byte (as pdfkit). No GIF, BMP, TIFF or SVG.
- Reading a PDF.

## License

Apache 2.0, see LICENSE.

This package is a port of pdfkit, copyright (c) 2014 Devon Govett, MIT license: the notice is in NOTICE. The AFM
files of the 14 standard fonts under `src/data` are Adobe's, copyright (c) 1985-1997 Adobe Systems Incorporated,
distributed with `src/data/MustRead.html` as their license asks. The test images under `tests/data` are pdfkit's.
