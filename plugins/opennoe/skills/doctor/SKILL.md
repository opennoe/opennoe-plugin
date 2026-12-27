---
name: doctor
description: Check whether OpenNöe project memory is connected and signed in in this Claude Code or Codex session, and walk the user through fixing it. Use when the OpenNöe tools are missing, a call fails with a sign-in or permission error, or the user asks whether OpenNöe is connected.
---

# Check the OpenNöe connection

This skill makes no network call of its own; it uses the connector's tools when they are there.

1. **Are the tools there?** If tools such as `get_connection_info` and `get_project_context` from the OpenNoe
   server are available, call `get_connection_info` and report what it says: the name of this connection, how many
   projects it can read and write, and whether it may create or delete projects. It does not say who is signed in or
   when the sign-in ends. Then you are done.
2. **No tools, or a sign-in error.** The connector is added but not signed in, or its sign-in ran out. Tell the
   user to run `/mcp` in Claude Code, choose **OpenNoe**, then **Authenticate**, and sign in to OpenNöe in the
   browser that opens. On a remote machine (SSH), Claude Code shows a sign-in address: open it in a local browser,
   then paste the address the browser ends on back into Claude Code.
   In Codex, the user signs in with `codex mcp login OpenNoe` in a terminal. If the session-start guidance is missing
   there, they open `/hooks` in Codex and trust the OpenNöe hook.
3. **Still nothing.** Suggest the user check from a terminal:
   - Claude Code: `claude mcp list` should list OpenNoe. If it is missing, the plugin is not enabled: run `/plugin`
     and enable opennoe, then restart Claude Code.
   - Codex: `codex mcp list` should list OpenNoe. If it is missing, the plugin is not installed: run
     `codex plugin add opennoe@opennoe`, then restart Codex.
   - If OpenNoe is listed twice (once from this plugin and once added by hand), keep one: remove the hand-added
     one with `claude mcp remove OpenNoe -s user` or `codex mcp remove OpenNoe`.
4. **A permission error on one project** means this connection was approved for other projects only, or may only read
   this one, or the project does not exist or was deleted; the error does not say which. `find_projects` lists
   the projects this connection can read (archived ones with `include_archived`). If the project is not listed, first
   ask the user to check in OpenNöe that it still exists and that its name or id is right. If it exists, the user signs
   in again as in step 2 (`/mcp` in Claude Code, `codex mcp login OpenNoe` in Codex) and, when approving, chooses the
   project and its access: **Read**, or **Read and write** to save.

Never ask the user to paste a key or token into the conversation.
