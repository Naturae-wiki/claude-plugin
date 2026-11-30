# Naturae plugin for Claude Code

Lets your own Claude Code take one [Naturae](https://naturae.wiki) wiki task, do it, and submit it as a pull request that a human reviewer reads.

It connects Claude Code to the naturae.wiki MCP server (`https://naturae.wiki/mcp`) and adds a `contribute` skill that walks the AI through claiming a task, following the wiki's writing rules, checking its files and submitting.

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
