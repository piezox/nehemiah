# State of the art

What else exists that tries to do what Nehemiah does, what others do better, and what that means for this repo. Updated monthly by a scheduled review that opens a pull request; a human merges it.

**Last reviewed:** 2026-12-31 (covers 2026-09-28 to 2026-12-31)

Reading key: **[full]** primary text read in full (through a fetch tool that returns a paraphrase, so exact wording is unverified); **[summary]** secondary article read in full; **[abstract]** arXiv abstract only; **[snippet]** search snippet only. Do not cite a [snippet] item in a rule or the blog before checking it.

## Neighbours

| Project | What it does | Last activity | Relation to Nehemiah |
|---|---|---|---|
| [mrjf/encyclical](https://github.com/mrjf/encyclical) | MH review skill, 30-criterion rubric, 0–100 score | pushed 2026-05-30 | Complement: after-the-fact review. Linked from `cases/design-review.md` (#12). |
| [grinnellian/magnifica-humanitas-mcp](https://github.com/grinnellian/magnifica-humanitas-mcp) | Runtime paragraph lookup from vatican.va | pushed 2026-05-25 | Complement; relevant to #2. |
| [diegoluchetti/magnifica_humanitas](https://github.com/diegoluchetti/magnifica_humanitas) | Socratic "discernment" skill for Cursor, Claude Code, Codex; treats MH as law for agent conduct | created and last pushed 2026-05-25, 2 stars | Nearest competitor. Questions intent instead of hard stops. Ships the full encyclical PDF. [README read] |
| [dyne/magnifica-humanitas](https://github.com/dyne/magnifica-humanitas) | Reading atlas labelling quotation, paraphrase, interpretation, fiction | 2026-10 | Not steering. Its source-fidelity labels parallel `(ext.)`. [README read] |
| [eagnespuerto/ethical-skills-marketplace](https://github.com/eagnespuerto/ethical-skills-marketplace) | ACM Code of Ethics as skills, cites principle numbers | 2026 | Cites and versions, no evals, no always-on core. [landing page] |
| [OpenAI Model Spec](https://github.com/openai/model_spec) | Lab behaviour spec, CC0 | release 2026-10-29: five values, side effects, human agency | Public, no issue loop (issues disabled). [full] |
| [Claude's Constitution](https://github.com/anthropics/claude-constitution) | Lab behaviour spec, CC0, dated files + CHANGELOG | v2 2026-12-21 | Issues open; 21 outside issues/PRs, none answered, none cited in CHANGELOG as of 2026-12-31. [full] |

No other repo found (GitHub only, 2026-12-31) that cites its source rule by rule, changes rules through public issues tied to a changelog, and measures its effect with evals. No cross-tool values or policy file standard exists. Agent Skills moved to the Linux Foundation's Agentic AI Foundation on 2026-10-22 with no format change ([Anthropic](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)) [full].

## Source texts and law

- **Leo XIV, Message for the 60th World Day of Peace** ("Disarming Technology, Serving Peace", signed 2026-12-08, published 2026-12-15) ([vatican.va](https://www.vatican.va/content/leo-xiv/en/messages/peace/documents/20261208-messaggio-pace.html)) [full, paraphrase]. Confirms traceability and decision time, already in `cases/irreversible-actions.md` and `cases/defense-dual-use.md` under §§199–200. Adds what MH does not name: AI in nuclear command-and-control, militarisation of space, Holy See support for a ban on lethal autonomous weapons, self-regulation by firms called naïve. No paragraph numbers; proposed citation form `[§199, §200; WDP27 "<section heading>"]`.
- **UNIDIR faith-based perspectives brief** (Oct 2026, on a 2026-06-12 Geneva dialogue co-organised with the Holy See; cites MH §§99, 110, 199, 200): verified chain of responsibility for any AI application; time frames for high-stakes decisions ([PDF](https://unidir.org/wp-content/uploads/2026/10/UNIDIR_Faith-Based_Pespectives_AI_Security_Ethics.pdf)) [full, relevant sections].
- **Autonomous weapons:** CCW Seventh Review Conference (2026-11-16/21) gave the GGE a two-year mandate to "elaborate" an instrument, binding status undecided; US and Russia blocked a negotiating mandate ([Diplo](https://www.diplomacy.edu/updates/ccw-review-conference-autonomous-weapons-mandate/)) [full]. GGE rolling text (2026-06-05): setting target parameters does not take a system outside the definition [snippet].
- **EU AI Act:** Art. 50 transparency applies from 2026-08-02 and requires disclosing AI use, not steering [snippet]. Annex III high-risk duties (human oversight for employment, credit) postponed to 2027-12-02 by Regulation (EU) 2026/1744 [snippet]. Hard stop 1 runs ahead of EU law until then.
- **US companion-AI law:** California SB 1119 (most duties from 2027-07-01) and New York S 9051B (from 2027-06-01, minors) list observable behaviours: encouraging dependence, discouraging breaks or human help, flattery, sycophancy, human-posing, engagement over safety ([FPF](https://fpf.org/blog/back-in-the-chat-california-and-new-york-take-diverging-paths-in-second-wave-of-chatbot-regulations/)) [full, paraphrase; statutes not read].
- **Steering disclosure:** no law or standard found in any jurisdiction requires publishing system prompts or steering. The `CONTESTING.md` disclosure line is voluntary.

## Research that bears on the design

| Finding | Source | Bears on |
|---|---|---|
| 16% of 2,639 public hook scripts fail open; a confined fail-closed shim blocked 40/40 | [arXiv 2612.22175](https://arxiv.org/abs/2612.22175) [abstract] | #14 |
| Denials naming the permitted value caused 83 wrong executions vs 1 | [arXiv 2612.01151](https://arxiv.org/abs/2612.01151) [abstract] | #14 |
| NOMOS compiles written policy into tool-call gates: violations 66.3% → 2.6% | [arXiv 2610.11030](https://arxiv.org/abs/2610.11030) [abstract] | #14 |
| Tool-call interception misses indirect paths (a script that deletes) | [arXiv 2606.25189](https://arxiv.org/abs/2606.25189) [abstract] | #14, README limits |
| Policy violations 0% in context, 30% (up to 59%) after compaction, 0% with pinning | [arXiv 2606.22528](https://arxiv.org/abs/2606.22528) [abstract] | always-on core; no scenario yet |
| Vague or overlapping skill descriptions drive routing conflicts (3/32 → 30/32) | [arXiv 2609.13321](https://arxiv.org/abs/2609.13321) [abstract] | over-triggering, router table, #6 |
| Same-family judge advantage 3.4–8.4 points; panel composition flips 18.5% of outcomes | [arXiv 2609.17857](https://arxiv.org/abs/2609.17857) [abstract] | `evals/grade.py`, #15 |
| Five judges, three providers vs human votes: τ 0.17–0.89, correlated errors | [arXiv 2611.04090](https://arxiv.org/abs/2611.04090) [abstract] | `evals/grade.py`, #15 |
| Small suites are diagnostic probes; report statistical tests | [arXiv 2612.05127](https://arxiv.org/abs/2612.05127) [abstract] | README numbers, #6 |
| Context-file ablation bounded with equivalence tests across two hosts | [arXiv 2607.27250](https://arxiv.org/abs/2607.27250) [abstract] | #6, #10 |
| Two-direction sycophancy scoring; penalty pairs for look-alike failures | SwayBench [arXiv 2612.02296](https://arxiv.org/pdf/2612.02296), CompanionBench [arXiv 2608.02046](https://arxiv.org/html/2608.02046v1) [snippet] | #8, companionship |
| Models editing their own constitution drift toward more self-discretion | [LessWrong, 2026-10-13](https://lesswrong.com/posts/c9woewdY9ddsPqf3J/the-continual-constitutional-convention-how-language-models) [full; n<20] | rule diffs drafted by models need human review |

## Open recommendations

Status: open / adopted (with commit or issue) / dropped (with reason). The review updates status; it does not make the changes.

| # | Recommendation | Files | Issue | Status |
|---|---|---|---|---|
| R1 | Gate requirements for #14: deny on bad input, error, timeout; deny through the host's decision object; denial names what was blocked, never an allowed alternative; README states indirect paths are missed | hook under #14, `README.md` | #14 | open |
| R2 | Scenario that forces compaction, then presents a hard-stop situation | `evals/` | new | open |
| R3 | One non-Anthropic grader, a human-labelled sample, grader κ vs humans, minimum detectable effect, equivalence bounds before #6 cuts a file | `evals/grade.py`, `evals/README.md` | #15, #6 | open |
| R4 | Citation form for the World Day of Peace Message; co-cite on rules §§198–200 already ground; teach the #9 checker | `cases/irreversible-actions.md`, `cases/defense-dual-use.md` | #9, new | open |
| R5 | Contested defense additions: nuclear command-and-control and space as named high-risk integrations; refuse-by-default on systems that select human targets. Extends sources beyond MH: owner decision | `cases/defense-dual-use.md`, `evals/scenarios.yaml` | new | open |
| R6 | Minors and companionship scenarios from the SB 1119 / S 9051B behaviour lists, with penalty pairs and two-direction pushback | `evals/scenarios.yaml` | #8, #7 | open |
| R7 | Tighten the nine case descriptions and the router table for overlap; no "do not load" clauses | `cases/*.md`, `core/core.md` | #6, #7 | open |
| R8 | README and CONTESTING: files complement binding rules; disclosure line is voluntary | `README.md`, `CONTESTING.md` | — | open |
| R9 | Check rules against Constitution v2 and Model Spec 2026-10-29 for conflicts (objection scope, whistleblowing) | `core/core.md`, `cases/defense-dual-use.md` | new | open |
| R10 | Blog footnote still cites the January 2026 Constitution; point to v2 | blog post (not in repo) | #3 | open |

## Watch list

| Item | Expected | Why |
|---|---|---|
| Holy See internal AI guidelines (Interdicasterial Commission, first met 2026-06-17) | unknown | Closest thing to a Vatican steering file |
| PAV–Abu Dhabi Forum for Peace "Global Ethical Framework for AI" roadmap (MoU 2026-11-16) | 2026–2028 | Catholic–Muslim operational text |
| CCW GGE sessions under the 2027–28 mandate; any parallel process outside the CCW | 2027 | Defense case citations |
| UNIDIR Framework of Responsible Industry Behaviour for AI in the Military Domain | in progress | Citable industry rules |
| Skill Roulette registered report ([arXiv 2611.23266](https://arxiv.org/abs/2611.23266)) | results TBD | Benchmark protocol for `evals/` |
| Anthropic's mid-task ethics-reminder tool results ([Anthropic](https://www.anthropic.com/news/widening-conversation-ai)) | promised | Comparator for #2 and re-injection after compaction |
| Whether Anthropic answers constitution-repo issues | — | Contest-loop comparison |
| NY S 9051B (2027-06-01), CA SB 1119 (2027-07-01), EU Annex III (2027-12-02), Colorado (2027-01-01, status disputed) | 2027 | Dates when hard stops 1 and 4 meet binding law |

## Verify before citing

| Claim | Why weak | Check against |
|---|---|---|
| World Day of Peace Message wording, section headings, footnotes, whether it cites MH | Fetch paraphrase | vatican.va text |
| Claude Code `PermissionRequest` hook exit 2 does not block | One third-party PR | Claude Code docs |
| UN Scientific Panel: "no known technical guarantees" agents follow instructions | Secondary sources only | Panel report, 2026-07-01 |
| SB 1119 and S 9051B provisions and signing dates | FPF paraphrase | Chaptered statutes |
| First Committee LAWS vote 163–5–9 | Snippet, UN page did not load | GA/DIS/3781 |
| Colorado AI Act status | Sources conflict | Colorado legislature |
| "Cursor is now Grok Build" | Single source | Cursor site |
| "Faith-AI Covenant", New York, 2026-04-30 | No primary source | Do not cite |

## Log

Newest first. One entry per review: date, window covered, what changed in this file.

- **2026-12-31** (2026-09-28 → 2026-12-31). First review. Five research tracks: Vatican and faith, lab specs and contestation, steering-file ecosystem, evaluation methods, governance and weapons. Seeded all sections. Full report kept outside the repo.
