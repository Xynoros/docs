<a id="xynolog-on-windows"></a>

# Xynoros on Windows

[Operator guide](../README.md) · [All guides](../../README.md)

A knowledge-base stack on Windows is Linux containers under
[Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/), started by the
[`xynoros` launcher](https://github.com/xynoros/cli/blob/main/README.md). The launcher runs in one of two places:

- **inside WSL2**, as the Linux build — the same binary a Linux machine runs;
- **on Windows itself**, as `xynoros.exe`.

Either way the knowledge base answers at `http://localhost:4000` on Windows: WSL2 forwards
`localhost` there.

## What you need

- Windows 10 or 11, 64-bit, with [WSL2](https://learn.microsoft.com/windows/wsl/install)
  (`wsl --install` from an administrator PowerShell).
- Docker Desktop on its WSL2 backend, running.
- `git`.
- An Anthropic API key for the [KB template](https://github.com/xynoros/kb-template)
  used below. After installing the launcher, configure the key as described in
  [step 2 of the Quick Start](../../QUICK-START.md#2-configure-settings).

## Inside WSL2

1. **Give the distribution Docker.** In Docker Desktop: *Settings → Resources → WSL integration*,
   and switch on the distribution you use. `docker version` then answers inside WSL.

2. **Install the launcher inside WSL.** With [Homebrew](https://brew.sh):

   ```bash
   brew install xynoros/xynoros/xynoros
   ```

   Or from the [GitHub Release](https://github.com/xynoros/cli/releases), with the
   [GitHub CLI](https://cli.github.com) — `amd64` here; `arm64` on an Arm machine:

   ```bash
   gh release download --repo Xynoros/cli --pattern 'xynoros_*_linux_amd64.tar.gz'
   tar -xzf xynoros_*_linux_amd64.tar.gz xynoros
   sudo install xynoros /usr/local/bin/xynoros
   ```

3. **Clone the KB template inside WSL's own filesystem** — under your WSL home, not under
   `/mnt/c`. Containers mount the clone, and a mount from the Windows drive is slow and does not
   keep Linux file modes.

   ```bash
   cd ~
   git clone https://github.com/xynoros/kb-template.git
   cd kb-template
   xynoros start --config anthropic
   xynoros useradd --email you@example.com
   ```

4. **Sign in** with `xynoros login`. It prints an address and a code; open the address in your
   Windows browser.

Everything else is as [Running knowledge bases on your computer](../LOCAL-XYNOLOG.md) describes it: `xynoros status`,
`xynoros logs`, `xynoros stop`. The launcher's own files are where Linux keeps them, inside WSL:
`~/.local/state/xynolog` and `~/.local/share/xynolog`.

## On Windows itself

1. **Install the launcher.** Download `xynoros_<version>_windows_amd64.zip` (or `_arm64`) from the
   [GitHub Release](https://github.com/xynoros/cli/releases), unzip it, and put
   `xynoros.exe` in a directory on your `PATH`. From PowerShell, with the GitHub CLI:

   ```powershell
   gh release download --repo Xynoros/cli --pattern 'xynoros_*_windows_amd64.zip'
   Expand-Archive xynoros_*_windows_amd64.zip -DestinationPath "$env:LOCALAPPDATA\Programs\xynoros"
   ```

   Then add `%LOCALAPPDATA%\Programs\xynoros` to your `PATH`. `xynoros version` answers from a new
   terminal.

2. **Clone the KB template with its bytes as committed.** A knowledge base's events and
   resources are addressed by their content, so Git must not rewrite their line endings:

   ```powershell
   git clone -c core.autocrlf=false https://github.com/xynoros/kb-template.git
   cd kb-template
   xynoros start --config anthropic
   xynoros useradd --email you@example.com
   ```

3. **Sign in** with `xynoros login`. It prints an address and a code, and opens the address in your
   web browser when you press Enter.

### Where the launcher keeps its files

| What | Where |
|---|---|
| The stack record, the registry of knowledge bases, sign-ins (`tokens.json`) | `%LOCALAPPDATA%\xynolog` |
| Each knowledge base's stores and kept secrets | `%LOCALAPPDATA%\xynolog\roots\<knowledge base>` |
| The launcher's log | `%LOCALAPPDATA%\xynolog\logs` |
| Configs staged for a running stack | `%TEMP%\xynolog-config.*` |

Each knowledge base's directory under `roots`, its kept secrets, `tokens.json` and each staging
directory carry an access list naming your account, the system and the administrators, and
inherit nothing from the directory above them.

`tokens.json` is the sign-in store every Xynos Logos SDK reads: a program built on the SDK and run by
the same Windows account uses the sign-in `xynoros login` made.

### What it needs on `PATH`

`docker`, `git`, and Windows' own `netstat` and `tasklist`, which is how the launcher names what
holds a port a stack needs. A knowledge base placed in a GitHub Codespace needs `gh` as well.
