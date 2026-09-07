# Weblate configuration and troubleshooting

Reference for the translation manager: how a project is plugged into the continuous localization loop, the traps that cost us days, and how to diagnose a problem without guessing. For the loop itself, see [how translations work](overview.md); for the day-to-day and release procedures, see [the workflow](workflow.md).

All five projects (`sonar`, `sonar-ui`, `ng-core`, `rero-ils`, `rero-ils-ui`) are set up this way, and the last ones were set up by *following* this page rather than discovering it — so it should cover the general case.

## Read this before configuring a new project

Three traps blocked us for days. They are not obvious from the symptom.

### The template cannot live inside the filemask

**Symptom.** Saving *Monolingual base language file* fails with **"Template language (messages) does not match source language (en_US)!"**

**Cause.** `clean_template()` derives a language code from the template path **by matching it against the filemask**. Under the mask `src/assets/i18n/*.json`, the file `src/assets/i18n/messages.json` yields the code `messages`, and the comparison `lang.base_code != source_language.base_code` fails. It has nothing to do with the *Source language*, which must not be touched. The *Language filter* does not help either: it filters the **discovery of translations**, not this validation. And no filemask works around it — in a Weblate filemask `*` compiles to `([^/]*)` and `?` is **not** a wildcard (it is escaped literally), so any `*.json` at that level also catches `messages.json`.

**Fix: move the template out of the filemask.** The path no longer matching the mask, `get_lang_code()` falls back to `return self.source_language.code` and the validation passes. This is also the shape of the monolingual example in the Weblate documentation (mask `langs/translation-*.json`, base `langs/reference.json`). Hence `projects/<app>/translations/messages.json` in our Angular repositories, which aligns them with the gettext projects — and incidentally stops a file the application never reads from being copied into `dist/`.

### A webhook delivered in `202` is not a success

Read from `weblate/trans/views/hooks.py`:

| Code | Body | Meaning |
| --- | --- | --- |
| **`200`** | `Update triggered: <proj>/<comp>` | A component matched and `perform_update` was queued. **This is the success.** |
| `202` | `No matching repositories found!` | `updated_components` is empty. **Nothing will happen.** |
| `201` | `Hook working` | The installation ping, no repository targeted. |

Matching is a funnel: repository URL → component `branch` equal to the pushed branch → `project__enable_hooks = True`. One broken link gives `202`, without saying which.

Useful corollary: with this topology **a push on `staging` always returns `202`**, and that is normal — the component follows `translations`. Only a push on the buffer must return `200`.

### A stuck repository lock

**Symptom.** "There appears to be an ongoing operation on the repository" plus a Rescan that never completes. Confirmed through the task API: `WeblateLockTimeoutError('Lock on lock:repository:<id> could not be acquired in 120s')`. It is held by a **suspended push**, and made worse by the *Squash* add-on and by the "Continue after completion" tabs, which **retry in a loop**.

**Fix.** *Stop clicking* — each action times out again and extends the block → close all the Weblate progress tabs → wait for the lock TTL (a few minutes) → then **Push** and **Rescan**. If it lasts more than 20 minutes: ticket to the Weblate support.

## Weblate component settings

### Common to both formats

* *Version control system*: **Git** — not "GitHub pull requests".
* *Repository* and *Repository push URL* = `git@github.com:rero/<repo>.git` · *Branch* = `translations` · *Push branch* = empty.
* ☑ *Push on commit* · ☑ *Lock on error* · *Merge style* = **Rebase** (internal only, it does not rewrite the remote).
* *Age of changes to commit* = **24 h**.
* ✗ **NOT** *Squash Git commits* — cleanliness comes from the release squash-merge and the reset that follows it, and the add-on destabilizes the merges and holds locks.
* ✗ **NOT** *Add missing languages* on the Angular components: it would propagate the languages of the other `rero_plus` components and create files the application does not serve.
* Project → ☑ *Enable hooks*.
* Source language = **English (United States)**, so that `en_US` is the source file and is not offered for translation.
* Add-on *Automatic translation*: suggests strings for the untranslated ones from the machine translation engines (DeepL, Weblate, Weblate translation memory), with an 80% threshold.

### gettext-specific

