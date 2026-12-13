# Wiki collage poster maker

Make print-ready Wikipedia fact posters. Every tile is a real figure from a Wikipedia article: the image in Wikipedia's gray thumbnail frame with the article's own caption underneath. Fill tiles at random or pick them by search, arrange them, and export a high-resolution JPG sized for printing (up to 36 × 48 in and beyond, at up to 300 dpi).

**Live app:** https://YOUR-USERNAME.github.io/wiki-collage-poster-maker/

![The poster editor, shown with its built-in sample tiles](screenshot.png)

## Features

- **Random facts.** Draw from all of Wikipedia, from articles matching some words, or from a category and its subcategories. You can also restrict to good and featured articles, set a minimum image size, and choose among 23 language editions. Captions are scored so descriptive, fact-like ones win over bare names and dates.
- **Search to place.** Search any article (or paste a Wikipedia link), see every captioned image in it, and click one to drop it into the selected tile.
- **Three layouts.** Justified rows, masonry columns, or an even grid. The rows layout picks row breaks that fill the page exactly while keeping cropping low and captions readable.
- **Tile editing.** Edit captions (`*asterisks*` for italics), drag to change the crop, zoom, lock tiles so Shuffle keeps them, swap tiles by dragging one onto another, undo and redo.
- **Poster styles.** Wikipedia, clean white, night and newsprint themes. Optional title, subtitle, credit line and tile numbers. All poster text is set in Times New Roman.
- **Print export.** Letter, 11 × 14, 11 × 17, 12 × 18, 16 × 20, 18 × 24, 20 × 30, 24 × 36, 27 × 40, 36 × 48, 40 × 60, A4 to A0, B1 or a custom size, in portrait or landscape, at 100 to 300 dpi, with optional 0.125″ bleed. The print resolution is written into the JPG, and a credits file is saved alongside it.
- **Print-quality warnings.** Each tile shows the effective dpi its source image will print at, and low-resolution tiles are flagged before you export.
- **Several posters.** Posters are saved in your browser automatically. Use **Save project file** / **Open project file** to back them up or move them to another browser or computer.

## Using it

1. Open the live app (or download `index.html` and open it in Chrome, Safari or Firefox).
2. Choose a poster size and print quality under **Poster**. The tiles fill themselves with random facts.
3. Click a tile to edit it, or press **Shuffle** to replace every unlocked tile.
4. Press **Export JPG**. Large posters take a minute or two because full-size images are downloaded for every tile.

Keyboard: arrow keys move between tiles, `R` rerolls the selected tile, `L` locks it, `Delete` removes it, `/` opens search, `⌘Z` / `Ctrl+Z` undoes.

### Printing tips

- 150 dpi is the usual target for large posters viewed from a few feet away. Use 300 dpi for small prints viewed up close.
- If a tile is marked low resolution, swap it or give it less space on the poster (fewer tiles per row, or a different arrangement).
- Turn on bleed if your print shop asks for it.

## How it works

Everything runs in the browser. There is no server and no build step: `index.html` is the whole app.

- Article text and images come from the public [MediaWiki Action API](https://www.mediawiki.org/wiki/API:Main_page) (`origin=*` CORS requests) and from `upload.wikimedia.org` / `thumb.wikimedia.org`.
- Random facts come from `generator=random`, or from `generator=search` with `gsrsort=random` for topics, categories (`deepcat:`) and good or featured articles. Each article's figures and captions are read from its parsed HTML.
- Images are requested only at Wikimedia's [standard thumbnail widths](https://www.mediawiki.org/wiki/Common_thumbnail_sizes), since other widths are refused.
- Wikimedia rate-limits anonymous API traffic. The app keeps few requests in flight, backs off when it gets HTTP 429, and resumes on its own. A 30-tile poster takes about 50 API requests.
- The preview and the export share one canvas renderer, so the JPG matches what you see. Large posters are rendered in strips and encoded by a streaming JPEG encoder in a Web Worker, so a 10,800 × 14,400 px export never needs one giant canvas.

## Content and licences

- Captions are Wikipedia text, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Each image keeps its own licence (often CC BY-SA, CC BY or public domain). Many require attribution. Every export comes with a `-credits.txt` file listing each image's article, file page, author and licence, and the **Credits** tab can copy the list.
- The app's own code is released under the MIT License (see `LICENSE`). This project is not affiliated with the Wikimedia Foundation.
