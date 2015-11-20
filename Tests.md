## Miscellaneous Smaller Tests

### Right-to-left Language Support :heavy_check_mark:

* :grey_exclamation: use an [OTL](http://mpdf1.com/manual/index.php?tid=502) font to display complex scripts

https://github.com/withanage/mpt/blob/master/static/tests/misc/pdf/rightToLeftFonts.pdf

### Footnote placement  :heavy_multiplication_x:

* neither mPDF nor Weasyprint currently support CSS footnotes
* instead, footnotes are handled as references and placed in the back of the document

https://github.com/withanage/mpt/blob/master/static/tests/misc/pdf/footnotes.pdf

## Habenstein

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