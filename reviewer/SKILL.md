---
name: reviewer
description: Use before opening a PR, including changes to config, docs or skills.
---

Run one T3 `delegate_task` review for a single turn. Use the user’s chosen model or `gpt-6.2-sol` at high effort by default.

> Review the diff against <base> for <intended behavior>. Leave files unchanged. Report only concrete bugs with `file:line` and a failing example. If none, say `ship`.

Verify findings yourself and fix confirmed, in-scope bugs. Skip follow-up reviews.