* Format **gettext PO** · *Monolingual base language file* **empty** · *Template for new translations* = `<path>/translations/messages.pot` · *Filemask* = `<path>/translations/*/LC_MESSAGES/messages.po`.
* ☑ add-on **Update PO files to match POT (msgmerge)**.

### Monolingual JSON specific

**Order matters: the template first, the add-ons second.** The values below are the ones applied on `sonar-ui`; the "found" column is the state you will find on a component that has never been migrated.

| Field (interface) · API field | Found | Target |
| --- | --- | --- |
| *Monolingual base language file* · `template` | `""` | `projects/<app>/translations/messages.json` — **the decisive change**. Outside the filemask, otherwise rejected: [trap n°1](#the-template-cannot-live-inside-the-filemask) |
| *Edit base file* · `edit_template` | `true` | **unchecked** — otherwise Weblate may write the template and the disjunction collapses |
| *Template for new translations* · `new_base` | `…/messages.json` | **empty** — `JSONFormat.empty_file_template = "{}\n"`, so a new language starts on `{}` instead of being pre-filled with English |
| *Version control system* · `vcs` | `github` (pull request mode) | `git` |
| *Repository push URL* · `push` | `""` | `git@github.com:rero/<repo>.git` |
| *Sort JSON keys* · `file_format_params.json_sort_keys` | `false` | `true` — the extraction passes `-s`, so the template is sorted |

Already correct, do not touch: *File format* = **JSON file** (flat — definitely not "JSON nested structure file", the keys contain dots) · the *Filemask* on the `i18n/` directory · the *Language filter* (`^(?!(messages)$).+$` on `sonar-ui`, `^(?!(en_US)$).+$` on the `rero-ils-*` and `ng-core` components), which excludes from the discovery a file name that is not a language · *JSON indentation* = 2 spaces · *Branch* = `translations` · *Merge style* = rebase · `push_on_commit: true` · `auto_lock_error: true`.

Add-ons to install **after** the template is set: ☑ *Remove blank strings* · ☑ *Cleanup translation files*.

Two fears that the Weblate source code lays to rest:

* **Switching `vcs` from `github` to `git` does not break the webhook.** The `hooks/github/` entry point can filter components by VCS, but `github_hook_helper()` only sets `exclude_component_vcs = ["github-app"]` — it does not require `vcs = "github"`. A component on `git` still matches.
* **Emptying *Template for new translations* stays valid.** `is_valid_base_for_new()` accepts an empty base as soon as `monolingual and empty_file_template is not None`, and `JSONFormat` defines `empty_file_template = "{}\n"`.

## GitHub setup, per repository

### Push rights for Weblate

1. A team (e.g. `weblate-push`) with **Write** on the repository.
1. Invite **`weblate`** (`hosted@weblate.org`) — the account, not a deploy key.
1. *Settings* → *Actions* → *General* → *Workflow permissions* → **Read and write**.
1. Protect `staging`. **Do not protect `translations`**: Weblate and the CI must be able to push to it directly.

### Weblate webhook

*Settings* → *Webhooks* → *Add webhook*: payload URL `https://hosted.weblate.org/hooks/github/`, content type `application/json`, event **push**, secret empty (the endpoint does not check it). Weblate matches by repository URL, but the project's `enable_hooks` must be checked.

### CI workflow

Copy `.github/workflows/extract-translations.yml` from a project of the same kind and adapt the repository name, the extraction command and the template paths. Its header comment documents the invariants; the essentials are:

```yaml
jobs:
  extract:
    if: github.repository == 'rero/<repo>'      # skip on forks
    ...
      - run: git merge --no-edit origin/staging  # MERGE, never rebase
      - run: pnpm run extract_messages           # or: uv run poe extract_messages
      - run: |
          # gettext: ignore POT-Creation-Date and '#:', rewritten on every run
          # JSON: plain diff, no timestamp
          git diff --quiet -- "$TEMPLATE" && exit 0
          git commit -m "chore(i18n): extract messages" -- "$TEMPLATE"
          # token set just before the push, merge origin/translations, retry ×3
```

The `origin` remote in the YAML is correct even though the team's clones use `upstream`: a GitHub Actions checkout has a single remote, named `origin`, which already points at `rero/<repo>`.

Finally, align the buffer once: `git push upstream upstream/staging:translations` (fast-forward if `translations` is an ancestor of `staging`, otherwise `--force-with-lease` followed by a *Reset* on the Weblate side). This is the same operation as [step 5 of the release](workflow.md#5-reset-the-buffer-onto-staging-mandatory), which repeats it at every release — as there, Commit + Push and lock the component first.

### Signal of a complete loop

The loop is proven when the CI commit touches only the template, the Weblate commit touches only language files, and the new strings appear as **untranslated in several languages** (not only in French). On an Angular project, add one check: **zero empty value** in the pushed JSON files.

The acceptance test that actually discriminates: translate **only part** of the new strings in one language, then count the keys of the file after the Weblate commit. With `K` new strings of which `n` translated, on a file of `C` keys:

| | expected keys | empty values |
| --- | --- | --- |
| *Remove blank strings* active | `C + n` | `0` |
| add-on missing or inactive | `C + K` | `K − n` |

Translating **all** the strings tests nothing: with no empty string to remove, the add-on has nothing to do and the two rows are identical.

## Troubleshooting

| Symptom | Real cause | Fix |
| --- | --- | --- |
| Conflict on the language files during the nightly merge, with no human edit | The buffer was not reset at the last release: stale merge base after the squash-merge. | [Steps 5-6 of the release](workflow.md#5-reset-the-buffer-onto-staging-mandatory). Check with `git merge-base --is-ancestor upstream/staging upstream/translations`. |
| "Template language (messages) does not match source language (en_US)!" when saving the template | The template is inside the filemask, so Weblate derives the language code `messages` from it. | [Move the template out of the mask](#the-template-cannot-live-inside-the-filemask). The *Language filter* does not fix this. |
| The *Remove blank strings* / *Cleanup translation files* add-ons are not in the list | Both inherit from `BaseCleanupAddon`, whose `can_install()` requires `component.has_template()`. An empty *Monolingual base language file* hides them. | Fill in the template field, save: the add-ons appear. |
| Blank labels in the Angular interface after a partial translation | Weblate writes `"key": ""` for an untranslated string, and `ngx-translate` only falls back to the source when the value is `undefined`. | Add-on *Remove blank strings*: the key is dropped, `ngx-translate` then returns the key, i.e. the English. |
| Webhook delivered in `202` but Weblate does not move | `202` **means** no component matched. Three causes: the pushed branch is not the component's, the repository URL does not match, or the project's `enable_hooks` is unchecked. | Compare the pushed branch with the component `branch` before suspecting the config — a push on `staging` legitimately returns `202`. Otherwise: project → *Settings* → *Enable hooks*. |
| "Push is turned off" | *Repository push URL* empty on the component. | Set `git@github.com:rero/<repo>.git`, *Push branch* left empty. |
| Push refused, or hangs on authentication | The `weblate` account (`hosted@weblate.org`) is not a Write collaborator. | Add it with **Write** (through a team). No separate deploy key needed. |
| Unstable merges, dirty history | The *Squash Git commits* add-on is installed. | Do **not** install it. Cleanliness comes from the release squash-merge. |
| A string is in the files but absent from the interface | Files up to date but database not reloaded = file ⇄ DB desync. | *Danger zone* → **Rescan all translation files**. |
| The branch Weblate follows was force-pushed | Weblate waits for its local branch to be up to date with the remote *before* committing, so pending changes would be lost. | *Repository maintenance* → **Reset** (web interface or the `wlc` client). Expected as [step 7 of the release](workflow.md#7-put-weblate-back-in-phase), where steps 1-2 guarantee nothing is pending. Outside that window, a force-push on `translations` is a mistake: Commit + Push and lock the component **first**, or the day's translations are gone. |
| The git push-back does not happen immediately | *Age of changes to commit* = 24 h: Weblate batches its commits. | Fine in production. To test, lower it (e.g. 1 h), or *Repository maintenance* → Commit + Push. |
| A huge first Weblate commit rewriting all the language files | One-off normalization to the Weblate format. | Expected and healthy. Let it push; there is no format churn afterwards. It can be tiny — on `sonar-ui`, a final newline on 4 files out of 7. |
| "N pending units (N skipped because of errors)" in *Repository status* | `errors_skipped` does not mean "error in progress": these are changes whose commit attempt failed, put in quarantine. The quarantine lifts when the repository revision changes, when the Weblate version changes, or after a week (`_apply_retry_filter`). The displayed count can therefore be stale, inherited from a misconfiguration window already fixed. | Read the number: `N = strings × languages` points at a global failure (config), not a per-string one. Commit once more and see whether it drops to 0 — the revision having changed, the quarantine is lifted. If it persists, it is an active failure: *Diagnostics* tab. |

> [!TIP]
> Do not run **Reset** or **Rescan** out of superstition: keep them for an actual symptom. If the counters are already right and the internal clone is on the right commit, they change nothing and can hold a lock. The one scheduled exception is the **Reset** of [step 7 of the release](workflow.md#7-put-weblate-back-in-phase), required because step 5 rewrote the branch.

## Debug toolbox

The most profitable lesson: **do not guess from screenshots**. The git export is readable without a token; the read-only API works anonymously on a public project but is throttled (and may answer `403`/`404` rather than `401`, which looks like a wrong path). `/repository/` and `/addons/<id>/` are closed anonymously.

| Question | Where to look |
| --- | --- |
| What did Weblate actually commit? | `git fetch https://hosted.weblate.org/git/<proj>/<comp>/ <branch>` then `git show FETCH_HEAD --stat` |
| Which commit is Weblate's internal clone on? | `git ls-remote https://hosted.weblate.org/git/<proj>/<comp>/` |
| What is the component's real configuration? | `/api/components/<proj>/<comp>/` → `template`, `new_base`, `vcs`, `push`, `language_regex`, `file_format_params` |
| Repository state (push/merge pending?) | `/api/components/<proj>/<comp>/repository/` → `needs_push`, `needs_commit`, `merge_failure` |
| Which languages does Weblate see, and where? | `/api/components/<proj>/<comp>/translations/` → `filename`, `total`, `translated` |
| Is the template really active? | Same endpoint: `total` must be identical for every language and equal to the number of extracted strings. A `total` that varies from one language to another means each file is still authoritative for itself, i.e. the template is not taken into account. A separate entry appears for the source language, with the template as `filename`. |
| Is the string in a given language's database? | `/api/translations/<proj>/<comp>/<lang>/units/?q=<text>` → `count` |
| Did a background task fail? | `/api/tasks/<uuid>/` → `completed`, `result` (this is where the `LockTimeoutError` showed up) |
| Was the webhook received and matched? | GitHub → *Settings* → *Webhooks* → *Recent Deliveries*. `200` = Update triggered, `202` = No matching repositories found. (Reading the body requires the `admin:repo_hook` scope.) |
| Why is this add-on not offered? | `weblate/addons/*.py` on GitHub → the `can_install()` method of the class |
| What does the webhook do with this return code? | `weblate/trans/views/hooks.py` → `get_hook_components()` (the matching funnel) and the end of `post()` (the 200/202 choice) |
| Is a protected branch blocking the push? | `gh api repos/rero/<repo>/rulesets`, then `/rulesets/<id>` → `conditions.ref_name.include`, `rules[].type`, `bypass_actors`. (`/branches/<b>/protection` returns 404 when the protection comes from a ruleset: do not conclude "not protected".) |

Counting the empty values of the Angular JSON files:

```bash
python3 -c "import json,glob;[print(f, sum(1 for v in json.load(open(f)).values() if v==''))
  for f in glob.glob('projects/*/src/assets/i18n/*.json')]"
```

## Recovery checklist

Before saying "it does not work", in this order:

1. `git merge-base --is-ancestor upstream/staging upstream/translations` — was the buffer reset ([step 5](workflow.md#5-reset-the-buffer-onto-staging-mandatory)) at the last release?
1. Is the last webhook delivery a `200` and not a `202`? ([`202` = no component matched](#a-webhook-delivered-in-202-is-not-a-success))
1. Is the project's *Enable hooks* checked?
1. Is *Repository push URL* filled in? (otherwise "Push is turned off")
1. Is the *Squash* add-on absent? Is `msgmerge` present (gettext), are *Remove blank strings* + *Cleanup* present (JSON)?
1. Is an add-on missing from the list? → the template is empty.
1. API `/repository/`: `needs_push` / `merge_failure`?
1. API `/tasks/<uuid>/`: a `LockTimeoutError`? → a lock; wait, do not hammer it.
1. String present in the files (git export) but not in the interface → Rescan.
1. Check with `units/?q=` on **several** languages, not just one.
