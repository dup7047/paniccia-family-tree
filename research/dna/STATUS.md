# DNA work status (kept by DNA-M)

Last updated: 12 Dec 2026, 23:45 UTC. Plan: `research/dna/DNA_PLAN.md`.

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
| **DNA-D (new session, password visible) tried the sign-in once, 12 Dec 22:41 UTC by the server clock: Cloudflare Turnstile ("Performing security verification / Verify you are human") on the first page load, before any field was filled.** Not clicked, not solved, nothing entered. So the password was never the only problem: 23andMe cannot be reached from these cloud servers at all. **No session tries 23andMe again before 13 Dec 22:41 UTC.** Realistic routes: Dante (or his assistant on his own computer, in a normal browser he signs in to himself) does the match-list steps, or exports/screenshots the lists for a session to code. Note: times written in this file run about 1 h 15 min ahead of the server clock | 12 Dec 22:41 | All 23andMe work (WP-D2, D4, D5 steps 2 to 4, D6, D7 keyword part, D8 tree read) |
| `TWENTYTHREEANDME_PASSWORD` was added to the environment about 22:45, but running sessions do not see it (env loads only at session start). DNA-M checked 22:47: not visible. Each session: check (names only); if missing, put `NEEDS NEW SESSION: 23andMe env` in your next commit and keep to paper work. A replacement session should read this file first and take over that session's prefix and packages | 12 Dec 22:10 | All match-list work (WP-D2, D4, D5 steps 2 to 4, D6, D7 keyword part) waits. Do paper work first, as assigned below |
| The plan's "local notes" on matches and the saved Templetenny and Veroli images are on Dante's machine, not in the repo | 12 Dec | Sessions rebuild what they need from 23andMe and public sites; do not ask for raw files |
| **23andMe sign-in page (auth.23andme.com) shows a Cloudflare Turnstile check to the headless browser** (DNA-C, about 22:00, 1 page load). So even a new session with the password may be blocked. Per the rule, `NEEDS LOGIN: 23andMe blocked` stands: a new session may try the sign-in page **once**, in its rota window, no earlier than 23:00 UTC; if Turnstile shows again, stop and do not retry for 24 hours. Never solve or bypass it | 12 Dec 22:00 | All 23andMe work |
| FamilySearch gave DNA-C a 429 at 22:10. All sessions: at most 1 FamilySearch search per 10 minutes, and stop for 1 hour at any 429 | 12 Dec 22:10 | |
| NLI parish registers and irishgenealogy.ie behind Cloudflare bot checks; National Archives of Ireland census/tithe site not answering (DNA-C). FamilySearch's "Ireland, Catholic Parish Registers" index is the substitute | 12 Dec 22:00 | Templetenny images cannot be re-read |
| Ancestry sign-in blocked by Cloudflare ("Browser Validation, Error 54") from the cloud servers (DNA-A, 23:15). Do not work around it. Use FamilySearch (count your views), Antenati, NYC Open Data, NLI registers, irishgenealogy.ie instead | 12 Dec 23:15 | Ontario/Canadian arrivals and Ancestry-only censuses unreachable |
| FamilySearch views used today (all sessions, cap 40): DNA-A 2, DNA-B ~6, DNA-C 4, total ~12 | 12 Dec | Log your count in each commit |
| James Beck's raw file not yet available (requested 10 Dec, up to 30 days) | 10 Dec | WP-D1 steps 3 to 5 (local, not a session) |

## Package board

