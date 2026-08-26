# Integrating the front-end into an application

The RERO+ front-end is a three-level stack, and there are two of them:

```text
ng-core                         generic Angular library, shared
  ├─ rero-ils-ui  ─────────────▶ rero-ils
  └─ sonar-ui     ─────────────▶ sonar
```

Each level pins the **published npm version** of the level below: `rero-ils-ui` and `sonar-ui` depend on a released `@rero/ng-core`, and the backends install a released `@rero/rero-ils-ui` / `@rero/sonar-ui` into their instance's static folder (the version is pinned in `scripts/bootstrap`).

So when you work on `ng-core` or on a UI project and want to see the result in the application, you have to inject your local build into the level above.

## The published version

Nothing to do: `uv run poe bootstrap` installs the pinned version.

To install another published version by hand:

```bash
cd path/to/invenio/instance/folder/static
pnpm install @rero/rero-ils-ui@latest      # or @rero/sonar-ui@latest
```

## A UI branch or PR into the application

Build a tarball, then hand it to `bootstrap` with `-t`. Both `rero-ils` and `sonar` accept it:

```bash
cd path/to/rero-ils-ui           # or sonar-ui
git checkout rero/pr/xxx
pnpm install
pnpm run pack                    # produces rero-rero-ils-ui-0.0.x.tgz

cd path/to/rero-ils              # or sonar
uv run poe bootstrap -t ../rero-ils-ui/rero-rero-ils-ui-0.0.x.tgz
```

## An `ng-core` branch into RERO ILS: `russian_dolls`

To test a local `ng-core` you need to rebuild the whole chain — `ng-core` into the UI project, then the UI project into the application. `rero-ils` ships a script that does exactly that:

```bash
cd path/to/rero-ils
uv run ./scripts/russian_dolls -c path/to/ng-core -u path/to/rero-ils-ui
```

Both repositories must be checked out locally on the branches you want to test.

> [!IMPORTANT]
> Run `russian_dolls` **after** `bootstrap`, so it overwrites it. Otherwise the versions actually served are the published npm ones, not your branches.

[`russian_dolls`](https://github.com/rero/rero-ils/blob/staging/scripts/russian_dolls) exists in `rero-ils` only. For `sonar`, or to do it by hand, chain the two packs and install the result in the instance's static folder — it takes less than a minute, where `bootstrap` takes several:

```bash
cd path/to/ng-core
pnpm install && pnpm run pack

cd path/to/sonar-ui
pnpm install
pnpm add ../ng-core/rero-ng-core-*.tgz
pnpm run pack

cd path/to/sonar
# resolve the static folder of the instance
static_folder=$(uv run invenio shell --no-term-title \
  -c "print('static_folder:%s' % app.static_folder)" | grep static_folder | cut -d: -f2-)
pnpm install --no-save --omit=dev ../sonar-ui/rero-sonar-ui-*.tgz --prefix "${static_folder}"
uv run invenio collect -v
uv run invenio webpack buildall
```

## Running only the UI, against a remote backend

If your change is confined to the UI project, you do not need a local backend: a deployed test instance can serve as one. Make sure its version is compatible with your local UI.

For `rero-ils-ui`, copy [`dev.proxy.conf.json`](dev.proxy.conf.json) to the root of the project and run:

```bash
pnpm exec ng serve --proxy-config dev.proxy.conf.json
```

Then sign in at <http://localhost:4200/signin/>.

Both UI repositories ship their own proxy configurations too: `rero-ils-ui` has one `pnpm run start-<app>-proxy` script per application (`admin`, `public-search`, `public-patron-profile`, …), and `sonar-ui` has a single `pnpm run serve`, both serving over HTTPS with the bundled certificate. Check `package.json`.

## Node version

The Angular projects are sensitive to the Node version — see [nvm](nvm.md). After switching Node version in a backend application, run `uv run invenio webpack clean`.
