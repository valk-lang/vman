
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// Controls how a shell falls back when completing an option or argument.
+ enum CompleteMode { default, files, directories, no_files }
// The shells that can be taught to complete a program.
+ enum Shell { bash, zsh, fish }
```

### CompleteMode

Controls how a shell falls back when completing an option or argument.

### Shell

The shells that can be taught to complete a program.

## Functions for 'main'

```js
// Returns the help text of a command: what it does, how it is used, and every command, option and argument it has.
+ fn help_text(command: Command, version: String ("")) String
// Writes the help text of a command directly into `out` without allocating an intermediate full string.
+ fn help_text_into(command: Command, out: Writer, version: String (""), use_colors: ?bool (null), max_width: uint (0)) void
```

### help_text

Returns the help text of a command: what it does, how it is used, and every command, option
and argument it has.

### help_text_into

Writes the help text of a command directly into `out` without allocating an intermediate full string.

- `use_colors`: overrides global `cli.colors` when non-null.
- `max_width`: wraps long descriptions to fit within `max_width` columns when greater than 0.

## Classes for 'main'

```js
// A program: its root command, and the running of it.
+ class App {
    // Per-app colour override (`null` follows `cli.colors` for stdout and terminal detection for stderr).
    + colors: ?bool
    // Where errors go. Standard error by default.
    + errors: Writer
    // Optional maximum column width for wrapping long help descriptions (`0` disables wrapping).
    + help_width: uint
    // Where the help text goes. Standard output by default.
    + out: Writer
    // The command the program itself is.
    + root: Command
    // The version, shown by `--version`.
    + version: String

    // Adds a `completion` command, which prints the script for the shell it is given.
    + fn add_completion_command(name: String ("completion")) App
    // Adds a built-in `help [command...]` subcommand that prints help for the root or any nested subcommand.
    + fn add_help_command(name: String ("help")) App
    // Returns what a shell should offer for `words`, the command line up to the cursor.
    + fn complete(words: Array[String]) Array[String]
    // Returns completion candidates with descriptions and the shell file-fallback directive.
    + fn complete_result(words: Array[String]) CompletionResult
    // Returns the script that teaches `shell` to complete this program.
    + fn completion_script(shell: Shell) String
    // Returns the completion script for a shell by name (`"bash"`, `"zsh"`, `"fish"`, or `"powershell"` / `"pwsh"`).
    + fn completion_script_for(shell: String) String !Error
    // Writes the completion script for a shell by name (`"bash"`, `"zsh"`, `"fish"`, or `"powershell"` / `"pwsh"`) into `out`.
    + fn completion_script_for_into(shell: String, out: Writer) void !Error
    // Writes the completion script for `shell` directly into `out`.
    + fn completion_script_into(shell: Shell, out: Writer) void
    // Returns the help text of the root command.
    + fn help() String
    // Writes the help text of the root command directly into `out`.
    + fn help_into(out: Writer) void
    // Creates a program with a root command of the same name.
    + static fn new(name: String, summary: String (""), version: String ("")) App
    // Reads the command line without running anything, for a program that answers by itself.
    + fn parse(args: Array[String]) Context !Error
    // Reads the command line and runs the command it names.
    + fn run(args: Array[String]) i32
}
```

### App

A program: its root command, and the running of it.

```valk
use cli

