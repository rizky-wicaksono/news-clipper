# Clipo (News Clipper)

Clipo is the new name of News Clipper: the tool names now end in "o", after Wicaksono. The address stays the same, and the file and folder names stay "News Clipper".

Same-size screenshots of news articles from a list of links, plus a CSV clipping list.
Runs on your own Mac with Google Chrome. No AI, no account, nothing is uploaded anywhere.

**[Download and instructions →](https://rizky-wicaksono.github.io/news-clipper/)** · The app has an English and an Indonesian interface.

Built by [Rizky Wicaksono](https://rizky-wicaksono.github.io) as part of a public experiment in *public relations engineering*.

Part of the **[PR Engineer Toolkit](https://github.com/rizky-wicaksono/pr-engineer-tools)**: small, free tools for the repetitive parts of public relations work.

![Clipo (News Clipper) screenshot](docs/screenshot.png)

## The PR problem it solves

Clipping reports are a weekly chore in PR: open every article, take a screenshot, crop it, rename it, paste it into a deck, and type the outlet, date and link into a spreadsheet. Every outlet has a different layout, ads and pop-ups, so the screenshots never match.

Clipo takes a list of links and does the repetitive part: one same-size image per article (outlet logo, headline, main photo and caption), filed by date, plus a CSV clipping list you can paste into your report.

![Example clipping](docs/example-clip.png)

## Use it in your browser

1. [Download the zip](https://rizky-wicaksono.github.io/news-clipper/news-clipper.zip) (or clone this repository) and unzip it, for example into Documents.
2. Right-click **News Clipper.command** → **Open** → **Open**. macOS asks once because the file came from the internet.
   The first run sets itself up (1-2 minutes).
3. Your browser opens http://localhost:8010. Paste news links, one per line, and click **Take screenshots**.
4. Results appear under **Recent clippings**. Open a run to see the images, then click **ZIP** (images + CSV) or **CSV**.
   Links that could not be clipped (for example a deleted article, HTTP 404) are listed with the reason.

Needs: macOS, Python 3 (`python3`) and Google Chrome. Without Chrome, Chromium is downloaded automatically.

## Use it in the Terminal

    cd ~/Documents/news-clipper
    ./clipper.sh links.txt

- `links.txt`: one link per line. A `.csv` with a `url` or `link` column also works.
- Images: `output/<publish date>/<YYYYMMDD>_<outlet>_<headline>.png` (one folder per date; the outlet is in the file name)
- Clipping list: `output/clippings.csv` (captured, link, outlet, published, headline, file, status), appended on every run.

Options:

    --mode logo|compact|page   logo (default): outlet logo + headline + main photo + caption, 1200x1120
                               compact: headline + main photo + caption, 1200x1000
                               page: the page from just above the headline, 1280x1600
    --width / --height    image size
    --no-label            logo/compact without the outlet · date · link line
    --full                also save the whole article as one long image (*_full.png)
    --no-all              do not switch to the single-page version (?page=all on Kompas/Tribun, ?single=1 on Detik)
    --out folder          another output folder
    --show                show the Chrome window while it works
    --overwrite           overwrite files with the same name

## Outlet logos

The default mode puts the outlet's logo at the top. Logos are found in this order:

1. Your own: a picture named after the outlet's website, saved in `~/Library/Application Support/News Clipper/logos/`
   (the page's Settings has an **Open logos folder** button). Name = domain without `www`, plus `.png`, for example
   `kompas.com.png`, `detik.com.png`, `republika.co.id.png`. `.jpg`, `.webp` and `.svg` also work. A logo for the main
   domain also covers its subdomains (`kompas.com.png` serves `nasional.kompas.com`).
2. Otherwise the logo is taken once from the article page itself and saved in the `auto` subfolder of that logos folder. If it looks wrong, copy
   the file one folder up (out of `auto`) and replace it with a better picture.
3. If no logo can be found, the outlet's name is written as text.

Logos are trimmed and scaled to the same visual size, so any picture size works.

## How it works

For each link it opens the article in Chrome without a window, blocks ad and tracker hosts, clicks common
"Accept/Close" buttons, hides pop-ups, cookie banners, floating headers and empty ad boxes, scrolls so lazy images load,
then captures a fixed-size area. The publish date comes from the article's metadata (in Jakarta time), or from the
link; an article without a date goes to an `undated` folder with a `nodate_` file name. Wrapped links from Google
Alerts, Google search or Facebook are opened at the real article, and the outlet is taken from the page that finally
loads. Link lists can be a .txt (any line with a link, also `1. https://…`) or a .csv separated by commas or semicolons.
The CSV is saved so Excel shows Indonesian punctuation correctly.

Use it for your own clipping and monitoring archive. Respect each outlet's terms and do not republish their articles
or photos. Paywalled articles show only what a visitor without a login sees.

## Files

    News Clipper.command   browser version (double-click, or right-click → Open the first time)
    clipper.sh               Terminal version
    setup.sh                 one-time setup (Python environment + Playwright)
    clipper.py               the screenshot engine
    web.py                   local web page for the browser version (localhost:8010, reachable from this Mac only)
    example_links.txt        example list of links

## License

The code in this repository is released under the [MIT License](LICENSE). The Manrope font is under the SIL Open Font License (`fonts/manrope-OFL.txt`). Playwright, installed by `setup.sh`, keeps its own license (Apache 2.0).
