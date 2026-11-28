# zpBootstrap-dark — context for Claude

## What this is
- A customized dark fork of **zpBootstrap 2.3**, a Bootstrap 3.4 theme for **Zenphoto 1.7a**. vincent3569 wrote it (inactive since about 2020), and the Zenphoto team now maintains it at github.com/zenphoto/zpBootstrap.
- The owner is a photographer, not a PHP developer. Explain changes in plain language, and say what each change does to the site.
- The fork exists mainly to change the look (colors and spacing). There are three variants: dark (the one in use), light and min. They share almost all of their PHP.

## Environments
- **Local:** XAMPP on Windows, `C:\xampp\htdocs\gallery`, at http://localhost/gallery. This theme folder is **live**: saving a file changes the local site right away.
- **Live:** two Zenphoto sites on the same GoDaddy shared hosting, kept at the same level as the local one. Files are copied there by hand (no automated deploy).
- The owner edits in VS Code and uses GitHub Desktop for git.
- The gallery root (`C:\xampp\htdocs\gallery`) is **not** a git repository. Only the theme folders are.

## Theme map
- `index.php` loads `home.php` (slider of random images plus latest news) when the option `zpB_homepage` is on. Otherwise it loads `gallery.php`.
- `album.php` hands off to `album_standard.php`, `album_infinitescroll.php` or `album_isotope.php`, depending on the theme options.
- Other pages: `image.php`, `news.php`, `pages.php`, `search.php`, `archive.php`, `contact.php`, `favorites.php`, `register.php`, `password.php`, `404.php`.
- Shared pieces:
  - `inc_header.php`: page head, navigation menu, keyboard prev/next script, login.
  - `inc_footer.php`.
  - `inc_print_*.php`: thumbnails, comments, GoogleMap, OpenStreetMap, news, infinite scroll.
- `functions.php`:
  - forces some plugin options
  - turns on mobileTheme
  - sets one set of thumbnail sizes for all devices (350 thumb, 720×360 album thumb; changed from upstream 2026-11-27, commit 55e7685)
  - holds the helpers `my_checkPageValidity`, `zpB_getRandomImages` and `zpB_hasNextNewsPage`.
- `themeoptions.php`: admin options, cacheManager sizes, and the menu_manager menu named `zpBootstrap` (shared by dark, light and min, as upstream).
- `theme_description.php`: the theme's name and description in the admin.
- Asset folders: `css/`, `js/`, `fonts/`, `images/`, `locale/`. There is no build step. `package.json` only installs Prettier for formatting, and `node_modules` is gitignored.

## Where the dark customizations live
- They are mostly CSS: `css/bootstrap.css` **and** `css/bootstrap.min.css` were edited directly, so always change both together. The rest is in `css/zpBootstrap.css` and the fancybox CSS.
- PHP changes compared with the base theme:
  - `image.php` and `inc_print_image_thumb.php`: removed the double caption.
  - `theme_description.php`: theme name. (The menu name stays `zpBootstrap`, as upstream.)
- To compare with the base theme: `diff -rq ../zpBootstrap . -x .git -x node_modules`

## Repositories and remotes (state on 2026-11-26)
- **This folder:** its own repo. `origin` is github.com/tplowe56/zpBootstrap-dark, branch `main`.
  - Its history was flattened at commit 76cdc5a ("delete previous history"), so it shares **no git history** with zenphoto/zpBootstrap. `git merge upstream` cannot work here.
  - Its `upstream` remote points to **zenphoto/zpBootstrap.git** (corrected 2026-11-26; it used to point to zenphoto/zenphoto, which is the whole CMS). Because the histories are unrelated, you can compare with upstream but not merge from it:
    ```
    git fetch upstream
    git diff HEAD upstream/master -- '*.php'
    ```
- **`../zpBootstrap`:** the full-history fork (about 180 commits). `origin` is tplowe56/zpBootstrap and `upstream` is zenphoto/zpBootstrap, which is correct. Use it to watch for upstream changes:
  ```
  git -C ../zpBootstrap fetch upstream
  git -C ../zpBootstrap log --oneline master..upstream/master
  git -C ../zpBootstrap diff master upstream/master -- '*.php'
  ```
  Then copy the relevant changes into this theme by hand, and into light and min too.
- **`../zpBootstrap-light` and `../zpBootstrap-min`:** flattened histories like this one, with no upstream remote.
- A Zenphoto core upgrade never overwrites a theme folder with a custom name. This theme is safe from upgrades, but it never receives upstream fixes automatically.

## Zenphoto API rules
- Before using a core function, check whether it is deprecated. Look for `@deprecated` docblocks in `../../zp-core`, especially `zp-core/deprecated/` and `zp-core/zp-extensions/deprecated-functions/`.
- Use the new forms:

  | Old (deprecated) | New |
  |---|---|
  | `gettext_th()` | `i18n::gettext_th()` |
  | `zp_apply_filter()` | `filter::applyFilter()` |
  | `zp_remove_filter()` | `filter::removeFilter()` |
  | `isAlbumPage()` | `hasAlbums()` |
  | `isImagePage()` | `hasImages()` |
  | `printContactForm()` | `contactForm::printContactForm()` |
  | `printRegistrationForm()` | `registerUser::printForm()` |
  | `printRegisterURL()` | `registerUser::printLink()` |
