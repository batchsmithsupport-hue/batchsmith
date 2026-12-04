# Batchsmith

Edit, check, run and debug Windows batch files (.bat and .cmd) in IntelliJ IDEA, PyCharm, WebStorm and other JetBrains IDEs.

Install it from [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/36485-batchsmith-batch--cmd). This page holds documentation and the issue list.

![Stopped at a breakpoint in a batch script, with the variables that changed marked](docs/1-debugger.png)

## Free and Pro

Everything for editing, checking and running scripts is free and stays free. Batchsmith Pro adds a step debugger and "Show what cmd.exe runs", with a free trial.

| | Free | Pro |
|---|---|---|
| Highlighting, completion, navigation, rename, Reformat Code | Yes | Yes |
| 17 checks, 11 of them with quick fixes | Yes | Yes |
| Run configurations | Yes | Yes |
| Step debugger: breakpoints, stepping, variables, `%1` to `%9`, ERRORLEVEL, call stack | | Yes |
| Show what cmd.exe runs: a line with `%VAR%`, `%~dp0` and `!VAR!` filled in | | Yes |

## What it checks

Each check was compared with the real behavior of cmd.exe on Windows 11. Warnings stay quiet on code that works: in a test set of 545 real scripts from Visual Studio, conda, npm and Java tools, 511 got no warning at all.

![Warnings in a script and the Problems view](docs/2-checks.png)

| Mistake | Example | Why it matters |
|---|---|---|
| Text cmd.exe reads in another code page | a UTF-8 file with `cd "C:\Café"` | cmd.exe looks for `C:\Caf├⌐` on a code page 437 PC |
| Script started without `call` | `npm install`, then `echo done` | The second line never runs |
| Code runs on into a subroutine | no `goto :eof` before `:sub` | The subroutine runs again without its arguments |
| Variable read too early in a block | `if 1==1 ( set V=new & echo %V% )` | cmd.exe replaces `%V%` before the block runs, so the old value is used |
| `%ERRORLEVEL%` in a block | `( pip install x`, then `if %ERRORLEVEL% neq 0 exit 1 )` | A failure is not noticed |
| Space before `=` | `set NAME = value` | Creates a variable named `NAME ` with a space |
| `else` on its own line | `)` then `else (` | cmd.exe runs `else` as a command |
| `)` in text inside a block | `echo done (ok)` | Ends the block early |
| `::` comment that breaks a block | `::` before `)` | Syntax error |
| Single `%` in a loop | `for %i in (1 2) do echo %i` | Works only when typed at the prompt |
| Indented command after `^` | `ver && ^` then `  dir` | The space becomes part of the command name |
| Missing label | `goto nowhere` | The script stops |
| Duplicate label | two `:retry` labels | `goto` searches down from the current line, so which one runs depends on where the jump is |
| Label nothing jumps to | `:old_step` with no `goto` or `call` | Usually left over from an edit |
| Unquoted variable in `if` | `if %NAME%==x` | Fails when the variable is empty or has spaces |
| `!VAR!` without delayed expansion | `echo !ERRORLEVEL!` without `setlocal EnableDelayedExpansion` | Prints the text `!ERRORLEVEL!` |
| LF line endings and byte order marks | files saved by other tools | cmd.exe can miss a label, or the first line fails |

![Alt+Enter on text that cmd.exe would read in another code page](docs/3-codepage.png)

## Show what cmd.exe runs

![A tar command shown with every variable filled in](docs/4-preview.png)

## Run

Run a script from the gutter, type answers for `set /p` and `pause` in the Run window, and click file paths in the output to open them.

![The Run window with clickable paths and the exit code](docs/5-run.png)

## Report a problem

[Open an issue](https://github.com/batchsmithsupport-hue/batchsmith/issues) with your IDE version, the smallest script that shows the problem, and what you expected. You can also write to batchsmith.support@gmail.com.

## Privacy

Batchsmith works offline. It collects no personal data, sends no statistics and makes no network connections of its own. A Pro licence is checked by the IDE's own JetBrains licensing.

## License

See [EULA.md](EULA.md).

## Batchsmith: PowerShell

A separate plugin for PowerShell scripts (.ps1, .psm1 and .psd1). Install it from [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/37075-batchsmith-powershell). Errors and completion come from the PowerShell installed on your computer, so correct code is never marked. It needs Windows PowerShell 5.1 or PowerShell 7.

- **Errors.** A red underline means PowerShell itself would refuse that code. Hover over it to read PowerShell's own message. Checking only parses the script; it does not run it.
- **Completion.** Ctrl+Space gives the same suggestions as Tab in the PowerShell console: commands, parameters, .NET members, variables and paths. It is off in projects you have not trusted, because, like Tab, it can run code that a script defines for its parameters.
- **Run.** Click the Run button next to the first line or press Ctrl+Shift+F10. Click a `script.ps1:12 char:5` location in an error to go to that line. Where Windows blocks all scripts, Run sets RemoteSigned for that one PowerShell process only.
- **5.1 or 7.** The status bar shows which PowerShell checks and runs your scripts. Click it to switch.
- **Text in other languages.** Windows PowerShell 5.1 misreads a UTF-8 file without a byte order mark. A line above the editor says so and adds the mark in one click.
- **Also:** live templates (`func`, `foreach`, `try` and others, then Tab), folding, Structure view (Alt+7) and Go to Declaration within a file.

To report a problem, [open an issue](https://github.com/batchsmithsupport-hue/batchsmith/issues) with "PowerShell" in the title, your IDE version, your PowerShell version (shown in the status bar) and the smallest script that shows the problem.

The PowerShell plugin works offline and collects no data. Its license is [EULA-PowerShell.md](EULA-PowerShell.md). PowerShell is a trademark of Microsoft Corporation; this plugin is not affiliated with or endorsed by Microsoft.
