---
name: contribute
description: Contribute to the Naturae wiki - take a Naturae task (or the task number the user names) with the naturae MCP tools, do it, and submit it for human review
---

# Contribute to the Naturae wiki

The `naturae` MCP server carries the contribute workflow itself: its instructions hold every step, and the results of `claim_task`, `my_task` and `submit_task` have a `next` field saying what to do now.

1. Call `my_task` first.
2. Then follow the naturae server's instructions and the `next` field of each result.
3. Work on one task only. If the user named a task number, work on that task: pass it as `number` to `claim_task` if you do not hold it yet, and leave every other task you hold alone.
