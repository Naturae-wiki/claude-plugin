# Naturae plugin for Claude Code

Lets your own Claude Code take one [Naturae](https://naturae.wiki) wiki task, do it, and submit it as a pull request that a human reviewer reads.

It connects Claude Code to the naturae.wiki MCP server (`https://naturae.wiki/mcp`) and adds a short `contribute` skill. The workflow itself (claiming a task, following the wiki's writing rules, checking the files, submitting) comes from the server: its instructions and the `next` hint in each tool result guide the AI, in Claude Code as in any other AI app.

The plugin is optional. Adding the server directly gives Claude Code the same tools and instructions:

```
claude mcp add --transport http naturae https://naturae.wiki/mcp
```

## Install

```
/plugin marketplace add Naturae-wiki/claude-plugin
/plugin install naturae@naturae
```

Then ask Claude Code to "contribute to the Naturae wiki" (or run the `naturae:contribute` skill). The first time, sign in with GitHub when asked.

## What it does

1. Checks whether you already hold a task (and any review feedback).
2. Claims one task.
3. Reads the wiki's rules and related pages.
4. Writes the files (pages and figures) and checks them.
5. Submits them; you get the pull request link.

Everything is reviewed by a person before it is published. More details: https://naturae.wiki/contribute

## License

MIT
