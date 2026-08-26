# Node versions (nvm)

[nvm] (Node Version Manager) lets you install several Node versions and switch between them per project. See the [project page](https://github.com/nvm-sh/nvm) for the installation.

Node is needed by the Angular projects (`ng-core`, `rero-ils-ui`, `sonar-ui`) and by the backend applications, which build their web assets with webpack during `bootstrap`.

## Compatible versions

* NodeJS `v24.14.0`
* npm `v11.9.0`

The CI runs Node 24 as well. No `.nvmrc` is committed in the projects, so you have to select the version yourself.

The three Angular projects use **pnpm**, pinned through the `packageManager` field of their `package.json` (currently `pnpm@11.15.1`). The backends use **npm**, to install the published UI package into the instance's static folder.

> [!WARNING]
> After switching Node version in a backend application, run `uv run invenio webpack clean` — the generated webpack project keeps a reference to the previous toolchain.

## Everyday commands

```bash
nvm ls              # versions installed on your machine
nvm ls-remote       # all the versions that exist
nvm install 24      # install a version
nvm use 24          # switch to it for this shell
nvm current         # version currently active
```

## Migrating to another version

```bash
nvm current                                        # e.g. v22.11.0
nvm install 24 --reinstall-packages-from=22.11.0   # install and carry the globals over
nvm uninstall 22.11.0                              # drop the old one
```

Then reinstall the dependencies of each project you work on:

```bash
pnpm install        # ng-core, rero-ils-ui, sonar-ui
```

And in a backend application, rebuild the assets:

```bash
uv run invenio webpack clean
uv run poe bootstrap
```

[nvm]: https://github.com/nvm-sh/nvm
