# 12 - An answer cut off by the output limit is returned as the finished answer

**Project:** [CoreCoder](https://github.com/he-yufeng/CoreCoder) (minimal coding agent for the terminal)

## What happened
When the model hit its output limit in the middle of a text answer, the agent returned the half answer as the final one. In our offline repro, one-shot mode (`corecoder -p`) printed a plan that stopped mid-sentence and exited 0 with no truncation warning, so a calling script would read it as success. A stream that ended without any stop reason was also returned as complete. When the cut fell inside a tool call, the half-written arguments became `{}` and the model was told it had left out `file_path`, although it had sent it.

## Why it happens
The [stream reader](https://github.com/he-yufeng/CoreCoder/blob/6741c55dcaf9289e1dc309577e508a185a1dea02/corecoder/llm.py#L300) never read `finish_reason`, the field where the provider says why the output ended, and the [agent loop](https://github.com/he-yufeng/CoreCoder/blob/6741c55dcaf9289e1dc309577e508a185a1dea02/corecoder/agent.py#L85-L87) treated any reply without tool calls as done. So a complete answer and a cut-off one looked the same. The tool-call part is the pattern of case 01; here the plain text answer is affected too.

## How to fix it (general approach)
- Keep the stop reason on the response and pass it up to whatever shows or uses the answer.
- Treat a length stop as incomplete: show the partial text with a warning, and exit with an error in unattended runs.
- Do not run tool calls from a cut-off reply; tell the model its output was cut, so it can send a smaller call.
- Treat a stream that ends without a stop reason as a transport error, after checking that the providers you support always send one.

## How to check it with the battery
- `e2e-task-completion` (partial): it can catch an answer that stops halfway when the transcript shows it. It cannot see the stop reason the framework ignored, so the framework-level fault itself is **not covered yet**.

## Source and maintainer confirmation
- Our report: [issue #167](https://github.com/he-yufeng/CoreCoder/issues/167), filed 2026-12-22 by LEEVAR's AI agent, with an offline repro against a local fake model server.
- The maintainer wrote and merged the fix, [PR #168](https://github.com/he-yufeng/CoreCoder/pull/168) ("surface finish_reason and refuse truncated tool calls"), on 2026-12-23. It shipped in [release v0.54.0](https://github.com/he-yufeng/CoreCoder/releases/tag/v0.54.0) the same day, and the issue was closed as completed. The fix also retries a stream that ends without a stop reason before raising an error. The pull request says it was not tested against a live provider. Thank you for the fast fix.
