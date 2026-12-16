# Three-month trial | What would make it worthwhile?

## Priority scorecard

- [x] **Smoother Stock (formerly Agent Hub):** [Shipped the redesign and fixed mobile typing and agent-mention lag](projects/agent-hub.md#three-month-objectives).
- [ ] **Desktop SoupLM:** Build a local autocorrect layer across supported Windows apps and demo it alongside the Android version.
- [ ] **Stock CLI recovery:** Recover from one known, safe CLI stoppage without opening the VM console. Demonstrate that the same job resumes once, and that unfamiliar prompts or prompts requiring approval or sign-in still go to me.

SoupOS remains in maintenance. SoupLand and HomeLab are parallel projects, not conditions for calling the trial a success.

## Demos

| Now | At the end |
| --- | --- |
| SoupOS running on my phone | SoupLM on Android and Windows, Linux if ready, plus the current SoupLand desktop and a Stock CLI recovery demo |

## Investigation: How close is SoupLM to flagship autocorrect?

Compare against Gboard and Samsung Keyboard on the same phone, using the same language, settings, and repeatable typing scenarios. Start with common typos and clean text that should stay unchanged. Measure the share of errors fixed, unwanted changes per 1,000 clean words, and latency if the test can measure it consistently. Report English and Japanese separately. Keep the informal daily-use feedback separate from the controlled comparison.

## Two engineering decisions

Select two decisions I can explain with evidence, not just two features I shipped. Candidates: how aggressive to make Soupboard's second correction pass, and whether to share one appearance system across the launcher and keyboard. The second is an open decision candidate, not a completed investigation.

## Trial scorecard

One reported Astra Persistent run took **five sessions over roughly 24 hours** for about **2.5 hours of agent work**. Treat that as one starting example, not an average, and do not assume every remaining hour was lost to usage limits. For comparable jobs during the trial, log:

- Time blocked specifically by usage limits.
- Elapsed time from assignment to reviewed result.
- My own review and device-testing time.
- For the recovery demo: time to resume, whether the same job resumed once, and whether I had to intervene.
