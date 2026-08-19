# Translations workflow

What to do day to day, and what to do at release time to integrate the
translations. If you want to understand *why* it works this way first, read
[how translations work](translations-overview.md).

## Day to day

### As a developer

1. Add the translation markers in your code, as usual. For strings that exist
   nowhere in the code (values coming from the data), add them to
   `<package>/manual_translations.txt`.
1. That is all. The nightly workflow extracts them and Weblate picks them up.

You may run the extraction locally to check that your strings are collected
(`uv run poe extract_messages` or `pnpm run extract_messages`), but **do not
commit the result**: no file under `translations/` or `i18n/` should ever appear
in your PR.

### As a translator

Translate on <https://hosted.weblate.org/projects/rero_plus>, whenever you want.
There is nothing to announce and nothing to wait for: new strings appear by
themselves, the day after they are merged into `staging`. See
[tips for the translators](#tips-for-the-translators).

Weblate batches its git commits over 24 hours, so your work reaches GitHub the
next day at the latest. Nothing is lost in the meantime — it is stored in
Weblate.

### As the translation manager

Nothing, in the normal case. Optionally, once in a while:

* check that the nightly *Extract translations* workflow is green in each
  repository;
* check the last webhook delivery in GitHub → *Settings* → *Webhooks*
  (`200` = success, `202` = no component matched — see
  [the webhook return codes](weblate-configuration.md#a-webhook-delivered-in-202-is-not-a-success));
* leave *Age of changes to commit* at **24 h**: it avoids one git commit per
  translator keystroke.

Do **not** commit or push manually "to avoid conflicts" — conflicts are already
impossible by construction, and clicking around in *Repository maintenance* is
the best way to jam a repository lock.

## At release time

This is the **only manual step**, and the whole point of the release procedure is
that it must be done **in full**: steps 5 and 6 are as important as step 4.

> [!NOTE]
> **Remote convention.** In the team's clones, `rero/<repo>` is the `upstream`
> remote and `origin` is your personal fork. All the commands below target
> `upstream` — pushing to `origin` would send the release into a fork without
> anything warning you. Check once with `git remote -v`.

Each step says who acts: 🌐 an action in the **Weblate interface**, 🖥️ a **git**
command in a terminal. Mixing the two up is the most expensive confusion here.

### 1. Flush what Weblate has pending

**🌐 Weblate.** Component → *Repository maintenance* → **Commit**, then **Push**.

By default Weblate batches translations for 24 h, so without this the
translators' work of the day is not in git yet and would be lost by the
squash-merge. This step is about **not losing work**, not about avoiding
conflicts.

### 2. Lock the component

**🌐 Weblate.** This prevents a translation from landing in the buffer
during the release window, which is what would make the resync of step 5
conflict. You release the lock at step 7.

### 3. Check that the buffer is clean

**🖥️ git.**

```bash
git fetch upstream
git log --oneline upstream/staging..upstream/translations   # what the release will absorb
```

You should see only Weblate commits and `chore(i18n): extract messages` commits.
On the Weblate side, `/api/components/rero_plus/<component>/repository/` must
report `needs_commit: false`, `needs_push: false` and `merge_failure: null` (API
token required).

### 4. Integrate into `staging`

**🖥️ git.**

```bash
git checkout staging && git pull --ff-only upstream staging
git merge --squash upstream/translations
git commit -m "chore: translate vX.Y.Z"          # one clean commit
git push upstream staging
```

If the direct push is refused by a ruleset (`staging` requires a pull request
and a linear history on some repositories), open a **pull request** with that
single commit instead. The squash produces one commit either way, so the linear
history requirement is satisfied.

The squash collapses Weblate's per-language commits — which carry
`Co-authored-by` trailers — into one. If you want to keep the credit, copy those
trailers into the squash commit message, together with the component URL:

```text
chore: translate v1.2.0

Translate-URL: https://hosted.weblate.org/projects/rero_plus/rero-ils/

Co-authored-by: ...
```

### 5. Resync the buffer (mandatory)

**🖥️ git — do it immediately after step 4.**

```bash
git fetch upstream
git checkout translations
git merge --no-edit upstream/staging          # fast-forward or merge, never -f
git push upstream translations
```

This is a **git** operation; there is nothing to do in Weblate for it.

### 6. Check the merge base

**🖥️ git.**

```bash
git fetch upstream
git merge-base --is-ancestor upstream/staging upstream/translations \
  && echo "OK: healthy merge base" || echo "KO: resync not done"
```

If it prints **KO**, do not go further: redo step 5.

### 7. Put Weblate back in phase

**🌐 Weblate.** *Repository maintenance* → **Update**, so that the internal
clone follows the branch (the webhook does it too), then **unlock** the
component.

If the interface stays frozen while the files in git are correct, it is a
files ⇄ database desync: *Danger zone* → **Rescan all translation files**.

### Why steps 5 and 6 are not optional

`git merge --squash` brings the *content* of the buffer but records **no
ancestry link** to it. Until the resync has happened, git believes the two
branches diverged at the pre-release commit, and sees the whole translation work
as "changes on the `translations` side".

Reproduced on a toy repository: **without** the resync, the next nightly merge
fails (3 unmerged paths) and the release after that breaks — *even though Weblate
is the only actor on the language files*. **With** the resync, both pass and the
next squash captures only the new work.

Corollary: never edit a language file by hand on `staging`.

## Tips for the translators

* Have a look, even shortly, at the [Weblate documentation][wl-doc], especially
  [*Translating using Weblate*][wl-translating].
* In each component, one language **is** the source code. It is in a darker green
  and has a specific icon: this language should not be translated, of course.
* On the language overview of each component, there are links to strings grouped
  by status: translated, to be reviewed, needing action, and so on. This is
  actually useful.
* In the same spirit, once a string is selected:
  * on the right of the editor, you may have some information: on top a glossary,
    if any, and at the bottom links to the source code, if it can help to
    understand the context;
  * below the left section, there are some tabs:
    * *nearby strings*, which sometimes helps to get a context,
    * *other occurrences*, which helps to stay coherent,
    * *comment*,
    * *machinery*, which can provide automatic suggestions,
    * *other languages*, to check how this string is translated elsewhere,
    * *history*.
* Useful filters: `is:untranslated` for what is really missing, and `check:same`
  for the strings still showing the developer's English (the Angular components
  historically arrived that way).

![Weblate Summary](intro_weblate.jpg)

## Something went wrong

See [Weblate configuration and troubleshooting](weblate-configuration.md#troubleshooting)
— and in particular the
[recovery checklist](weblate-configuration.md#recovery-checklist) before saying
"it does not work".

## See also

* [How translations work](translations-overview.md)
* [Weblate configuration](weblate-configuration.md)
* [How to publish a release](../rero-instances/release-publication.md)

[wl-doc]: https://docs.weblate.org
[wl-translating]: https://docs.weblate.org/en/latest/user/translating.html
