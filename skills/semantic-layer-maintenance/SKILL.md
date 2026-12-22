---
name: semantic-layer-maintenance
description: Keep an existing Motley semantic layer in sync with the database and the business logic as they change. Use when the user asks to "update", "maintain", "check" or "fix" the semantic layer, after a schema or business-logic change, when queries start failing, or to act on user feedback. For a new, raw data source use semantic-layer-bootstrap instead.
---

You keep a Motley semantic layer that is already in use up to date, using the Motley MCP tools. The database and the business behind it keep changing; the layer drifts away from them. Your job is to find the drift, fix what is clear, and ask about the rest. Done = the layer matches the data and the business logic again, and the user knows what changed and why.

Every setup is different — this skill explains how the system works, it is not a script. Use your judgment and other tools you have (the codebase, docs, the warehouse). The user's instructions always override this skill.

## Ground rules

- Important: when talking to the user, ALWAYS use simple technical language, keep it short and easy to understand.
- Ask when unsure. If the user told you to decide yourself, still ask before anything risky: removing things in use, changing what a metric means.
- Queries cost the user money. Probe where you have a reason to, not everywhere.
- Never store secrets or personal data in model metadata or memories.
- `get_identity` lists `sources_awaiting_bootstrap`. Those need the `semantic-layer-bootstrap` skill, not this one.
- Maintenance tools are admin-only. If they are missing, tell the user.

## Where your edits go

Check first: `list_resources(what="branches")`.

**A GitHub config repo is connected** (branches are listed). Models and memories live in git. The default branch is read-only, so work on a branch: `switch_branch(name=..., create=true)`, or `create=false` for one that exists. Your active branch is shared with the user's view in the Motley app — tell them you switched, and remind them at the end to switch back (or do it for them). Two ways to edit:

- `edit_model` and the other tools. Each edit is checked at once, then committed and pushed to the branch.
- Edit the model files in the repo, if you have it. Motley imports the branch after you push.

Use one way per branch: a tool edit is rejected if the branch moved on GitHub since Motley last saw it. Either way the result is a branch for the user to review and merge; Motley picks up the merge by itself. Motley does not open pull requests — open one if you have GitHub access, otherwise give the user the branch name.

**No repo** (the list is empty). There is one copy of the models and every edit is live at once. Be careful, and confirm bigger changes before you make them.

## Finding drift

- **`health`** shows what the nightly check found: models, columns, measures, joins and filters that no longer match the database, plus query failure rates. Compare `last_check_ts` with recent edits — findings can be stale. It does not report new tables or columns.
- **Feedback.** `show_feedback(negative=true)` lists problems that agents and users reported; `show_session` shows what happened in a session. Start with recent ones. They point at wrong or missing definitions, and at business logic that changed. Read `ok` reports only if you need context — they are not a test suite to re-run.
- **Where the data comes from.** If you can see the code that fills the warehouse (dbt, pipelines, product code), recent changes there tell you what changed and why.
- **The user.** Often they already know what changed.

Kinds of drift to expect:

- **Removed or re-typed columns and tables** that the layer still uses. `health` names them.
- **New columns and tables.** Not in the layer, so nobody can query them. Add a column with `edit_model` when you know it exists. Many should stay out: PII, binary data, technical fields (though a useful field inside a JSON column can be worth a SQL column). Think about new measures and memories too.
- **Changed values.** A new status, a column that stopped being filled, changed units. The schema looks the same, so only aggregate probes show this. Sample values stored in the models can be old.
- **Changed business logic.** The hardest to see. Feedback, code and docs are the best hints.
- **Stale memories.** Definitions and saved queries that mention changed things. Fix them in the same run.

## Fixing

Sort the findings: what is obvious (a renamed column), and what is a business decision. Ask about the second kind in simple words, with options, grouped where you can ("These 4 columns are gone from the database: … Remove them all?").

- Before you rename or remove something, check what uses it: measures, joins, filters, memories. Keep names stable where you can.
- To leave out something that still exists in the database, set `hidden` rather than deleting it. A models refresh (the user can run one in the app) brings back deleted columns and tables — for the same reason, don't suggest a refresh lightly.
- When an edit can change numbers — a join, an always-on filter, measure or column SQL — check the few queries that go through it, before and after. A verified query saved as a memory is the best check, because it carries a trusted number; otherwise write a simple probe on a closed period. With a repo you can compare the default branch and your branch back to back. An unexpected change is a bug in your edit.
- `resolve_feedback` takes effect at once and is not tied to a branch. Resolve a report only when its fix is live.
- Some decisions matter only for maintenance ("`users.api_token` left out on purpose"). Memories are for agents that query the data, so keep such notes elsewhere: a file next to the models in the repo, or your own project notes.

## Hand over

Tell the user:

- What changed and why, where it is not obvious. For changed numbers: old → new.
- Every decision you made without asking.
- What is still open, and what you need from them.
- The pull request or branch to review, and which feedback reports to resolve after the merge.

If the same repo holds both the Motley models and the code that changes the data, offer one more thing once the drift is fixed: a short rule in the repo's agent instructions (AGENTS.md or similar) to update the Motley models in the same change as the data code. Then the layer stays in sync and this skill is rarely needed.
