# zpBootstrap-dark — context for Claude

## What this is
- A customized dark fork of **zpBootstrap 2.3**, a Bootstrap 3.4 theme for **Zenphoto 1.7a**. vincent3569 wrote it (inactive since about 2020), and the Zenphoto team now maintains it at github.com/zenphoto/zpBootstrap.
- The owner is a photographer, not a PHP developer. Explain changes in plain language, and say what each change does to the site.
- The fork exists mainly to change the look (colors and spacing). There are three variants: dark, light and min. They share almost all of their PHP.
- The theme is meant to be usable by other people, not only on the owner's sites.

## Working with the theme
- The theme folder sits in a Zenphoto install's `themes/` folder, so Zenphoto core is at `../../zp-core`.
- There is no build step: saving a file changes the site as soon as the page is reloaded.
- Theme files are deployed to live sites by copying them by hand.
- After changing `themeoptions.php`, open the theme's options page in the admin once, so cache sizes and the menu are registered again.
- Translation files must be named after the theme's folder: `locale/<lang>/LC_MESSAGES/zpBootstrap-dark.mo` (and `.po`). `i18n::gettext_th()` uses the folder name as the gettext domain, so the upstream name `zpBootstrap.mo` is never loaded. If the folder is renamed, rename these files too.
- `readme.htm` (English and French) states the Zenphoto 1.7 requirement and the changes from upstream; keep it in step with the code.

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
  - sets one set of thumbnail sizes for all devices (see "Image sizes and the cache manager")
  - holds the helpers `my_checkPageValidity`, `zpB_getRandomImages` and `zpB_hasNextNewsPage`.
- `themeoptions.php`: admin options, cacheManager sizes, and the menu_manager menu named `zpBootstrap`.
- `theme_description.php`: the theme's name and description in the admin.
- Asset folders: `css/`, `js/`, `fonts/`, `images/`, `locale/`. `package.json` only installs Prettier for formatting, and `node_modules` is gitignored.

## Where the customizations live
- They are mostly CSS: `css/bootstrap.css` **and** `css/bootstrap.min.css` were edited directly, so always change both together. The rest is in `css/zpBootstrap.css` and the fancybox CSS.
- PHP changes compared with the base theme are marked in the code with `CHANGED FROM UPSTREAM` comments, written so they can be shown to the Zenphoto developers. In summary:
  - `image.php` and `inc_print_image_thumb.php`: removed the double caption.
  - `theme_description.php`: theme name.
  - `functions.php` and `themeoptions.php`: image sizes and cache sizes (see below).
  - Newer Zenphoto API calls where upstream still uses deprecated ones (see "Zenphoto API rules").

### Admin toolbox hidden by design
- `css/zpBootstrap.css` (top of the file) hides Zenphoto's admin toolbox, the box Zenphoto adds at the top of every page for a logged-in admin (`<div id="zp__admin_module">`, printed by `zp-core/template-functions/template-functions-general.php`):
  ```css
  #zp__admin_module {
    display: none;
  }
  ```
- This is a deliberate design choice: the theme is designed to run **without** the admin toolbox in the header. Do not remove the rule or "fix" it.
- Upstream zpBootstrap shows the toolbox and only sets its `z-index` (the "Zenphoto admin overwriting" section further down the same file; that rule is still there and harmless).
- Admins reach the back end through the login/admin links in the navigation menu (`inc_header.php`) or by going to `/zp-core/admin.php`.

## Repositories
- This theme: github.com/tplowe56/zpBootstrap-dark, branch `main`. Light and min are separate repositories (tplowe56/zpBootstrap-light, tplowe56/zpBootstrap-min).
- The history was flattened at commit 76cdc5a ("delete previous history"), then linked back to zenphoto/zpBootstrap with a merge commit that changed no files ("Link history to upstream", upstream a6dcc84). Upstream updates can now be merged, with an `upstream` remote pointing to zenphoto/zpBootstrap:
  ```
  git fetch upstream
  git log --oneline HEAD..upstream/master
  git switch -c upstream-update
  git merge upstream/master
  ```
  Settle conflicts (keep the parts marked `CHANGED FROM UPSTREAM` and the colors), check the site in the browser, then merge the branch into `main`. Merge normally: never squash or rebase the link commit or an upstream merge, or Git loses the connection.
