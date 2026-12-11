# claude-code-scout-agent

A free, read-only "scout" subagent for Claude Code, plus a job brief template with a "Done when:" line. Copy them into your own project and edit them.

Not affiliated with or endorsed by Anthropic. Claude Code is a separate product with its own paid plan.

## What's here

```
.claude/agents/scout.md      a read-only finder subagent
templates/brief-template.md  a brief to hand any worker a job
```

## Install

1. Copy `.claude/agents/scout.md` into the `.claude/agents/` folder of your project (make the folder if it is missing).
2. Start Claude Code in that project. Ask something like "use the scout agent to find where the config is loaded".

On a Mac, press Command + Shift + Period in Finder to see the hidden `.claude` folder.

## Why it is built this way

- **No edit tools.** The tools line lists only Read, Grep and Glob, so the scout cannot change files even if asked to.
- **The cheapest model.** Finding a file does not need a strong model, so it runs on Haiku with low effort. Change the `model:` line if you want.
- **"Say where you looked."** When it finds nothing it must list where it searched, so you can tell "not found" from "did not search".
- **Answers as path, line, quote.** You can check every answer by opening the line.

## The brief template

Each job gets a goal, the files to read, what the worker may and may not touch, and a line that starts with `Done when:`. That line names a check you can run or see. Without it, the worker decides for itself when it is finished.

## Check the frontmatter yourself

The fields used (`name`, `description`, `model`, `effort`, `tools`) are the ones listed in the Claude Code docs for subagents: https://code.claude.com/docs/en/sub-agents. Fields can change, so compare with that page before you rely on them.

## More

These two files come from a larger paid set (a CLAUDE.md template, three more subagents and two skills, $9): https://payhip.com/b/0CxtB. That set is my own product, and Claude (AI) wrote most of both it and this repo. You do not need it to use what is here.

## License

MIT, see `LICENSE`.
