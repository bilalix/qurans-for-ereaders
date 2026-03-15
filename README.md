# Qurans for E-Readers

This repository is a personal collection of Quran files that I use across different e-ink devices and reading setups. The main goal is simple: keep everything organised in one place, make it easier to move between devices, and share the collection with anyone else who might find these formats useful.

It is not an official publication or a polished software project. It is a practical library of reading copies in different formats for different screens, workflows, and preferences.

## Why this exists

I read on a mix of e-ink devices, and each one tends to work better with a different format. Some are better with PDF, some with MOBI or KFX, and some need device-specific packages. Keeping those files scattered around was inconvenient, so this repository brings them together in one place.

## Repository layout

### `kindle_kobo_oxyx_etc/`

General files for Kindle, Kobo, Onyx/Boox-style devices, and other readers that can handle standard ebook or PDF formats.

- `epub/quran_arabic.epub`: Arabic EPUB copy.
- `kfx/quran.kfx`: Kindle KFX version.
- `mobi/quran.mobi`: Standard MOBI version.
- `mobi/indopak/`: Split ZIP archives containing larger IndoPak MOBI files.
- `mobi/indopak/quran_white_background.zip.001` + `.002`: Reconstructs `quran_white_background.mobi`.
- `mobi/indopak/quran_black_background.zip.001` + `.002`: Reconstructs `quran_black_background.mobi`.
- `pdf/quran_small_copy.pdf`: Small-copy PDF.
- `pdf/quran_al_madina_by_juz/`: 30 separate PDF files, one for each juz of the Madina mushaf.
- `pdf/indopak/quran_13_lines.pdf`: IndoPak 13-line PDF.
- `pdf/indopak/quran_13_lines_cropped.pdf`: Cropped IndoPak 13-line PDF.
- `pdf/indopak/quran_9_lines_gaba.pdf`: IndoPak 9-line PDF.
- `pdf/indopak/quran_13_line_by_juz/`: 30 separate juz PDFs in IndoPak 13-line format.
- `pdf/indopak/quran_16_line_colored_by_juz/source.txt`: Source links for the larger 16-line coloured files that are not stored directly in this repository.

### `xteink/`

Files prepared for XT EInk devices.

- `X3.zip`: X3 package containing an `.xtc` file plus a screenshot, preset image, and a short README inside the archive.
- `X4.zip`: X4 package containing an `.xtc` file plus a screenshot, preset image, and a short README inside the archive.
- `indopak/`: IndoPak-oriented XT EInk bundle.
    - `indopak/quran_landscape.zip`: Landscape package.
    - `indopak/quran_landscape_by_juz.zip`: Landscape by-juz package.
    - `indopak/quran_portrait.zip`: Portrait package.
    - `indopak/quran_portrait_by_juz.zip`: Portrait by-juz package.
    - `indopak/quran_9_lines_gaba.zip`: 9-line package.
    - `indopak/surah_al_kahf.zip`: Surah Al-Kahf package.
    - `indopak/surah_al_mulk.zip`: Surah Al-Mulk package.

### Root files

- `cover_indopak.png`: Cover image used for the IndoPak material.

## Notes on extraction

The split files in `kindle_kobo_oxyx_etc/mobi/indopak` are meant to be extracted with [7-Zip](https://www.7-zip.org/).

If you want to open one of those larger MOBI files:

1. Install 7-Zip.
2. Keep both parts of the archive in the same folder.
3. Right-click the `.zip.001` file.
4. Extract it with 7-Zip.

That will reconstruct the full MOBI file:

- `quran_white_background.mobi`
- `quran_black_background.mobi`

The same recommendation applies if you want to open any of the ZIP bundles under `xteink/indopak/`.

## Source notes

Some source links are kept in text files inside the repository:

- `kindle_kobo_oxyx_etc/pdf/indopak/quran_13_line_by_juz/source.txt`
- `kindle_kobo_oxyx_etc/pdf/indopak/quran_16_line_colored_by_juz/source.txt`

In particular, the 16-line coloured-by-juz set is referenced by source link instead of being stored directly here because of its size.

## Intended use

This repository is mainly for people who want Quran files ready for e-ink reading without having to gather them again from multiple places. If you use Kindle, Kobo, Boox/Onyx, XT EInk devices, or similar readers, there may already be a version here that suits your device.
