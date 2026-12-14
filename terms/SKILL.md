---
name: terms
description: Give the user the vocabulary for what they're describing, then do the task.
disable-model-invocation: true
---

The user knows what they want but not the words for it. Before starting the task, teach them those words. Then do the task.

## Vocabulary first

Read enough of the codebase to know which terms apply here. Then write:

- **Their words, translated.** Take each loose phrase in the request and give the precise term, a one-line definition, and how it applies in this project. Example: "never spike" → *tail latency* or *p99*. Include only the terms the task depends on, usually 3 to 8.
- **The request, restated.** Rewrite the request in those terms as one short paragraph the user could paste next time. Keep their numbers and goals exactly as they gave them.
- **Gaps the words expose.** Point out anything the precise version makes ambiguous, conflicting or impossible to measure as stated. Examples: a percentile with no sampling window, a memory budget that doesn't say which kind of memory, two targets that work against each other. Say which reading you'll take.

Keep this section short. It's a glossary for this task, not a lecture.

## Then the task

Go straight into the work using the terms you defined. Don't wait for confirmation, unless a gap you found changes what you would build. In that case, ask that one question first.

Use the same terms all the way through, including in the final report, so the user sees them in use.
