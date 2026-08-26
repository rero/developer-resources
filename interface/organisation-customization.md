# Per-organisation customization

> [!NOTE]
> This page is specific to **RERO ILS**: organisations and view codes exist in no other RERO+ application.

Each RERO ILS organisation has a **view code** — `highlands` for the *Libraries of the British Ministry of Magic*, for instance — which gives it its own public URL: <https://localhost:5000/highlands/>.

That code is used to customize the look of the organisation's pages, without touching the templates.

## How it works

1. Every page of the organisation carries the code in its `<body>` tag:

   ```html
   <body id="view-highlands">
   ```

2. Every page also loads `<code>.css`, from the folder configured by `RERO_ILS_THEME_ORGANISATION_CSS_ENDPOINT`:

   ```python
   RERO_ILS_THEME_ORGANISATION_CSS_ENDPOINT = "/static/themes/css/"
   RERO_ILS_PERSONALIZED_CSS_BY_VIEW = True
   ```

   The files themselves are static assets of the theme: `rero_ils/theme/static/themes/css/<code>.css`. `global.css` applies to every view.

3. That stylesheet targets `body#view-<code>`, so its rules apply to this organisation only. Wrap them in `@layer bootstrap` **and mark them `!important`** — the two go together, see [why](#why-layer-bootstrap-and-important):

   ```css
   @layer bootstrap {
     body#view-highlands nav.rero-ils-header {
       background-color: #333333 !important;
     }

     body#view-highlands nav.rero-ils-header img.rero-ils-logo {
       display: none;
     }

     div#highlands-logo {
       content: url('/static/themes/images/logo-highlands.svg');
       max-height: 44px;
     }
   }
   ```

   Images go next to the stylesheets, in `rero_ils/theme/static/themes/images/`.

## Why `@layer bootstrap` and `!important`

`page.html` declares the cascade order of the whole page:

```css
@layer bootstrap, babel, theme, base, rero-ils-ui, primeng, utilities;
```

`bootstrap` comes **first**, which for normal declarations makes it the **weakest** layer — everything Angular, Tailwind and PrimeNG add afterwards wins over it, whatever the specificity. Putting the organisation stylesheet there and stopping would achieve nothing.

But cascade layers **reverse for `!important`**: among important declarations, the *earliest* layer wins. So a rule that is both in `@layer bootstrap` and `!important` beats every other important rule on the page.

That is the whole trick, and it explains the shape of the existing files: the layer alone is not enough, `!important` alone would still lose to an important rule in a later layer. You need both.

Two consequences when writing one of these stylesheets:

* a declaration **without** `!important` will most likely be overridden — do not assume it failed to load;
* keep them narrow. `body#view-<code>` scoping plus `!important` is a blunt instrument, and it is the last word on the page.

## Adding a new organisation

1. Add `rero_ils/theme/static/themes/css/<code>.css`.
2. Rebuild the assets: `uv run invenio collect -v && uv run invenio webpack buildall`.
3. Check `https://localhost:5000/<code>/`.

Setting `RERO_ILS_PERSONALIZED_CSS_BY_VIEW = False` disables the mechanism entirely — the stylesheet is then not loaded at all.

> [!NOTE]
> The endpoint is a configuration value: an installation can point it at an external server instead, in which case the `<code>.css` files must be served from there.
