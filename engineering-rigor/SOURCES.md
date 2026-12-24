# Sources and change list

Upstream: <https://github.com/backnotprop/pstack> (MIT, © 2026 Lauren Tan), a standalone mirror of `cursor/plugins/pstack`.
Vendored commit: `240423f155871c2748a59cab0d15aa5b2914fbda`, dated 2026-12-23.
Upstream license text: [`LICENSE.upstream`](LICENSE.upstream).

## Files

| This folder | Upstream path | Changes |
|---|---|---|
| `SKILL.md` | new | Index: 24 principles as a table, the five skills, Hermes notes, what was deliberately left out. |
| `benchmark-checklist/SKILL.md` | `skills/benchmark-checklist/SKILL.md` | Dropped `disable-model-invocation` (Hermes ignores it, so it was only misleading). |
| `arena/SKILL.md` | `skills/arena/SKILL.md` | Same frontmatter drop; todo list, runner selection, fan-out, cross-judge and principle references rewritten for Hermes (`delegate_task`, no per-role model routing without `advanced-delegation`, parent-model panels stated as such). |
| `interrogate/SKILL.md` | `skills/interrogate/SKILL.md` | Same frontmatter drop; intent restated inline instead of via `in-your-own-words`, adversary spawn via `delegate_task`, arena reference made relative to this folder, judge pool line replaced. |
| `no-prose/SKILL.md` | `skills/no-prose/SKILL.md` | Same frontmatter drop; harness paths list made Hermes-specific, principle and eval-playbook references repointed inside this folder. |
| `unslop/SKILL.md` | `skills/unslop/SKILL.md` | Same frontmatter drop plus a "use when" clause in the description. |
| `eval-playbook.md` | `skills/poteto-mode/playbooks/eval.md` | Same frontmatter drop; transcript path no longer names Cursor, dispatcher model pin removed, candidate spawn note made model-route aware. |
| `LICENSE.upstream` | `LICENSE` | Copied verbatim so the MIT notice travels with the code. |

Rules 1-2 of `unslop` are absent upstream; its numbering is stable because other text cites it, so the gap is intentional.

## Deliberately not vendored

`poteto-mode`, `setup-pstack`, `make-bot-ui`, `ketchup`, `ketchup-video`, `create-verification-skill` (needs `references/feature-map-example` and a maintainer loop), and the other principle files (their rules are indexed in `SKILL.md` instead).

## Re-syncing

```bash
cd /path/to/pstack && git fetch --depth 1 origin main && git rev-parse HEAD
```

Then diff each vendored file against upstream, re-apply the edits above (frontmatter drop plus Hermes substitutions), and bump the commit and date in this file and in `SKILL.md`. The upstream repo is a mirror that tracks `cursor/plugins/pstack` and fails CI on a stale generated copy, so pin a commit rather than tracking `main`.