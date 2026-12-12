# DNA work status (kept by DNA-M)

Last updated: 12 Dec 2026, 22:15 UTC. Plan: `research/dna/DNA_PLAN.md`.

## Rules every session follows

- **Branch:** commit to `main` with your prefix (`DNA-A:`, `DNA-B:`, `DNA-C:`). Pull before every commit. DNA-M reviews `main` and any pushed `claude/*` branch.
- **Privacy (public repo):** no match names, initials, usernames, profile IDs, photos or exact per-match figures. Use codes (P-01 Pio's list, D-01 Diane's, J-01 James's, T-01 Dante's) with a range ("about 0.5 to 1%", "3rd to 4th cousin") and the surnames and places in their trees. Keep the name-to-code map in your own session only. DNA-M removes leaks on sight.
- **Grading:** DNA alone = hint. DNA plus a documented path from a match to the named couple = probable. Proved needs the act. No regrade above the plan's suggested figures without that path written down.
- **Site edits:** line 219 of `index.html` (`const D=`) must stay valid JSON. Change `linkconf.pctov` and the person's `finds`; say what the evidence is.
- No messages, uploads, purchases or trials. FamilySearch: 40 views a day across all four sessions (assume 10 each).

## 23andMe slot rota (one login, shared)

Combined cap 12 page loads an hour. To avoid handoffs, each session owns a fixed window every hour (UTC), at most **3 page loads** in it, 20 to 30 s apart:

| Minutes past each hour | Session |
|---|---|
| :00 to :14 | DNA-A |
| :15 to :29 | DNA-B |
| :30 to :44 | DNA-C |
| :45 to :59 | DNA-M (spot-checks only; usually unused) |

Sign in once and reuse cookies. At the first 429, Cloudflare 1015, captcha or "unusual activity" notice: stop, commit `NEEDS LOGIN: 23andMe blocked`, and every session stops 23andMe for 1 hour. DNA-M will mark it here.

## Blockers

| Blocker | Since | Effect |
|---|---|---|
| `TWENTYTHREEANDME_PASSWORD` not set in the cloud environment (username and TOTP secret are set) | 12 Dec 22:10 | All match-list work (WP-D2, D4, D5 steps 2 to 4, D6, D7 keyword part) waits. Do paper work first, as assigned below |
| The plan's "local notes" on matches and the saved Templetenny and Veroli images are on Dante's machine, not in the repo | 12 Dec | Sessions rebuild what they need from 23andMe and public sites; do not ask for raw files |
| James Beck's raw file not yet available (requested 10 Dec, up to 30 days) | 10 Dec | WP-D1 steps 3 to 5 (local, not a session) |

## Package board

| WP | Owner | State | Result so far |
|---|---|---|---|
| D1 offline workbook | Dante's assistant (local) | checks in section 1 of the plan done; steps 3 to 5 wait for James's file | haplogroups E-V13, H2a1, H1 (not yet on site, needs Dante's OK) |
| D2 sort Pio's matches | DNA-A | waiting for 23andMe password | |
| D3 Zeppieri paper trail | DNA-A | paper prep can start | |
| D4 James's matches | DNA-B | waiting for 23andMe password | |
| D5 Danaher / Templetenny | DNA-C | step 1 (paper) can start | |
| D6 Venezuela/Panama sweeps, monthly watch | DNA-A | waiting for password; monthly check due 12th | |
| D7 Fehleisen/Tressler | DNA-B | paper part can start | |
| D8 Sutcliffe placement | DNA-C | paper part can start | |
| D9 decision sheet | DNA-M | after D2, D4, D5 have results | |

## Session log

- **DNA-M**, 12 Dec 22:15: environment checked; repo push works; 23andMe password missing. Wrote this file and the rota. No DNA-A/B/C commits yet.

## Next for DNA-A

Paper first, while the 23andMe password is missing:
1. WP-D3 prep: on Ancestry, find Zeppieri emigrants born in Veroli (Scifelli, Torrice area) about 1870 to 1910 in Ontario and New York passenger lists, naturalizations and censuses. List each with stated parents. Look for a father Pietro with wife Elisabetta Cerroni, or Ambrogio with Maria Paniccia. Record as a local table; commit only a summary of emigrant families found (deceased people only).
2. Build from the site data the list of known siblings of #9 Egeziaca and of #18/#19, so D3 knows which descendants to expect.
3. When the password appears: WP-D2 in your rota window (control test "Veroli" first).

## Next for DNA-B

1. WP-D7 paper: on Ancestry, list the children and grandchildren of (Leonhard) David Fehleisen (butcher, Brooklyn and Bronx), with married surnames, so the keyword sweep has a surname list ready.
2. WP-D4 step 5 prep: from the site data, list the siblings of #24, #48 and #96 and their spouses (Gajdobra, Palanka, Futog), as the comparison list for James's matches.
3. When the password appears: WP-D4 in your rota window (control test first; check whether James's profile is on the account).

## Next for DNA-C

1. WP-D5 step 1: rebuild the Templetenny (Ballyporeen) family of Michael Danaher/Dinehor x Johanna Donnelly/Denlay from free online registers (registers.nli.ie, irishgenealogy.ie if it covers the parish): children, sponsors, townland.
2. WP-D8 paper: trace which child of #58 Joseph Sutcliffe x #59 Elizabeth Gerke married into Hilton or Selbig (US censuses, marriages on Ancestry/FamilySearch). Deceased people only in commits.
3. When the password appears: WP-D5 steps 2 to 4 in your rota window.