- The **GoogleMap plugin is deprecated as a whole** (`printGoogleMap`, `GoogleMap::js`) and has no replacement. Prefer the `openstreetmap` plugin, which this theme already supports through `inc_print_osm.php`.
- As of 2026-11-27 the theme uses the new forms throughout (commit efdd781 and earlier). Upstream zpBootstrap still calls `isImagePage()` and `printRegistrationForm()`; this theme deliberately keeps the newer `hasImages()` / `registerUser::printForm()` there.

## Zenphoto core builds differ between sites
- "1.7a" is a pre-release whose files changed over time. Two installs labelled 1.7a can contain different code, so the version number doesn't tell you whether they match.
- Zenphoto issue #1542 (filed by the owner on 2026-11-25 and fixed upstream in zenphoto/zenphoto commit d864be6):
  - Some builds have `hasImages()` calling `getTotalPages(true)`. That breaks album pages and infinite-scroll pagination.
  - The upstream fix is `hasImages($one_image_page = false)` passing the value through.
  - The local install was hand-patched to `getTotalPages(2)` in `zp-core/template-functions/template-functions-album.php`, which behaves the same.
- Uploading theme files that call `hasImages()` / `hasAlbums()` to a live site with a different core build broke the page (2026-11-26). Before uploading theme changes, make sure the live core file matches the local one.

## Cache manager work (in progress, paused 2026-11-26)
Goal: the cache manager should pre-build exactly the set of files the site uses, so nothing is generated when someone views a page.

**Theme bugs in `themeoptions.php` `addCacheSize` (not fixed yet):**
- The album thumbnail is registered from `zpB_album_thumb_width`/`height`. Those are only set by `functions.php` on the front end, so in the admin the entry is registered blank. The original zpBootstrap has this bug too.
- FIXED 2026-11-27 (uncommitted at time of writing): the slider entry is back to upstream's 1000×500 crop, matching `home.php`, and the odd 360×360 line and its `$thumb` variable were removed.
- Still open: register fixed sizes for the album thumbnail.

**Phone sizes:** on phones (but not tablets), `functions.php` switches to a 350×350 image thumbnail and a 720×360 album thumbnail. The cache manager never registers these, so the first phone visit generates them.
- Options: pre-register them (10 files per image), use one set for all devices, or drop the phone switch.
- Claude recommended one set for all devices: 350 thumbnail and 720×360 album thumbnail. The owner hasn't decided.

**Zenphoto core bug (report upstream, not a theme issue):** the cache manager pre-builds the admin's thumbnails as `_110_thumb` and `_135_thumb` (`cacheManager.php` lines 107-108). The admin requests `w110`/`h110` and `w135`/`h135` according to the photo's shape (`getAdminThumbSizes` in `admin-functions-layout.php`), so they never match for non-square images. The suggested fix is for the admin to use the plain size.

**Done 2026-11-27 (commit 55e7685, same in light and min):** one size set for all devices; the cache manager now builds exactly: admin 40 crop, 80 crop; theme 350 thumb, 720×360 album thumb (`_thumb`), 1000 image page, and 1000×500 slider only when `zpB_homepage` is on.
- Still wasted/missing (Zenphoto core, issue filed by the owner): `_110_thumb`/`_135_thumb` built but unused; `_w135_thumb`/`_h135_thumb` needed but not built.
- `_400_admin` (crop panel) cannot be pre-cached: `admin-thumbcrop.php` uses `getImageProcessorURI()` and `i.php` always re-processes admin requests.
- Old 220 and 360×180 cache files are still on disk; the owner chose not to purge yet.

**Cleanup:** the cache manager's options page still lists sizes from old theme names (`zpBootstrapDark`, `zpBootstrap-dk`) and from themes that are no longer used (liberatus, zpbase, garland, zenpage, zpMobile). The owner chose to keep them (2026-11-27).

**Menu (fixed 2026-11-28):** all three variants create and print the shared menu `zpBootstrap` (`inc_header.php:200`), as upstream. The owner chose one shared menu over a menu per variant. The stray `zpBootstrap-dark` menu was deleted; its 2 rows are backed up in `zp-data/backup-menu-zpBootstrap-dark-2026-11-28.sql`.

## History notes
- 2026-11-26, commit 431d3f1:
  - Committed the hand-copied upstream fixes.
  - Defined `$img_effect` (taken from the `image_gray` option, as upstream does) in `themeoptions.php`.
  - Defined `$thumb` as null. It was undefined before, so the behavior didn't change. What the third `addCacheSize` line was meant to do is unclear.
- `CLAUDE.md` is committed to this repository (since 2026-11-28).

## Working rules
- Never commit, push or change remotes without asking the owner first.
- Changes appear live on localhost as soon as a file is saved. Check them by loading the pages in the browser.
- To see deprecation notices, turn on the `deprecated-functions` plugin in the Zenphoto admin.
- When you change the PHP, mention that light and min probably need the same change.