fn main(args: Array[String]) {
    let app = cli.App.new("greet", "Greet someone", "1.0.0")
    app.root.option("times", "n", "How often to greet", "1")
    app.root.argument("name", "Who to greet", true)
    app.root.on_run(fn(ctx: cli.Context) i32 !cli.Error {
        let times = ctx.int("times", 1) !>
        let i: uint = 0
        while i++ < times.to(uint) : println("Hello " + ctx.arg("name"))
        return 0
    })
    exit(app.run(args))
}
```

#### colors

Per-app colour override (`null` follows `cli.colors` for stdout and terminal detection for stderr).

#### errors

Where errors go. Standard error by default.

#### help_width

Optional maximum column width for wrapping long help descriptions (`0` disables wrapping).

#### out

Where the help text goes. Standard output by default.

#### root

The command the program itself is.

#### version

The version, shown by `--version`.

#### add_completion_command

Adds a `completion` command, which prints the script for the shell it is given.

```valk
app.add_completion_command()
// mytool completion bash >> ~/.bashrc
```

#### add_help_command

Adds a built-in `help [command...]` subcommand that prints help for the root or any nested subcommand.

#### complete

Returns what a shell should offer for `words`, the command line up to the cursor.

The first word is the program, and the last is the word being completed, empty when the
cursor is after a space. This is what the `__complete` command answers with, and it is
what a test can check without a shell.

```valk
assert(app.complete(.{ "vcs", "remote", "--" }).contains("--help"))
```

#### complete_result

Returns completion candidates with descriptions and the shell file-fallback directive.

#### completion_script

Returns the script that teaches `shell` to complete this program.

The script is a few lines that ask the program itself what to offer, so it never has to
be written again when a command or an option is added.

```sh
mytool completion bash > /etc/bash_completion.d/mytool     # or source it from .bashrc
mytool completion zsh  > ~/.zfunc/_mytool
mytool completion fish > ~/.config/fish/completions/mytool.fish
```

#### completion_script_for

Returns the completion script for a shell by name (`"bash"`, `"zsh"`, `"fish"`, or `"powershell"` / `"pwsh"`).

#### completion_script_for_into

Writes the completion script for a shell by name (`"bash"`, `"zsh"`, `"fish"`, or `"powershell"` / `"pwsh"`) into `out`.

#### completion_script_into

Writes the completion script for `shell` directly into `out`.

#### help

Returns the help text of the root command.

#### help_into

Writes the help text of the root command directly into `out`.

#### new

Creates a program with a root command of the same name.

#### parse

Reads the command line without running anything, for a program that answers by itself.

#### run

Reads the command line and runs the command it names.

Returns what the program should exit with: what the command returned, 0 after help or the
version, and 2 when the command line could not be read, which is what a shell expects for
a usage error.

`args` is what `main` is given, the program path first.

```js
// A value that is not written behind a name: `mytool build <target>`.
+ class Argument {
    // The values the argument allows, or empty when anything goes.
    + choices: Array[String]
    // Lists the values a shell should offer for this argument, given the words typed so far.
    + complete: ?fn(Array[String])(Array[String])
    // Controls file/directory fallback during shell completion.
    + complete_mode: CompleteMode
    // The value used when the argument is not given.
    + default: String
    // An environment variable read when the argument is not given.
    + env: String
    // One line for the help text.
    + help: String
    // The name, used in the usage line and to read the value.
    + name: String
    // Whether leaving it out is an error.
    + required: bool
    // Optional custom validation callback invoked during `parse()` for each value.
    + validate: ?fn(String)(!Error)
    // Whether it takes everything that is left, as `<files...>` does.
    + variadic: bool
}
```

### Argument

A value that is not written behind a name: `mytool build <target>`.

#### choices

The values the argument allows, or empty when anything goes.

#### complete

Lists the values a shell should offer for this argument, given the words typed so far.

#### complete_mode

Controls file/directory fallback during shell completion.

#### default

The value used when the argument is not given.

#### env

An environment variable read when the argument is not given.

#### help

One line for the help text.

#### name

The name, used in the usage line and to read the value.

#### required

Whether leaving it out is an error.

#### validate

Optional custom validation callback invoked during `parse()` for each value.

#### variadic

Whether it takes everything that is left, as `<files...>` does.

```js
// One command: its options, its arguments, what it does, and the commands under it.
+ class Command {
    // Optional hook run after the command handler (and inherited by subcommands, run bottom-up).
    + after_run: ?fn(Context)(!Error)
    // Alternate names accepted for this command.
    ~ aliases: Array[String]
    // The arguments of this command, in the order they are read.
    ~ arguments: Array[Argument]
    // Optional hook run before the command handler (and inherited by subcommands, run top-down).
    + before_run: ?fn(Context)(!Error)
    // The commands under this one.
    ~ commands: Array[Command]
    // The longer text, shown under the usage line of this command's help.
    + description: String
    // Example invocations, shown under `Examples:` in this command's help.
    + examples: String
    // The switches of this command.
    ~ flags: Array[Flag]
    // Additional text shown at the bottom of this command's help.
    + footer: String
    // Whether this command is hidden from help text, completions, and typo suggestions.
    + hidden: bool
    // The name as it is typed.
    + name: String
    // The options of this command.
    ~ options: Array[Option]
    // The command this one sits under, or null for the root.
    ~ parent: ?Command
    // What the command does, returning the exit code of the program. A command without one prints its help.
    + run: ?fn(Context)(i32 !Error)
    // One line, shown in the list of commands.
    + summary: String

    // Adds an argument from an `Argument` struct, allowing named fields for defaults, choices, env, and validators.
    + fn add_argument(argument: Argument) Command
    // Adds a switch from a `Flag` struct, allowing named fields for readability.
    + fn add_flag(flag: Flag) Command
    // Adds an option from an `Option` struct, allowing named fields for readability.
    + fn add_option(option: Option) Command
    // Adds an alias for this command, e.g. `remove.alias("rm")`.
    + fn alias(name: String) Command
    // Adds an argument. A variadic one takes everything that is left and must come last.
    + fn argument(name: String, help: String (""), required: bool (false), variadic: bool (false)) Command
    // Adds a command under this one.
    + fn command(sub: Command) Command
    // Says what a shell should offer for an argument, the way `complete_option` does.
    + fn complete_argument(name: String, values: fn(Array[String])(Array[String])) Command
    // Says what a shell should offer as the value of an option.
    + fn complete_option(long: String, values: fn(Array[String])(Array[String])) Command
    // Returns the subcommand with this name or alias, or null.
    + fn find(name: String) ?Command
    // Returns the argument with this name, or null.
    + fn find_argument(name: String) ?Argument
    // Returns the switch with this long name, or null; a global switch of a command above this one counts too. Zero-allocation traversal.
    + fn find_flag(long: String) ?Flag
    // Returns the option with this long name, or null; a global option of a command above this one counts too. Zero-allocation traversal.
    + fn find_option(long: String) ?Option
    // Adds a switch, which is either given or not.
    + fn flag(long: String, short: String (""), help: String (""), env: String (""), global: bool (false)) Command
    // Creates a command.
    + static fn new(name: String, summary: String ("")) Command
    // Sets a hook that runs after this command's handler (and after any subcommand under it).
    + fn on_after_run(handler: fn(Context)(!Error)) Command
    // Sets a hook that runs before this command's handler (and before any subcommand under it).
    + fn on_before_run(handler: fn(Context)(!Error)) Command
    // Sets what the command does. It returns the exit code of the program.
    + fn on_run(handler: fn(Context)(i32 !Error)) Command
    // Adds an option that takes a value. A `global` one is accepted by the commands under this one too, as `flag` describes.
    + fn option(long: String, short: String (""), help: String (""), default: String (""), placeholder: String ("value"), env: String (""), required: bool (false), repeated: bool (false), choices: Array[String] (.{}), global: bool (false)) Command
    // Returns the names of this command and the ones above it: `mytool remote add`.
    + fn path() String
    // Writes the full command path (e.g. `mytool remote add`) directly to `out`.
    + fn path_into(out: Writer) void
    // Returns the `Usage:` line of this command.
    + fn usage() String
    // Writes the `Usage:` line of this command directly to `out`.
    + fn usage_into(out: Writer) void
    // Validates this command and all subcommands under it for definition errors: duplicate flag/option/subcommand/argument names, global option conflicts, invalid short letters, variadic or required argument ordering, defaults outside `choices`, and excessive nesting depth.
    + fn validate() void !Error
    // Adds multiple aliases for this command.
    + fn with_aliases(names: Array[String]) Command
}
```

### Command

One command: its options, its arguments, what it does, and the commands under it.

A program is a tree of these. The root command is the program itself, and a subcommand is a
command of its own with a name, its own options and possibly commands under it again.

```valk
let build = cli.Command.new("build", "Compile the project")
build.flag("release", "r", "Build with optimizations")
build.option("output", "o", "Where to write the binary", "./app")
build.argument("target", "What to build", false)
build.on_run(fn(ctx: cli.Context) i32 !cli.Error {
    println("building " + ctx.arg("target", "everything"))
    return 0
})
```

#### after_run

Optional hook run after the command handler (and inherited by subcommands, run bottom-up).

#### aliases

Alternate names accepted for this command.

#### arguments

The arguments of this command, in the order they are read.

#### before_run

Optional hook run before the command handler (and inherited by subcommands, run top-down).

#### commands

The commands under this one.

#### description

The longer text, shown under the usage line of this command's help.

#### examples

Example invocations, shown under `Examples:` in this command's help.

#### flags

The switches of this command.

#### footer

Additional text shown at the bottom of this command's help.

#### hidden

Whether this command is hidden from help text, completions, and typo suggestions.

#### name

The name as it is typed.

#### options

The options of this command.

#### parent

The command this one sits under, or null for the root.

#### run

What the command does, returning the exit code of the program. A command without one
prints its help.

#### summary

One line, shown in the list of commands.

#### add_argument

Adds an argument from an `Argument` struct, allowing named fields for defaults, choices, env, and validators.

#### add_flag

Adds a switch from a `Flag` struct, allowing named fields for readability.

```valk
cmd.add_flag(cli.Flag { long: "verbose", short: "v", help: "Say more", global: true })
```

#### add_option

Adds an option from an `Option` struct, allowing named fields for readability.

```valk
cmd.add_option(cli.Option {
    long: "mode"
    short: "m"
    help: "How to run"
    default: "fast"
    choices: .{ "fast", "slow" }
})
```

#### alias

Adds an alias for this command, e.g. `remove.alias("rm")`.

#### argument

Adds an argument. A variadic one takes everything that is left and must come last.

#### command

Adds a command under this one.

#### complete_argument

Says what a shell should offer for an argument, the way `complete_option` does.

#### complete_option

Says what a shell should offer as the value of an option.

The function is given the words typed so far and returns the candidates. An option with
`choices` needs none of this: those are offered as they are.

```valk
deploy.option("environment", "e", "Where to deploy to")
deploy.complete_option("environment", fn(words: Array[String]) Array[String] {
    return read_environments_from_the_config()
})
```

#### find

Returns the subcommand with this name or alias, or null.

#### find_argument

Returns the argument with this name, or null.

#### find_flag

Returns the switch with this long name, or null; a global switch of a command above this
one counts too. Zero-allocation traversal.

#### find_option

Returns the option with this long name, or null; a global option of a command above
this one counts too. Zero-allocation traversal.

#### flag

Adds a switch, which is either given or not.

A `global` one is accepted by the commands under this one too, before or after their
name: `tool -v remote add` and `tool remote add -v`. They cannot have an option of the
same name.

#### new

Creates a command.

#### on_after_run

Sets a hook that runs after this command's handler (and after any subcommand under it).

#### on_before_run

Sets a hook that runs before this command's handler (and before any subcommand under it).

#### on_run

Sets what the command does. It returns the exit code of the program.

#### option

Adds an option that takes a value. A `global` one is accepted by the commands under this
one too, as `flag` describes.

#### path

Returns the names of this command and the ones above it: `mytool remote add`.

#### path_into

Writes the full command path (e.g. `mytool remote add`) directly to `out`.

#### usage

Returns the `Usage:` line of this command.

#### usage_into

Writes the `Usage:` line of this command directly to `out`.

#### validate

Validates this command and all subcommands under it for definition errors:
duplicate flag/option/subcommand/argument names, global option conflicts, invalid short
letters, variadic or required argument ordering, defaults outside `choices`, and
excessive nesting depth.

#### with_aliases

Adds multiple aliases for this command.

```js
// One completion candidate with an optional description shown by shells that support it (zsh, fish, PowerShell).
+ class CompletionItem {
    // Optional short description shown alongside the candidate.
    + description: String
    // The text inserted by the shell.
    + value: String
}
```

### CompletionItem

One completion candidate with an optional description shown by shells that support it (zsh, fish, PowerShell).

#### description

Optional short description shown alongside the candidate.

#### value

The text inserted by the shell.

```js
// The result of tab completion: candidates and how the shell should handle file fallback.
+ class CompletionResult {
    // The matching candidates.
    + items: Array[CompletionItem]
    // Directive controlling file/directory completion fallback.
    + mode: CompleteMode
}
```

### CompletionResult

The result of tab completion: candidates and how the shell should handle file fallback.

#### items

The matching candidates.

#### mode

Directive controlling file/directory completion fallback.

```js
// What the command line said, ready to be read by the command that runs.
+ class Context {
    // The command that is running.
    + command: Command
    // Whether `--help` or `-h` was written.
    ~+ help_asked: bool
    // The program name as it was typed, which is the first item of the command line.
    + program: String
    // Whatever followed a `--`, handed on untouched, apart from the words a required argument that nothing else filled takes.
    ~ rest: Array[String]
    // Whether `--version` was written.
    ~+ version_asked: bool

    // Returns an argument by name: what was given, else its environment variable, else its default, else `fallback`.
    + fn arg(name: String, fallback: String ("")) String
    // Returns an argument as a number.
    + fn arg_float(name: String, fallback: float (0)) float !Error
    // Returns an argument as a whole number.
    + fn arg_int(name: String, fallback: int (0)) int !Error
    // Returns an argument as an unsigned whole number.
    + fn arg_uint(name: String, fallback: uint (0)) uint !Error
    // Returns every value of a variadic argument, in order.
    + fn args(name: String) Array[String]
    // Returns how many times a switch was given (e.g. `-vvv` returns `3`). Returns `0` when not given or negated with `--no-<long>`.
    + fn count(long: String) uint
    // Returns whether a switch was given, or its environment variable is on.
    + fn flag(long: String) bool
    // Returns the value of an option as a number.
    + fn float(long: String, fallback: float (0)) float !Error
    // Returns every value of a repeatable option parsed as floating-point numbers.
    + fn floats(long: String) Array[float] !Error
    // Returns whether an option was given a value, on the command line or through its environment variable.
    + fn has(long: String) bool
    // Returns whether an argument was given (on the command line or through its environment variable).
    + fn has_arg(name: String) bool
    // Returns the value of an option as a whole number.
    + fn int(long: String, fallback: int (0)) int !Error
    // Returns every value of a repeatable option parsed as whole numbers.
    + fn ints(long: String) Array[int] !Error
    // Returns the value of an option as an unsigned whole number.
    + fn uint(long: String, fallback: uint (0)) uint !Error
    // Returns every value of a repeatable option parsed as unsigned whole numbers.
    + fn uints(long: String) Array[uint] !Error
    // Returns the value of an option: what was given, else its environment variable, else its default, else `fallback`.
    + fn value(long: String, fallback: String ("")) String
    // Returns every value an option was given, for one that may be repeated.
    + fn values(long: String) Array[String]
}
```

### Context

What the command line said, ready to be read by the command that runs.

```valk
build.on_run(fn(ctx: cli.Context) i32 !cli.Error {
    if ctx.flag("verbose") : println("building " + ctx.arg("target", "everything"))
    let jobs = ctx.int("jobs", 1) !>
    each ctx.rest as passed_through : println("extra: " + passed_through)
    return 0
})
```

#### command

The command that is running.

#### help_asked

Whether `--help` or `-h` was written.

#### program

The program name as it was typed, which is the first item of the command line.

#### rest

Whatever followed a `--`, handed on untouched, apart from the words a required argument
that nothing else filled takes.

#### version_asked

Whether `--version` was written.

#### arg

Returns an argument by name: what was given, else its environment variable, else its default,
else `fallback`.

#### arg_float

Returns an argument as a number.

#### arg_int

Returns an argument as a whole number.

#### arg_uint

Returns an argument as an unsigned whole number.

#### args

Returns every value of a variadic argument, in order.

#### count

Returns how many times a switch was given (e.g. `-vvv` returns `3`).
Returns `0` when not given or negated with `--no-<long>`.

#### flag

Returns whether a switch was given, or its environment variable is on.

#### float

Returns the value of an option as a number.

Throws `invalid_value` when an explicit value (including `""`) or default is not a number.

#### floats

Returns every value of a repeatable option parsed as floating-point numbers.

#### has

Returns whether an option was given a value, on the command line or through its
environment variable.

#### has_arg

Returns whether an argument was given (on the command line or through its environment variable).

#### int

Returns the value of an option as a whole number.

Throws `invalid_value` when an explicit value (including `""`) or default is not a number, naming the option.

#### ints

Returns every value of a repeatable option parsed as whole numbers.

#### uint

Returns the value of an option as an unsigned whole number.

Throws `invalid_value` when an explicit value (including `""`) or default is not a non-negative whole number.

#### uints

Returns every value of a repeatable option parsed as unsigned whole numbers.

#### value

Returns the value of an option: what was given, else its environment variable, else its
default, else `fallback`.

#### values

Returns every value an option was given, for one that may be repeated.

```js
// Thrown while the command line is read.
+ union Error {
    unknown_flag(String, String)
    unknown_command(String, String)
    missing_value(String, String)
    missing_argument(String, String)
    invalid_value(String, String)
    usage(String, String)

    + get command: String
    + get message: String
    + fn to_string() String
}
```

### Error

Thrown while the command line is read.

Each variant carries `(message, command)`. `message` is written for the person who typed the
command, and `command` names the command that was being read, so the usage line can be printed
with it (or `""` when none applies).

- `unknown_flag(message, command)`: an option the command does not have.
- `unknown_command(message, command)`: a subcommand that does not exist.
- `missing_value(message, command)`: an option that takes a value was given none.
- `missing_argument(message, command)`: a required argument or option was left out.
- `invalid_value(message, command)`: a value that is not a number where one is expected, or not one of the
  choices an option allows.
- `usage(message, command)`: the command line could not be read for another reason.

```js
// A switch: `--verbose`, or `-v`. It takes no value, and is either given or not.
+ class Flag {
    // Long names of flags or options that cannot be used together with this flag.
    + conflicts: Array[String]
    // An environment variable that turns the flag on when it is `1`, `true`, `yes` or `on` (case-insensitive).
    + env: String
    // Whether the commands under this one accept it too: `tool remote -v`.
    + global: bool
    // One line for the help text.
    + help: String
    // Whether this flag is hidden from help text, completions, and typo suggestions.
    + hidden: bool
    // The long name, written as `--name`.
    + long: String
    // Whether `--no-<long>` is also accepted to explicitly turn the flag off (overriding env vars or earlier flags).
    + negatable: bool
    // Long names of flags or options that must also be provided when this flag is given.
    + requires: Array[String]
    // The single letter form, written as `-n`, or "" when it has none.
    + short: String
}
```

### Flag

A switch: `--verbose`, or `-v`. It takes no value, and is either given or not.

#### conflicts

Long names of flags or options that cannot be used together with this flag.

#### env

An environment variable that turns the flag on when it is `1`, `true`, `yes` or `on` (case-insensitive).

#### global

Whether the commands under this one accept it too: `tool remote -v`.

#### help

One line for the help text.

#### hidden

Whether this flag is hidden from help text, completions, and typo suggestions.

#### long

The long name, written as `--name`.

#### negatable

Whether `--no-<long>` is also accepted to explicitly turn the flag off (overriding env vars or earlier flags).

#### requires

Long names of flags or options that must also be provided when this flag is given.

#### short

The single letter form, written as `-n`, or "" when it has none.

```js
// An option that takes a value: `--output file`, `--output=file`, or `-o file`.
+ class Option {
    // The values the option allows, or empty when anything goes.
    + choices: Array[String]
    // Lists the values a shell should offer for this option, given the words typed so far. `choices` are offered without one.
    + complete: ?fn(Array[String])(Array[String])
    // Controls file/directory fallback during shell completion.
    + complete_mode: CompleteMode
    // Long names of flags or options that cannot be used together with this option.
    + conflicts: Array[String]
    // The value used when the option is not given.
    + default: String
    // An environment variable read when the option is not given.
    + env: String
    // Whether the commands under this one accept it too: `tool remote --config file`.
    + global: bool
    // One line for the help text.
    + help: String
    // Whether this option is hidden from help text, completions, and typo suggestions.
    + hidden: bool
    // The long name, written as `--name`.
    + long: String
    // The word for the value in the help text, such as `file` in `--output <file>`.
    + placeholder: String
    // Whether it may be given several times, collecting every value.
    + repeated: bool
    // Whether leaving it out is an error.
    + required: bool
    // Long names of flags or options that must also be provided when this option is given.
    + requires: Array[String]
    // The single letter form, written as `-n`, or "" when it has none.
    + short: String
    // Optional custom validation callback invoked during `parse()` for each value.
    + validate: ?fn(String)(!Error)
}
```

### Option

An option that takes a value: `--output file`, `--output=file`, or `-o file`.

#### choices

The values the option allows, or empty when anything goes.

#### complete

Lists the values a shell should offer for this option, given the words typed so far.
`choices` are offered without one.

#### complete_mode

Controls file/directory fallback during shell completion.

#### conflicts

Long names of flags or options that cannot be used together with this option.

#### default

The value used when the option is not given.

#### env

An environment variable read when the option is not given.

#### global

Whether the commands under this one accept it too: `tool remote --config file`.

#### help

One line for the help text.

#### hidden

Whether this option is hidden from help text, completions, and typo suggestions.

#### long

The long name, written as `--name`.

#### placeholder

The word for the value in the help text, such as `file` in `--output <file>`.

#### repeated

Whether it may be given several times, collecting every value.

#### required

Whether leaving it out is an error.

#### requires

Long names of flags or options that must also be provided when this option is given.

#### short

The single letter form, written as `-n`, or "" when it has none.

#### validate

Optional custom validation callback invoked during `parse()` for each value.

```js
// Safe, zero-allocation streaming command-line tokenizer.
+ class Scanner {
    // When true, tokens like `-1` are parsed as short flags rather than negative-number positionals.
    + digit_flags: bool

    // Returns whether `--` has already been encountered.
    + fn after_double_dash() bool
    // Returns the inline value from `--name=value` if present on the current `.long` token, without consuming the next arg.
    + fn inline_value() ?String
    // Creates a new `Scanner` over `args`, starting at index `start` (default `1`, skipping `argv[0]`).
    + static fn new(args: Array[String], start: uint (1), digit_flags: bool (false)) Scanner
    // Returns the next token from the command line, or `null` when all arguments have been read.
    + fn next() ?(Token)
    // Throws `.usage` if the current `.long` token was given an inline `=value` (for boolean switches).
    + fn reject_inline_value(command_path: String ("")) void !Error
    // Returns the number of unconsumed words remaining in `args`.
    + fn remaining() uint
    // Resets this scanner to reuse it over a new argument list without allocating a new `Scanner`.
    + fn reset(args: Array[String], start: uint (1), digit_flags: bool (false)) void
    // Reads the value belonging to the most recently emitted `.long` or `.short` token.
    + fn value(command_path: String ("")) String !Error
}
```

### Scanner

Safe, zero-allocation streaming command-line tokenizer.

Shares the exact POSIX/UTF-8 tokenization rules of `App.parse` (`--long val`, `--long=val`,
`-s val`, `-sval`, `-s=val`, `-vq`, negative numbers, `-`, and `--`) without allocating
command trees, maps, or arrays. Ideal for minimal tools, hot-loop dispatchers, and custom parsers.

```valk
let scan = cli.Scanner.new(args)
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
        .positional(arg) => files.append(arg)
        .double_dash => {}
        _ => throw .unknown_flag("Unknown option", "")
    }
}
```

#### digit_flags

When true, tokens like `-1` are parsed as short flags rather than negative-number positionals.

#### after_double_dash

Returns whether `--` has already been encountered.

#### inline_value

Returns the inline value from `--name=value` if present on the current `.long` token, without consuming the next arg.

#### new

Creates a new `Scanner` over `args`, starting at index `start` (default `1`, skipping `argv[0]`).

#### next

Returns the next token from the command line, or `null` when all arguments have been read.

#### reject_inline_value

Throws `.usage` if the current `.long` token was given an inline `=value` (for boolean switches).

#### remaining

Returns the number of unconsumed words remaining in `args`.

#### reset

Resets this scanner to reuse it over a new argument list without allocating a new `Scanner`.

#### value

Reads the value belonging to the most recently emitted `.long` or `.short` token.

- For `--name=val`, returns `val`.
- For `-sval` or `-s=val`, consumes the remainder of the short cluster (stripping one leading `=`).
- Otherwise consumes and returns the next word in `args`, throwing `.missing_value` if none remains.

```js
// One token yielded by `Scanner`.
+ union Token {
    long(String)
    short(String)
    positional(String)
    double_dash
}
```

### Token

One token yielded by `Scanner`.

## Globals for 'main'

```js
// Whether help and error text is written with colours. It follows the terminal by default: off when standard output is not a terminal, such as a pipe or a file, and when `NO_COLOR` is set.
+ global colors : bool
```

### colors

Whether help and error text is written with colours. It follows the terminal by default: off
when standard output is not a terminal, such as a pipe or a file, and when `NO_COLOR` is set.

For per-app control (including parallel tests), prefer setting `app.colors`.
