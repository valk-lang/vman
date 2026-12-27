# vman

The official package manager and toolchain switcher for the Valk programming language.

**[Valk Language](https://valk-lang.dev) · [Package Registry](https://vpkg.dev) · [Templates](templates/) · [Design Notes](DESIGN.md)**

## Install

Linux / macOS:

```sh
curl -sSL https://valk-lang.dev/vman.sh | bash
```

Windows (PowerShell):

```powershell
irm https://valk-lang.dev/vman.ps1 | iex
```

To install `vman` together with the latest Valk compiler, use `https://valk-lang.dev/install.sh` (or `https://valk-lang.dev/install.ps1` on Windows).

## Quick commands

| Command | Description |
| :--- | :--- |
| `vman new <dir> [-t <tpl>]` | Create a new project from a template |
| `vman init` | Create or update `valk.json` for this project |
| `vman install [pkg] [mask]` | Install project dependencies, or add a package (`--frozen`, `--libs`, `--ignore-min`) |
| `vman update` | Update dependencies to the newest versions allowed by their masks |
| `vman remove <pkg>` | Remove a package from this project |
| `vman search <query>` | Search packages on [vpkg.dev](https://vpkg.dev) (`--tag`, `--vendor`, `--sort`, `--json`) |
| `vman info <pkg>` | Show package metadata, versions, dependencies, and stats (`--valk`, `--json`) |
| `vman login [api-key]` | Authenticate with a [vpkg.dev](https://vpkg.dev/account) API key (`~/.vman/credentials.json`) |
| `vman logout` | Remove stored vpkg.dev credentials |
| `vman whoami` | Show the authenticated vpkg.dev account and active API key scopes (`--json`) |
| `vman publish [repo]` | Register a GitHub repository on vpkg.dev (auto-detects `git remote origin`) |
| `vman refresh [repo]` | Re-index versions, metadata, and docs on vpkg.dev (`--async`, `--json`) |
| `vman unpublish <repo> -y` | Delete a package you own from vpkg.dev |
| `vman outdated` | Check which project dependencies have newer versions (`--json` for scripts) |
| `vman versions <pkg>` | List tagged versions of a package and the Valk versions they require |
| `vman use [version]` | Install a Valk compiler version and activate it |
| `vman unuse <version>` | Remove an installed Valk compiler version |
| `vman template [name] [dir]` | List built-in/custom templates or write starting code into a project |
| `vman global [install\|remove\|update]` | Install, list, update, or remove user-wide CLI programs from packages |
| `vman clean [target]` | Remove unused vendor packages, caches, and cloned repos (`vman clean all`) |
| `vman self-update` | Update `vman` itself |
| `vman fetch` | Save the list of released Valk versions |
| `vman completion <shell>` | Print shell completion scripts (`bash`, `zsh`, `fish`) |
| `vman version` | Show the installed `vman` version (`--version`) |

Every command documents its own flags via `vman <command> -h` (for example `vman use -h`, `vman init -h`, `vman clean -h`), or run `vman -h` for full CLI help.

### Common workflows

```sh
vman new my_app                        # create ./my_app with valk.json and starter code
vman new my_api -t http-server         # scaffold an HTTP server project
vman search postgres                   # search packages on vpkg.dev (--json for scripts)
vman init --name my_pkg --min 0.11.0   # create or update valk.json
vman install --frozen                  # reproducible CI install without modifying valk.json
vman outdated                          # check for newer in-mask and latest releases (--json for scripts)
vman clean all                         # clean unused vendor packages, cache and cloned repos
```

## Highlights

- **Compiler toolchain switching** — Install, switch, and remove Valk compiler versions per project with `vman use` and `vman unuse`.
- **Version-aware dependency resolution** — Picks the highest compatible release for your project's Valk version (`require.valk.min`), supports semantic masks (`1.4.x`), `--frozen` CI installs, and opt-in binary libraries (`--libs`).
- **Project scaffolding & custom templates** — Ships with `cli`, `hello`, `http-server`, and `package` templates, and supports user/team overrides in `~/.vman/templates/`.
- **Global CLI programs** — Build and install user-wide command-line tools from any package declaring `"global": true` in `valk.json`.
- **Registry search & shell completion** — Search [vpkg.dev](https://vpkg.dev), script CI checks with `--json`, and enable dynamic `bash`, `zsh`, and `fish` completions.

## Reference

<details>
<summary><strong>Templates & custom templates</strong></summary>

A template is starting code for a project. Run `vman template` to list the templates that ship with `vman`:

| Template | Description |
| :--- | :--- |
| `cli` | A command line tool: options, arguments, and shell completion |
| `hello` | A program that prints, to start a project from |
| `http-server` | An HTTP server with a router, JSON replies, and a clean shutdown |
| `package` | A package to publish: source, tests, a Makefile, and a readme |

Write a template into a project with `vman template {name}`:

```sh
vman template cli my-tool
cd my-tool
valk build src -o my-tool
```

A template is written into an empty directory. Without a second argument, that is the current directory—or, when there is already work there, a new `./{template}` directory next to it:

```sh
~/code $ vman template hello
# This directory is not empty, writing into ./hello
# Created directory: hello
# Wrote: hello/src/main.valk
```

A directory passed as the second argument (`vman template hello apps/greeter`) is created if it does not exist yet. Either way, that directory is the project whose `valk.json` is updated and where packages are installed.

Non-empty directories are never overwritten: `vman` stops unless `--force` is passed. `valk.json`, `vendor`, and hidden entries such as `.git` do not count, so `vman init`, `vman use`, and `git init` can run first. Any packages a template needs are installed automatically, and `{name}` in template files becomes the directory name without a leading `valk-` prefix.

#### Custom templates

The four built-in templates ship inside the `vman` binary (source in [`templates/`](templates/)). Your own templates live in `~/.vman/templates/`, one directory per template, and appear with a `*` next to their name. Giving a custom template the same name as a built-in one overrides it.

Each template directory contains the files to write plus an optional `template.json` (which is never copied into generated projects):

```json
{
    "description": "How this template is listed",
    "config": { "name": "{{name}}" },
    "dependencies": {
        "cli": { "src": "github.com/0xlorenz/valk-cli", "version": "0.3.x" }
    }
}
```

`config` is merged into the project's `valk.json` (leaving existing keys intact) and every entry under `dependencies` is installed. To customize a built-in template, export it first:

```sh
vman template package --export
```

This writes `~/.vman/templates/package/`, after which `vman template package` uses your copy. `vman self-update` never touches `~/.vman/templates/`, so custom templates survive updates.

</details>

<details>
<summary><strong>Global programs</strong></summary>

A package declares its build targets under `make` in `valk.json`. Any target marked `"global": true` can be installed for your user rather than for a single project:

```sh
vman global install github.com/user/valk-tool
vman global install github.com/user/vutils --select vgrep,vfind   # install specific programs
vman global install github.com/user/vutils --all                  # install all global programs (including auto: false)
vman global                 # list installed packages and the commands they provide
vman global remove vutils --select vgrep                          # remove a single program
vman global remove tool     # remove a package and all of its programs
vman global update [pkg]    # rebuild every global package (or one) at the newest version allowed
```

Each package is installed in its own small project under `~/.vman/global`, compiled with the active Valk version, and linked into `~/.local/bin` (on Windows, a shim is placed next to `valk`, which the installer already adds to `PATH`). `vman global remove` cleans up the links as well.

The target key becomes the command name:

```json
{
    "name": "tool",
    "make": {
        "tool": { "dir": "src", "global": true, "args": "--static" },
        "extra": { "dir": "extra", "global": true, "auto": false },
        "dev": { "dir": "src", "args": "--def \"DEV=1\"" }
    }
}
```

`dir` is the directory compiled and `args` is passed directly to the compiler. Set `"auto": false` on a global target to make it opt-in (only built when chosen with `--select` / `-s` or `--all` / `-a`). Running `vman global install <pkg> --select <name>` again adds to the package's installed programs, and `vman global update` rebuilds only the selected set. Targets without `"global": true` (and shell-command targets) remain project-local, and target names containing paths rather than plain command names are skipped.

</details>

<details>
<summary><strong>Compiler version requirements & binary libraries</strong></summary>

A package can declare the lowest Valk version it supports in `valk.json` (packages without a `require` block support all versions):

```json
{
    "name": "mysql",
    "require": {
        "valk": {
            "min": "0.7.0"
        }
    }
}
```

`vman install {pkg}` inspects every tagged version and installs the highest version matching the mask that supports the project's Valk version (its `use` field, or the active compiler version if unset). Use `vman versions {pkg}` to inspect every tagged version and its requirement.

Without an explicit mask (`vman install {pkg} 1.x.x`), the newest compatible version is installed and saved in `valk.json` with an open patch digit (`1.4.x` for `1.4.0`, `0.2.x` for `0.2.3`) so `vman update` stays within patch releases. Re-run `vman install` to move past the mask.

`vman install` and `vman update` fail when no compatible version exists or an installed dependency requires a newer compiler. Pass `--ignore-min` to continue with a warning instead:

```sh
vman install github.com/user/repo --ignore-min
```

Packages that ship precompiled binaries (a `libs/<target>` directory) are only linked when their `valk.json` entry sets `"libs": true`. Pass `--libs` to opt in:

```sh
vman install github.com/valk-lang/openssl-win-x64 --libs
```

`vman use {version}` switches regardless and warns if project dependencies require a newer compiler. `vman install` and `vman update` also warn when the active compiler is older than the project's `use` version; running `vman use` in the project directory switches to the right version. The compiler itself warns rather than blocking, and displays the requirement alongside any build failure.

</details>

<details>
<summary><strong>Shell tab completion</strong></summary>

```sh
vman completion bash > /etc/bash_completion.d/vman
vman completion zsh  > ~/.zfunc/_vman
vman completion fish > ~/.config/fish/completions/vman.fish
```

Once installed, `vman use <tab>` completes installed Valk versions, `vman remove <tab>` completes dependencies in the current project, and `vman clean <tab>` completes cleanable targets.

</details>

<details>
<summary><strong>Development, testing & building</strong></summary>

```sh
make vman       # Build the vman binary
make test       # Build and run the test suite
make lint       # Lint source and tests with --deny-warnings
make dist-all   # Build release archives for Linux, macOS, and Windows
```

`vman` parses its CLI using [valk-cli](https://github.com/0xlorenz/valk-cli), vendored directly in `vendor/` so `vman` can bootstrap without a package manager. To upgrade `valk-cli`, run:

```sh
vman install github.com/0xlorenz/valk-cli
```

and commit the updated files in `vendor/`.

</details>

## License

[MIT](LICENSE).