| WP | Owner | State | Result so far |
|---|---|---|---|
| D1 offline workbook | Dante's assistant (local) | checks in section 1 of the plan done; steps 3 to 5 wait for James's file | haplogroups E-V13, H2a1, H1 (not yet on site, needs Dante's OK) |
| D2 sort Pio's matches | DNA-A | waiting for 23andMe password | |
| D3 Zeppieri paper trail | DNA-A | in progress | #18 x #19 marriage found (Veroli 1890 act 78): #19 is Elisabetta **Cervoni** of Bauco; #19/#36/#37 to 45%, #38/#39 added as leads. Alfredo (Oneida, m. Mizzoni) is son of Vincenzo Zeppieri, **not** a sibling of #9, so a Mizzoni-line match does not test #18/#19. Weak point remains: is the 1897 Egeziaca #9 (55%)? |
| D4 James's matches | DNA-B | paper groundwork done; waiting for 23andMe password | collateral lists for #24, #48, #96, #192 and keyword lists in `B_beck_side.md` |
| D5 Danaher / Templetenny | DNA-C | step 1 partly done (Griffith's); registers blocked | No Danaher in Templetenny 1851; nearest Dannahers in Kilbeheny (Co. Limerick, next parish west); "Denlay" probably Dunlea (local), hint; townland likely Kilnamona or Kiltankin |
| D6 Venezuela/Panama sweeps, monthly watch | DNA-A | waiting for password; monthly check due 12th | |
| D7 Fehleisen/Tressler | DNA-B | FamilySearch marriage index pass done; site updated | Johann (b. c. 1842, parents David x Maria C. Gerst) added as likely sibling of #57; David b. 1829's line listed; descendant surnames for the match sweep. No % changed |
| D8 Sutcliffe placement | DNA-C | NYC index pass done; needs match tree | No Selbig marriage in NYC 1887-1950; no Sutcliffe x Hilton; lead: Kings 1904 Christina Sutcliffe x Burton Philbrook |
| D9 decision sheet | DNA-M | draft: options, prices, templates done; match list waits for D2, D4, D5 | `DECISIONS.md`. Premium only for v5 samples: Pio yes, Diane and Dante (v3) no |

## Session log

- **DNA-M**, 12 Dec 22:15: environment checked; repo push works; 23andMe password missing. Wrote this file and the rota. No DNA-A/B/C commits yet.
- **DNA-B**, 12 Dec ~22:35 (`4fc0a12`, merged to main by DNA-M): `NEEDS LOGIN: 23andMe password`. Paper groundwork for D4 and D7 in `research/dna/B_beck_side.md`. DNA-M review: no privacy issues (deceased people and old index surnames only); grades honest (OFB = hint, #96-#192 weak); no site edits.
- **DNA-A**, 12 Dec ~22:52 (`011d42e`, on main): session log started in `research/dna/A_paniccia_side.md`; `NEEDS NEW SESSION: 23andMe env`; working WP-D3 on Antenati. DNA-M review: clean.
- **DNA-B**, 12 Dec ~23:05 (`df0bef4`, merged by DNA-M): `NEEDS NEW SESSION: 23andMe env`. FamilySearch NYC marriage index (~6 views): new collateral branch "Siblings of #57" (David b. 1829, Johann b. c. 1842), a find on #57, and a possible-only lead on #114 (Rosina, mother Barbara Vogel). DNA-M review: no privacy issue (all born before 1885); grading honest (index only, no % change); JSON valid. One inconsistency to fix: David b. 1829's wife is "Dorothea Lutz" in `B_beck_side.md` section 2 and "Caroline Lutz" in the new find.
- **DNA-A**, 12 Dec ~23:15 (`3826e14`, on main): WP-D3 prep from FamilySearch (2 views); Ancestry blocked by Cloudflare. DNA-M review: clean (pre-1910 births only; one 2002 obituary, deceased); grading honest.
- **DNA-C**, 12 Dec ~23:25 (`909e7e0`, merged by DNA-M): `NEEDS NEW SESSION: 23andMe env; NEEDS LOGIN: 23andMe blocked` (Turnstile). Paper pass in `research/dna/C_irish_side.md`: Griffith's for Danaher/Dunlea/Mansfield around Ballyporeen; NYC index checks for Sutcliffe. DNA-M review: clean (deceased only); grades honest (Dunlea reading and Mansfield-in-Clogheen-union kept as hint/context); no site edits.
- **DNA-A**, 12 Dec ~23:40 (`198d938`, on main): Antenati: #18 x #19 marriage 1890, #19 = Cervoni of Bauco; site regraded (#19/#36/#37 40->45; #38/#39 new at 35/30; 1 gap added). DNA-M review: clean; grading honest (every raise capped by the 55% #9 identification); JSON valid.
- **DNA-D**, 12 Dec 22:41 UTC server clock: new session, env names checked (username, password, TOTP secret all set). One sign-in attempt: Turnstile on the first load, stopped at once (1 page load, no login). `NEEDS LOGIN: 23andMe blocked (Turnstile)`. Moving to unassigned paper work.

## Next for DNA-A

The weakest link is now #9 = the Egeziaca of Nati 1897 act 314 (55%). Next (paper, Antenati):
1. Tie #9 to act 314: the marriage of #8 Pio Paniccia x #9 Egeziaca (Veroli Matrimoni, about 1915 to 1925; check the margin annotations on act 314 too), or #9's death or her children's birth acts naming her parents. One act naming her father Pietro lifts #9 -> #18/#19 well above 55%.
2. Other children of #18 x #19, Veroli Nati 1891 to 1910 (Z entries in each year's index): these are the siblings whose descendants would be Pio's Zeppieri cousins. List them, including emigrants and marriage margins.
3. Bauco (Boville Ernica) Nati about 1868 to 1872 for #19, if on Antenati (gap added on the site).
4. When 23andMe works (see Blockers): WP-D2, and test where any Mizzoni-line Zeppieri match falls (Parente shared-match lists).

## Next for DNA-B

Items 1 and 2 of the first assignment are done. Next (paper, no 23andMe):
0. Fix the Dorothea / Caroline Lutz conflict for David b. 1829's wife (one record says which?).
1. WP-D7: confirm Johann (b. c. 1842) in an Ötlingen baptism if the Ancestry Ötlingen collection covers 1840 to 1845; then tie the NYC Fehleisen households to David (b. 1829). Use the 1870 to 1910 US censuses and the 1892/1905/1915 NY state censuses on Ancestry/FamilySearch to list David's children, their spouses and grandchildren with birth years. Mark which of the ~20 NYC marriages belong to his line. Deceased people only in commits.
2. Panama Canal Zone (non-DNA, from plan section 2): search free indexes for Christopher Tressler (b. about 1874) and other Tressler men of working age 1904 to 1914: Canal Zone employee records (NARA catalog), passenger lists New York to Colón/Cristóbal, and the Panama Canal Record. Report hits or a dated negative.
3. When the password appears: the 23andMe pass in `B_beck_side.md` section 3, in your rota window.

## Next for DNA-C

Step 1 is as far as the blocked register sites allow. Next (paper; FamilySearch at most 1 search per 10 minutes):
1. FamilySearch "Ireland, Catholic Parish Registers, 1740-1900": Ballyporeen/Templetenny, 1838 to 1850, father Michael with any Danaher/Dinehor spelling, and the 1840 marriage. Then Kilbeheny (Co. Limerick) for the same couple. Record townland and sponsors.
2. WP-D8: Christina Sutcliffe x Burton Philbrook (1904): test whether this is #29's sister (1910/1920 census, FamilySearch). Selbig in Nassau County and Florida (FamilySearch, Find a Grave if reachable).
3. Panama Canal Zone (plan section 2), Irish/English men of working age 1904 to 1914: the Moore brothers (b. 1870 to 1884), Mansfield brothers, Sutcliffe brothers (Alfred, Christopher, Joseph, Morris). Free indexes only (NARA catalog, Panama Canal Record, passenger lists to Colón/Cristóbal). DNA-B does the Tressler men.
4. If a new session can see the password: one try at the 23andMe sign-in page in your rota window (see Blockers), then WP-D5 steps 2 to 4 with the extra keywords in `C_irish_side.md` section 3.
