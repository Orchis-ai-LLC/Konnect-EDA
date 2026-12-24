# Troubleshooting

## Konnect says it needs KiCad 11

The KiCad it found is older, and the message names its version and folder.
Install KiCad 11 from [kicad.org](https://www.kicad.org/download/); it installs
beside the older one. If you already have it, Konnect is looking at the wrong
one: set `kicad_cli` in Konnect's settings to KiCad 11's `kicad-cli` (see
"kicad-cli not found" below), then restart your AI app.

## "symbol … not found", or KiCad has no library table

KiCad 11 sets up its symbol and footprint libraries the first time its window
opens. Open it once, accept the default libraries, close it, and ask your AI to
try again. You need not restart anything.

## Windows blocks or removes konnect.exe

Windows may warn you the first time. The download is not code-signed yet, so
SmartScreen can say "Windows protected your PC", and Defender or another
antivirus can hold the file back. If you downloaded it from our
[Releases](https://github.com/Orchis-ai-LLC/Konnect-EDA/releases) page, choose
**More info → Run anyway**. If your antivirus removed `konnect.exe`, restore it
from the antivirus's history and
[tell us](https://github.com/Orchis-ai-LLC/Konnect-EDA/issues) which product
flagged it. Never turn your antivirus off for Konnect. On a work computer, ask
whoever manages it.

## The AI cannot download a datasheet

Only you can allow it. Run `konnect datasheets allow` in a terminal and type
`yes`. `konnect datasheets status` shows the setting, and `konnect datasheets
deny` takes it back. Some sites refuse automated downloads: save the PDF into
your project folder instead.

## JLCPCB assembly cannot obtain native midpoint geometry

Open the exact requested `.kicad_pcb` in PCB Editor and enable KiCad IPC.
JLCPCB assembly export requires native per-pad bounding boxes; a saved file or
another open board is not a substitute. Stop editing during export. A missing
box or changing live snapshot refuses the attempt before output creation;
retry after correcting the reported cause. The tool does not save or modify
your board. Generic and fabrication-only exports retain file-based behavior.

If positions move after upgrading, review old anchor-compensation offsets in
your correction policy. Midpoints now precede user corrections, so old
workarounds can double-correct them. See [JLCPCB coordinates and evidence](https://github.com/Orchis-ai-LLC/Konnect-EDA/blob/main/docs/JLCPCB_CPL_CORRECTIONS.md).
Always inspect the fabricator's placement preview before ordering.

## IPC operation returned `ipc_outcome_unknown`

Stop automatic retries. Konnect sent a request but could not establish its
outcome, or a transaction's attempted rollback failed. The live board may
contain some or all of the requested changes; this is not proof that nothing
happened. The structured error reports `board_state: unknown` and
`retry_safe: false`.

Inspect the requested board in KiCad and reconcile what was actually applied
before repeating any mutation. Do not edit the saved file as a workaround:
it may be older than the live editor state. Keep the full diagnostic, including
any commit identifier, when reporting the failure. Bounded recovery is only
available for schematic-to-PCB sync when the original operation answers within
its additional recovery window. An unknown result does not establish that an
undo will reverse a pending, unpublished commit.

## Schematic sync returned `ipc_batch_recovered`

The apply was aborted after a late IPC reply, not published. Konnect confirmed
the known commit was dropped and compared a fresh serialized live snapshot
with the exact target's pre-apply snapshot. This reports `board_state: unchanged`,
`drop_confirmed: true`, and `retry_safe: false`. Review the live board and run a
fresh dry run before deciding whether to apply again; do not replay the old
apply automatically or edit the saved file as a workaround.

Sync allows up to 30 additional seconds after an ordinary 30-second receive
window. The remaining allowance is shared by rollback and verification, not
renewed at each step. Missing or late publish replies cannot be rolled back
automatically; failed verification still reports `ipc_outcome_unknown`.

Sync creates are sent in ordered groups of at most 32 footprints, with every
group and the updates inside one KiCad commit. A successful apply is one Undo
entry, not one entry per group. This bounds the item count, not the serialized
request bytes: it does not establish KiCad's listener size limit or eliminate
timeouts. A rejected or uncertain group stops the apply; Konnect never retries
it or publishes a partial group sequence automatically.

## Which Konnect binary is this client using?

Your AI client's MCP configuration names the path of the binary it starts. Run
that path with `--version` to see its version. After an update, restart the
client: it keeps the old process until then. The `kicad` part of the AI's
`project_state` answer says which KiCad the process reached.

## Installed guidance is out of date

`konnect init` writes skills, agents, and Claude hooks once. Upgrading Konnect
does not touch them, so an older install keeps advising the old tools. Run
`konnect status` (add `--client codex` for Codex) with the binary your MCP
client uses. Each file and hook is compared with that binary's bundle:

| Status | Meaning |
|--------|---------|
| `current` | Byte-identical to the bundle, or the exact hook command `init` writes |
| `different` | Present, but not identical: an older release's copy, or your own file or edit |
| `missing` | Not present |
| `unreadable` | Present but could not be read, or `settings.json` is not valid JSON or not the shape Claude expects |

A `different` hook carries a reason: `legacy_handler` is the pre-hook-JSON
`… skill <name>` form, which Claude ignores, and `other_executable` is a hook
that runs another Konnect binary, written exactly as `konnect init` writes it.

The serving process makes the same comparison for both clients once per
installed guidance version, meaning each install marker. The first start
for that marker scans, records the resulting state in
`~/.konnect/.guidance-checked-<client>`, and sets the MCP `initialize`
`instructions` to a one-line notice when either client is `out_of_sync`. Later
starts read the record instead of rescanning and give no notice. Running
`konnect init` starts a new check. Upgrading the binary alone does not.
`konnect status` always scans. Nothing rewrites guidance. Run `konnect init` to
update. It replaces an older release's copy, and keeps and lists your own files
and edits. To take Konnect's version of one, move yours aside and run it again.

A project install (`konnect init --project`) is checked the same way. The server looks from its working
directory, then from `CLAUDE_PROJECT_DIR`, up to the repository root, as
Claude Code does for project skills, and reports the nearest install. If
`status` shows the hooks `current` but they never fire, check where Claude Code
starts: it reads `settings.local.json` from the folder it starts in on Windows
and from the repository root elsewhere, so install at the repository root. Its
record is `<dir>/.claude/.konnect-guidance-checked-claude`, kept only when the
project has Konnect's marker. Use `konnect status --project` and
`konnect init --project` for it.

## Konnect does not work in the KiCad window I have open

Konnect edits the window that has your project open. If it uses a KiCad of its
own in the background instead, check these:

1. In that window, **Preferences → Plugins → Enable KiCad API** is ticked. KiCad
   shows a line such as `Listening on ipc://C:\Users\<you>\AppData\Local\Temp\kicad\api.sock`.
2. The project open there is the one you named to your AI.
3. The board or schematic editor is open, not only the project window.

Konnect looks for KiCad on every tool call, so you need not restart it. If your
KiCad listens at an unusual address, set it as `ipc_address` in Konnect's
settings. A saved address is used even when KiCad now
listens elsewhere, so delete one that is stale. For Flatpak KiCad, see
Install.

## PCB tools return "KiCad must be running with the requested board open"

The IPC tools talk to KiCAD's **running PCB editor**. Open your board file in
KiCAD first, and make sure the API is enabled (previous section).

That message, with `error.kind: "editor_unavailable"`, means the transport was
unreachable or KiCAD answered without serving a board (for example, only the
project manager is open). If KiCAD *is* running with
that board open and a tool still refuses, the error you get back is the tool's
own reason — "a polygon needs at least 3 points", "requested board … is not open
in KiCAD" — and it names what to change about the request.

## KiCad is running, but `ipc_failure` says it did not answer

`check_kicad_ui` and `open_project` report `ipc_failure` as
`{ "kind", "message" }` whenever they establish why KiCad did not answer their
Ping. It is `null` when no kind was established: the Ping succeeded with
`AS_OK`, or
`check_kicad_ui`'s own timeout expired first, which it reports as
`timed_out: true`. The kind comes from the error NNG returned, so it tells
apart cases that used to share one `false`, and each has a different fix:

| `kind` | What happened | What to do |
|---|---|---|
| `not_configured` | No address was configured or discovered. | See ["KiCAD IPC socket path not configured"](#kicad-ipc-socket-path-not-configured). |
| `no_listener` | Nothing is listening at the address. | Open an editor with the API enabled, and check the address against KiCad's "Listening on" line. |
| `access_denied` | The operating system refused this account access to the endpoint. Likely a different account or a restrictive ACL. | Run Konnect as the same operating-system user as KiCad; see below. |
| `handshake_failed` | A listener accepted the connection and did not complete NNG's handshake. | Another program holds KiCad's address ([#531](https://github.com/mixelpixx/Konnect/issues/531)). Close it, then restart KiCad so it can bind. |
| `transport_error` | Any other dial or send failure. | Read `message`. |
| `request_failed` | The request did not complete and may have reached the endpoint. A KiCad status in `message` (for example `AS_NOT_READY` while an editor is still loading) proves it did; a receive timeout or a malformed reply does not. | With a KiCad status: wait for the editor to finish loading, then retry. Without one: treat the endpoint as unproven and check what holds the address. |

`handshake_failed` takes NNG's fixed 10-second negotiation limit to appear.
That is longer than `check_kicad_ui`'s default 5-second budget, which then
reports `timed_out` instead, so pass `timeout_seconds` above 10 to see it.

### `access_denied` from a sandboxed AI client

Some AI clients run tool commands in a sandbox under a separate
operating-system account. On Windows, Codex does
([#300](https://github.com/mixelpixx/Konnect/issues/300),
[#532](https://github.com/mixelpixx/Konnect/issues/532)). The refusal itself
proves only that the operating system denied this account. The likely cause in
that setup: KiCad's endpoint was created by the desktop user, and a Windows
named pipe created without an explicit security descriptor gives full control
only to its creator and read access to everyone else, while a request needs
both read and write. A Konnect started inside the sandbox is then refused,
however its address is configured. A restrictive ACL on the pipe produces the
same kind.

The known workaround: run Konnect outside the sandbox, as the same user as
KiCad, over HTTP:

```toml
# konnect.toml in the directory Konnect is started from
transport = "http"
http_address = "127.0.0.1:3000"
ipc_address = "ipc://C:/Users/<you>/AppData/Local/Temp/kicad/api.sock"
```

Start `konnect` from a normal terminal and point the client at
`http://127.0.0.1:3000/mcp`; `http://127.0.0.1:3000/health` answers `ok` while
the server is up. Keep the address on `127.0.0.1`: the HTTP transport has no
authentication. KiCad needs no change.

## Tools answer from the file while KiCad is open

Tools that read the board IPC-first report `"source": "ipc"` or `"file"`, and a
`file` answer means the live board was never consulted — unsaved changes are
missing from it. Those tools go through one shared IPC helper, and it logs a
`WARN` on stderr each time the transport could not be reached, naming the
address it tried; check that against the address KiCad reports as "Listening
on".

The warning covers that helper, which is every tool that falls back to a file.
It is not a global "IPC failed" log: the health tools (`check_kicad_ui`,
`launch_kicad_ui`) and `get_project_info` dial KiCad directly and report the
outcome in their own response — `ipc_responsive`, `connected` — rather than
falling back to anything, so read those fields instead of looking for a
warning. `check_kicad_ui` and `open_project` also say why in `ipc_failure`
(previous section). A KiCad that *answered and refused* is not warned about anywhere; that
is a tool error, and it says so.

## "layer 'X' has no KiCAD board layer this build can represent"

The footprint or request names a layer this build cannot map, so the request was
refused before anything was sent. Nothing on the board changed.

This refusal exists because the alternative is worse. KiCAD 10.0.5 does not
validate the layer field on an incoming item, so an unrepresentable value used
to reach it and **terminate the process**, discarding any unsaved board
([#237](https://github.com/mixelpixx/Konnect/issues/237)). Konnect now stops at
its own boundary instead.

Every layer a KiCAD 10 footprint can legally draw on is supported, including
`Dwgs.User`, `Cmts.User`, `Eco1/2.User`, `F/B.Adhes`, `Margin`, `Rescue`,
`In1.Cu`–`In30.Cu` and `User.1`–`User.45`. If you hit this on stock library
content, that is a bug worth reporting with the footprint name — the message
names the layer and the item.

**If you are on v0.6.0 or earlier**, placing
`Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal` or
`Connector:BJB_Pico_46.110.1001_Receptacle_Horizontal` can kill KiCAD outright.
Update to v0.6.1 or later.

## `unsafe_file_fallback` after KiCad disappears

Konnect remembers each board it positively observes open through IPC during the
current server process. If IPC later becomes unreachable, a board-file mutation
for that same board fails with `error.kind: "unsafe_file_fallback"` instead of
editing the saved file. KiCad may have crashed or been force-quit with unsaved
state, so the saved `.kicad_pcb` is not known to be authoritative. The error
confirms that Konnect left it unchanged
([#240](https://github.com/mixelpixx/Konnect/issues/240)).

KiCad running with no PCB editor open is *not* this state: nothing was ever
identified, so a `board_source` read answers from the saved file and says
`no_pcb_editor_at_endpoint`. The refusal below is only for a board this server
did observe live.

Read-only tools that take a `board_source` selector report the same kind for the
same reason, and nothing was going to be written: under the default
`board_source: "auto"` they refuse rather than present a possibly stale file as
the board's current state. The recovery below applies, and inspecting the
snapshot deliberately — `board_source: "saved"`, which answers and states its
freshness limitation — is also available there.

Recover deliberately:

1. Reopen or recover the board in KiCad.
2. Reconcile any recovered/unsaved work and save the authoritative board.
3. Continue through live IPC.

If KiCad was intentionally closed cleanly and closed-board mode is desired,
first confirm that the saved file is authoritative, then restart Konnect to
begin a new server session. Repeating the tool call does not clear the safety
memory, and an agent must not restart Konnect or edit `.kicad_pcb` directly to
bypass the refusal.

This memory is intentionally process-local. It cannot detect a KiCad crash that
happened before the current Konnect process started. File-fallback success
therefore carries a warning describing that cold-start limitation.

## `invalid_configuration` from a config tool

`load_user_config`, `get_effective_config` or a save refuses with
`error.kind: "invalid_configuration"` when a Konnect preferences file exists
but cannot be used. `error.path` names the file and `error.reason` starts with
`malformed_json:` (invalid JSON, or a root that is not an object — often a
truncated write or a hand edit) or `unreadable:` (permissions, a directory at
that path, invalid UTF-8).

Konnect used to answer with its defaults here, and the next save then replaced
the file with them. It now refuses and writes nothing, so your settings are
still in the file. Open it, fix the JSON (or move it aside to start again from
the defaults), and retry. The user file is `%APPDATA%\konnect\config.json` on
Windows, `~/Library/Application Support/konnect/config.json` on macOS and
`~/.konnect/config.json` elsewhere; a project's is
`<project_dir>/.konnect/project.json`.

A save that ends in `mutation_outcome_uncertain` could not prove what is on
disk. Read the file before retrying; do not assume nothing was written.

## An older schematic-to-PCB sync left extra unnamed pads

Konnect versions v0.4.0 through v0.6.1 could rewrite each drawing shape inside
a footprint as an anonymous pad while `update_pcb_from_schematic` reassigned
pad nets ([#244](https://github.com/mixelpixx/Konnect/issues/244)). Current
versions prevent and detect that corruption, but prevention does not repair a
board already saved by an affected release.

Open the affected board in KiCAD, load `pcb_components`, and call
`repair_corrupted_footprints` with the board path. Its default dry run scans
for #244's exact signature: an anonymous pad with no net and an empty layer set,
paired one-for-one with a drawing shape missing from the registered footprint
library. It refuses ambiguous pad layouts or an unavailable library rather
than guessing. Optionally pass `references` to restrict the scan.

Review `candidates`, then call the tool again with `dry_run: false` and the
exact returned `plan_revision` as `expected_plan_revision`. All candidates are
repaired in one KiCAD undo commit. Only the missing drawing shapes are added,
drawn as the library draws them. Placement, footprint identity, symbol path and
every pad, drawing and text the footprint still has go back unchanged. A live
read-back verifies that the phantom pads are gone and the expected drawing
shapes returned. Save the
board and run DRC afterward. Ctrl-Z reverses the complete repair if its visual
result is not what you expect.

## "kicad-cli not found"

Common install paths are found on their own, including through the Windows
registry. For another one, set `kicad_cli` in Konnect's settings file:

- Windows: `%APPDATA%\konnect\config.toml`
- macOS: `~/Library/Application Support/konnect/config.toml`
- Linux: `~/.config/konnect/config.toml`

A `konnect.toml` or `settings.json` in the folder Konnect starts from, or a
`settings.json` beside the binary, is read first. **Only the first file found is
loaded; later ones are not merged in.** A file under any other name is read only
when passed with `--config`.

## A schematic write is blocked by a KiCad editor lock

Konnect refuses to change a `.kicad_sch` file while the sibling
`~<name>.kicad_sch.lck` exists. Close the schematic editor normally and retry.
Read-only schematic tools remain available while the lock exists.

KiCad's lock stores only a username and hostname, not a process identifier or
document-instance token. Konnect therefore cannot distinguish a live lock from
one left by a crash without risking unsaved editor state. It treats valid,
foreign-host, empty, and malformed locks alike and never removes one
automatically. If KiCad crashed, first confirm that no schematic editor owns the
file; reopening and closing the project cleanly is the preferred way to resolve
the lock. Remove a confirmed stale lock manually only as a last resort.

## Transaction recovery is blocked by divergent content

Multi-file schematic changes persist a `.konnect-transaction-<id>.json`
write-ahead journal in the project before changing any target. On restart,
Konnect safely completes files that still match either the recorded before
image or intended replacement. It never overwrites a file changed by KiCad or
another process after the journal was written.

Inspect active journals without printing their contents:

```text
konnect transaction status <project-dir>
```

Each target is reported as `pending`, `applied`, or `divergent`. Retry safe
recovery with:

```text
konnect transaction recover <project-dir>
```

If a target is divergent, first inspect the schematic in KiCad and preserve
the version you want. To unblock future transactions without changing any
schematic file, explicitly abandon the journal:

```text
konnect transaction abandon <project-dir> <transaction-id> --force
```

Abandonment renames the journal to
`.konnect-transaction-<id>.abandoned.json`; it does not restore, replace, or
delete a target. The abandoned file is retained as recovery evidence and is
ignored by future transactions. Delete it only after you have made any backup
you need.

Active and abandoned journals contain complete before/after images of every
affected schematic. Treat them as sensitive, do not attach them to bug reports
without reviewing their contents, and do not commit them. Both forms are
ignored by the repository `.gitignore`.

Cooperative document locks are stored outside the project under the platform
local-data directory. Set `KONNECT_STATE_DIR` to an absolute directory to
override that location. A relative override is rejected rather than falling
back to project-local sidecars.

## The AI cannot see a tool

Each phase of a design lists only its own tools, and moving to the next phase
changes the list. If your client does not follow the change, restart it.
Konnect gives a client that is known not to follow changes the whole list from
the start, and refuses a tool from another phase with `phase_gate`, naming the
phase it belongs to.

## Plugin doesn't appear in KiCAD

Install via **Plugin and Content Manager → Install from File** with the
`konnect-pcm-*.zip` release asset (not the bare binary archives), then restart
KiCAD.

## A board no longer opens after `set_active_layer`

Konnect v0.12.0 could write an unsupported `(active_layer "...")` entry into a
board's `(setup ...)` block. KiCad 10.0.6 cannot parse that token because the
active layer belongs to the editor session, not the `.kicad_pcb` document.

Close the board in KiCad, make a backup copy, remove only the injected
`(active_layer "...")` line from the board file, and reopen the board. Do not
remove the surrounding `(setup ...)` block. Konnect versions containing the
fix for #610 refuse `set_active_layer` with `unsupported_capability` and leave
the file byte-identical until stable KiCad IPC exposes a native operation with
readback.
