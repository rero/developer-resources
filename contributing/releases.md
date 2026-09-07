# How to publish a new release?

Releases of the RERO+ projects are **automated** with [semantic-release]. You no longer bump versions, write the changelog or tag commits by hand: a GitHub Actions workflow does it from the [Conventional Commits][cc] history.

Two flavours share the exact same principle, and **every RERO+ project is on one of them**:

* **Python** — `rero-ils`, `sonar`, `rero-mef`, `rero-invenio-base`, `rero-invenio-files`, `rero-invenio-thumbnails` and `flask-wiki` use [python-semantic-release] (`[tool.semantic_release]` in `pyproject.toml`, with a `release.yml` workflow running `uvx` so that python-semantic-release is not needed in the projects dependency trees).
* **Angular** — `ng-core`, `rero-ils-ui`, `sonar-ui` use [semantic-release] (`.releaserc.json`).

## The mechanism

Versioning is entirely derived from the commit messages since the last tag, so **the release quality depends on clean [Conventional Commits][cc]**:

| Commit type | Version bump |
| --- | --- |
| `feat` | minor |
| `fix`, `perf`, `docs`, `style`, `refactor`, `test`, `build`, `ci`, `chore` | patch |
| breaking change (`!` / `BREAKING CHANGE:`) | minor |

When you trigger the release workflow, it automatically:

1. computes the next version from the commit history;
2. updates the version (e.g. `pyproject.toml` + `version.py`, or `package.json`);
3. updates the lock file (`uv.lock` or `package-lock.json`);
4. regenerates `CHANGELOG.md`;
5. commits everything as `chore(release): vX.Y.Z`, tags `vX.Y.Z` and publishes a **GitHub Release**, all on `staging`;
6. **fast-forwards `master`** to that commit (`rero-ils` additionally force-pushes `bib-latest`).

Publishing the GitHub Release then triggers the **publish** workflow that ships the artifact:

* PyPI libraries → `pypi-publish.yml` runs `uv build` && `uv publish` (trusted publishing via OIDC — no API token is stored);
* npm packages (`rero-ils-ui`, `sonar-ui`, `ng-core`) → `publish.yml` builds the library and runs `npm publish`;
* the applications (`rero-ils`, `sonar`, `rero-mef`) are **not** published to a registry — they are deployed as Docker images.

## Before you release

1. **Bump the internal dependencies yourself — semantic-release will not.** The workflow bumps *only* the version of the project it releases; it never updates the versions your project **depends on**. So you must commit those dependency updates on `staging` (a regular `build:` / `chore:` commit) **before** running the release action:
   * `rero-ils-ui` / `sonar-ui`: update `@rero/ng-core` in `package.json` (then `pnpm install`);
   * `rero-ils` / `sonar`: update the `@rero/rero-ils-ui` / `@rero/sonar-ui` version in `scripts/bootstrap`;
   * any application depending on a RERO+ Python library (`rero-invenio-base`, `rero-invenio-files`, `rero-invenio-thumbnails`, `flask-wiki`): bump it in `pyproject.toml`, then `uv lock`.

   Because each project pins the **published** version of the one below, this also fixes the release order — always go from the bottom of the stack up:
   1. the shared libraries: `ng-core`, `rero-invenio-*`, `flask-wiki`
   2. `rero-ils-ui` / `sonar-ui`
   3. the applications: `rero-ils`, `sonar`, `rero-mef`
2. Make sure `staging` contains everything planned for the release and that CI is green.
3. **Translations**: integrate into `staging` the translations accumulated on the `translations` branch (one squash commit), then immediately reset that branch onto `staging`. [See the translations workflow][2].

## Test the release before publishing

For `rero-ils`, a release is **validated before** the release workflow is run:

1. Prepare the **data-migration scripts** required by this release. They are not kept in the repository: they live in the project's GitHub **wiki**, one page per release series — [Migration workflow 1.2x][mig-ils] for `rero-ils`, [Migration workflow][mig-sonar] for `sonar`. Add your scripts to the page of the series being released, in the order they must be run.
2. Build an image from `staging` — typically via a PR that bumps the internal dependencies from the relevant branches — and deploy it, together with the migration scripts, to the **`bib-test`** server so the clients / PO can test it. (You may also deploy to a `dev` server first for internal testing.)
3. **Freeze `staging` during the whole testing period**: do not merge anything new into it. Otherwise the release would ship changes that were never tested.
4. Fix any problem found with new commits on `staging` and redeploy for testing.
5. Only once everything is validated do you cut the release (next section).

The **Angular** projects (`ng-core`, `rero-ils-ui`, `sonar-ui`) can be released earlier if convenient, since a follow-up patch release is cheap — as long as the backend then pins the right published version (see step 1 above).

## Cut the release

1. On GitHub, open the project's **Actions** tab.
2. Select the **Release** workflow and **Run workflow** on the `staging` branch. (The workflow refuses to run from any other branch.)
3. Wait for it to finish, then check that the GitHub Release, the tag and the updated `master` (and `bib-latest` for `rero-ils`) look correct, and that the publish workflow succeeded for PyPI/npm packages.

## Deploy

Once the release is published:

1. Prepare the production images.
2. Re-apply the (already prepared) data-migration scripts to the **production** server and deploy the new version.
3. Deploy the new version to the demo server [ils.test.rero.ch][demo] as well.

[cc]: https://www.conventionalcommits.org
[python-semantic-release]: https://python-semantic-release.readthedocs.io
[semantic-release]: https://semantic-release.gitbook.io
[2]: ../translations/workflow.md#at-release-time
[mig-ils]: https://github.com/rero/rero-ils/wiki/Migration-workflow-1.2x
[mig-sonar]: https://github.com/rero/sonar/wiki/Migration-workflow
[demo]: https://ils.test.rero.ch
