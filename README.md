
# Valk package manager

Used for installing Valk packages and managing compiler versions

## Install

Linux / macOS:
```bash
curl -sSL https://valk-lang.dev/vman.sh | bash
```

Windows (PowerShell):
```powershell
irm https://valk-lang.dev/vman.ps1 | iex
```

To install `vman` together with the latest Valk compiler, use `https://valk-lang.dev/install.sh` (or `install.ps1` on Windows).

## Usage

```
vman -h
```

```
Valk package manager

Usage:
  vman <command>

Installs packages for a project, and the valk versions to build it with.

Commands:
  install      Install the packages of this project, or add one
  update       Update the packages to the newest versions they allow
  remove       Remove a package from this project
  search       Search packages on vpkg.dev
  outdated     Check which project dependencies have newer versions
  versions     List the versions of a package, and the valk versions they need
  new          Create a new project from a template
  init         Write a valk.json for this project
  template     Write starting code into this project
  global       Install the programs a package offers, for your user
  use          Install a valk version and make it the one in use
  unuse        Remove an installed valk version
  self-update  Update vman itself
  clean        Remove what is no longer needed
  version      Show the version of vman
  fetch        Save the list of released versions
  completion   Print the script that completes this program in your shell

Options:
  -h, --help     Show this help
      --version  Show the version
```

Every command explains itself with `vman <command> -h`, for example:

```
vman use -h
vman init -h
vman clean -h
```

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

## Templates

A template is starting code for a project. `vman template` lists the ones that ship with
vman:

```
vman template

# Templates
  cli           A command line tool: options, arguments and shell completion
  hello         A program that prints, to start a project from
  http-server   An HTTP server with a router, JSON replies and a clean shutdown
  package       A package to publish: source, tests, a Makefile and a readme
```

`vman template {name}` writes one into the current project:

```
vman template cli my-tool
cd my-tool
valk build src -o my-tool
```

A template starts a project, so it is written into an empty directory. Without a second
argument that is the current one, or, when there is already work there, a new `./{template}`
next to it:

```
~/code $ vman template hello
# This directory is not empty, writing into ./hello
# Created directory: hello
# Wrote: hello/src/main.valk
```

The directory given as the second argument (`vman template hello apps/greeter`) is created
when it is not there yet. Either way that directory is the project: its `valk.json` is the
one the template writes to and the one packages are installed into.

A directory that holds work is never written into: the command says so and stops.
`valk.json`, `vendor` and hidden entries such as `.git` do not count, so `vman init`,
`vman use` and `git init` can come first. `--force` writes here anyway.

A template that needs a package installs it, and `{name}` in the code becomes the name of
the directory, without the `valk-` prefix a package repository usually carries.

### Templates of your own

The four above ship inside the vman binary. Your own live in `~/.vman/templates/`, one
directory per template, and they are listed with a `*` next to them. A template there with
the name of a built-in one replaces it, so a project can be started the way your team
starts projects rather than the way vman does.

A directory is all it takes: the files to write, optionally a `template.json` beside them:

```json
{
    "description": "How this template is listed",
    "config": { "name": "{{name}}" },
    "dependencies": {
        "cli": { "src": "github.com/0xlorenz/valk-cli", "version": "0.3.x" }
    }
}
```

`config` is added to the project's `valk.json` (existing keys are left alone) and every
package under `dependencies` is installed. `template.json` itself is never written into a
project.

To start from a built-in one, copy it out and edit it:

```
vman template package --export
```

That writes `~/.vman/templates/package/`, after which `vman template package` uses your
copy. `self-update` unpacks over `~/.vman` but never writes `templates/`, so what you put
there survives an update.

The built-in templates live in `templates/` in this repository, in exactly the same
layout.

## Programs

A package declares what it makes with `make` in its `valk.json`, and a build marked
`"global": true` can be installed for your user rather than for a project:

```
vman global install github.com/user/valk-tool
vman global                 # what is installed, and the commands it gave you
vman global remove tool
vman global update          # every one of them again, at the newest version it allows
```

Each package is installed in a small project of its own under `~/.vman/global`, built with
the valk version in use, and its programs are linked into `~/.local/bin` (on Windows a shim
goes next to `valk`, which the installer already put on PATH). `vman global remove` takes
the links away with it.

The name of the build is the command you type:

```json
{
    "name": "tool",
    "make": {
        "tool": { "dir": "src", "global": true, "args": "--static" },
        "dev": { "dir": "src", "args": "--def \"DEV=1\"" }
    }
}
```

`dir` is what gets compiled and `args` is passed to the compiler as it is. A target without
`global`, and a target written as a line to run, is for the project itself, so a package
that marks nothing cannot be installed this way. A name that is a path rather than a plain
command is skipped.

## Compiler version requirements

A package declares the lowest valk version it supports in its `valk.json`. A
package without a `require` block supports every version.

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

`vman install {pkg}` reads this from every tagged version and installs the
highest one matching the version mask that supports the valk version of the
project: its `use`, or the version in use when it has none. `vman versions {pkg}`
lists every tagged version with its requirement.

Without a mask (`vman install {pkg} 1.x.x`), the newest version is installed and
`valk.json` saves it with its last number open: `1.4.x` for 1.4.0, `0.2.x` for
0.2.3, so later updates only take patch releases.
`vman update` moves to the newest version within that mask; install the package
again to move past it.

A package that needs a newer valk is an error: `vman install` and `vman update`
stop when no version of it fits, or when an installed dependency does not.
`--ignore-min` goes ahead with a warning instead:

```
vman install github.com/user/repo --ignore-min
```

A package that ships compiled libraries (a `libs/<target>` directory) is only
linked when its entry in `valk.json` says `"libs": true`, so you know a
dependency brings binaries. `--libs` writes it:

```
vman install github.com/valk-lang/openssl-win-x64 --libs
```

`vman use {version}` switches in any case, and warns when the project's
dependencies need a newer valk. `vman install` and `vman update` also warn when the
valk in use is older than the project's `use` version, because a build would use that
older one; `vman use` in the project switches to the right one.

The compiler only warns: a build with an older valk than a package asks for still
runs, and shows the requirement next to the error when it fails.

## Testing

```sh
make test
```

## Tab completion

```sh
vman completion bash > /etc/bash_completion.d/vman
vman completion zsh  > ~/.zfunc/_vman
vman completion fish > ~/.config/fish/completions/vman.fish
```

`vman use <tab>` then offers the valk versions that are installed, `vman remove <tab>` the
packages this project uses, and `vman clean <tab>` what can be cleaned.

## Building it

vman reads its command line with [valk-cli](https://github.com/0xlorenz/valk-cli), which lives in
`vendor/` in this repository so that vman builds without a package manager to install it. To
move to a newer valk-cli, run `vman install github.com/0xlorenz/valk-cli` and commit what lands
in `vendor/`.
