Origo is Kōtuku's primary tool for executing Tiri scripts, and is located in the root folder of our distribution as `origo`.  On Linux and MacOS a `tiri` symlink to the same executable is also installed.

Run `origo` with `--help` to see the available options and confirm that the install worked correctly.  At the time of writing, this looks as follows:

```
Origo 2026.9.7

Origo launches Tiri scripts developed for Kotuku.

   origo [options] [script.ext] arg1 arg2=value ...

The following options are available:

 --procedure [n] The name of a procedure to execute.
 --time          Print the amount of time that it took to execute the script.
 --dialog        Display a file dialog for choosing a script manually.
 --backstage     Enables the backstage REST API (see Wiki).
 --statement     Instead of running a script file, executes a single statement or expression.
 --audio-device  Select the audio output device.
 --jit-options   Development options that control the behaviour of the compiler.
 --version       Prints the version, git branch and commit, and build type on separate lines.

Logging options; messages are printed to stderr:

 --log-api       Activates run-time log messages at API level.
 --log-info      Activates run-time log messages at INFO level.
 --log-error     Activates run-time log messages at ERROR level.
 --log-file      Write log output to the given file path.
```

The bare word `help` is accepted as an alternative to `--help`.  Unrecognised options that begin with `--` are ignored without complaint, so a typo in an option name will not stop your script from running.

## Framework Options

The options listed by `--help` are those belonging to Origo itself.  The Kōtuku core intercepts a further set of options before Origo sees them, and these are available to every Kōtuku program:

|Option|Description|
|-|-|
| `--log-none` | Suppress all log output. |
| `--log-warning` | Activate log messages at WARNING level.  `--log-warn` is accepted as an alias. |
| `--log-xapi` | Activate extended API log messages. |
| `--log-debug` | Activate debug-level log messages. |
| `--log-trace` | Activate the most detailed log messages.  `--log-all` is an alias. |
| `--log-threads` | Include thread identification in log output; useful when debugging concurrency issues. |
| `--log-memory` | Report memory allocations and expose private memory blocks. |
| `--log-file [path]` | Write log output to a file.  The log level is raised to API level if it is currently lower.  `--log-file=path` is also accepted. |
| `--set-volume [name=path]` | Define or override a volume, e.g. `--set-volume packages=/path/to/staged/packages`.  Repeat the option to set multiple volumes. |
| `--gfx-driver=[name]` | Select the display driver.  Use `headless` for automated testing and CI. |
| `--home=[name]` | Override the name of the user's home folder. |
| `--sync` | Flush log output synchronously; can help when log messages are being interleaved or lost. |
| `--no-crash-handler` | Disable Kōtuku's crash handler so that the host system produces a core dump instead. |
| `--no-console` | Windows only; suppress the automatic console window. |

Log levels are cumulative, so each option enables its own level and every level above it.  All log output is written to stderr, leaving stdout free for your script's own output.

Note that `--time` serves a dual purpose.  Origo prints the total execution time once the script completes, and the core additionally prefixes every log message with an elapsed timestamp, which is useful for identifying where time is being spent during a run.

## Script Parameters

Any arguments that follow the script path are passed through to the script rather than being interpreted by Origo.  Three forms are supported:

|Form|Result|Access|
|-|-|-|
| `name` | The parameter `name` is set to the string `"true"`. | `arg('name')` returns `'true'` |
| `name=value` | The parameter `name` is set to `value`. | `arg('name')` returns `'value'` |
| `name={ a b c }` | Expands to `name(0)=a`, `name(1)=b`, `name(2)=c`, with `name:size` set to the total count. | `arg('name(0)')`, `arg('name:size')` |

The braces of the array form must be separated by whitespace so that they are received as individual arguments.  Note that all parameters are delivered to the script as strings, so a numeric value must be converted with `tonumber()` before use.

```
origo myscript.tiri verbose output=results.txt files={ a.txt b.txt }
```

```tiri
if arg('verbose') then print('Verbose mode') end
local out   = arg('output', 'default.txt')  -- The second argument is a default value
local first = arg('files(0)')
local total = tonumber(arg('files:size'))
```

## JIT Options

The `--jit-options` parameter accepts a comma-separated list of development options that control the Tiri compiler's behaviour. These options are primarily useful for debugging scripts, diagnosing parser issues, and profiling performance.

**Usage:**
```
origo --jit-options trace-tokens,dump-bytecode script.tiri
```

Unknown option names are reported as warnings and otherwise ignored, so a typo will not prevent the script from running.

### General Options

|Option|Description|
|-|-|
| `diagnose` | Continues parsing after the first error to report all syntax issues, and enables deeper log tracing. |
| `dump-bytecode` | Prints a disassembly of bytecode instructions after parsing. |
| `profile` | Enables timers to profile JIT parsing and configures run-time profiling. |
| `off` | Disables the JIT compiler. |
| `trace-on-error` | Captures a stack traceback for every runtime error where it is first raised.  The traceback is reported once after the message when the error escapes uncaught, including in `Script.ErrorMessage`, and a caught error exposes it as the exception's `stackTrace` field.  It is not added to the error message, and a bare `raise` does not capture another. |

### Tips

|Option|Description|
|-|-|
| `top-tips` | Print important tips that relate to type safety and correctness issues only. |
| `tips` | Print tips that address performance and code quality issues. |
| `all-tips` | Print all tips and style suggestions (noisy). |

### Tracing

Tracing options produce log output at API level.  The log level is raised automatically whenever any trace option or `profile` is used, so `--log-api` does not need to be specified alongside them.

|Option|Description|
|-|-|
| `trace` | Enables all of the trace options listed below. |
| `trace-tokens` | Trace the emission of tokens. |
| `trace-expect` | Enable trace expectation messages during parsing. |
| `trace-boundary` | Enable log messages for AST boundary crossing. |
| `trace-types` | Trace type inference and type checking decisions. |
| `trace-cfg` | Trace ControlFlowGraph edge creation and patching. |
| `trace-operators` | Trace OperatorEmitter method calls and decisions. |
| `trace-registers` | Trace RegisterAllocator reservations and releases. |
| `trace-assignments` | Trace PreparedAssignment lifecycle and hazard handling. |
| `trace-value-category` | Trace ValueUse, ValueSlot and LValue operations. |

These options are applied globally to the process.  The equivalent settings can be applied to an individual script through the `JitOptions` field of the Tiri class.

### Examples

Example scripts are provided in the `examples` folder of this distribution.  We recommend starting with the widget example as follows, where `install-path` and `source-path` are replaced appropriately:

```
[install-path]/origo --log-error [source-path]/examples/widgets.tiri
```

> [!TIP]
> Try running a second time with `--log-api` to observe run-time log output while toying with the example.  Try a few of the other examples to get a feel for what you can achieve, and load them into a text editor to see how they were created.

## Auto Execution

If `origo` is run without a script path, `--statement` or `--dialog`, it falls back to a sequence of checks to determine what to run:

1. If a `package.zip` file is present in the same folder as the `origo` executable, it is mounted as a read-only filesystem named `package:` and `package:main.tiri` is executed.
2. Otherwise, if a `main.tiri` file is present in the current working directory, it is executed.
3. Otherwise, a file dialog is displayed so that a script can be chosen manually.
4. If the display driver is headless and no dialog can be shown, the help page is printed instead.

The first of these makes it possible for you to distribute your scripts as portable projects with minimal effort.  The `origo` executable should be renamed to the name of your project so that your end users will associate the executable with your application.
