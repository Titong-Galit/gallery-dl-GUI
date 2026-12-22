# gallery-dl-GUI
A Tkinter front-end for gallery-dl, a downloader by Mike Fährmann.


# gallery-dl GUI

A small Tkinter desktop front-end for [gallery-dl](https://github.com/mikf/gallery-dl)
with a built-in Settings page for logins (cookies, tokens, API keys, `arl`, ...).

gallery-dl itself must already be installed (`pip install gallery-dl`).
This app does not bundle or install it — it just builds a gallery-dl config
from the settings and runs `gallery-dl` for you.

Optional: to remove bottom watermarks / scanlation footers from downloaded
images, install Pillow + numpy (`pip install pillow numpy`). The built-in
watermark auto-crop (on by default) matches each page against your saved
MangaFox templates in `mangafox_templates` and cuts at the trained watermark
height before packing into `.cbz`.

Optional for proxies: `requests` + `PySocks` (`pip install requests pysocks`)
enable SOCKS proxy checks and faster HTTPS proxy testing. Without them the
Proxies page still works with plain HTTP proxies via Python's standard
library.

Optional for the manga catalog: `requests` is needed to sync the catalogs
(`pip install requests`); BeautifulSoup (`pip install beautifulsoup4`) improves
HTML parsing but the app falls back to a built-in parser when it is missing.

## Run

```
python gallery_dl_gui.py
```

or double-click `run.bat` (uses `pythonw`, so no console window).

You can also pass URLs straight in:

```
python gallery_dl_gui.py https://www.pixiv.net/en/users/1234
```

## Build a standalone `.exe` (PyInstaller)

```
pip install pyinstaller
pyinstaller --noconfirm --onefile --windowed --name gallery_dl_gui gallery_dl_gui.py
pyinstaller --noconfirm --onedir --windowed --name gallery_dl_gui gallery_dl_gui.py
```

The built app is only the GUI — it needs gallery-dl's own `gallery-dl.exe`.
Either keep `gallery-dl.exe` next to the built app (in the same folder as the
`.exe` for `--onefile`, or inside the app folder / `_internal` for `--onedir`),
or bundle it into the build:

```
pyinstaller --noconfirm --onefile --windowed --name gallery_dl_gui --add-binary "gallery-dl.exe;." gallery_dl_gui.py
```

The frozen app only looks for an external `gallery-dl.exe` next to itself,
inside its bundle folder, or on `PATH`; it never relaunches itself as
`gallery-dl`.

### Portable settings

By default settings live in `%APPDATA%\gallery-dl-gui`. In *Settings -> General
-> Settings location* you can switch to **Alongside this app** (portable) or a
**Custom folder**. Saving moves `settings.json`, `gallery-dl.json`,
`cookies.txt` and `mangafox_templates` (if present) to the new folder and uses
it from then on. For a built exe, "alongside" means the folder containing the
`.exe` (works for both `--onefile` and `--onedir`); make sure that folder is
writable (not `C:\Program Files`). You can also create an empty
`gallery-dl-gui.portable` file next to the script/exe by hand to turn on
portable mode. A custom folder is remembered in `config-location.txt` in the
default AppData folder so the app finds it on the next launch.

## What it does

* **Modern sidebar layout:** a left sidebar switches between four pages:
  **Download** (a compact URL queue — one short box since the log now shares
  the page — plus chapter range, Resume and Auto-crop options, and a **Log**
  panel directly below with the warnings/errors filter and **Export log…**;
  the inner **Manga catalog** tab holds the catalog browser
  described below), **Jobs** (per-URL status, file counts, manga state,
  search/status filters, Details / Copy missing / Recheck chapters / Retry
  failed / Remove buttons, with an inner **Jobs / Library** tab bar where
  Library holds tracked manga across sessions), **Proxies** (scrape, check and
  rotate proxies) and **Settings** (all app options in General / Sites-Logins /
  Cropping / Advanced tabs). Everything is embedded in the main window — no
  Settings or Proxy pop-up windows. The theme toggle sits at the bottom.
  `Ctrl+1` … `Ctrl+4` jump to Download, Jobs, Proxies and Settings.
* **Manga catalog (Download → Manga catalog tab, or *Tools → Manga catalog* /
  `Ctrl+Shift+M`):** browse several gallery-dl-supported manga sites without
  leaving the app: **FanFox**, **WeebCentral**, **MangaHere**, **MangaTown**,
  **Webtoons**, **Tapas** and **Dynasty Scans**. Pick a source and click
  **Update / Sync catalog** to fetch the full directory in the background
  (progress is shown next to the buttons and reported in the log); results are
  cached per source as `manga_catalog_<source>.json` (e.g.
  `manga_catalog_fanfox.json`, `manga_catalog_webtoons.json`) in the settings
  folder and reloaded on the next launch. Each source brings what it publishes:
  FanFox / MangaHere / MangaTown include ratings (MangaTown also has author,
  status and genres), WeebCentral has full metadata, Webtoons lists titles
  across 17 genre pages (merging genres for titles that appear in several),
  Tapas uses its public catalog API (author, status, year, genres) and Dynasty
  Scans is an alphabetical Yuri directory with title/URL only. **Filters** cover
  title, type (Japanese Manga, Korean Manhwa, Chinese Manhua, Webtoon, ...),
  author, artist, genres (click to include, double-click to exclude, click
  again to clear), rating, year and completed/ongoing.
  **Merge CSV…** adds rows from a CSV export into the cache, **Export CSV…**
  saves the filtered list, **Add to queue** appends the selected title URLs to
  the URL box and jumps back to the Download & Log view, and double-clicking a
  row opens its page in the browser. Needs `requests` for syncing (BeautifulSoup
  is optional; a built-in fallback parser is used when it is missing).
* Multi-URL queue, one URL per line — jobs run one after another.
* Save the current URL list to a text file (**Save…** / `Ctrl+S`) and
  load it again later with **Load…** to continue where you left off.
  With *Settings → General → Options → Remember URL list between sessions*
  ticked (default), the URL box is also restored automatically on the next
  launch (ignored when URLs are passed on the command line).
* **Manga Library (persistent, under Jobs → Library):** every manga tracked
  after a download or recheck is remembered in `manga_library.json` in the
  settings folder, with title, site, Ongoing/Completed state, downloaded/total
  chapters, missing chapters, folder path, last checked time and check history
  (last 20 checks). The **Library** tab lists all tracked titles with search
  and state filters, summary counts and a count badge in the sidebar. Select a
  title for **Details**, **Copy missing**, **Open folder**, **Recheck selected**
  or **Remove** (removing does not delete files); **Recheck all ongoing** runs
  a recheck for every ongoing title one after another. Rechecks launched from
  the Library stay on the Library tab and reuse each title's stored chapter
  range. *Settings → General → Manga chapter tracking → Auto-recheck ongoing
  manga every [N] hours* (0 = off) rechecks all ongoing titles automatically
  in the background, using the same queue.
* **Jobs actions and filters:** the **Jobs** tab has a URL/title search box and
  a status filter (All / Waiting / Running / Done / Failed / Cancelled).
  **Retry failed** replaces the job list with fresh Waiting jobs for every
  failed URL, keeping each job's chapter range; **Remove** deletes the selected
  row without touching downloaded files.
* **Finish notifications:** when a download or recheck finishes (or an
  automatic recheck finds changes), the taskbar button flashes and a short
  sound plays. Turn it off in *Settings → General → Options → Notify when
  downloads or rechecks finish*.
* **gallery-dl update check:** *Tools → Check for gallery-dl updates* asks
  GitHub for the latest release in the background and compares it with the
  installed `gallery-dl --version` (it only reports; it never installs
  anything).
* **Continue where you left off:** the *Resume: skip already downloaded* checkbox
  (on by default) keeps a download archive so re-running a URL only fetches new
  chapters/files — also works with `.cbz`.
* **Chapter range for manga sites:** the *Chapters: [ ] to [ ]* boxes download
  only a chapter range (e.g. `50` to `80`, decimals like `8.5` work too) from
  title URLs on MangaDex, MangaFreak, WeebCentral, TCB Scans, Webtoons
  (episodes), MangaFox, MangaTown, MangaRead, RawKuma, MangaKakalot/Manganato,
  MangaFire and MangaPark. Leave them empty for everything.
* **Manga chapter tracking (manga sites only):** after a manga title URL
  finishes, the app asks gallery-dl itself for the title's chapter list, checks
  which chapters are on disk, and logs how many are downloaded plus any missing
  chapter numbers. Manga folders are organized below the output folder as
  `<output>/Ongoing/<site>/<manga>` while chapters are missing and
  `<output>/Completed/<site>/<manga>` once every listed chapter has been
  downloaded. Re-running a title later that has new chapters moves it back to
  `Ongoing`. The Jobs table shows the state and missing count, and
  double-clicking a job opens a details window with the full missing chapter
  list, folder path, check history and notes. Right-click a job (or use the
  details window) for **Recheck chapters** and **Copy missing chapters**.
  * **Recheck chapters** re-lists the manga's chapters and updates the
    Ongoing/Completed state without downloading anything; it reuses the job's
    chapter range and stored manga folder, and is disabled while a download is
    running.
  * **Range-aware reporting:** when a *Chapters* range was used, missing
    chapters are split into *Missing in selected range* and *Missing outside
    selected range*. Chapters outside the selected range still count as
    missing, so the manga stays in `Ongoing` until every listed chapter is
    downloaded — the details window and log explain this.
  * **Copy missing chapters** copies a plain-text summary (grouped by range
    when applicable) to the clipboard.
  * **Check history:** the details window keeps the last checks and state
    moves (time, state, downloaded/total, missing count, moved-from, note).
  * **Manga-site map refresh:** *Tools → Refresh manga site list* runs
    `gallery-dl --list-extractors`, derives manga-like hosts from the
    extractor examples, and saves the extra host map to `manga_sites.json` in
    the settings folder (the built-in list stays as fallback for frozen
    builds). If gallery-dl uses a manga-like extractor for a host the map does
    not know, the log shows a one-time warning pointing to that menu item.

  Toggle it and rename the `Ongoing` / `Completed` folders in
  *Settings → General → Manga chapter tracking*; *Tools → Open
  Ongoing folder* / *Open Completed folder* jump straight there. General
  galleries (Pixiv, Twitter, etc.) are not tracked or moved.
* **Watermark auto-crop (template-based, MangaFox):** on by default — tick or
  untick *Auto-crop watermark* next to *Resume: skip already downloaded* in the
  main window. Every downloaded page is matched against your saved watermark
  templates (the `mangafox_templates` PNG + JSON library made by the MangaFox
  library cropper) and cut at the trained watermark height; unmatched pages are
  left untouched. Configure the templates folder, match strictness (default
  `0.45`), *Preview on image…* and *Open templates folder* in *Settings →
  Cropping*. When *Save as `.cbz`* is also on, pages are cropped first and then
  packed into the `.cbz`. Needs Pillow + numpy (`pip install pillow numpy`).
  This template method replaces the earlier gap-scan cropper.
* **Residential proxy scraper, checker and rotator:** open the **Proxies** page
  in the sidebar (or *Tools → Proxies*, or *Settings → General → Network →
  Open Proxies tab →*). It can fetch proxy lists from
  custom residential/custom URLs (one per line, optional Basic auth in the
  URL), from public free lists (not guaranteed residential), and from a
  provider gateway/API (`http://gateway:port` or `socks5h://gateway:port` with
  optional username/password). Candidates are tested against a configurable
  **Test target URL** (pick a preset: MangaDex, DeviantArt, Pinterest,
  Google 204, or type your own), optionally filtered by country, sorted by
  latency, and collected until the **target working goal** is reached. The
  DeviantArt preset tests `https://www.deviantart.com/robots.txt` because
  DeviantArt's HTML pages often return 403 (CloudFront) to free/datacenter
  proxies. The action toolbar
  (**Scrape & Check**, **Stop**, **Import .txt…**, **Export .txt…**,
  **Re-verify**, **Remove selected**, **Clear**) sits directly below the proxy
  table. **Re-verify** updates every row in place and marks unreachable proxies
  as *Failed* instead of removing them from the list. **Use Selected** sets
  the active proxy; **Import .txt…** / **Export .txt…** move proxy lists as
  plain text. Tick *Settings → General → Network → Auto-rotate proxy on ban/error*
  to retry a failed job with the next pooled proxy whenever gallery-dl reports
  a ban / 403 / 429 / proxy or Cloudflare error (fatal errors such as 404 or
  unsupported URLs are not retried). The proxy used last is remembered and
  listed first on the next run. Scraper settings and provider credentials are
  saved in `settings.json` (plain text); scraped pool entries are kept only in
  memory/session unless you export them.
* **URL auto-detection:** when you type or paste URLs, the right side of the
  URL header shows the detected site(s) — e.g. `Detected: MangaFox
  (fanfox.net)`. Hover a URL line for a tooltip with the site's notes and
  whether the *Chapters* range applies; *Change…* preselects the matching
  site in *Sites / Logins*. Hovering any entry in the *Sites / Logins* list
  also shows its tooltip.
* Light / dark theme: click the **☾ Dark mode / ☀ Light mode** button at the
  bottom of the sidebar, use *Tools → Dark mode*, or press `Ctrl+Shift+D`. The
  choice is saved in `settings.json` and restored on the next launch; the
  Settings and Proxies pages, sidebar, cards and job/log views follow the
  active theme.
* Live log with colour-coded info / warning / error lines and `saved` / `skip`
  entries, a **Show** filter (All / Warnings & errors) and **Export log…**,
  plus a Jobs table with per-URL status, file counts, timing, search/status
  filters and **Retry failed** / **Remove** actions. Select a job to enable
  the **Details**, **Copy missing**, **Recheck chapters**, **Retry failed**
  and **Remove** toolbar buttons (right-click and double-click work too).
* Stop button terminates the running gallery-dl process.
* Settings page with four tabs across the top:
  * **General** — output folder, filename format, download archive (*Resume*),
    proxy (plus *Auto-rotate proxy on ban/error* and *Open Proxies tab →*), retries,
    timeout, request interval, rate limit, dry run,
    Windows-safe names, **save as `.cbz` comic archive**, **pack `.cbz` as
    each chapter finishes (before the next chapter/link)**, **Track manga
    chapters** (`Ongoing` / `Completed` folder names, missing-chapter
    reporting, **Auto-recheck ongoing manga every [N] hours**), **Notify when
    downloads or rechecks finish**, **Remember URL list between sessions**,
    metadata / info.json / tags output, extra CLI arguments, and
    **Settings location** (user profile, alongside the app for portable mode,
    or a custom folder).
  * **Sites / Logins** — ready-made forms for Pixiv, Pixiv Fanbox, Twitter/X,
    Patreon, ExHentai/E-Hentai, Reddit, Instagram, Danbooru, Gelbooru, Weibo,
    SubscribeStar, DeviantArt, Pinterest, MangaDex, MangaFreak, WeebCentral,
    TCB Scans, Webtoons, Tapas, MangaFox, MangaTown, MangaRead, RawKuma,
    MangaKakalot / Manganato, MangaFire and MangaPark. Each site has a
    **Test this login** button.
  * **Cropping** — template watermark auto-crop: enable, templates folder,
    found-template count, match strictness (0.20–0.85), *Preview on image…*
    and *Open templates folder*.
  * **Advanced** — arbitrary `site / key / value` extractor options (this is
    where you put anything not covered by the presets, e.g. an `arl` token:
    site = the extractor name, key = `arl`), plus a raw JSON override that is
    merged last into the generated config.
* Browser-cookie import (`--cookies-from-browser`) instead of pasting cookies.
* Per-site cookies are written both into the generated gallery-dl config
  (`extractor.<site>.cookies.*`) and into a Netscape `cookies.txt` that is
  passed with `-C`, which is what some extractors actually need.

## Login fields at a glance

| Site | What to paste |
| --- | --- |
| Pixiv | `PHPSESSID` cookie and/or OAuth `refresh-token` (`gallery-dl oauth:pixiv`) |
| Fanbox | `FANBOXSESSID` cookie |
| Twitter / X | `auth_token` + `ct0` cookies |
| Patreon | `session_id` cookie |
| ExHentai | `ipb_member_id`, `ipb_pass_hash`, `igneous` |
| Reddit | `reddit_session` cookie |
| Instagram | `sessionid` + `csrftoken` |
| Danbooru | username + API key |
| Gelbooru | user id + API key |
| Weibo | `SUB` + `SUBP` cookies |
| SubscribeStar | session cookie |
| Pinterest | optional: `_pinterest_sess` + `csrftoken` cookies (public boards need none) |
| DeviantArt | optional: `auth` + `auth_secure` + `userinfo` cookies, or username + password; own `client-id` / `client-secret` strongly recommended (shared key is rate-limited) |
| MangaDex | optional: username + password + personal API `client-id` / `client-secret`, `lang` |
| MangaFreak | nothing — public, just paste the URL |
| WeebCentral, TCB Scans, Webtoons, MangaFox, MangaTown, MangaRead, RawKuma | nothing — public, just paste the URL |
| Tapas | optional: email + password (or `_cpc_` cookie) for subscriber/adult episodes |
| MangaKakalot / Manganato | nothing — public; behind Cloudflare, may need browser cookies |
| MangaFire | nothing - public; optional `lang` (default `en`). **Broken since Dec 2026** — MangaFire's site redesign removed the API gallery-dl uses (404 / NotFoundError); use MangaDex or another mirror until gallery-dl updates |
| MangaPark | nothing — public; optional `source` on the Advanced tab |

Cookies are copied from the browser's developer tools
(Application → Cookies). Everything else can be set on the Advanced tab.

## Files created

By default everything lives in your user profile:

* Windows: `%APPDATA%\gallery-dl-gui\`
* Linux/macOS: `~/.config/gallery-dl-gui/`

Use *Settings -> General -> Settings location* to move everything to a custom
folder or alongside the app (portable mode). For a built exe, "alongside" is
the folder containing the exe. The files stay together in whichever folder is
selected:

```
settings.json     your settings (includes cookies/tokens in plain text)
gallery-dl.json   generated gallery-dl config (rewritten on every run)
cookies.txt       generated Netscape cookies file (rewritten on every run)
manga_sites.json  optional refreshed manga host -> extractor map
                  (written by Tools -> Refresh manga site list; safe to edit)
manga_library.json  tracked manga library (title, state, missing chapters,
                    folder, check history) used by the Library tab
last_urls.txt     remembered URL list from the previous session
                  (only when Remember URL list between sessions is on)
manga_catalog_fanfox.json       cached FanFox catalog (Manga catalog tab)
manga_catalog_weebcentral.json  cached WeebCentral catalog
manga_catalog_mangahere.json    cached MangaHere catalog
manga_catalog_mangatown.json    cached MangaTown catalog
manga_catalog_webtoons.json     cached Webtoons catalog
manga_catalog_tapas.json        cached Tapas catalog
manga_catalog_dynastyscans.json cached Dynasty Scans catalog
gallery-dl-gui.portable   marker created in portable mode (next to the app)
mangafox_templates\       optional watermark templates, if kept in this folder
```

Moving the settings folder to a custom/portable location also carries
`manga_library.json` and `last_urls.txt` along with the other files.

**Privacy:** cookies, tokens and proxy provider credentials are stored in plain
text. Keep the settings folder private, don't commit it anywhere, and remember
that a portable copy carries them with it. Use *Tools → Open settings folder* to
get there quickly.

## Tests

Permanent regression tests for manga tracking, the v3.0/v3.1 features and the
manga catalog (Library, auto-recheck, notifications/URL memory, Jobs/Log
filters, update check, merged Download & Log view, Jobs/Library tabs, embedded
Settings/Proxies pages, catalog parsing/filtering/CSV/queueing) live in
`tests/`:

```
python -m unittest discover -s tests -v
```

They use temporary folders and never touch `settings.json`, portable files,
or your real config/output folders.

## Tips

* **Save as `.cbz`:** tick *General → Options → Save as .cbz comic archive*.
  gallery-dl then packs each chapter / gallery into a single
  `<chapter name>.cbz` (a ZIP of the images) next to where the folder would
  have been — handy for comic readers. Leave it off for loose image files.
  Keep **Resume** ticked so later runs only download chapters that are not in
  the archive yet and add them as new `.cbz` files. If every file is skipped,
  the log tells you how to force a rebuild (uncheck Resume or delete the
  archive file, which is `.gallery-dl-archive.sqlite3` in the download folder
  unless you set another path in Settings). When **Auto-crop watermark** is on
  (the default), the app receives the downloaded images, crops them with your
  templates first, and then packs the cropped images into the `.cbz` itself —
  Resume still works the same way, and re-runs append new pages to an
  existing `.cbz`. Untick *Auto-crop watermark* in the main window to let
  gallery-dl pack the `.cbz` directly without cropping. Flat Webtoons / Naver
  Webtoon folders are kept unpacked while manga tracking is on (see *Missing
  chapters* below).
* **Pack `.cbz` before the next chapter/link:** tick *General → Options → Pack
  .cbz as each chapter finishes (before next chapter/link)* together with
  *Save as `.cbz`*. With Auto-crop on, the app watches gallery-dl's output and
  as soon as a chapter's files are complete it briefly pauses gallery-dl,
  crops and packs that chapter's `.cbz`, then lets the next chapter continue —
  so raw pages do not pile up for the whole title. The next link in the URL
  queue still starts only after the current link is fully cropped and packed.
  With Auto-crop off, gallery-dl's own `--cbz` already packs each chapter
  before moving on, so the option mainly matters alongside auto-crop.
* **Watermark auto-crop (`Auto-crop watermark`):** uses your saved template
  library (the `mangafox_templates` PNG + JSON pairs) instead of scanning for
  white gaps. It is on by default; leave the templates folder blank to
  auto-detect `mangafox_templates` in the app's settings folder, the app
  folder, or your Desktop; otherwise browse to the folder that holds the
  template `.png` + `.json` pairs in *Settings → Cropping*. Pages matching a
  template are cut at its trained watermark height; unmatched pages stay
  untouched and animated GIFs are skipped. *Match strictness* defaults to
  `0.45` (lower = matches more pages, higher = stricter); use
  *Preview on image…* in *Settings → Cropping* to see the red cut line and
  score on one of your own pages before downloading. Needs Pillow + numpy
  (`pip install pillow numpy`). If a crop fails for one image it is logged as a
  warning and the file is kept uncropped. By default cropping runs after
  gallery-dl finishes each URL, and the app then builds the `.cbz` itself from
  the cropped files (with early `.cbz` packing ticked, it crops and packs each
  chapter instead, before the next chapter continues). Old settings from the
  gap-scan version are migrated automatically, with auto-crop turned on.
* **Download only some chapters:** type a start and/or end chapter in the
  *Chapters* boxes above the URL buttons. For example `50` to `80`, or just
  `100` in the first box for "chapter 100 onward". Decimals work too (`8.5`).
  It applies to manga title URLs from the supported manga sites; chapter URLs
  and other sites ignore it. Combined with Resume, you can also just re-run the
  whole title and only missing chapters are fetched.
* **Missing chapters / Ongoing vs Completed:** paste a manga **title** URL (not
  an individual chapter or listing URL) from a manga site. When the download
  finishes, the log shows e.g. `Manga: Title — 118/120 chapter(s) downloaded`
  and `Missing chapters (2): 45, 46`, and the job row in the Jobs table shows
  `Ongoing · 2 missing` or `Completed`. Double-click the row (or right-click →
  *Job details*) to see every missing chapter number, the folder path, notes
  and the check history. Right-click a job for **Recheck chapters** (refresh
  the chapter list and state without downloading; also in the details window)
  and **Copy missing chapters** (copies the missing list to the clipboard).
  A series stays in `Ongoing` while chapters are missing (or when the chapter
  list could not be fetched); once all listed chapters are present it moves to
  `Completed`, and if the site later lists new chapters the next run or recheck
  moves it back to `Ongoing`. gallery-dl's own chapter names/folders are
  checked for each listed chapter, including `.cbz` files; `.part` partial
  downloads do not count. When a *Chapters* range was selected, the log and
  details split missing chapters into *in selected range* and *outside selected
  range*; chapters outside the range still count as missing, so the series
  stays in `Ongoing` until everything listed is downloaded.
  Notes and limits:
  * Tracking works for title URLs on manga sites (MangaDex, MangaFox,
    MangaKakalot/Manganato, Webtoons, Naver Webtoon, TCB Scans, MangaFire,
    MangaPark, MangaFreak, MangaRead, MangaTown, RawKuma, WeebCentral,
    MangaReader, Batcave, Hiperdex, AllPornComic, Dynasty Scans, Dandadan,
    etc.). Non-manga galleries are never moved.
  * If gallery-dl uses a manga-like extractor for a host that is not in the
    built-in map, the log warns once and points to *Tools → Refresh manga site
    list* (which writes `manga_sites.json`) or you can add the host/category
    there by hand. *Tools → Refresh manga site list* needs `gallery-dl` and
    cannot run while a download is in progress.
  * Very long manga titles can exceed Windows' classic 260-character path
    limit; chapter detection and Ongoing/Completed moves use extended-length
    paths so they still work, but keep the output folder reasonably short if
    gallery-dl or other tools also need to open those files.
  * Chapter and listing URLs cannot be checked for completeness — they stay
    `Ongoing` with a "chapter list was empty" note.
  * Webtoons and Naver Webtoon download episodes into one flat folder; while
    tracking is on they are kept as loose images (folder-wide `.cbz` packing
    is skipped for those two sites) so each episode number stays visible.
    Picking a few chapters with the *Chapters* range box still downloads those
    episodes, but other episodes will show as missing.
  * If the site does not expose chapter numbers in gallery-dl's metadata the
    app falls back to the numbers in chapter URLs; unusual layouts or
    multi-manga URLs are left in `Ongoing` with a warning instead of being
    marked complete.
  * **Library and scheduled rechecks:** open **Jobs** in the sidebar and switch
    to its **Library** tab to see every manga you have downloaded or rechecked,
    including
    titles from earlier sessions. Search by title/URL/site, filter by
    Ongoing/Completed, double-click for full details and check history, copy
    missing chapters, open the manga folder, recheck one title or
    **Recheck all ongoing**. Tick *Settings → General → Manga chapter tracking
    → Auto-recheck ongoing manga every [N] hours* to let the app recheck
    ongoing titles automatically; when a recheck finds new chapters or a move
    between Ongoing/Completed the status bar, log and finish notification
    report it. Removing a title from the Library only forgets it — the files
    stay on disk.
  * **Retrying failures:** if some URLs failed (for example due to a proxy or
    rate limit), fix the cause and press **Retry failed** on the Jobs tab.
    Only failed jobs are re-queued, and each keeps the chapter range it was
    started with. Use the search/status filters to find a job, **Remove** to
    clear old rows, and **Export log…** on the Download & Log view to save the
    full session log (the *Show* filter only changes what is displayed).
  * **Checking for gallery-dl updates:** *Tools → Check for gallery-dl
    updates* compares your installed version with the latest GitHub release
    and reports the result in the status bar and log.
  * MangaFire chapter listing is affected by the same site breakage as its
    downloads (see below).
* Start with **Test this login** after filling in a site — it runs a dry-run
  extraction and prints the result in the log.
* **MangaDex only downloads one chapter:** the *Chapter language* field in
  Settings → Sites filters chapters (`en` = English only). Clear it to get all
  languages, or list several: `en,ja`. Also, MangaDex marks licensed chapters
  as *external* links to the official publisher — those cannot be downloaded
  by anyone.
* **MangaKakalot / Manganato: `Cloudflare challenge (403 Forbidden)`** —
  Cloudflare only lets requests through with the browser session that passed
  its check. Easiest fix:
  1. Open the site in Chrome (or Firefox) and wait for the page to load.
  2. Close that browser **completely** (Chrome keeps background processes —
     check Task Manager for `chrome.exe`).
  3. Settings → General → **Load cookies from browser** = that browser, then run
     again. For these sites the app automatically sends that browser's own
     User-Agent together with the cookies, which Cloudflare requires.

  Can't close the browser? In the browser's DevTools → Application → Cookies
  copy `cf_clearance`, and from DevTools → Network → any request copy the
  `User-Agent` request header; paste both into Settings → Sites / Logins →
  MangaKakalot / Manganato. The cookie is tied to that exact User-Agent and
  your current IP address, and expires after a while. Alternatively download
  the same manga from MangaFox, MangaTown, MangaRead, WeebCentral or MangaDex.
* **MangaFire returns `404` / `NotFoundError`:** MangaFire redesigned its
  site in December 2026; gallery-dl 1.32.22 still calls the removed
  `/api/titles/...` endpoint while the new site uses a token-protected
  `/api/v2` API. Nothing in this app can work around that — use MangaDex or
  another mirror until gallery-dl updates its MangaFire extractor.
* `cookies: [Errno 13] Permission denied …\Chrome\User Data\...\Cookies` means
  Chrome is running and Windows has locked its cookie database. Close Chrome
  completely, or use Firefox / paste cookies under *Sites / Logins*.
* If a site returns 429 / "too many requests", increase *Request interval*
  (e.g. `2.0-4.0`) or set a proxy.
* `gallery-dl` skips files listed in the download archive (Resume). Clear the
  archive file (path shown in Settings) or uncheck *Resume* to re-download
  everything. A job showing `0 saved, N skipped` means everything was already
  downloaded before.
* **Blocked / rate-limited (403, 429, Cloudflare)?** Open **Proxies**, scrape
  or import working proxies until the target goal is reached, press **Use
  Selected**, then optionally tick *Auto-rotate proxy on ban/error* in Settings
  → General → Network before starting. For residential proxies use your
  provider's gateway under *Provider gateway* (e.g.
  `http://gateway.provider.com:8000` with user/password) or add your
  provider's plain-text list URLs under *Residential / custom list URLs*.
  Public free proxies are rarely residential and often slow — raise the test
  timeout or target URL if most fail. Export the working list to a `.txt` to
  reuse it later, and import it back on the same Proxies page.
* Leave *Filename format* empty to keep each site's own default naming.
* Lost a login? Cookies expire. Grab fresh ones and test again.


<img width="1218" height="832" alt="window_20261222_201825" src="https://github.com/user-attachments/assets/eb0a2c85-1582-4797-9e69-9f072680ccb0" />
<img width="1218" height="832" alt="window_20261222_201047" src="https://github.com/user-attachments/assets/abe2a163-e5dc-440c-a87c-81cf71ad3d32" />
<img width="1218" height="832" alt="window_20261222_201042" src="https://github.com/user-attachments/assets/28bc643e-238a-4e64-9651-41bba3548f8c" />
<img width="1218" height="832" alt="window_20261222_201037" src="https://github.com/user-attachments/assets/929e90bb-9f65-4c23-b573-1e98e3f3fb13" />
<img width="1122" height="832" alt="window_20261222_201033" src="https://github.com/user-attachments/assets/e000763b-c7cd-4a1e-b2ac-4706d3ba8f5d" />
<img width="1122" height="832" alt="window_20261222_200509" src="https://github.com/user-attachments/assets/8f04417c-5f67-4566-b0ad-83865ec6b3b9" />
<img width="1122" height="832" alt="window_20261222_200329" src="https://github.com/user-attachments/assets/1d4bf958-7467-41e8-91fc-595d6701062a" />
<img width="722" height="532" alt="window_20261222_200247" src="https://github.com/user-attachments/assets/f2cfcc84-36df-422b-9244-1bbea78f8417" />
<img width="1122" height="832" alt="window_20261222_200228" src="https://github.com/user-attachments/assets/373e9664-7d5a-4925-8051-bb5bbbd43c8e" />
<img width="1122" height="832" alt="window_20261222_200224" src="https://github.com/user-attachments/assets/a37eeea4-7a37-4960-bbca-e6ec013a8c9c" />
<img width="1122" height="832" alt="window_20261222_200219" src="https://github.com/user-attachments/assets/764867ad-7810-4a50-8015-5c5925942af7" />
<img width="1122" height="832" alt="window_20261222_200154" src="https://github.com/user-attachments/assets/a0fce9de-3da1-4bb2-9c3b-2d9af41507f6" />
<img width="1122" height="832" alt="window_20261222_200035" src="https://github.com/user-attachments/assets/09402269-4c84-4562-a9e5-b3a9e8d983dc" />
<img width="1122" height="832" alt="window_20261222_200032" src="https://github.com/user-attachments/assets/b691f2c2-0a2d-467b-83e2-2a70f8c0d0de" />
<img width="1122" height="832" alt="window_20261222_200026" src="https://github.com/user-attachments/assets/5df3b725-92f7-4489-8bce-34c417fba01e" />
<img width="1122" height="832" alt="window_20261222_200021" src="https://github.com/user-attachments/assets/3f30a075-b78d-4c85-b23b-e9764bd4e05f" />
