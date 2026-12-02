# Light OS — PDF Tools

## Viewing

```bash
evince file.pdf &        # GNOME document viewer
mupdf file.pdf           # very light, install via module
```

## Text and information (poppler-utils)

```bash
pdfinfo file.pdf                     # pages, size, metadata
pdftotext file.pdf out.txt           # extract text
pdftotext -layout file.pdf out.txt   # keep the column layout
pdfimages -all file.pdf img          # extract embedded images
pdftoppm -png -r 150 file.pdf page   # render pages to PNG
```

## Merging and splitting

```bash
# poppler
pdfunite a.pdf b.pdf c.pdf merged.pdf
pdfseparate file.pdf page-%d.pdf

# qpdf (install via module)
qpdf --empty --pages a.pdf b.pdf -- merged.pdf
qpdf file.pdf --pages . 1-5 -- first-five.pdf
qpdf file.pdf --rotate=+90:1 rotated.pdf
```

## Compressing (Ghostscript)

```bash
gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/ebook \
   -dNOPAUSE -dQUIET -dBATCH -sOutputFile=small.pdf big.pdf
```

`/screen` is smallest, `/ebook` is a good middle ground, `/printer` keeps
high quality.

## Creating PDFs

```bash
# Images to PDF
convert scan-*.jpg scans.pdf             # ImageMagick, see image-tools.md

# Office documents to PDF
libreoffice --headless --convert-to pdf report.odt
```

## Password protection

```bash
qpdf --encrypt userpass ownerpass 256 -- in.pdf locked.pdf
qpdf --password=userpass --decrypt locked.pdf open.pdf
```

## Removing metadata

```bash
exiftool -all= file.pdf
qpdf --linearize file.pdf clean.pdf      # rewrite so the old data is gone
```

See also the [Privacy guide](privacy-guide.md).
