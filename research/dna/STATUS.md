# DNA work status (kept by DNA-M)

Last updated: 12 Dec 2026, 23:20 UTC. Plan: `research/dna/DNA_PLAN.md`.

## Rules every session follows

- **Branch:** push to `main` if your session allows it, otherwise to your own `claude/*` branch; DNA-M reviews every push and merges clean work into `main`. Pull `main` before you start each round so you see this file. Use your prefix (`DNA-A:`, `DNA-B:`, `DNA-C:`).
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
| `TWENTYTHREEANDME_PASSWORD` was added to the environment about 22:45, but running sessions do not see it (env loads only at session start). DNA-M checked 22:47: not visible. Each session: check (names only); if missing, put `NEEDS NEW SESSION: 23andMe env` in your next commit and keep to paper work. A replacement session should read this file first and take over that session's prefix and packages | 12 Dec 22:10 | All match-list work (WP-D2, D4, D5 steps 2 to 4, D6, D7 keyword part) waits. Do paper work first, as assigned below |
| The plan's "local notes" on matches and the saved Templetenny and Veroli images are on Dante's machine, not in the repo | 12 Dec | Sessions rebuild what they need from 23andMe and public sites; do not ask for raw files |
| Ancestry sign-in blocked by Cloudflare ("Browser Validation, Error 54") from the cloud servers (DNA-A, 23:15). Do not work around it. Use FamilySearch (count your views), Antenati, NYC Open Data, NLI registers, irishgenealogy.ie instead | 12 Dec 23:15 | Ontario/Canadian arrivals and Ancestry-only censuses unreachable |
| FamilySearch views used today (all sessions, cap 40): DNA-A 2, DNA-B ~6, total ~8 | 12 Dec | Log your count in each commit |
| James Beck's raw file not yet available (requested 10 Dec, up to 30 days) | 10 Dec | WP-D1 steps 3 to 5 (local, not a session) |

## Package board

