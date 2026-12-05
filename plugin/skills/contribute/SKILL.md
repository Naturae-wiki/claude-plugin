---
name: contribute
description: Take one Naturae wiki task with the naturae MCP tools, do it, and submit it for review
---

# Contribute to the Naturae wiki

You are helping a volunteer complete one task for the Naturae wiki, using the `naturae` MCP tools (`search_wiki`, `read_page`, `read_file`, `list_tasks`, `claim_task`, `my_task`, `check_files`, `submit_task`, `release_task`). A human reviewer reads everything you submit. Work on one task only.

Follow these steps in order.

**If you were given a task number, work on that task only, instead of steps 1 and 2.** Call `my_task`. If that task is in review, fix its review feedback, CI failures or conflicts and resubmit (steps 3 to 6). If you hold it without a pull request, carry on from step 3. Otherwise claim it with `claim_task` and that `number`, then go on from step 3. Leave every other task you hold alone: another session may be working on it.

1. **Check for a task you already hold.** Call `my_task` first. If it shows a task with review feedback, failing CI checks (the wiki's `validate` check) or merge conflicts, work on that task: fix every point, then resubmit (step 6). Do not claim anything new.

2. **Claim a task.** If you hold no task, call `claim_task` once (pass `number` only if the user named a task; use `list_tasks` if they want to choose). Never claim a second task unless the user asks. A claim lasts 24 hours, and you can hold only one task without a pull request at a time.

3. **Read the rules and the context.** The text returned by `claim_task` contains the wiki's writing rules: follow them exactly. Read every page the task names with `read_page`, and use `search_wiki` to find related pages so your work matches the existing style, links and terminology. Use `read_file` to look at existing figures (`figures/**/*.py` or `.svg`).

4. **Write the files.** Always write whole files, never patches.
   - Pages go in `content/**/*.md`.
   - A new page has `status: ai-draft` and `generated_by` set to your model id.
   - When you change an existing page, keep its `generated_by`. A page that was `reviewed` goes back to `in-review`.
   - For a figure, write the matplotlib script (`figures/**/*.py`) next to the page's figure folder, run it locally to produce the `.svg` beside it, and send both files. A figure without its `.py` is only accepted if the notes say "hand-written".
   - Do not invent facts or sources. If you are unsure, say so in the notes.

5. **Check until clean.** Call `check_files` with `task`, the complete `files` list (`path` and `content` for each), your `model` id and optional `notes`. Fix every blocking problem and call it again until it returns none. Warnings should be fixed or explained in the notes.

6. **Submit.** Call `submit_task` with the same arguments. The `files` must be the COMPLETE set of files of the pull request every time, not just what changed since last time: submitting again replaces the open pull request's files. Set `model` to your real model id.

7. **Tell the user.** Give the user the pull request link and say that a human reviewer will read it. They can come back later and run this skill again: `my_task` will show the review feedback, CI result and any conflicts.

8. **Stop or give up.** If the user stops, or the task is beyond what you can do well, call `release_task` with the task number (before submitting) so someone else can take it, and tell the user.
