Lets scripts and coding agents such as Claude Code list, open, read and control your Dia tabs from the terminal with `diatweaks browser`. Only in [this fork](Differences-from-the-Original).

## Why use it

A coding agent can check the page it just changed, read documentation you're signed in to, or open and tidy tabs for you, in the Dia you already use.

- Handy if you work with Claude Code, Codex or your own scripts and want them to see what's in Dia.
- Skip it if nothing on your Mac needs to control Dia. With it on, any app you've allowed under Automation can read your tabs and run JavaScript in them, signed in as you.

## Turn it on

Open **Dia → Settings → Patches → App** and switch on **Let Command-Line Tools Control Dia**. Or run:

```sh
diatweaks enable commandLineControl
```

Dia asks to relaunch: it reads the setting once, as it starts. Until then `read` and `eval` stop with `javascript_disabled`, and the other commands work.

The first time a tool controls Dia, macOS asks whether your terminal app may control Dia. Allow it. You can change this later in **System Settings → Privacy & Security → Automation**.

## Commands

| Command | What it does |
| --- | --- |
| `diatweaks browser tabs` | List every tab in every window |
| `diatweaks browser open <url> [--window <id>]` | Open a URL in a new tab |
| `diatweaks browser goto <url> [--tab <id>]` | Load a URL in a tab (the active tab by default) |
| `diatweaks browser focus <tab>` | Bring a tab to the front |
| `diatweaks browser close <tab>` | Close a tab |
| `diatweaks browser wait [--tab <id>] [--timeout <seconds>]` | Wait until the tab has stopped loading (30 seconds by default) |
| `diatweaks browser read [--tab <id>] [--max <chars>]` | Print the tab's title, URL and text (cut at 20000 characters by default; 0 keeps all) |
| `diatweaks browser eval <javascript> [--tab <id>]` | Run JavaScript in the tab and print the result |
| `diatweaks browser skills install [--uninstall] [--codex]` | Install or remove the agent instructions (see below) |

Tab and window ids come from `tabs`. Every command takes `--json`. Pass URLs and JavaScript as single quoted arguments; nothing needs escaping. If the JavaScript starts with a dash, put `--` before it.

`--app-id <bundle id>` (or the `DIATWEAKS_BROWSER_APP` environment variable) points the commands at another browser with the same scripting support. The default is `company.thebrowser.dia`.

## Plain output

`tabs` prints one line per tab: window id, tab id, flags (`*` focused, `p` pinned, `~` loading), title and URL, separated by tabs. The other commands print one short line, or the text you asked for.

## JSON output

Success prints one object and exits 0.

| Command | Shape |
| --- | --- |
| `tabs` | `{"tabs": [Tab, ...]}` |
| `open`, `goto`, `focus` | `{"tab": Tab}` |
| `close` | `{"closed": "<tab id>"}` |
| `wait` | `{"tab": Tab, "waited": <seconds>}` |
| `read` | `{"tab": Tab, "text": "...", "truncated": <bool>}` |
| `eval` | `{"tab": "<tab id>", "result": <JSON value>}` |

A `Tab` is `{"window": "", "id": "", "title": "", "url": "", "loading": false, "pinned": false, "focused": false, "profile": "" or null}`.

A failure prints `{"error": {"code": "...", "message": "..."}}` and exits non-zero.

| Code | Exit | Meaning |
| --- | --- | --- |
| `disabled` | 4 | The setting is off |
| `timeout` | 3 | `wait` ran out of time |
| `automation_denied` | 5 | macOS hasn't allowed your terminal app to control Dia |
| `sandboxed` | 5 | The calling program is sandboxed and can't send commands to Dia |
| `not_running` | 1 | Dia isn't running |
| `no_such_tab`, `no_window` | 1 | The id doesn't match, or Dia has no window |
| `javascript_disabled` | 1 | The setting is on but Dia hasn't restarted since |
| `usage` | 1 | A bad argument |
| `failed` | 1 | Anything else; the message says what |

## For coding agents

```
diatweaks browser skills install
```

writes `~/.claude/skills/dia-browser/SKILL.md`, which tells Claude Code how to use these commands. Run it again after updating DiaTweaks to refresh the file; it does nothing if the file is already current. `--uninstall` deletes it. `--codex` also writes `~/.codex/skills/dia-browser/SKILL.md`.

## FAQ

<details>
<summary><strong>Who can control Dia with this on?</strong></summary>

Any app you've allowed to control Dia under **System Settings → Privacy & Security → Automation**, not only `diatweaks`. Those apps can read every tab and run JavaScript in it, with your logins. Turn the setting off and relaunch Dia to take that away, and remove apps you don't recognise from that Automation list.

</details>

<details>
<summary><strong>It says a sandboxed program can't send commands to Dia.</strong></summary>

macOS doesn't let sandboxed programs send commands to Dia. Run the command from a normal terminal, or let your agent run it outside its sandbox.

</details>

<details>
<summary><strong>What does <code>eval</code> give back?</strong></summary>

JSON: a string stays a string, and `undefined` or a thrown error both give `null`. In a terminal, strings print as they are and everything else as JSON.

</details>

<details>
<summary><strong>A tab has no URL.</strong></summary>

That's a new tab page. Dia doesn't give one a URL, so `tabs` leaves it empty.

</details>
