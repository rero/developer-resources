# How translations work

RERO+ applications are translated on [Weblate][wl], with a **continuous localization** setup:

* source strings are extracted from the code **automatically, every night**;
* translators work on Weblate **continuously**, without waiting for anybody;
* translations are integrated into `staging` **once per release**, by one manual procedure ([see the workflow](workflow.md)).

Nobody extracts messages by hand any more, and no developer ever commits a translation file.

## The key idea: split the roles by file, not by branch

| Actor | Writes | Never writes |
| --- | --- | --- |
| **CI** (GitHub Actions) | the **template** — the list of source strings | the language files |
| **Weblate** | the **language files** — one per language | the template |

The two actors touch **disjoint sets of files**, so a CI ⇄ Weblate conflict is *impossible by construction* — as long as the release procedure is carried out to the end (see [why the last steps are mandatory](workflow.md#why-steps-5-to-7-are-not-optional)).

## The `translations` branch

Each repository has a long-lived `translations` branch, the **buffer**:

```text
translations = staging + the translations not yet released
```

* Weblate is connected to `translations`, **never** to `staging`.
* The branch is **never rebased** and is deliberately **not protected**: both Weblate and the CI must be able to push to it.
* It is **squash-merged** into `staging` once per release, then **reset onto `staging`** — the only force-push it ever receives ([step 5](workflow.md#5-reset-the-buffer-onto-staging-mandatory)).
* Its history therefore never spans more than one release cycle. Outside that single step, a force-push on the buffer is a mistake: [it costs Weblate its pending changes](weblate-configuration.md#troubleshooting).

## The loop

```mermaid
flowchart TD
    dev["Developer<br/>adds a translation marker in the code"] --> staging[("staging")]
    staging -->|"nightly, 02:00 UTC<br/>git merge (never rebase)"| ci["GitHub Actions<br/>extract-translations.yml"]
    ci -->|"extract_messages<br/>commits the template only"| buffer[("translations")]
    buffer -->|"GitHub push webhook"| wl["Weblate<br/>hosted.weblate.org"]
    wl --> tr["Translators<br/>translate the new strings"]
    tr -->|"1 commit per language<br/>language files only"| buffer
    buffer -->|"release: git merge --squash<br/>= 1 commit in staging"| staging
    staging -->|"reset onto staging immediately after<br/>(mandatory)"| buffer

    style dev fill:#e8f4ea,stroke:#4c8c5a,color:#16201d
    style tr fill:#e8f4ea,stroke:#4c8c5a,color:#16201d
```

Only the last two arrows — the ones labelled *release* and *reset* — are done by a human, once per release. Everything above them happens on its own.

## What "extraction" actually does

Extraction **scans the source code** for translation markers and writes the list of source strings it finds into the **template**. It does not translate anything, and it does not touch the language files.

* **Python projects**: [`pybabel extract`][babel] follows `babel.ini` and collects `_()` markers from `*.py`, Jinja2 templates, JavaScript and selected JSON keys (JSON schemas, forms). Strings that exist nowhere in the code — values coming from the data, for instance — are declared in `<package>/manual_translations.txt`, which the extractor reads like any other source file.
* **Angular projects**: `ngx-translate-extract` collects the keys used by `ngx-translate` (`_('key')`, the `translate` pipe / directive) from the project sources.

| Project | Extraction command | Template (CI) | Language files (Weblate) |
| --- | --- | --- | --- |
| `rero-ils` | `uv run poe extract_messages` | `rero_ils/translations/messages.pot` | `rero_ils/translations/<lang>/LC_MESSAGES/messages.po` |
| `sonar` | `uv run poe extract_messages` | `sonar/translations/messages.pot` | `sonar/translations/<lang>/LC_MESSAGES/messages.po` |
| `rero-ils-ui` | `pnpm run extract_messages` | `projects/<app>/translations/messages.json`<br/>(`shared`, `admin`, `public-search`) | `projects/<app>/src/assets/rero-ils-ui/<app>/i18n/<lang>.json` |
| `ng-core` | `pnpm run extract_messages` | `projects/rero/ng-core/translations/messages.json` | `projects/rero/ng-core/src/lib/translate/i18n/<lang>.json` |
| `sonar-ui` | `pnpm run extract_messages` | `projects/sonar/translations/messages.json` | `projects/sonar/src/assets/i18n/<lang>.json` |

Each of these repositories runs the extraction in `.github/workflows/extract-translations.yml`, whose header comment documents the invariants of the job. The workflow commits **only** the template, and only when its content really changed (for gettext, the `POT-Creation-Date` header and the `#:` source locations are ignored, as they churn on every run).

The Python projects have three more [Babel][babel] tasks, which the CI does *not* run: `uv run poe update_catalog` (propagate the template into the `.po` — that is Weblate's job, through its `msgmerge` add-on), `uv run poe init_catalog -f <lang>` (create the catalog of a new language) and `uv run poe compile_catalog` (build the `.mo` files used at runtime). Running them locally is fine; committing the result is not.

> [!IMPORTANT]
> In the Angular projects, the template lives in `<project>/translations/`, **outside** the Weblate filemask — and it must stay there. See [why](weblate-configuration.md#the-template-cannot-live-inside-the-filemask).

## gettext vs monolingual JSON

The loop is the same for all projects. The only real difference is **where the source string lives**, which is what decides how Weblate is configured.

A `.po` file is **bilingual**: each unit carries both the source (`msgid`) and the translation (`msgstr`), so `fr.po` is self-sufficient. The `.pot` is only a skeleton for new languages and the raw material of the `msgmerge` add-on, which physically writes the new `msgid`s into each `.po`.

A JSON file is **monolingual**: each unit is `identifier → text in that language`, with no room for the source. Weblate therefore needs a second file to know what a key means: the **template** (*Monolingual base language file*). Once it has it, propagation is no longer a file operation — it is implicit in Weblate's database: every key of the template exists as a unit in every language, translated or not.

| | gettext (`sonar`, `rero-ils`) | monolingual JSON (`sonar-ui`, `ng-core`, `rero-ils-ui`) |
| --- | --- | --- |
| Where the source lives | in each `.po` | in the template file |
| Where the template is declared | *Template for new translations* | *Monolingual base language file* |
| What propagates new keys | the `msgmerge` add-on | Weblate itself, no add-on |
| An untranslated string in the file | `msgstr ""` → gettext falls back to the `msgid` | `""` → rendered **empty**; needs *Remove blank strings* |
| Obsolete keys | `msgmerge` marks them `obsolete` | *Cleanup translation files* add-on |

> [!WARNING]
> **In our Angular repositories the keys are English text**, which makes a language file look bilingual — but `en.json` is **not** the template. It is a real target language: polished English written for the users, where the keys are only the developer's approximation (`"Date ascending"` → `"Date (oldest)"`, `"external_url"` → `"External URL"`, `"Loading..."` → `"Loading…"`). Making `en.json` the template would have the CI overwrite it at every extraction.

### Why untranslated Angular strings are not empty

Weblate would write `"key": ""` for a string nobody translated yet, and `ngx-translate` only falls back to the source when the value is `undefined` — `""` is rendered as is, i.e. a **blank label** in the interface. The *Remove blank strings* add-on removes those keys from the language files instead, so `ngx-translate` returns the key, which is the English source.

Concretely: on a file of 223 keys, 9 new strings of which 2 are translated into German gives `de.json` with **225 keys and 0 empty values** — not 232 keys of which 7 are empty.

### Why the CI no longer runs `update_catalog`

Historically the Angular CI ran `update_catalog`, which pre-fills every language file with the English text. Weblate then counts those strings as *translated*, and the only way to spot them is the *Unchanged translation* check (`check:same` filter). It was the sole option at the time, since without a template a key absent from all language files is invisible to Weblate.

Now that the template is declared, new strings arrive with the native `is:untranslated` status, exactly like on the Python projects, and `update_catalog` has no reason to run in the CI any more. The task is still available locally, and the English values already in place are untouched — they remain findable with `check:same`.

## What this means for a developer

* **Do**: add the translation markers in your code, and declare in `manual_translations.txt` the strings that come from the data.
* **You may**: run the extraction locally to check that your strings are picked up — just do not commit the result.
* **Never**: commit a template or a language file, and above all never edit a language file by hand on `staging`. That is the one collision that conflicts under any merge policy.

## Weblate project and components

One project, [`rero_plus`][wl], with one component per template:

| Component | Repository | Format |
| --- | --- | --- |
| `rero-ils` | `rero/rero-ils` | gettext PO |
| `sonar` | `rero/sonar` | gettext PO |
| `rero-ils-admin` | `rero/rero-ils-ui` (`admin`) | JSON |
| `rero-ils-public-search` | `rero/rero-ils-ui` (`public-search`) | JSON |
| `rero-ils-shared` | `rero/rero-ils-ui` (`shared`) | JSON |
| `ng-core` | `rero/ng-core` | JSON |
| `sonar-ui` | `rero/sonar-ui` | JSON |

Their exact settings, and how to plug a new project into this loop, are in [Weblate configuration](weblate-configuration.md).

## And afterwards?

Translated files are only used at build/run time:

* Python: `pybabel compile` turns the `.po` into `.mo` — `rero-ils` does it in `scripts/bootstrap`;
* Angular: the JSON files are served as assets and loaded by `ngx-translate`.

[wl]: https://hosted.weblate.org/projects/rero_plus
[babel]: https://babel.pocoo.org
