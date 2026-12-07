# Install Outlook MCP for a Copilot CLI user

Use this guide as the AI assistant installing the **local server** for the
current user. The plugin supplies the skill and server source, but does not
install Python dependencies or register an MCP server automatically. Do not
copy somebody else's `mcp-config.json`, Outlook profile, signatures, or mail.

1. Confirm this is **Windows** with **classic Outlook** installed and an
   Outlook profile signed in as the intended user. New Outlook for Windows
   does not expose the COM interface this server requires. Confirm Python
   3.12 or newer is available with `py -3.12 --version` (or use an existing
   Python 3.12+ executable). Locate this installed plugin's `server` directory
   next to this guide. If the plugin is not installed yet, obtain access to
   the marketplace, run `copilot plugin marketplace add
   <authorized-owner>/<marketplace-repo>`, then `copilot plugin install
   shared-skill-outlook-mcp@nuvoton-copilot-marketplace`. Do not assume a
   particular user's disk path or repository checkout.
2. In PowerShell, with `$serverDir` set to the absolute path of this plugin's
   `server` folder, install in a **per-user virtual environment**:

   ```powershell
   $venv = Join-Path $env:LOCALAPPDATA 'outlook-mcp\venv'
   py -3.12 -m venv $venv
   & (Join-Path $venv 'Scripts\python.exe') -m pip install $serverDir
   & (Join-Path $venv 'Scripts\python.exe') -c "import win32com.client, pywinauto, mcp, outlook_mcp"
   ```

   On subsequent plugin updates, reinstall from the updated `$serverDir`.
   Do not copy the plugin's bundled tests, caches, or repository paths into
   the user's MCP configuration.
3. Check `copilot mcp list` for an existing `outlook` entry. If one already
   exists, inspect its source/configuration before changing it; do not create
   a duplicate or overwrite another user's settings. For a new installation,
   register the venv executable in the **current user's** MCP config:

   ```powershell
   $exe = Join-Path $venv 'Scripts\outlook-mcp.exe'
   copilot mcp add outlook --env OUTLOOK_ALLOW_WRITE=0 --env OUTLOOK_ALLOW_SEND=0 -- $exe
   ```

   The command writes to the user's `~\.copilot\mcp-config.json`. Never put
   mailbox settings or tokens in a tracked workspace file. The server uses
   the local Outlook session; it does **not** require an Entra app, tenant ID,
   or password. `OUTLOOK_ALLOW_WRITE=0` keeps sends, read-state changes and
   attachment saves disabled; `OUTLOOK_ALLOW_SEND=0` also prevents sending if
   other writes are later enabled. Drafting and saving unsent meeting invites
   are still possible.
4. In Copilot CLI, run `/mcp reload` and check `/mcp list`; then call
   `outlook.health()` through the MCP tool and confirm it connects to the
   intended Outlook profile. Health may start classic Outlook if it is closed.
   Do not read mail bodies, change messages, or send test mail as an install
   check. Ask the user before enabling any write or send permission. If the
   server fails, use `server\README.md` troubleshooting and verify classic
   Outlook, Python/venv imports, and the executable path before retrying.

This package is Windows/classic-Outlook only. Each person installs it under
their own account and sees only mail synced to their own Outlook profile.
Free-slot searches default to a Sunday-Thursday workweek; pass `workdays`
explicitly for other schedules. Adding Teams links to meetings requires the
Teams add-in and an English-language "Teams Meeting" button in classic Outlook.
