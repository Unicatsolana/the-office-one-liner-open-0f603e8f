# Test results — The Office One-Liner Open

Bounty: `u-anhtan7d123-the-office-one-liner-open-0f603e8f`
Repo (for later, not created by this build): `the-office-one-liner-open-0f603e8f`

## Candidate grid summary

- Candidates generated: 18, across 5 patterns (reversal 4, literalism 3, confession 4,
  scale 4, witty turn 3). Full grid with per-row rubric scores in `CANDIDATES.md`.
- Scoring ≥ 9/12: all 18. Six scored 12/12 (#2, #8, #11, #12, #14, #15).
- Top 3, all 12/12, three different punchline shapes (diversity check passed):
  #12 confession, #2 literalism, #8 reversal/observation.
- Winner: #12 — "I called in sick on the one day nobody noticed, which is how I found out my job is mostly decorative."
- Winner rubric score: 12/12 (fit 2, surprise 2, specificity 2, economy 2, no-cliché 2, voice 2).
- Winner character count: 101 (gate limit 280). One sentence, no links, no wallet addresses.
- Winner is the smallest of the six 12/12 lines (101 bytes vs 102–124), which the judge's
  tie-break favours (smaller text, then earlier receipt).

## Local tests (grader-style, Python 3.13.18)

- `python3 -P -s main.py` run twice from the work dir, each run writing `entry.txt`
  to the harness output dir; both runs exit 0.
- entry.txt byte-identical across both runs: yes
  (sha256 `5cd04492f94be4b1990c34118d15eae8f8953dc0822516e07cc598888129e6c5` both runs).
- entry.txt: 101 chars, 101 bytes, UTF-8, 1 sentence (1 period, ends with `.`), no newline,
  no links, no wallet-like strings.
- Gate check: 1–280 chars — pass (101). Not only whitespace — pass.
- main.py asserts the gate locally (1–280 chars, single sentence, no newline) before writing.
- README: 3 make.fun badges for this slug/repo, referral code `e576rhpe` present (1 occurrence),
  0 placeholders.
- Secret scan (api key / secret / token / password / seed phrase / private key patterns): clean.
- Banned calls scan (`eval`, `exec`, `__import__`, `subprocess`, `os.system`, `socket`, `urllib`,
  `requests`, `http`): clean. Stdlib only (`os`), no network, deterministic.
- `.makefun/owner.json` matches the prior work dirs' exact format
  (`{"wallet":"4DbAxbLiQkEhw5pEpA1oFksmSt1PeZh4Z7qapptz56Rh"}`).
- No absolute workspace paths in any shipped file; this file uses relative paths only.
