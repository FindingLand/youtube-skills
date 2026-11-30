# Claude Code for non-programmers: quick setup

From my YouTube Short "What Claude Code Does That Claude Can't".

Checked Nov 30, 2026. It took me several hours to get this right; these steps get you to a first useful result.

1. **Check your plan.** Claude Code needs Pro (20 dollars a month, or 17 a month paid yearly) or higher. It's not on Free. It shares the same usage limits as your chats. [Pricing](https://claude.com/pricing) · [Limits](https://support.claude.com/en/articles/11145838)
2. **Open it the easy way.** Install the Claude desktop app, sign in, click the **Code** tab. Nothing else to install. [Overview](https://code.claude.com/docs/en/overview)
3. **Pick one folder.** Make a folder just for this, like "My AI work", and choose it in the Code tab. Claude works inside that folder.
4. **Give it house rules.** Type `/init`. It writes a rules file (CLAUDE.md). Add your rules in plain words: "always ask before deleting", "write in simple English". It reads this every time it starts. [Memory](https://code.claude.com/docs/en/memory)
5. **Safety first.** Choose a mode where it asks before editing or running anything, then loosen it once you trust it. [Permission modes](https://code.claude.com/docs/en/permission-modes)
6. **First useful task.** Example: "Rename every PDF in this folder by its date and list them in a spreadsheet." Read its plan, approve, check the result. Wrong? Type `/rewind`. [Undo](https://code.claude.com/docs/en/checkpointing)
7. **When you're ready:** connect your tools ([MCP](https://code.claude.com/docs/en/mcp)), add automatic checks ([hooks](https://code.claude.com/docs/en/hooks)), run it on a schedule ([routines](https://code.claude.com/docs/en/routines)).

Paste into your own AI: "I'm not a programmer. Walk me through setting up Claude Code using these steps, one at a time, and wait for me after each one: [paste steps]"
