# Overview

| *test* | mPDF | Prince | FOP | AHF |
|---|:---:|:---:|:---:|:---:|
| PDF bookmarks | [ :white_check_mark:](http://mpdf1.com/manual/index.php?tid=118) |  :white_check_mark: |  :white_check_mark: |  :white_check_mark: |
| footnotes | :x:  |  :white_check_mark: |  :white_check_mark: |  :white_check_mark: |
| page breaking footnotes | :x:  |  ? |  :white_check_mark: |  :white_check_mark: |
| endnotes |  :white_check_mark: |  :white_check_mark: |  :white_check_mark: |  :white_check_mark: |
| PDF/A |  :white_check_mark: |  :white_check_mark: |  :white_check_mark: |  :white_check_mark: |
| hyphenation dict |
| PDF versions |
| font embedding |
| image options |

# Test Reports

## Miscellaneous mPDF Tests

### Right-to-left Language Support :heavy_check_mark:

* :grey_exclamation: use an [OTL](http://mpdf1.com/manual/index.php?tid=502) font to display complex scripts

https://github.com/withanage/mpt/blob/master/static/tests/misc/pdf/rightToLeftFonts.pdf

### Footnote placement  :heavy_multiplication_x:

* neither mPDF nor Weasyprint currently support CSS footnotes
* instead, footnotes are handled as references and placed in the back of the document

https://github.com/withanage/mpt/blob/master/static/tests/misc/pdf/footnotes.pdf

## Habenstein Tests

[src (docx, xml)](https://github.com/withanage/mpt/tree/master/static/tests/habenstein/src)
[pdf](https://github.com/withanage/mpt/tree/master/static/tests/habenstein/pdf)

### Out Of The Box

* python vs PHP
* .orig.xml vs xml
* one .fo (Chapter 4)

https://github.com/withanage/mpt/tree/master/static/tests/habenstein/pdf/html2pdfOOTB

### PDF/A

* full document only (references)

https://github.com/withanage/mpt/blob/master/static/tests/habenstein/pdf/html2pdfA/hst.full.pdf