- `bootstrap.min.css` has very long lines, so almost any upstream change to it will conflict. Keep this theme's version and redo the upstream change by hand, in `bootstrap.css` too.
- Light and min are not linked to upstream. Copy relevant changes into them by hand.
- A full-history fork also exists at github.com/tplowe56/zpBootstrap, which is useful for following upstream commits.
- A Zenphoto core upgrade never overwrites a theme folder with a custom name. The theme is safe from upgrades, but it never receives upstream fixes automatically.

## Zenphoto API rules
- Before using a core function, check whether it is deprecated. Look for `@deprecated` docblocks in `zp-core`, especially `zp-core/deprecated/` and `zp-core/zp-extensions/deprecated-functions/`.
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
- The theme uses the new forms throughout. Upstream zpBootstrap still calls `isImagePage()` and `printRegistrationForm()`; this theme deliberately keeps the newer `hasImages()` / `registerUser::printForm()`.
- The **GoogleMap plugin is deprecated as a whole** (`printGoogleMap`, `GoogleMap::js`) and has no replacement. Prefer the `openstreetmap` plugin, which the theme supports through `inc_print_osm.php`.

## Zenphoto core builds differ between sites
- "1.7a" is a pre-release whose files changed over time. Two installs labelled 1.7a can contain different code, so the version number doesn't tell you whether they match.
- Zenphoto issue #1542: some builds have `hasImages()` calling `getTotalPages(true)`. The upstream fix (zenphoto/zenphoto commit d864be6) added a parameter, `hasImages($one_image_page = false)`, but the default is still wrong: it counts image pages too, so plain `hasImages()` is never true and no image thumbs show (seen with master of 2026-12-01).
- The theme therefore always calls **`hasImages(2)`** (count album pages only). This cannot help on builds with `getTotalPages(true)` hard-coded, because they ignore the argument. The fix that works on every build is in core: `$imagestart = getTotalPages(2);` in `hasImages()` (`zp-core/template-functions/template-functions-album.php`). A core upgrade overwrites it, so check that line after each one.
- Before uploading theme changes to a site, make sure its core has the classes the theme uses (`i18n`, `filter`); older 1.7a builds do not.

## Image sizes and the cache manager
Goal: the cache manager pre-builds exactly the files the site uses, so no page view has to generate an image.

- **One set of sizes on every device** (changed from upstream, which switches by device): image thumbnail 350×350 cropped, album thumbnail 720×360 cropped. Reasons are in the comment in `functions.php`: the cache manager cannot pre-build per-device sizes, and the old desktop sizes (220, 360×180) were scaled up by the layout.
- The values appear in both `functions.php` (front end) and `themeoptions.php` (stored options and cache sizes). Keep them in sync.
- Cache sizes registered by `themeoptions.php`:
  - "Default thumb size" (theme option `thumb_size`, stored as 350) → `_350_w350_h350_cw350_ch350_thumb`
  - "Default sized image" (`image_size` 1000) → `_1000`
  - album thumbnail → `_w720_h360_cw720_ch360_thumb`. The `$thumb` argument is the integer `1`, not `true`: `cacheManager::loadImage()` treats `=== true` as "apply the manual thumb crop", which `printCustomAlbumThumbImage()` does not do.
  - home page slider → `_w1000_h500_cw1000_ch500`, registered **only** when `zpB_homepage` is on.
- Zenphoto core limitations (not theme bugs):
  - The cache manager's admin sizes 110 and 135 are built as `_110_thumb` / `_135_thumb`, but the admin requests `_w135_thumb` / `_h135_thumb` by photo shape, and never uses 110. Reported upstream by the owner.
  - The crop panel's `_400_admin` image cannot be pre-cached: `admin-thumbcrop.php` uses `getImageProcessorURI()` and `i.php` always re-processes admin requests.
- The isotope album layout (`album_isotope.php`) uses its own sizes (235×150, 150×235, 150), which are not registered with the cache manager.

## Menu
- All three variants create and print one shared menu named `zpBootstrap` (`themeoptions.php` and `inc_header.php`), as upstream does. The owner chose a shared menu over one menu per variant.
- Menu Manager's dropdown lists menus that exist in the database, not themes.

## Working rules
- Never commit, push or change remotes without asking the owner first.
- Check changes by loading the pages in the browser.
- To see deprecation notices, turn on the `deprecated-functions` plugin in the Zenphoto admin.
- When you change the PHP, mention that light and min probably need the same change.
