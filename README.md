# Batchsmith

Edit, check and run Windows batch files (.bat and .cmd) in JetBrains IDEs.

This page holds documentation and the issue list. The plugin itself is installed from JetBrains Marketplace.

## What it checks

| Mistake | Example | Why it matters |
|---|---|---|
| Variable read too early in a block | `if 1==1 ( set V=new & echo %V% )` | cmd.exe replaces `%V%` before the block runs, so the old value is used |
| `%ERRORLEVEL%` in a block | `( pip install x`, then `if %ERRORLEVEL% neq 0 exit 1 )` | A failure is not noticed |
| Space before `=` | `set NAME = value` | Creates a variable named `NAME ` with a space |
| `else` on its own line | `)` then `else (` | cmd.exe runs `else` as a command |
| `)` in text inside a block | `echo done (ok)` | Ends the block early |
| `::` comment before `)` | | Syntax error |
| Single `%` in a loop | `for %i in (1 2) do echo %i` | Works only when typed at the prompt |
| Indented command after `^` | `ver && ^` then `  dir` | The space becomes part of the command name |
| Missing label | `goto nowhere` | The script stops |
| LF line endings | | cmd.exe can miss a label, depending on its position |
| Byte order mark | | The first line fails |

## Report a problem

Please include your IDE version, the smallest script that shows the problem, and what you expected.

## Privacy

Batchsmith works offline. It collects no personal data, sends no statistics and makes no network connections.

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