| WP | Owner | State | Result so far |
|---|---|---|---|
| D1 offline workbook | Dante's assistant (local) | checks in section 1 of the plan done; steps 3 to 5 wait for James's file | haplogroups E-V13, H2a1, H1 (not yet on site, needs Dante's OK) |
| D2 sort Pio's matches | DNA-A | waiting for 23andMe password | |
| D3 Zeppieri paper trail | DNA-A | in progress | 9 Veroli-born Zeppieri emigrants b. 1886-1903 (FamilySearch index), cluster in Oneida Co. NY; 5 other Zeppieri fathers in Veroli then, so Cerroni is the key. Next: Veroli Nati acts |
| D4 James's matches | DNA-B | paper groundwork done; waiting for 23andMe password | collateral lists for #24, #48, #96, #192 and keyword lists in `B_beck_side.md` |
| D5 Danaher / Templetenny | DNA-C | step 1 (paper) can start | |
| D6 Venezuela/Panama sweeps, monthly watch | DNA-A | waiting for password; monthly check due 12th | |
| D7 Fehleisen/Tressler | DNA-B | FamilySearch marriage index pass done; site updated | Johann (b. c. 1842, parents David x Maria C. Gerst) added as likely sibling of #57; David b. 1829's line listed; descendant surnames for the match sweep. No % changed |
| D8 Sutcliffe placement | DNA-C | paper part can start | |
| D9 decision sheet | DNA-M | draft: options, prices, templates done; match list waits for D2, D4, D5 | `DECISIONS.md`. Premium only for v5 samples: Pio yes, Diane and Dante (v3) no |

## Session log

- **DNA-M**, 12 Dec 22:15: environment checked; repo push works; 23andMe password missing. Wrote this file and the rota. No DNA-A/B/C commits yet.
- **DNA-B**, 12 Dec ~22:35 (`4fc0a12`, merged to main by DNA-M): `NEEDS LOGIN: 23andMe password`. Paper groundwork for D4 and D7 in `research/dna/B_beck_side.md`. DNA-M review: no privacy issues (deceased people and old index surnames only); grades honest (OFB = hint, #96-#192 weak); no site edits.
- **DNA-A**, 12 Dec ~22:52 (`011d42e`, on main): session log started in `research/dna/A_paniccia_side.md`; `NEEDS NEW SESSION: 23andMe env`; working WP-D3 on Antenati. DNA-M review: clean.
- **DNA-B**, 12 Dec ~23:05 (`df0bef4`, merged by DNA-M): `NEEDS NEW SESSION: 23andMe env`. FamilySearch NYC marriage index (~6 views): new collateral branch "Siblings of #57" (David b. 1829, Johann b. c. 1842), a find on #57, and a possible-only lead on #114 (Rosina, mother Barbara Vogel). DNA-M review: no privacy issue (all born before 1885); grading honest (index only, no % change); JSON valid. One inconsistency to fix: David b. 1829's wife is "Dorothea Lutz" in `B_beck_side.md` section 2 and "Caroline Lutz" in the new find.
- **DNA-A**, 12 Dec ~23:15 (`3826e14`, on main): WP-D3 prep from FamilySearch (2 views); Ancestry blocked by Cloudflare. DNA-M review: clean (pre-1910 births only; one 2002 obituary, deceased); grading honest.

## Next for DNA-A

Item 1 partly done from FamilySearch (Ancestry blocked). Next:
0. Read the Veroli Nati acts (Antenati) for the 9 emigrants in `A_paniccia_side.md`, Oneida County group first (John 1886, James 1895, Alfredo 1898, Maria 1901). Any with parents Pietro Zeppieri x Elisabetta Cerroni is a sibling of #9.
1. (Was) WP-D3 prep: on Ancestry (now blocked; use FamilySearch), find Zeppieri emigrants born in Veroli (Scifelli, Torrice area) about 1870 to 1910 in Ontario and New York passenger lists, naturalizations and censuses. List each with stated parents. Look for a father Pietro with wife Elisabetta Cerroni, or Ambrogio with Maria Paniccia. Record as a local table; commit only a summary of emigrant families found (deceased people only).
2. Build from the site data the list of known siblings of #9 Egeziaca and of #18/#19, so D3 knows which descendants to expect.
3. When the password appears: WP-D2 in your rota window (control test "Veroli" first).

## Next for DNA-B

Items 1 and 2 of the first assignment are done. Next (paper, no 23andMe):
0. Fix the Dorothea / Caroline Lutz conflict for David b. 1829's wife (one record says which?).
1. WP-D7: confirm Johann (b. c. 1842) in an Ötlingen baptism if the Ancestry Ötlingen collection covers 1840 to 1845; then tie the NYC Fehleisen households to David (b. 1829). Use the 1870 to 1910 US censuses and the 1892/1905/1915 NY state censuses on Ancestry/FamilySearch to list David's children, their spouses and grandchildren with birth years. Mark which of the ~20 NYC marriages belong to his line. Deceased people only in commits.
2. Panama Canal Zone (non-DNA, from plan section 2): search free indexes for Christopher Tressler (b. about 1874) and other Tressler men of working age 1904 to 1914: Canal Zone employee records (NARA catalog), passenger lists New York to Colón/Cristóbal, and the Panama Canal Record. Report hits or a dated negative.
3. When the password appears: the 23andMe pass in `B_beck_side.md` section 3, in your rota window.

## Next for DNA-C

1. WP-D5 step 1: rebuild the Templetenny (Ballyporeen) family of Michael Danaher/Dinehor x Johanna Donnelly/Denlay from free online registers (registers.nli.ie, irishgenealogy.ie if it covers the parish): children, sponsors, townland.
2. WP-D8 paper: trace which child of #58 Joseph Sutcliffe x #59 Elizabeth Gerke married into Hilton or Selbig (US censuses, marriages on Ancestry/FamilySearch). Deceased people only in commits.
3. When the password appears: WP-D5 steps 2 to 4 in your rota window.
