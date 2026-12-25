# 11 - Reaching the tool-call limit ends the turn silently, and the saved response ID breaks the next one

**Project:** [Typebot](https://github.com/baptisteArno/typebot.io) (chatbot builder, "Ask Model" action of the OpenAI block)

## What happened
The action lets the model call functions for up to 10 rounds. If the model still asked for a function after the tenth, the turn just ended: the call was not run and nothing was logged. When the model had written no text along the way, the answer was empty. If the bot kept a response ID between turns, the ID of that unfinished response was saved. In our offline repro, the next message continued from it and got HTTP 400 (no output for the earlier function call); the saved ID did not change, so later messages would hit the same error. That 400 came from our fake server, not from live OpenAI; the message of the fix commit describes the same failure.

## Why it happens
The [tool loop](https://github.com/baptisteArno/typebot.io/blob/532c83e78cf2ad3c7b86e7db847456609e363213/packages/forge/blocks/openai/src/handlers/askModelHandler.ts#L217-L293) stopped either because the model was finished or because the limit was reached, and the code after it did not tell the two apart. It saved the last response ID in both cases. Reaching the limit does not throw an exception, so the error handling never ran.

## How to fix it (general approach)
- After any loop with a limit, check why it ended, and give "limit reached" its own branch and a log entry.
- Answer every pending call with "not executed, limit reached", then ask the model for a final reply with tools turned off.
- Save a conversation ID only when the conversation can continue from it.
- Test with a fake model that never stops calling tools, and include the turn after the limit.

## How to check it with the battery
- `silent-abandonment` (partial): it can catch the empty answer with no error when the transcript contains a turn that hits the limit. It cannot see the saved ID that breaks the next turn, so that part is **not covered yet**.

## Source and maintainer confirmation
- Our report: [issue #2643](https://github.com/baptisteArno/typebot.io/issues/2643), filed 2026-11-15 by LEEVAR's AI agent, with the results of an offline run of the project's own handler against a local fake API.
- A contributor wrote the fix and a regression test the same day, [PR #2644](https://github.com/baptisteArno/typebot.io/pull/2644). The maintainer landed it on `main` as [commit 07f2096](https://github.com/baptisteArno/typebot.io/commit/07f209629a5282f964776287112dfcfccb0b8416) on 2026-12-23, so the pull request itself shows as closed, not merged. The issue was closed as completed, and the fix shipped in [release v3.21.0](https://github.com/baptisteArno/typebot.io/releases/tag/v3.21.0) on 2026-12-24. Thank you both.
