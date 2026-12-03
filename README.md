## Projects

Two MCP servers that put AI and human in the same visible
terminal.

<div align="center">
  <img src="https://github.com/user-attachments/assets/6ebec366-832f-484a-ae74-285bc754c437" alt="social-image" width="640" />
</div>

### [PowerShell.MCP](https://github.com/yotsuda/PowerShell.MCP)

A PowerShell module. `Install-Module PowerShell.MCP` exposes the
running pwsh session — and everything reachable from it (cmdlets,
PSGallery, .NET, CLI tools) — to MCP-compatible AI clients. You
can also `Import-Module` into an already-running elevated pwsh,
and AI controls that exact session.

### [SplashShell](https://github.com/yotsuda/SplashShell)

A standalone MCP server, built on a PTY foundation, that turns
any shell, REPL, or debugger into a shared-console surface. 20
adapters out of the box: bash / pwsh / zsh / cmd, 13 REPLs
(python, node, fsi, jshell, groovy, racket, sbcl, ccl, abcl, lua,
deno, sqlite3, babashka), and 3 debuggers (perldb / jdb / pdb). Switch
between them per-command within one MCP session. C# NativeAOT,
distributed via npm with Authenticode signing and SLSA provenance.

SplashShell trades PowerShell.MCP's depth in pwsh for breadth:
because the shell runs under a real PTY, AI can answer interactive
prompts (`Read-Host`, ssh passphrases, …), and it works with any
shell, REPL or debugger. PowerShell.MCP stays the choice for
attaching to an existing (elevated) pwsh and for driving remote
machines.

### Differences at a glance

|  | **PowerShell.MCP** | **SplashShell** |
|---|---|---|
| **Install** | `Install-Module PowerShell.MCP` | `npm i -g splashshell` |
| **Runtime** | PowerShell module | Standalone NativeAOT binary |
| **Operates** | pwsh only | 20 adapters (shells / REPLs / debuggers), per-command switchable |
| **Attach to an existing session** | Yes — `Import-Module` into any running pwsh, including elevated | No — SplashShell only operates on consoles it spawned |
| **Remote machines** | Up to four, side by side — TLS, one-time pairing code, works behind NAT | No |
| **Peek at a live console** | Not supported | `peek_console` tool lets either side watch what the other is doing in any active console |
| **Ctrl+C to interrupt commands** | `cancel` stops AI commands (pipeline stop + Ctrl+C); a call that ignores it, or a prompt, needs `close_console` | Both user and AI can Ctrl+C, and it interrupts any command regardless of who issued it |
| **Interactive prompt response** (`Read-Host`, `read -p`) | User only | User or AI |
| **File-operation tools** | PowerShell cmdlets (`Show-TextFiles`, `Add-LinesToFile`, …) | MCP tools (`read_file`, `edit_file`, `find_files`, …) — same problem space as Claude Code's built-ins |
| **Platforms** | Windows / Linux / macOS, validated | Windows x64 / Linux x64 / macOS arm64 via npm. Unit tests run on all three in CI; shells and REPLs are exercised mostly on Windows |
| **Signing** | Authenticode (Azure Key Vault), win-x64 binaries | Authenticode (Azure Key Vault) + npm SLSA provenance |

**Both projects' file tools** auto-detect file encoding (UTF-8 /
UTF-16 / Shift-JIS / EUC-JP / GBK / …) and preserve original line
endings (LF / CRLF / mixed). Where Claude Code's built-in file
tools default to UTF-8 / LF and may not preserve non-UTF-8
encodings or CRLF line endings, these detect and preserve the
original — Japanese / Chinese sources and CRLF Windows projects
survive AI edits intact.

### Shared philosophy

The AI is a *participant* in your terminal session, not a separate
agent running commands behind your back. Both keep a visible
window, both allow multiple parallel consoles, both keep ANSI
color where the tool emits it, both spill oversized command output
to a temp file. The differences above are about integration depth
and surface area, not about whether AI and human share the terminal.
