# Backend PR Risk Triage

One sticky comment per pull request that tells the reviewer **how much attention this PR
deserves, and where to spend it**.

It exists because diff size answers that question badly in both directions. A 1,200-line
locale sync needs a skim. A two-line change that drops a preserved field, raises a limit or
adds a backfill can be the riskiest PR of the week — and reads as trivial in the file list.

It is **not** a reviewer. It never reports a bug, a style point, a suggestion or a question.
`backend-claude-code-review.yml` is the only thing on these repos that reports findings.

## The three axes

| axis | 🟢 | 🟡 | 🔴 |
|---|---|---|---|
| **Blast radius** — who is exposed on deploy | `internal` — nothing user-visible changes | `feature` — one endpoint or flow | `wide` — every request, boot config, authz, or a cross-service contract |
| **Reversibility** — what it takes to undo | `revert-clean` — revert and redeploy | `needs-a-step` — rebuild an index, set a variable, order against a client release, write back a logged previous value | `one-way` — destructive migration, a bulk write the code selects, sent push, deleted object |
| **Detectability** — how fast we find out | `immediate` — raises, or is obviously wrong | `delayed` — needs real traffic; visible in hours | `metrics-only` — a wrong result still looks plausible |

### Who chooses the rows

A bulk write means different things depending on who picks the rows it changes.

- **The code picks them**: a migration, a backfill, a rake task (also one a person starts by
  hand), a job or a callback. Deploying or running it changes data no one asked for row by
  row, so a bulk write there is `one-way` unless it stores the previous values.
- **An internal operator picks them**: an admin or CMS endpoint that writes the records the
  caller sends. Deploying it changes nothing, and a revert stops further writes. What
  matters is whether one wrong call can be undone. When the write logs the before state in
  the same transaction and an existing endpoint can write it back, it is `needs-a-step`.
  When the before state is not kept, or cannot be written back (purged files, a deleted id
  others reference, a sent push), it is `one-way`.

