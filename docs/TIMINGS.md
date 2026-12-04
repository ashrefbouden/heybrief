# Voice vs clicking: our internal timings (4 Dec 2026)

**What this is, honestly:** our own measurement on our demo site, not a user study. The voice side uses times HeyBrief measured live on Jira Cloud. The clicking side is an estimate made with the Keystroke-Level Model (KLM), a standard HCI method for predicting how long a skilled user needs for a sequence of clicks and keystrokes, using a Jira page-load time we measured on the same site. Small sample, one site, one person's setup.

## Inputs

| Input | Value | Source |
|---|---|---|
| Jira issue page load (R) | 2.15 s (median of 5 loads: 2.01, 2.37, 1.79, 2.15, 3.52) | measured live, 4 Dec |
| KLM operators | K = 0.28 s per keystroke, P = 1.1 s point, BB = 0.2 s click, M = 1.35 s mental step | Card, Moran & Newell; Kieras |
| Speaking rate | 150 words per minute | common conversational rate |
| HeyBrief: understand a talk-back sentence | 2.1 s | measured by the app (receipt), live |
| HeyBrief: save 3 issue updates + flag + standup note | 6.1 s and 8.3 s (two runs) | measured by the app, live |
| HeyBrief: run the P1 response plan (assign, start, comment, create review) | 3.6 s | measured by the app, live |

## Task A: three-issue standup update
"I finished HB-6, HB-5 is blocked on legal, I'll pick up HB-2 today."

**Clicking (KLM):** open each issue by key (M + click search + 6 keys + Enter + R = 6.76 s, x3 = 20.3 s), two status changes (M + 2 clicks = 3.95 s, x2 = 7.9 s), add a flag with the comment "Blocked on legal" (M + 3 clicks + 16 keys = 9.7 s). **Total: about 37.9 s.**

**Voice (measured):** speak 15 words (6.0 s) + understood (2.1 s) + glance at the yes card (M, 1.35 s) + say "yes" (0.6 s) + save (6.1 to 8.3 s). **Total: 16.1 to 18.3 s**, and HeyBrief also writes the standup note in Confluence and an audit comment on each issue, which the clicking path above does not include.

**Result: about 52 to 58 % less time.**

## Task B: take an unowned P1 incident
Assign it to yourself, start it, tell the team, open a post-incident review.

**Clicking (KLM):** open the incident (6.76 s), Assign to me (M + click, 2.65 s), move to In Progress (3.95 s), comment "I'm on it" (M + 2 clicks + 25 keys, 10.95 s), create the review issue (M + 2 clicks + 45 keys + R, 18.7 s). **Total: about 43.0 s**, and that assumes you already noticed the incident.

**Voice (measured):** HeyBrief's heads-up proposes the plan; glance (1.35 s) + say "yes" (0.6 s) + save (3.6 s). **Total: about 5.6 s.**

**Result: about 87 % less time**, not counting the time it takes to notice an unowned P1 at all, which is what Heads-up removes.

## Limits
- KLM predicts expert, error-free performance; real users are slower on both sides.
- Voice recognition errors are not modelled; typing the same sentence works the same way.
- One demo site, one browser (Microsoft Edge), our own network.
