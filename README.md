# The Holy Bible: Young's Literal Translation (YLT)

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A clean, searchable Markdown edition of **Young's Literal Translation (YLT)**, the strictly literal Bible translation produced by Scottish publisher and biblical scholar Robert Young (1822–1888). First published in 1862 and revised through the final posthumous 3rd edition of 1898, the YLT seeks to mirror the grammatical structure, word order, and verb tenses of the original Hebrew and Greek texts. This repository provides the complete 66-book Protestant canon (`1,189` chapters, `31,102` verses) organized verse-by-verse in UTF-8 Markdown with Hugo-compatible YAML front matter for study, linguistic comparison, software integration, and digital publishing.

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | Robert Young (1822–1888) |
| **Composition Date** | 1898 (3rd revised edition; 1st ed. 1862, rev. 1887) |
| **Original Language** | British English (translated from Hebrew, Aramaic, and Greek) |
| **Edition / Translator** | 3rd Revised Edition (1898; 66-book Protestant canon; Markdown digital edition) |
| **Repository Type** | Primary Text |

## File Structure

The 66 books of the Protestant canon are organized as lowercase hyphenated directories at the repository root (`1,256` Markdown content files excluding `README.md`: `67` `_index.md` files—root plus 66 books—and `1,189` chapter files comprising `1,039` `chapter-<N>.md` files and `150` `psalms/psalm-<N>.md` files):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── genesis/                     # Old Testament (39 books)
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-50.md)
├── ...
├── psalms/                      # 150 Psalms named psalm-<N>.md
│   ├── _index.md
│   ├── psalm-1.md
│   └── ... (psalm-150.md)
├── ...
├── matthew/                     # New Testament (27 books)
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-28.md)
├── ...
└── revelation/
    ├── _index.md
    ├── chapter-1.md
    └── ... (chapter-22.md)
```

## Original Sources

* **Primary Source Edition:** Robert Young, *The Holy Bible, Consisting of the Old and New Covenants, Translated According to the Letter and Idioms of the Original Languages* (1st ed., Edinburgh: A. Fullarton & Co., 1862; 3rd revised ed., Edinburgh: George Adam Young & Co., 1898).
* **Digital Facsimile / Upstream Corpus:** [eBible.org — Young's Literal Translation (`engylt`)](https://ebible.org/details.php?id=engylt) (combined USFM, VPL/SQL, and plain-text distributions of the 1898 revised edition).

## Editorial & Transcription Methodology

* **Digitization Method:** Compiled into structured UTF-8 Markdown from the eBible.org `engylt` USFM, VPL/SQL, and plain-text distributions (`engylt1898eb.zip`).
* **Spelling & Punctuation:** Preserves nineteenth-century British/Scottish-English orthography and archaic forms (e.g., *honour*, *favour*, *labour*, *armour*, *behaviour*, *centre*, *colour*, *neighbour*, *saviour*, *sceptre*, *shew*, *fulness*, *causeth*, *doth*, *hath*), uses Unicode em-dashes (`—`, `7,116` occurrences), and renders the Tetragrammaton consistently as `Jehovah` (`6,831` occurrences).
* **Pagination & Line Numbers:** Original print page numbers are not retained; Scripture is indexed by book directory, chapter file (`chapter-<N>.md` / `psalm-<N>.md`), and verse number.
* **Omissions & Alterations:** Contains the complete 66-book Protestant canon (`31,102` verses) matching traditional KJV verse numbering without abridgment.

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `meta`, `year`, `cascade`, `group`, and `listStyle` on `_index.md` files).
* **Reference System:**
  * Each chapter file opens with a level-1 heading (`# <Book> <Chapter>`, e.g., `# Psalm 23`, `# John 1`).
  * Verses are placed one per paragraph and prefixed with **bold Unicode superscript verse numbers** (`**¹**`, `**²**`, ...), e.g. from `psalms/psalm-23.md`:

    ```markdown
    # Psalm 23

    **¹** Jehovah [is] my shepherd, I do not lack,

    **²** In pastures of tender grass He causeth me to lie down, By quiet waters He doth lead me.
    ```

* **Annotations & Apparatus:**
  * `[...]` square brackets appear across `1,156` chapters marking translator-supplied English words (e.g., `[is]`, `[are]`).
  * Unicode em-dashes (`—`) appear `7,116` times reflecting Young's clause punctuation.
  * No Markdown footnotes (`[^1]`), italics (`*...*`), blockquotes (`>`), raw HTML tags, HTML entities, or hyperlinks are used.

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). The Holy Bible: Young's Literal Translation (Digital Edition). GitHub.
https://github.com/lyteword/ylt
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** Young's Literal Translation (1862; 3rd revised ed., 1898, by Robert Young, d. 1888) is in the **Public Domain** worldwide (published prior to 1931 in the United States and author deceased more than 70 years ago under life+70 copyright terms).
* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