Before this rule, the CMS endpoints that CMS-R calls got all three values for the same
kind of change, depending on whether `update_all` appeared in the diff: a logged reorder
was `revert-clean` on one PR and `one-way` on the next (pic-collage-stickers#1777, #1807,
#1859). A dry run over 19 PRs, three runs each, matched a code-read expectation in 33 of
57 runs before and 54 of 57 after, and kept every migration, backfill, sent email and
purged-file delete at `one-way`.

A consequence: an operator write path is never `revert-clean`, because a wrong save is not
undone by a revert. Such PRs are Medium at least, never Low.

## The level

Computed in `post-risk.sh`, never by the model:

```
High    reversibility is one-way
        OR detectability is metrics-only and blast is feature/wide
        OR blast is wide and detectability is delayed
Low     revert-clean AND immediate AND blast is internal/feature
Medium  everything else
then    a low-confidence judgment is raised one level, never lowered
```

Risk is the **worst** axis, not the average. `chore(db): drop unused announcements table` is
17 lines with an `internal` blast radius, and it is High, because `drop_table` takes the rows
with it and the `down` block only restores an empty table.

## Shape

```
extract-signals.sh   facts    — production reach, buckets, fan-in, risky operations in ADDED lines
      ↓
   the model         judgment — three axis values, three reasons, three prose fields. Nothing else.
      ↓
   post-risk.sh      output   — the level, the rendered comment, one upserted sticky comment
```

The model never writes the comment and never picks the level. That is what makes the format
identical on every PR, and it means the level rule can be re-tuned without re-prompting
anything.

## When the author disagrees

The judgement is made from the diff, and the diff does not say "that consumer is not in
production yet" or "we agreed this format with the other team last week". So the author can
correct it: **reply with `/risk` and the reason.**

That re-runs the triage with the reply as *trusted* input — the team's rule is that the
author's judgement wins, because they hold context the code cannot show. The axes move, the
level is recomputed from them by the usual rule, and a `> [!NOTE]` block at the end of the
comment records what moved and why, with a link to the reply:

```
> [!NOTE]
> Adjusted after a `/risk` reply:
>
> Risk lowered from **high** to **medium**.
>
> **Blast radius** 🔴 `wide` → 🟢 `internal` — the author confirmed the TTM retraining
> pipeline is still under development, so no existing feature reads the export ([reply](…))
```

Three things make this work rather than become an argument:

- **The history accumulates in the one comment.** The conclusion and how it got there are
  both in the thing a reviewer already reads; nobody has to scroll the thread.
- **The replies are re-read on every later run.** Without that, the next push recomputes
  from the diff alone, silently re-raises the level, and the author has to argue again —
  the loop `backend-claude-code-review.yml` already had to be rewritten to escape.
- **The script decides what moved, the model only says why.** An adjustment the model
  claims but did not make is dropped, so the history stays true even when the judgement is
  wrong.

Only `/risk` comments from OWNER / MEMBER / COLLABORATOR count, and never from a bot —
our own comment advertises `/risk` in its footer, so without the bot filter it would feed
itself. A `/risk` with no reason changes nothing.

A comment counts only when one of its lines **starts** with `/risk`, like any slash
command. Quoting the bot's comment copies its footer ("Reply with `/risk` …"), and a bare
"contains `/risk`" rule re-ran the whole triage on that quote (pic-collage-stickers#1750,
pic-collage-server#4565). The rule is in `risk-command.jq`. The workflow's `gate` job and
`fetch-risk-replies.sh` both read it, so a comment cannot start a run and then be ignored
as a reply. The caller stubs still test `contains(body, '/risk')`: that only decides
whether the gate job starts.

## Properties worth keeping

- **Low renders two lines and no table.** Most PRs are Low. A three-row table on a
  locale-only PR is the noise the backend reviewer was rewritten to stop producing.
- **One comment, edited in place on every push.** Comment edits do not notify, so keeping
  the level current costs the author nothing.
- **No ratchet.** Unlike the iOS tier classifier, the level may fall when an author drops
  the migration. This is information, not a gate.
- **Same commit, same answer.** A run on the commit the comment was written for (a `/risk`
  reply, not a push) has no new code to judge. An axis may move there only with a credited
  `adjustments` entry. Any other move is undone by `post-risk.sh`, and with no credited
  entry at all the previous judgment stands, prose included. The comment's hidden state
  records the full sha and the rendered judgment for this. The model also reads the
  previous triage (`--emit-prior`) as its starting point. Without this rule,
  pic-collage-stickers#1750 went medium → high → medium on one commit, each time with a
  note saying the reply moved nothing.
- **Fail-open and silent.** A missing or malformed judgment posts nothing and leaves the
  previous comment in place. "Risk unknown" is not a thing this bot says. A stale level with
  an older sha in its footer is honest; an invented one is not.
- **A defect is never named, and never counts as evidence.** The judgment sometimes spots a
  real bug while reading. It says nothing about it, in any string, and does not let it move
  an axis — it rates the change the author intended. Findings belong to
  `backend-claude-code-review.yml`, where the author can reply to them, resolve them or
  decline them; a claim made in this comment can do none of those. Observed live on
  pic-collage-server#4426, where a run justified `detectability: immediate` with an
  undefined enum value it had noticed.
- **Operations are candidates, not verdicts.** `update_all` in a migration is a backfill;
  the same call in a test factory is nothing. The regex finds them; the model decides.
  They are only scanned in files that a production process actually loads — a
  `.rubocop_todo.yml` listing old migration filenames used to look like a destructive
  migration.

## Calling it

```yaml
jobs:
  risk-triage:
    if: github.event.pull_request.draft == false
    uses: cardinalblue/.github/.github/workflows/backend-pr-risk.yml@main
    secrets:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

Triggered on `opened`, `ready_for_review` and `synchronize`. Bot-authored PRs are included
on purpose: a human still merges them and needs the same routing.

A repo whose layout the shared bucket table gets wrong can add
`.github/pr-risk-path-rules.json` — a JSON array of `{"re","bucket","prod"}` objects checked
before the built-in rules. Malformed overlays are ignored with a warning, because the file
lives in the PR's own head commit.
