# OpenNöe for Claude Code and Codex

OpenNöe is project memory that several AI apps share. This plugin connects Claude Code and Codex to it and tells your
AI, at the start of each session, how to use it.

You need an OpenNöe account: <https://opennoe.com>

## Auto-recording is on by default

**With this plugin and after you sign in, your AI saves project records to your OpenNöe account without asking each
time:** decisions you accepted, results, progress, tasks and requirements. For new work that will clearly continue, it
also makes a project and tells you its name. After saving, it says in one line what it saved.

**To turn it off for a project**, tell your AI: “Turn off auto-recording for this project.” From then on it saves only
what you ask for. To go back, say “Turn on auto-recording for this project.” A project where you turned it off before
stays off.

To keep something out, say “Do not record this.”

To stop it for everything, remove this plugin (see [Remove](#remove)) or disconnect the app on the AI connections screen
of your OpenNöe space.

To let your AI read but not save, select **Choose projects** when you approve the sign-in, set each project to **Read**,
and leave **Also allow creating new projects** off. If you are already signed in, sign in again to choose this.

Your AI follows these instructions; they are not a lock. OpenNöe itself refuses to save when the connection is
read-only or disconnected.

## Install

### Claude Code

```
claude plugin marketplace add opennoe/opennoe-plugin
claude plugin install opennoe@opennoe
```

Start a new session, run `/mcp`, choose **OpenNoe**, then **Authenticate**, and sign in to OpenNöe in the browser.

### Codex

```
codex plugin marketplace add opennoe/opennoe-plugin
codex plugin add opennoe@opennoe
codex mcp login OpenNoe
```

Start Codex, open `/hooks` and trust the OpenNöe hook. Codex does not show the guidance before you trust it, and asks
again when the hook changes.

## What it adds

- **The OpenNöe connector** (`.mcp.json`): its address only, `https://mcp.opennoe.com/mcp`. The app keeps the sign-in
  itself; the plugin holds no key. Your AI reads and saves your project records through this connector.
- **Session-start guidance** (`hooks/hooks.json`): one `printf` command that shows your AI a fixed text. The command
  itself reads no file, makes no network call and saves nothing. The text is what tells your AI to save records through
  the connector.
- **Skills**: `resume` (pick up a project), `handoff` (record decisions, results and tasks, and hand off) and `doctor`
  (check the connection and fix sign-in, in Claude Code and Codex). In Claude Code: `/opennoe:resume`, `/opennoe:handoff`,
  `/opennoe:doctor`.

## Already connected?

If you added OpenNöe by hand, keep only one of the two. To remove your own entry:

```
claude mcp remove OpenNoe -s user
```

```
codex mcp remove OpenNoe
```

If you pasted the OpenNöe instructions from <https://opennoe.com/connect> into `~/.claude/CLAUDE.md` or
`~/.codex/AGENTS.md`, you can delete them there. They say the same as this plugin, and a project you turned off stays off.

## Update

Claude Code keeps the version you installed until you update it, unless you turned on auto-update for the `opennoe`
marketplace (off by default; `/plugin`, then **Marketplaces**). To update it yourself:

```
claude plugin marketplace update opennoe
claude plugin update opennoe@opennoe
```

Codex can change to a new version by itself: when you start a new session, it may already have the new version, without
a command from you. To check for one yourself:

```
codex plugin marketplace upgrade opennoe
```

Then start a new session. In Codex, open `/hooks` and trust the hook again if it changed.

## Remove

```
claude plugin uninstall opennoe@opennoe
claude plugin marketplace remove opennoe
```

```
codex plugin remove opennoe@opennoe
codex plugin marketplace remove opennoe
```

This removes the connector, the guidance and the skills. Your records stay in your OpenNöe account.

Other apps: <https://opennoe.com/connect>. Privacy policy: <https://opennoe.com/privacy>

## License

MIT. See LICENSE.
