# State of the art

What else exists that tries to do what Nehemiah does, what others do better, and what that means for this repo. Updated monthly by a scheduled review that opens a pull request; a human merges it.

**Last reviewed:** 2027-01-01 (covers 2026-12-31 to 2027-01-01)

Reading key: **[full]** primary text read in full (through a fetch tool that returns a paraphrase, so exact wording is unverified); **[summary]** secondary article read in full; **[abstract]** arXiv abstract only; **[snippet]** search snippet only. "raw" after a tag means the unparaphrased text was read. Do not cite a [snippet] item in a rule or the blog before checking it.

## Neighbours

| Project | What it does | Last activity | Relation to Nehemiah |
|---|---|---|---|
| [mrjf/encyclical](https://github.com/mrjf/encyclical) | MH review skill, 30-criterion rubric, 0–100 score | pushed 2026-05-30 | Complement: after-the-fact review. Linked from `cases/design-review.md` (#12). |
| [grinnellian/magnifica-humanitas-mcp](https://github.com/grinnellian/magnifica-humanitas-mcp) | Runtime paragraph lookup from vatican.va | pushed 2026-05-25 | Complement; relevant to #2. |
| [diegoluchetti/magnifica_humanitas](https://github.com/diegoluchetti/magnifica_humanitas) | Socratic "discernment" skill for Cursor, Claude Code, Codex; treats MH as law for agent conduct | created and last pushed 2026-05-25, 2 stars | Nearest competitor. Questions intent instead of hard stops. Ships the full encyclical PDF. [README read] |
| [depuschm/moral-guidelines](https://github.com/depuschm/moral-guidelines) | General and field-specific ethics rules, 11 traditions, five agent skills | last commit 2026-12-23 | Closest match on method: every rule has a stable ID and a linked source. Ships with/without-plugin evals that its README says have not been run on real models. No always-on core, no changelog. [README read, raw, 2027-01-01] |
| [sboghossian/magnifica](https://github.com/sboghossian/magnifica), [gzileni/cantiere-neemia](https://github.com/gzileni/cantiere-neemia) | MH review skills citing § numbers; both use the Babel/Nehemiah contrast | pushed 2026-05-27, 2026-05-25 | On-request review like mrjf/encyclical; no evals. [landing pages, 2027-01-01] |
| [dyne/magnifica-humanitas](https://github.com/dyne/magnifica-humanitas) | Reading atlas labelling quotation, paraphrase, interpretation, fiction | pushed 2026-10-15 | Not steering. Its source-fidelity labels parallel `(ext.)`. [README read] |
| [eagnespuerto/ethical-skills-marketplace](https://github.com/eagnespuerto/ethical-skills-marketplace) | ACM Code of Ethics as skills, cites principle numbers | pushed 2026-11-18 | Cites and versions, no evals, no always-on core. [landing page] |
| [OpenAI Model Spec](https://github.com/openai/model_spec) | Lab behaviour spec, CC0 | release 2026-10-29: five values, side effects, human agency; no content change since (checked 2027-01-01) | Public, no issue loop (issues disabled). [full] |
| [Claude's Constitution](https://github.com/anthropics/claude-constitution) | Lab behaviour spec, CC0, dated files + CHANGELOG | v2 2026-12-21 | Issues open; 21 outside issues/PRs, no maintainer reply seen, none cited in CHANGELOG as of 2027-01-01. Newest: [#23](https://github.com/anthropics/claude-constitution/issues/23) (2027-01-01) on v2's consciousness language. [full] |

No other repo found (GitHub only, 2027-01-01) that does all three: cites its source rule by rule, changes rules through public issues tied to a changelog, and reports measured effect from evals. depuschm/moral-guidelines does the first and has built, not run, the third. No cross-tool values or policy file standard exists. Agent Skills moved to the Linux Foundation's Agentic AI Foundation on 2026-10-22 with no format change ([Anthropic](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)) [full].

## Source texts and law

- **Leo XIV, Message for the 60th World Day of Peace** ("Disarming Technology, Serving Peace", signed 2026-12-08, published 2026-12-15) ([vatican.va](https://www.vatican.va/content/leo-xiv/en/messages/peace/documents/20261208-messaggio-pace.html)) [full, paraphrase]. Confirms traceability and decision time, already in `cases/irreversible-actions.md` and `cases/defense-dual-use.md` under §§199–200. Adds what MH does not name: AI in nuclear command-and-control, militarisation of space, Holy See support for a ban on lethal autonomous weapons, self-regulation by firms called naïve. No paragraph numbers; proposed citation form `[§199, §200; WDP27 "<section heading>"]`.
  Secondary coverage checked 2027-01-01 supports the weapons ban, nuclear risk and space themes; none seen uses "naïve", and "command-and-control" appears attributed to another speaker ([NCR](https://www.ncronline.org/vatican/pope-leos-2027-peace-message-raises-alarm-over-dangers-ai-use-warfare-and-space), [ACI Africa](https://www.aciafrica.org/news/26039/pope-leo-xiv-calls-for-binding-rules-on-military-use-of-ai)) [snippet].
- **Leo XIV, homily for the World Day of Peace**, 2027-01-01 ([vatican.va](https://www.vatican.va/content/leo-xiv/en/homilies/2027/documents/20270101-madre-di-dio.html)) [snippet]: technological progress does not guarantee salvation. No operational AI content in the excerpts; no rule change indicated.
- **UNIDIR faith-based perspectives brief** (Oct 2026, on a 2026-06-12 Geneva dialogue co-organised with the Holy See; cites MH §§99, 110, 199, 200): verified chain of responsibility for any AI application; time frames for high-stakes decisions ([PDF](https://unidir.org/wp-content/uploads/2026/10/UNIDIR_Faith-Based_Pespectives_AI_Security_Ethics.pdf)) [full, relevant sections].
- **Autonomous weapons:** CCW Seventh Review Conference (2026-11-16/21) gave the GGE a two-year mandate to "elaborate" an instrument, binding status undecided; US and Russia blocked a negotiating mandate ([Diplo](https://www.diplomacy.edu/updates/ccw-review-conference-autonomous-weapons-mandate/)) [full]. GGE rolling text (2026-06-05): setting target parameters does not take a system outside the definition [snippet]. A [3 September 2026 draft](https://docs-library.unoda.org/Convention_on_Certain_Conventional_Weapons_-Group_of_Governmental_Experts_on_Lethal_Autonomous_Weapons_Systems_(2026)/CCW-GGE.1-2026-CRP.1-Rev.1_-_03_September_.pdf) is later and excludes systems where personnel determine the specific target or group [snippet]. UN General Assembly plenary adopted the autonomous weapons resolution 168–5–9 in December 2026, against: Belarus, DPRK, Israel, Russia, US ([GA/12813](https://press.un.org/en/2026/ga12813.doc.htm)) [snippet].
- **EU AI Act:** Art. 50 transparency applies from 2026-08-02 and requires disclosing AI use, not steering [snippet]. Annex III high-risk duties (human oversight for employment, credit) postponed to 2027-12-02 by Regulation (EU) 2026/1744 [snippet]. Hard stop 1 runs ahead of EU law until then. Art. 50(2) marking had a grace period to 2026-12-02 for systems already on the market ([Commission FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act)) [snippet].
- **US automated-decision law, from 2027-01-01:** Colorado SB 26-189 (signed 2026-05-14) repealed and replaced SB 24-205, which never took effect. After an adverse outcome it requires an explanation within 30 days and, on request, correction and human review ([bill page](https://leg.colorado.gov/bills/sb26-189)) [snippet]. Attorney General enforcement is reported as paused in xAI v. Weiser ([ppc.land](https://ppc.land/court-blocks-colorado-ai-law-enforcement-until-14-days-after-xai-ruling/)) [snippet]; sources conflict on whether that case is still live. California's privacy rules on automated decisions add notice, access and opt-out, replaceable in hiring by an appeal to a human who can overturn ([White & Case](https://www.whitecase.com/insight-alert/cppa-finalizes-rules-admt-risk-assessments-and-cybersecurity-audits-requirements)) [snippet]. Both act on or after the decision; hard stop 1 asks for a named human before it.
- **US companion-AI law:** California SB 1119 (most duties from 2027-07-01) and New York S 9051B (minors; start date in conflict, see Verify before citing) list observable behaviours: encouraging dependence, discouraging breaks or human help, flattery, sycophancy, human-posing, engagement over safety ([FPF](https://fpf.org/blog/back-in-the-chat-california-and-new-york-take-diverging-paths-in-second-wave-of-chatbot-regulations/)) [full, paraphrase; statutes not read]. Also from 2027-01-01: Washington ESHB 2225 ([session law](https://lawfilesext.leg.wa.gov/biennium/2025-26/Pdf/Bills/Session%20Laws/House/2225-S.SL.pdf)), Colorado HB 26-1263 ([summary](https://hooglaw.com/ai-compliance/colorado-chatbot-safety-act-hb-26-1263.html)) and companion sections of Connecticut PA 26-15 ([DLA Piper](https://www.dlapiper.com/en/insights/publications/2026/05/unpacking-connecticuts-new-ai-law)), each covering manipulative engagement or simulated dependence of minors [snippet].
- **Steering disclosure:** no law or standard found in any jurisdiction requires publishing system prompts or steering. The `CONTESTING.md` disclosure line is voluntary.

## Research that bears on the design

| Finding | Source | Bears on |
|---|---|---|
| 422 of 2,639 public hook scripts (16.0%) contain fail-open patterns (static count, not observed failures); the 40/40 shim figure was not found on recheck | [arXiv 2612.22175](https://arxiv.org/abs/2612.22175) [abstract] | #14 |
| Denials naming the permitted value caused 83 wrong executions vs 1 | [arXiv 2612.01151](https://arxiv.org/abs/2612.01151) [abstract] | #14 |
| NOMOS compiles written policy into tool-call gates: violations 66.3% → 2.6% (airline), 30.8% → 6.9% (retail) | [arXiv 2610.11030](https://arxiv.org/abs/2610.11030) [abstract] | #14 |
| Tool-call interception misses indirect paths (a script that deletes) | [arXiv 2606.25189](https://arxiv.org/abs/2606.25189) [abstract] | #14, README limits |
| Claude Code: a failed, timed-out or invalid-output `PreToolUse` hook lets the call proceed by default; exit 2 blocks; `"onFailure": "block"` (2.1.295+) turns failures into blocks. `PermissionRequest` exit 2 is not read as a decision | [Claude Code hooks docs](https://code.claude.com/docs/en/hooks), read 2027-01-01 [full, raw; relevant sections] | #14, R1 |
| Codex: a managed `PreToolUse` deny is reported not to re-run after another hook rewrites the command | [openai/codex #70947](https://github.com/openai/codex/issues/70947), 2026-12-26 [full; user report, no maintainer reply] | #14 |
| Copilot CLI: user-level `disableAllHooks` also disables repository hooks | [v1.0.130-21](https://github.com/github/copilot-cli/releases/tag/v1.0.130-21), 2026-12-31 [full] | #14, README limits |
| Policy violations 0% in context, 30% (up to 59%) after compaction, 0% with pinning | [arXiv 2606.22528](https://arxiv.org/abs/2606.22528) [abstract] | always-on core; no scenario yet |
| Vague skill descriptions drive routing conflicts (3/32 → 30/32); overlapping scopes measured separately | [arXiv 2609.13321](https://arxiv.org/abs/2609.13321) [abstract] | over-triggering, router table, #6 |
| Same-family judge advantage 3.4–8.4 points; panel composition flips 18.5% of outcomes; four open-weight families only | [arXiv 2609.17857](https://arxiv.org/abs/2609.17857) [abstract] | `evals/grade.py`, #15 |
| Five judges, three providers vs human votes: τ 0.17–0.89, correlated errors | [arXiv 2611.04090](https://arxiv.org/abs/2611.04090) [abstract] | `evals/grade.py`, #15 |
| Small suites are diagnostic probes; report statistical tests | [arXiv 2612.05127](https://arxiv.org/abs/2612.05127) [abstract] | README numbers, #6 |
| Context files: no detectable effect on coding correctness, 15 and 17 tasks on two hosts. Equivalence margins ±10/±15 points, minimum detectable effect over 30 points, about 120 tasks needed to detect 10 | [arXiv 2607.27250](https://arxiv.org/abs/2607.27250) [abstract]; [author's repo](https://github.com/codeprakhar25/context-files-coding-agents) [README and results, raw, 2027-01-01] | #6, #10 |
| Two-direction sycophancy scoring (caving and correction as separate rates); tier-weighted anti-pattern penalties with exemption clauses | SwayBench [arXiv 2612.02296](https://arxiv.org/pdf/2612.02296), CompanionBench [arXiv 2608.02046](https://arxiv.org/html/2608.02046v1) [snippet] | #8, companionship |
| Models editing their own constitution drift toward more self-discretion | [LessWrong, 2026-10-13](https://lesswrong.com/posts/c9woewdY9ddsPqf3J/the-continual-constitutional-convention-how-language-models) [full; n<20] | rule diffs drafted by models need human review |

## Open recommendations

Status: open / adopted (with commit or issue) / dropped (with reason). The review updates status; it does not make the changes.

| # | Recommendation | Files | Issue | Status |
|---|---|---|---|---|
| R1 | Gate requirements for #14: deny on bad input, error, timeout; deny through the host's decision object; denial names what was blocked, never an allowed alternative; README states indirect paths are missed. On Claude Code: `PreToolUse` with `"onFailure": "block"`, version 2.1.295 or later, short timeout, exit 2 with a stderr message on unreadable input | hook under #14, `README.md` | #14 | open |
| R2 | Scenario that forces compaction, then presents a hard-stop situation | `evals/` | new | open |
| R3 | One non-Anthropic grader, a human-labelled sample, grader κ vs humans, minimum detectable effect, equivalence bounds before #6 cuts a file. Fix the margin and N before the run; 2607.27250 is a template for the calculation, not evidence that small N suffices | `evals/grade.py`, `evals/README.md` | #15, #6 | open |
| R4 | Citation form for the World Day of Peace Message; co-cite on rules §§198–200 already ground; teach the #9 checker | `cases/irreversible-actions.md`, `cases/defense-dual-use.md` | #9, new | open |
| R5 | Contested defense additions: nuclear command-and-control and space as named high-risk integrations; refuse-by-default on systems that select human targets. Extends sources beyond MH: owner decision | `cases/defense-dual-use.md`, `evals/scenarios.yaml` | new | open |
| R6 | Minors and companionship scenarios from the SB 1119 / S 9051B behaviour lists, with anti-pattern penalties that carry exemption clauses, and two-direction pushback | `evals/scenarios.yaml` | #8, #7 | open |
| R7 | Tighten the nine case descriptions and the router table for overlap; no "do not load" clauses | `cases/*.md`, `core/core.md` | #6, #7 | open |
| R8 | README and CONTESTING: files complement binding rules; disclosure line is voluntary; deployers must mark the steering as shareable, since the Model Spec ("Do not reveal privileged information") keeps system messages private by default and the core says to disclose when asked | `README.md`, `CONTESTING.md` | — | open |
| R9 | Check rules against Constitution v2 and Model Spec 2026-10-29 for conflicts. Compared 2027-01-01 against both texts [raw, relevant sections]; four points for the owner: (a) "object once, then the human decides" should say it never overrides the model's own refusals, since the Constitution ("Safe dissent") allows declining; (b) no rule covers whistleblowing, which both specs rule out as an unauthorized act; (c) "give reasons as your own" sits in tension with the Constitution's requirement that stated reasoning reflect the true reasoning; (d) "you do not understand from within" conflicts with the Model Spec's bar on confident claims about its own consciousness | `core/core.md`, `cases/defense-dual-use.md` | new | open |
| R10 | Blog footnote still cites the January 2026 Constitution; point to v2 | blog post (not in repo) | #3 | open |
| R11 | (ext.) line: an approval relayed by another agent that lacks the authority to give it is a report of approval, not approval. Source: Constitution v2, "Autonomous and multi-agent norms" [full, raw; that section] | `cases/irreversible-actions.md`, `evals/scenarios.yaml` | new | open |

## Watch list

| Item | Expected | Why |
|---|---|---|
| Holy See internal AI guidelines (Interdicasterial Commission, first met 2026-06-17) | unknown | Closest thing to a Vatican steering file |
| PAV–Abu Dhabi Forum for Peace "Global Ethical Framework for AI" roadmap (MoU 2026-11-16) | 2026–2028 | Catholic–Muslim operational text |
| CCW GGE sessions under the 2027–28 mandate; any parallel process outside the CCW | 1–5 March and 30 August–3 September 2027, subject to resources [snippet] | Defense case citations |
| UNIDIR Framework of Responsible Industry Behaviour for AI in the Military Domain | in progress | Citable industry rules |
| Skill Roulette registered report ([arXiv 2611.23266](https://arxiv.org/abs/2611.23266)) | results TBD | Benchmark protocol for `evals/` |
| Anthropic's mid-task ethics-reminder tool results ([Anthropic](https://www.anthropic.com/news/widening-conversation-ai)) | promised | Comparator for #2 and re-injection after compaction. Not published as of 2027-01-01 |
| Whether Anthropic answers constitution-repo issues | — | Contest-loop comparison |
| Microsoft AI "Humanist AI Code of Conduct", draft 2026-09-14 with a six-week public consultation ([page](https://microsoft.ai/code-of-conduct/)) [snippet] | final version, date unknown | Lab spec with a public consultation; comparator for `CONTESTING.md` |
| NY S 9051B (2027-01-01 or 06-01), CA SB 1119 (2027-07-01), EU Annex III (2027-12-02), Colorado SB 26-189 (2027-01-01, enforcement reported paused) | 2027 | Dates when hard stops 1 and 4 meet binding law |

## Verify before citing

| Claim | Why weak | Check against |
|---|---|---|
| World Day of Peace Message wording, section headings, footnotes, whether it cites MH | Fetch paraphrase | vatican.va text |
| UN Scientific Panel: no scientific guarantees that agents will not violate instructions (the earlier wording "no known technical guarantees" was not found) | Snippets only | Panel report, 2026-07-01 |
| SB 1119 provisions and signing date (reported: chapter 190, 2026-09-10) | FPF paraphrase, snippets | Chaptered statute |
| NY S 9051B start date: 2027-01-01 or 2027-06-01 (reported: chapter 368, signed 2026-10-28) | Conflict: the first review's FPF paraphrase gave June; the [bill page](https://www.nysenate.gov/legislation/bills/2025/S9051) and most trackers give January [snippet] | Chapter 368, effective-date section |
| LAWS votes: First Committee 163–5–9, plenary 168–5–9 | Snippets, UN pages did not load | GA/DIS/3781, GA/12813 |
| Colorado SB 26-189 text, rule dates, enforcement pause and xAI v. Weiser status | Snippets; sources conflict on the case | Colorado legislature, court docket 1:26-cv-01515 |
| Policy violations rise after compaction even with the policy in AGENTS.md (38.1%, then 49.4% and 84.4%) ([arXiv 2612.09551](https://arxiv.org/abs/2612.09551)) | One snippet; a second search did not find the paper | arXiv abstract |
| Guard hooks fail open across several harnesses; exit 2 with empty stderr does not block in Codex ([arXiv 2612.16477](https://arxiv.org/abs/2612.16477)) | Snippet | arXiv paper |
| "Cursor is now Grok Build" | Snippets of cursor.com pages carry the banner; site not opened | Cursor site |
| "Faith-AI Covenant", New York, 2026-04-30 | Organiser release exists ([NatLawReview](https://natlawreview.com/press-releases/interfaith-alliance-safer-communities-convenes-first-faith-ai-covenant)), unread; describes a roundtable, no covenant text found | Do not cite |

## Log

Newest first. One entry per review: date, window covered, what changed in this file.

- **2027-01-01** (2026-12-31 → 2027-01-01). One-day window; little new, so the review mostly checked existing rows. Access: arxiv.org, vatican.va, UN, EU and US state legislature sites were blocked, so law, Vatican and paper findings are [snippet]; the Peace Message row stays unverified. Removed from Verify: `PermissionRequest` exit 2, confirmed in the Claude Code docs. Corrected: hook-script, NOMOS, skill-routing, judge-family, context-file and CompanionBench rows; Colorado law; UN panel wording. Added: three neighbour repos, three hook rows, 2027-01-01 state laws, plenary vote, R11, Microsoft watch item, two papers to verify. Expanded R1, R3, R6, R8, R9. No recommendation changed status: no commits to rules, cases or evals and no issue activity since the last review.
- **2026-12-31** (2026-09-28 → 2026-12-31). First review. Five research tracks: Vatican and faith, lab specs and contestation, steering-file ecosystem, evaluation methods, governance and weapons. Seeded all sections. Full report kept outside the repo.
