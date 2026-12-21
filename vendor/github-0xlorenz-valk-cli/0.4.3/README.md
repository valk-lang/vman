# valk-cli

Command line parsing for [Valk](https://valk-lang.dev): options, subcommands, arguments, tab
completion, streaming writers, a zero-allocation tokenizer, and the help text that goes with them.
Purely written in Valk, with no os-package dependencies.

Requires Valk 0.10.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-cli
```

## Example

```rust
use cli

fn main(args: Array[String]) {
    let app = cli.App.new("greet", "Greet someone", "1.0.0")
    app.root.option("times", "n", "How often to greet", "1")
    app.root.flag("loud", "l", "Greet in capitals")
    app.root.argument("name", "Who to greet", true)
    app.root.on_run(fn(ctx: cli.Context) i32 !cli.Error {
        let times = ctx.int("times", 1) !>
        let i: int = 0
        while i++ < times {
            let line = "Hello " + ctx.arg("name") + "!"
            println(ctx.flag("loud") ? line.upper() : line)
        }
        return 0
    })
    exit(app.run(args))
}
```

```
$ greet Ada -n 2 --loud
HELLO ADA!
HELLO ADA!
```

`run` reads the command line, runs the command it names, and returns what the program should
exit with: what your handler returned, 0 after `--help` or `--version`, and 2 when the command
line could not be read.

## What it reads

The forms every unix tool takes:

```
--output file      --output=file      -o file      -ofile      -o=file
--verbose          -v                 -vq          -vvv        (switches, repeatable for counts)
--no-color                                                     (negatable switches)
--                 everything after this is a value, `-x` and all
-                  a value on its own, as tools read it for standard input
```

Values that are not written behind a name are handed to the arguments in order, wherever they
appear on the line: `tool one.txt --verbose two.txt` gives `one.txt` and `two.txt` to the
arguments and turns the switch on. A negative number such as `-5` is a value too, unless the
command uses digits as letters. A value that starts with a `-` goes after `--`: words there fill
the required arguments the others left empty, and the rest is handed on in `ctx.rest`.

## Options, switches and arguments

### Positional registration

```rust
app.root.flag("verbose", "v", "Say more")                        // --verbose / -v
app.root.option("output", "o", "Where to write", "out.txt")      // --output <value>, with a default
app.root.argument("source", "What to read", true)                // <source>, required
app.root.argument("extra", "More files", false, true)            // [extra...], takes the rest
```

### Struct-based registration (recommended for advanced options)

For options with many fields — choices, defaults, environment variables, validators, constraints,
negatable flags, hidden flags, or completion modes — use `add_flag`, `add_option`, and `add_argument`:

```rust
app.root.add_flag(cli.Flag {
    long: "color"
    help: "Colorize output"
    env: "TOOL_COLOR"
    negatable: true               // accepts --color and --no-color
    global: true
})

app.root.add_option(cli.Option {
    long: "mode"
    short: "m"
    help: "How to run"
    default: "fast"
    placeholder: "mode"
    env: "TOOL_MODE"
    choices: .{ "fast", "slow" }
    conflicts: .{ "quiet" }       // mutually exclusive with --quiet
    requires: .{ "config" }       // requires --config to be set
    validate: fn(val: String) !cli.Error {
        if val.length == 0 : throw .invalid_value("--mode cannot be empty", "")
    }
})

app.root.add_argument(cli.Argument {
    name: "env"
    help: "Target environment"
    default: "staging"
    env: "TOOL_ENV"
    choices: .{ "dev", "staging", "prod" }
})
```

What is typed on the command line wins over the environment (including `--no-*` overriding a
truthy env var), which wins over the default. Flag environment variables accept `1`, `true`, `yes`,
and `on` case-insensitively.

`Command.validate()` (also run automatically during `parse()`) validates command trees for
duplicate names/shorts/aliases, invalid short letters, non-last variadic arguments, required
arguments after optional ones, defaults outside `choices`, global clashes, and invalid constraint
targets.

## Reading what was given

```rust
ctx.command                    // the matched Command
ctx.program                    // argv[0] as typed
ctx.flag("verbose")            // whether a switch was given (or enabled by env)
ctx.count("verbose")           // how many times a switch was given (e.g. `-vvv` -> 3)
ctx.has("output")              // whether an option was given via CLI or env
ctx.value("output")            // the value, else the environment, else the default
ctx.values("include")          // every value of a repeatable option
ctx.int("times", 1) !>         // signed whole number (`invalid_value` on non-number or explicit `""`)
ctx.uint("port", 8080) !>      // unsigned whole number
ctx.float("ratio", 1.0) !>     // floating-point number
ctx.ints("id") !>              // repeatable option values as Array[int]
ctx.uints("port") !>           // repeatable option values as Array[uint]
ctx.floats("weight") !>        // repeatable option values as Array[float]
ctx.has_arg("source")          // whether an argument was given via CLI or env
ctx.arg("source")              // an argument by name (else env, else default, else fallback)
ctx.arg_int("count", 0) !>     // typed argument getters
ctx.arg_uint("count", 0) !>
ctx.arg_float("scale", 1.0) !>
ctx.args("extra")              // every value of a variadic argument
ctx.rest                       // whatever followed `--`
```

## Subcommands, aliases, hidden items, and hooks

A command holds commands of its own, as deep as you like:

```rust
let remote = cli.Command.new("remote", "Work with remotes")
let remove = cli.Command.new("remove", "Remove a remote")
remove.alias("rm").with_aliases(.{ "del" })
remove.argument("name", "Its name", true)
remove.on_run(fn(ctx: cli.Context) i32 !cli.Error {
    println("removed " + ctx.arg("name"))
    return 0
})
remote.command(remove)
app.root.command(remote)
```

- **Aliases**: `cmd.alias("rm")` / `cmd.with_aliases(.{ "rm", "del" })` work in `find`, parsing,
  help text (`remove, rm, del`), and typo suggestions.
- **Hidden items**: set `hidden: true` on `Command`, `Flag`, or `Option` to hide internal or
  deprecated items from help text, completions, and typo suggestions while still accepting them.
- **Global options**: mark `global: true` on a `Flag` or `Option` so every subcommand below
  accepts it (`vcs -v remote rm origin` and `vcs remote rm -v origin`).
- **Lifecycle hooks**: `cmd.on_before_run(fn(ctx) !Error)` runs top-down from root to leaf before
  the command handler (ideal for loading `--config` or setting up logging once);
  `cmd.on_after_run(fn(ctx) !Error)` runs bottom-up from leaf to root for cleanup.
- **Built-in `help` command**: `app.add_help_command()` adds `mytool help [command...]` with tab
  completion.

## Help and errors

`--help` and `-h` print the help of the command they follow; `--version` prints the version on
the root command when `app.version` is non-empty. A command that declares `-h`, `--help`, or
`--version` itself keeps them for its own use.

Commands support rich help sections:

```rust
cmd.summary = "One-line summary"
cmd.description = "Longer multi-line explanation shown under Usage."
cmd.examples = "mytool build --release\nmytool help build"
cmd.footer = "See https://example.com for docs."
```

- `app.help()` and `cli.help_text(cmd, version)` render help as a `String`.
- `app.colors = false` (or `true`) overrides colours per `App` without mutating global
  `cli.colors` (great for parallel tests). By default stdout and stderr each follow their own TTY
  and `NO_COLOR`.
- `app.help_width = 80` wraps long descriptions cleanly at word boundaries.
- `app.out` and `app.errors` accept any `io.Writer` (such as a `ByteBuffer`).

Your handler throws `cli.Error` for anything the person typed wrong, which is printed with usage
context:

```rust
if times < 1 : throw .invalid_value("--times takes a number above zero", ctx.command.path())
```

## Tab completion

`app.add_completion_command()` adds a `completion` command that prints completion scripts for
bash, zsh, fish, and PowerShell:

```sh
mytool completion bash > /etc/bash_completion.d/mytool
mytool completion zsh  > ~/.zfunc/_mytool          # a directory on your fpath
mytool completion fish > ~/.config/fish/completions/mytool.fish
mytool completion powershell | Out-String | Invoke-Expression
```

You can also generate scripts programmatically via `app.completion_script(cli.Shell.bash)` (with
`cli.Shell.bash`, `cli.Shell.zsh`, `cli.Shell.fish`) or `app.completion_script_for("powershell")`.

Out of the box completion handles subcommands (with summaries as descriptions in zsh, fish, and
PowerShell), long/short/negatable option names, global options before or after subcommands,
`choices` on both options and arguments, `--name=value`, UTF-8 short options, and file/directory
fallback modes (`cli.CompleteMode.default`, `.files`, `.directories`, `.no_files`). For dynamic
values, attach a completer function:

```rust
deploy.complete_option("environment", fn(words: Array[String]) Array[String] {
    return read_environments(words)
})
deploy.complete_argument("service", fn(words: Array[String]) Array[String] {
    return services_in_the_config()
})
```

Test completion directly without a shell using `app.complete(words)` or `app.complete_result(words)`.

## High-performance & low-allocation APIs

Alongside the ergonomic `App` / `Command` / `Context` API, `valk-cli` provides safe, zero-allocation
and streaming primitives:

### Streaming `*_into` writers

Write help text, usage lines, command paths, and completion scripts directly to any `io.Writer`
without intermediate `String` allocations:

```rust
cmd.path_into(out)
cmd.usage_into(out)
cli.help_text_into(cmd, out, app.version, app.colors, app.help_width)
app.help_into(out)
app.completion_script_into(cli.Shell.bash, out)
app.completion_script_for_into("powershell", out) !>
```

### Zero-allocation `cli.Scanner`

For minimal tools, hot-loop dispatchers, or custom parsers, `cli.Scanner` streams POSIX/UTF-8
tokens (`.long`, `.short`, `.positional`, `.double_dash`) directly over `Array[String]` with zero
heap allocations and full bounds checking:

```rust
let scan = cli.Scanner.new(args)
let verbose = false
let output = "out.txt"

while true {
    let tok = scan.next() ?! break
    match tok {
        .long("verbose") | .short("v") => {
            scan.reject_inline_value() !>
            verbose = true
        }
        .long("output") | .short("o") => {
            output = scan.value() !>
        }
        .positional(file) => handle_file(file)
        .double_dash => {}
        _ => throw .unknown_flag("Unknown option", "")
    }
}
```

Reuse a scanner across multiple argument lists with `scan.reset(other_args)`.

## Reading without running

`app.parse(args)` returns the `Context` without running anything:

```rust
let ctx = app.parse(.{ "tool", "--output", "a.txt", "in.txt" }) ! panic("%{E.message}")
assert(ctx.value("output") == "a.txt")
```

## Errors

| code | when |
| --- | --- |
| `unknown_flag` | an option the command does not have |
| `unknown_command` | a subcommand that does not exist |
| `missing_value` | an option that takes a value was given none |
| `missing_argument` | a required argument, option, or `requires` dependency was left out |
| `invalid_value` | not a number where one is expected, not one of the choices, or failed `validate` |
| `usage` | duplicate option, conflicting options, invalid definition, or other usage error |

## Development

`make test` runs the suite, `make example` builds the example and prints its help, `make lint`
checks the sources and `make docs` regenerates the API documentation. Override the compiler with
`make vc=/path/to/valk test`.
