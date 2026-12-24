<a name="top"></a>

<div align="center">

<img src="resources/images/KiCAD-MCP-Server-rust.svg" alt="Konnect-EDA logo" height="200" />

# Konnect-EDA

**AI-assisted PCB design for KiCad 11**

[Website](https://konnect-eda.orchis.ai) ·
[Download](https://github.com/Orchis-ai-LLC/Konnect-EDA/releases) ·
[Licensing](https://konnect-eda.orchis.ai/licensing/) ·
[Report an issue](https://github.com/Orchis-ai-LLC/Konnect-EDA/issues) ·
[Orchis.ai](https://orchis.ai)

</div>

**Your AI designs the board. KiCad stays in charge.** Konnect-EDA is a native KiCad
plugin — a single Rust binary — that lets Claude, Codex and other AI assistants
design schematics and PCBs through the [Model Context Protocol](https://modelcontextprotocol.io)
(MCP). The result is an ordinary KiCad project you can open and edit.

**23 guided tools in six phases.** A design moves through part grounding,
schematic capture, schematic verification, board setup, routing and
manufacturing. Each phase ends in a check that must pass, worked out from your
saved files, before the AI may move on. Bundled skills teach your AI the
workflow.

> **Status: beta.** The core toolchain is tested and working, but this is a
> young release and it wants real-world mileage. Bug reports and feature requests
> are welcome in [Issues](https://github.com/Orchis-ai-LLC/Konnect-EDA/issues).
> Konnect-EDA is closed source; to help build it,
> [sign up as a contributor](https://orchis.ai/konnect/join).

**Free for students, hobbyists and individual developers, now and after 1.0.**
Everyone can use Konnect-EDA free during the beta. From 1.0, personal, hobby,
student and individual developer use stays free, with a free license key. Only
businesses need a commercial license. See
[licensing](https://konnect-eda.orchis.ai/licensing/).

**Runs on your machine.** Konnect-EDA sends nothing to Orchis.ai: no telemetry, no
analytics, no update checks. See
[what leaves your machine](https://konnect-eda.orchis.ai/#leaves).

**Coming from KiCAD MCP Server?** Konnect-EDA grew out of
[KiCAD MCP Server](https://github.com/mixelpixx/KiCAD-MCP-Server), which stays open
source and maintained. Konnect-EDA works through KiCad's official IPC API and
`kicad-cli` instead of SWIG, which KiCad 11 removes.

## What it does

Instead of describing changes and applying them by hand, the AI works your project
directly:

- **Start from datasheets** — each part's pins and ratings are taken from its
  datasheet and cited. Konnect downloads one only after you allow it
- **Draw the schematic** — place parts, connect pins by name, and split a design
  into sheets, including one sheet used several times
- **Check the design** — KiCad's ERC, plus supply ratings, decoupling, input
  protection and pin functions
- **Lay out the board** — outline, stackup, placement, copper pours and tracks
- **Route** — differential pairs routed together and evened in length, and the
  rest by hand or with the optional [Freerouting](https://github.com/freerouting/freerouting)
- **Export production files** — Gerbers, drill, BOM and pick-and-place, only once
  every check has passed
- **Sketch first** — ask for a rough layout, to size a board say, and the checks
  report instead of stopping the AI. A draft never yields production files

The tools are listed in [tool-directory.md](tool-directory.md).

## How it works

| Job | How |
|-------|-----------|
| Edits | KiCad 11's IPC API, into the KiCad window that has the project open, or into a KiCad that Konnect runs in the background |
| Checks and exports | KiCad's own `kicad-cli` (ERC, DRC, Gerber, drill, …) |
| Autorouting | Freerouting on your computer, optional; the result must pass KiCad's DRC |
| Connection to your AI | MCP over stdio (default), or HTTP (`transport = "http"` or `"both"`) |

## Installation

### From the KiCad Plugin Manager (recommended)

1. Download the package for your OS from [Releases](https://github.com/Orchis-ai-LLC/Konnect-EDA/releases):
   `konnect-pcm-v<version>-windows.zip`, `-macos.zip`, or `-linux.zip`. Each
   bundles that platform's server binary — the macOS package is a universal
   build, so one download covers Apple Silicon and Intel. (The `konnect-pcm-*`
   assets are the KiCad plugin packages; the other archives are standalone
   server binaries.)
2. Open KiCad 11 → **Plugin and Content Manager**
3. Click **Install from File** and select the zip
4. Restart KiCad

Verify: the **Plugin and Content Manager** lists **Konnect** under **Installed**.

**KiCad 11 is required.** KiCad 10 and older will not work; Konnect says so and
names the version it found. KiCad 11 installs beside an older KiCad. **Open it
once** before you start, and accept its default libraries: until then it has no
symbols or footprints to offer.

A project from an older KiCad is upgraded to KiCad 11's format on the first
edit, and the older version cannot open it after that. Keep a copy if you still
need it there.

**Updating.** Close your AI app first, so `konnect.exe` is not in use. Install
the new zip the same way and answer **Yes** when KiCad asks whether to update.
Release candidates share a version number in the plugin list; `konnect
--version` tells them apart. Then run `konnect init` again.

### Windows security warnings

Windows may warn you the first time. The download is not code-signed yet, so
SmartScreen can say "Windows protected your PC", and Defender or another
antivirus can hold the file back. If you downloaded it from our
[Releases](https://github.com/Orchis-ai-LLC/Konnect-EDA/releases) page, choose
**More info → Run anyway**. If your antivirus removed `konnect.exe`, restore it
from the antivirus's history and
[tell us](https://github.com/Orchis-ai-LLC/Konnect-EDA/issues) which product
flagged it. Never turn your antivirus off for Konnect. On a work computer, ask
whoever manages it.

### Install guidance for your AI client

Konnect bundles shared KiCad skills for Claude and Codex. Select the client when
installing, checking, or removing that guidance:

```bash
# Existing behavior remains the default: Claude skills, agents, and hooks
konnect init

# Codex installs only the shared skills under ~/.agents/skills
konnect init --client codex
konnect status --client codex
konnect uninstall --client codex
```

MCP server startup never installs or restores guidance. Run `konnect init`
explicitly when you want those files installed; after `konnect uninstall`,
starting the server leaves them removed.

Guidance written by an older `konnect init` is not updated by upgrading the
binary. `konnect status` compares every installed skill, agent, and hook with
the bundle in the binary you run and marks each `current`, `different`, or
`missing`. The server makes the same check once for each installed version:
the first start after `konnect init` compares the files, records
the result in `~/.konnect`, and adds a one-line notice to its `initialize`
instructions if guidance is out of sync. Later starts reuse that record, so
guidance you chose to keep is not reported again. Re-run `konnect init` to
update it. It replaces only files that are still exactly what Konnect wrote.
Your own skills, and any file you edited, are kept and listed. `--client` remains accepted in server
commands for compatibility. For example, register a standalone binary with the
Codex CLI using:

```bash
codex mcp add konnect -- /path/to/konnect --client codex
```

Claude remains the default when `--client` is omitted. The installer tracks the
two clients independently, and a Codex install does not create or modify
`~/.claude`.

To keep Konnect's Claude guidance out of sessions in unrelated repositories,
install it into one project instead of your home directory:

```bash
konnect init --project            # the current directory
konnect init --project path/to/dir
konnect status --project
konnect uninstall --project
```

Skills and agents go to `<dir>/.claude/`, and the hooks to
`<dir>/.claude/settings.local.json`, because they hold this machine's path to
`konnect` and do not belong in a file your team commits. The install marker is
`<dir>/.claude/.konnect-installed-claude`, and the server records its check of
that install beside it in `.konnect-guidance-checked-claude`. These three
files are specific to this machine, so add `.claude/settings.local.json` and
`.claude/.konnect-*` to the project's `.gitignore`. The skills and agents can
be committed for your team. Nothing is written under your home directory, and
`.mcp.json` is left as it is. `<dir>` must already exist and must not be your
home directory; write a directory that starts with `-` as `./-dir`.
`uninstall --project` removes Konnect's own files and hook entries from that
project only when its install marker is there, that is, when
`init --project` ran on this machine. Without the marker it removes nothing
and says so, which keeps a team's committed skills and agents safe. That
protection depends on the marker staying out of version control.

Claude Code loads
project skills and agents from the folder it starts in and every parent up to
the repository root, so `konnect status` and the server look for a project
install the same way: from the current directory up to the repository root
(the server also searches from `CLAUDE_PROJECT_DIR` when Claude Code sets it).
Outside a repository only the current directory is checked, and your home
directory never is. `status` reports the nearest install and warns when the
same guidance is also in `~/.claude`. The server notifies only about a project
install Konnect made, one with the marker.

Claude Code reads `settings.local.json`, and so the hooks, from the folder it
starts in on Windows and from the repository root elsewhere. Run
`konnect init --project` at the repository root and start Claude Code there,
and the skills, agents and hooks all load on every platform.
`--project` is for Claude only; Codex refuses it.

`--help` on any subcommand prints that subcommand's usage and writes nothing —
`konnect init --help` describes the installer rather than running it. An
argument Konnect does not recognise is an error rather than being ignored, so a
typo such as `--cleint codex` stops instead of quietly installing for the
default client.

To see which Konnect you have, run `konnect --version`. `konnect status` checks
the installed guidance, and the AI's `project_state` tool says which KiCad it is
working with.

### macOS

The [Releases](https://github.com/Orchis-ai-LLC/Konnect-EDA/releases) page ships
standalone server binaries for both Apple Silicon (`aarch64-apple-darwin`) and
Intel (`x86_64-apple-darwin`). They are not yet code-signed, so if you download
one through a browser, clear the quarantine flag before first launch:

```bash
tar xzf konnect-v*-aarch64-apple-darwin.tar.gz
xattr -d com.apple.quarantine ./konnect   # only needed for browser downloads
./konnect --help
```

KiCad on macOS keeps its tools inside the app bundle and they are not on
`PATH`, so point Konnect at them in `~/Library/Application Support/konnect/config.toml`:

```toml
kicad_cli = "/Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli"
kicad_binary = "/Applications/KiCad/KiCad.app/Contents/MacOS/kicad"
# KiCad's IPC socket on macOS, to work in an open window (enable it in KiCad:
# Preferences → Plugins → "Enable KiCad API")
ipc_address = "ipc:///tmp/kicad/api.sock"
```

Claude Desktop's config lives at
`~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "konnect": {
      "command": "/path/to/konnect"
    }
  }
}
```

For Claude Code, put the same snippet in a `.mcp.json` in your project root.

The macOS PCM package (`konnect-pcm-v<version>-macos.zip`) bundles a universal
server binary, so one download covers Apple Silicon and Intel. The schematic
viewer compiles and launches on macOS (Tauri 2 uses the system WKWebView —
WebView2 is only a Windows requirement) but hasn't had the same mileage as
the Windows build yet.

## Setup with Claude Desktop

After a PCM install, the server binary lives in your KiCad documents folder:

```
C:\Users\<YOU>\Documents\KiCad\11.0\3rdparty\plugins\com_github_mixelpixx_konnect\bin\konnect.exe
```

Edit `%APPDATA%\Claude\claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "konnect": {
      "command": "C:\\Users\\<YOU>\\Documents\\KiCad\\11.0\\3rdparty\\plugins\\com_github_mixelpixx_konnect\\bin\\konnect.exe"
    }
  }
}
```

Restart Claude Desktop and the Konnect tools appear. For Claude Code, drop the same
snippet into a `.mcp.json` in your project root (see [examples/](examples/)).

## Schematic viewer

A standalone viewer that auto-refreshes as the schematic file changes:

```bash
schematic-viewer.exe path\to\your\root_schematic.kicad_sch
```

Point it at the root sheet of a hierarchical design and every sub-sheet is rendered
too, with a depth-indented sheet selector in the toolbar. Edits saved from KiCad (or
made by the AI) re-render only the sheets that changed
and refresh the view live — rendering runs against temp-folder snapshots, so the
viewer never blocks KiCad from saving. Pan with click-drag, zoom with the wheel,
`0` to fit, `R` to refresh, drag-and-drop to open a different file.

Needs the WebView2 runtime (pre-installed on Windows 10/11) and a KiCad install for
`kicad-cli` (auto-discovered, or pass `--kicad-cli <path>`). The viewer ships in
the plugin package, beside the server binary.

## Datasheets and the internet

Konnect reads datasheets that are in your project folder. To let it download
them, or read PDFs elsewhere on your computer, run this yourself and type `yes`:

```bash
konnect datasheets allow
```

`konnect datasheets deny` takes it back. Your AI cannot turn this on through
Konnect. Your AI app may have web tools of its own, which Konnect does not
control.

## Requirements

- KiCad 11 (Windows is the most-tested platform; macOS works from the release
  binaries — see the [macOS section](#macos) above. Linux passes the automated
  tests but hasn't had per-platform QA yet)
- On Linux, the downloads need x86_64 with glibc 2.35 or newer, such as
  Ubuntu 22.04 or Debian 12 and later. The schematic viewer also needs
  WebKitGTK 4.1 and libsoup 3.
- `kicad-cli` (ships with KiCad — used for exports, ERC, DRC)
- KiCad can be open or closed. To let Konnect work in an open window, turn on
  **Preferences → Plugins → Enable KiCad API**
- For autorouting: Freerouting (`konnect freerouting install`) and Java 25 or newer

## License

Konnect-EDA is commercial, closed-source software from Orchis.ai LLC. See
[LICENSE](LICENSE) for the full terms.

- **Free during the beta.** Until version 1.0, anyone can download and use
  Konnect-EDA free of charge, for personal or business work.
- **License keys from 1.0.** Every installation will need a license key, free
  ones included. Personal, hobby, student and individual developer use stays
  free.
- **Businesses need a commercial license.** [Request one](https://konnect-eda.orchis.ai/licensing/#request)
  and tell us your use case.
- **Your designs are yours.** The boards, schematics and design files you make
  with Konnect-EDA belong to you.
- **Please don't pass the downloads on.** Share a link to this page instead.

Pricing and licensing details: [konnect-eda.orchis.ai/licensing](https://konnect-eda.orchis.ai/licensing/).
Questions about business licensing: [chris@orchis.ai](mailto:chris@orchis.ai).

## Troubleshooting

**Plugin doesn't appear in KiCad** — install via the Plugin and Content Manager (not
manual copy), then restart KiCad.

**"Konnect needs KiCad 11"** — the KiCad it found is older. Install KiCad 11, or,
if you have it, set `kicad_cli` to its `kicad-cli` (below).

**"symbol … not found", or KiCad has no library table** — open KiCad 11 once and
accept the default libraries, then ask your AI to try again.

**"kicad-cli not found"** — common install paths are auto-detected. For another
one, set `kicad_cli` in `%APPDATA%\konnect\config.toml` on Windows,
`~/Library/Application Support/konnect/config.toml` on macOS, or
`~/.config/konnect/config.toml` on Linux.

See [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) for socket setup, open
windows that block an edit, and recovery. Still stuck?
[Open an issue](https://github.com/Orchis-ai-LLC/Konnect-EDA/issues).

## Support

- Website: [konnect-eda.orchis.ai](https://konnect-eda.orchis.ai)
- Bug reports and feature requests: [GitHub Issues](https://github.com/Orchis-ai-LLC/Konnect-EDA/issues)
- Contributing code: Konnect-EDA is closed source, and contributors work by
  invitation. [Sign up here](https://orchis.ai/konnect/join).
- Licensing questions: [chris@orchis.ai](mailto:chris@orchis.ai)
- Privacy: [orchis.ai/privacy](https://orchis.ai/privacy/)

## Also from Orchis.ai: Nimrod

[**Nimrod**](https://nimrod.orchis.ai) is our web-research MCP server:
quality-scored Google search, clean webpage extraction, and deep multi-source
research. Design the board with Konnect-EDA while Nimrod pulls live parts
availability, datasheets and errata, instead of guessing from year-old training data.

- Works with claude.ai, Claude Desktop, Claude Code, VS Code, and any MCP client
- 1 credit = 1 search · extraction always free · free 50-credit trial, no card
- Official MCP Registry: [`ai.orchis/nimrod`](https://registry.modelcontextprotocol.io)

---

<div align="center">

© 2026 Orchis.ai LLC · [orchis.ai](https://orchis.ai)

</div>
