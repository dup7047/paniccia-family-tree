# DNA work status (kept by DNA-M)

Last updated: 13 Dec 2026, 00:00 UTC. Plan: `research/dna/DNA_PLAN.md`.

## Rules every session follows

- **Branch:** push to `main` if your session allows it, otherwise to your own `claude/*` branch; DNA-M reviews every push and merges clean work into `main`. Pull `main` before you start each round so you see this file. Use your prefix (`DNA-A:`, `DNA-B:`, `DNA-C:`, `DNA-D:`).
- **Privacy (public repo):** no match names, initials, usernames, profile IDs, photos or exact per-match figures. Use codes (P-01 Pio's list, D-01 Diane's, J-01 James's, T-01 Dante's) with a range ("about 0.5 to 1%", "3rd to 4th cousin") and the surnames and places in their trees. Keep the name-to-code map in your own session only. DNA-M removes leaks on sight.
- **Grading:** DNA alone = hint. DNA plus a documented path from a match to the named couple = probable. Proved needs the act. No regrade above the plan's suggested figures without that path written down.
- **Site edits:** line 219 of `index.html` (`const D=`) must stay valid JSON. Change `linkconf.pctov` and the person's `finds`; say what the evidence is.
- No messages, uploads, purchases or trials. FamilySearch: 40 views a day across all four sessions (assume 10 each).

## 23andMe: DNA-D only (from 13 Dec 00:00 UTC)

**DNA-D** (new session, can see the password) now owns **all** 23andMe match-list work. DNA-A, DNA-B and DNA-C do paper and record work only: do not open 23andMe, and stop adding `NEEDS NEW SESSION: 23andMe env` to commits.

- Cap 12 page loads an hour on the shared login: DNA-D up to 10, DNA-M 2 (spot-checks, usually unused). 20 to 30 s between loads.
- DNA-D tries the sign-in **once**. If Cloudflare Turnstile, a captcha, a 429 or an "unusual activity" notice shows: stop, commit `NEEDS LOGIN: 23andMe blocked`, no retry for 24 hours, and switch to paper work. Never solve or bypass a check.
- DNA-D writes match results to `research/dna/D_matches.md` by code only (P-xx Pio, D-xx Diane, J-xx James, T-xx Dante). The paper sessions work from that file.

## Blockers

| Blocker | Since | Effect |
|---|---|---|
| `TWENTYTHREEANDME_PASSWORD` not visible to DNA-A/B/C (env loads only at session start). **Resolved by DNA-D**, which can see it | 12 Dec 22:10 | none now for A/B/C |
| **DNA-D's one sign-in try, 12 Dec 22:41 UTC (server clock): Cloudflare Turnstile ("Performing security verification / Verify you are human") on the first page load, before any field was filled.** Not clicked, not solved, nothing entered; 1 page load. So the missing password was never the only problem: 23andMe's sign-in cannot be reached from these cloud servers. **`NEEDS LOGIN: 23andMe blocked`. No session opens 23andMe before 13 Dec 22:41 UTC.** Realistic routes: Dante signs in himself on his own computer and does the match-list steps (or exports/screenshots the lists for a session to code). Note: times written in this file run about 1 h 15 min ahead of the server clock | 12 Dec 22:41 | All 23andMe work (D2, D4, D5 steps 2-4, D6, D7 keywords, D8 tree). DNA-D switches to unassigned paper work |
| The plan's "local notes" on matches and the saved Templetenny and Veroli images are on Dante's machine, not in the repo | 12 Dec | Sessions rebuild what they need from 23andMe and public sites; do not ask for raw files |
| **23andMe sign-in page (auth.23andme.com) shows a Cloudflare Turnstile check to the headless browser** (DNA-C, about 22:00, 1 page load). So even a new session with the password may be blocked. DNA-D makes the one try (see above) | 12 Dec 22:00 | All 23andMe work |
| FamilySearch gave DNA-C a 429 at 22:10. All sessions: at most 1 FamilySearch search per 10 minutes, and stop for 1 hour at any 429 | 12 Dec 22:10 | |
| NLI parish registers and irishgenealogy.ie behind Cloudflare bot checks; National Archives of Ireland census/tithe site not answering (DNA-C). FamilySearch's "Ireland, Catholic Parish Registers" index is the substitute | 12 Dec 22:00 | Templetenny images cannot be re-read |
| Ancestry sign-in blocked by Cloudflare ("Browser Validation, Error 54") from the cloud servers (DNA-A, 23:15). Do not work around it. Use FamilySearch (count your views), Antenati, NYC Open Data, NLI registers, irishgenealogy.ie instead | 12 Dec 23:15 | Ontario/Canadian arrivals and Ancestry-only censuses unreachable |
| FamilySearch views used today (all sessions, cap 40; DNA-D 6): DNA-A 2, DNA-B ~6, DNA-C 4, total ~12 | 12 Dec | Log your count in each commit |
| James Beck's raw file not yet available (requested 10 Dec, up to 30 days) | 10 Dec | WP-D1 steps 3 to 5 (local, not a session) |

## Package board

| WP | Owner | State | Result so far |
|---|---|---|---|
| D1 offline workbook | Dante's assistant (local) | checks in section 1 of the plan done; steps 3 to 5 wait for James's file | haplogroups E-V13, H2a1, H1 (not yet on site, needs Dante's OK) |
| D2 sort Pio's matches | DNA-D (23andMe), DNA-A (paper) | waiting for DNA-D | |
| D3 Zeppieri paper trail | DNA-A | in progress | #18 x #19 marriage found (Veroli 1890 act 78): #19 is Elisabetta **Cervoni** of Bauco; #19/#36/#37 to 45%, #38/#39 added as leads. Alfredo (Oneida, m. Mizzoni) is son of Vincenzo Zeppieri, **not** a sibling of #9, so a Mizzoni-line match does not test #18/#19. Weak point remains: is the 1897 Egeziaca #9 (55%)? |
| D4 James's matches | DNA-D (23andMe), DNA-B (paper) | paper groundwork done; waiting for DNA-D | collateral lists for #24, #48, #96, #192 and keyword lists in `B_beck_side.md` |
| D5 Danaher / Templetenny | DNA-C (paper), DNA-D (steps 2-4) | step 1 partly done (Griffith's); registers blocked | No Danaher in Templetenny 1851; nearest Dannahers in Kilbeheny (Co. Limerick, next parish west); "Denlay" probably Dunlea (local), hint; townland likely Kilnamona or Kiltankin |
| D6 Venezuela/Panama sweeps, monthly watch | DNA-D (23andMe), DNA-A (paper) | waiting for DNA-D; monthly check due 12th | |
| D7 Fehleisen/Tressler | DNA-B (paper), DNA-D (keywords) | FamilySearch marriage index pass done; site updated | Johann (b. c. 1842, parents David x Maria C. Gerst) added as likely sibling of #57; David b. 1829's line listed; descendant surnames for the match sweep. No % changed |
| D8 Sutcliffe placement | DNA-C (paper), DNA-D (match tree) | NYC index pass done; needs match tree | No Selbig marriage in NYC 1887-1950; no Sutcliffe x Hilton; lead: Kings 1904 Christina Sutcliffe x Burton Philbrook |
| D9 decision sheet | DNA-M | draft: options, prices, templates done; match list waits for D2, D4, D5 | `DECISIONS.md`. Premium only for v5 samples: Pio yes, Diane and Dante (v3) no |

## Session log

- **DNA-M**, 12 Dec 22:15: environment checked; repo push works; 23andMe password missing. Wrote this file and the rota. No DNA-A/B/C commits yet.
- **DNA-B**, 12 Dec ~22:35 (`4fc0a12`, merged to main by DNA-M): `NEEDS LOGIN: 23andMe password`. Paper groundwork for D4 and D7 in `research/dna/B_beck_side.md`. DNA-M review: no privacy issues (deceased people and old index surnames only); grades honest (OFB = hint, #96-#192 weak); no site edits.
- **DNA-A**, 12 Dec ~22:52 (`011d42e`, on main): session log started in `research/dna/A_paniccia_side.md`; `NEEDS NEW SESSION: 23andMe env`; working WP-D3 on Antenati. DNA-M review: clean.
- **DNA-B**, 12 Dec ~23:05 (`df0bef4`, merged by DNA-M): `NEEDS NEW SESSION: 23andMe env`. FamilySearch NYC marriage index (~6 views): new collateral branch "Siblings of #57" (David b. 1829, Johann b. c. 1842), a find on #57, and a possible-only lead on #114 (Rosina, mother Barbara Vogel). DNA-M review: no privacy issue (all born before 1885); grading honest (index only, no % change); JSON valid. One inconsistency to fix: David b. 1829's wife is "Dorothea Lutz" in `B_beck_side.md` section 2 and "Caroline Lutz" in the new find.
- **DNA-A**, 12 Dec ~23:15 (`3826e14`, on main): WP-D3 prep from FamilySearch (2 views); Ancestry blocked by Cloudflare. DNA-M review: clean (pre-1910 births only; one 2002 obituary, deceased); grading honest.
- **DNA-C**, 12 Dec ~23:25 (`909e7e0`, merged by DNA-M): `NEEDS NEW SESSION: 23andMe env; NEEDS LOGIN: 23andMe blocked` (Turnstile). Paper pass in `research/dna/C_irish_side.md`: Griffith's for Danaher/Dunlea/Mansfield around Ballyporeen; NYC index checks for Sutcliffe. DNA-M review: clean (deceased only); grades honest (Dunlea reading and Mansfield-in-Clogheen-union kept as hint/context); no site edits.
- **DNA-A**, 12 Dec ~23:40 (`198d938`, on main): Antenati: #18 x #19 marriage 1890, #19 = Cervoni of Bauco; site regraded (#19/#36/#37 40->45; #38/#39 new at 35/30; 1 gap added). DNA-M review: clean; grading honest (every raise capped by the 55% #9 identification); JSON valid.
- **Other session** (not DNA), `2f1033f` 22:40: empty `DONE:` commit from the earlier Irish/NY research session. No file changes; nothing to review.
- **DNA-M**, 13 Dec 00:00: DNA-D added; all 23andMe work moved to DNA-D.
- **DNA-D**, 12 Dec 22:41 UTC server clock (`DNA-D: NEEDS LOGIN`): env names checked (username, password, TOTP secret all set). One sign-in try: Turnstile on the first load; stopped at once. Now on paper work: Venezuela records route for #4 Umberto (WP-D6 paper part).
- **DNA-D**, 12 Dec ~23:40 UTC server clock: WP-D6 records side for #4's Venezuela years (`D_matches.md`). FamilySearch (6 views): about 100 Paniccia entries in Venezuela (pre-war Lara group in Duaca/Barquisimeto with Colagiacomo, Testani, Fiacco; later Caracas/Valencia group), **none is #4 and none names a father Umberto Paniccia**. Dated negative added to #4's finds (`unverified`, no % change). New sweep keywords: Duaca, Barquisimeto, Lara, Colagiacomo, Testani, Fiacco. CISEI has no 1950s Venezuela coverage.

## Next for DNA-A

The weakest link is now #9 = the Egeziaca of Nati 1897 act 314 (55%). Next (paper, Antenati):
1. Tie #9 to act 314: the marriage of #8 Pio Paniccia x #9 Egeziaca (Veroli Matrimoni, about 1915 to 1925; check the margin annotations on act 314 too), or #9's death or her children's birth acts naming her parents. One act naming her father Pietro lifts #9 -> #18/#19 well above 55%.
2. Other children of #18 x #19, Veroli Nati 1891 to 1910 (Z entries in each year's index): these are the siblings whose descendants would be Pio's Zeppieri cousins. List them, including emigrants and marriage margins.
3. Bauco (Boville Ernica) Nati about 1868 to 1872 for #19, if on Antenati (gap added on the site).

## Next for DNA-B

Items 1 and 2 of the first assignment are done. Next (paper, no 23andMe):
0. Fix the Dorothea / Caroline Lutz conflict for David b. 1829's wife (one record says which?).
1. WP-D7: confirm Johann (b. c. 1842) in an Ötlingen baptism if the Ancestry Ötlingen collection covers 1840 to 1845; then tie the NYC Fehleisen households to David (b. 1829). Use the 1870 to 1910 US censuses and the 1892/1905/1915 NY state censuses on Ancestry/FamilySearch to list David's children, their spouses and grandchildren with birth years. Mark which of the ~20 NYC marriages belong to his line. Deceased people only in commits.
2. Panama Canal Zone (non-DNA, from plan section 2): search free indexes for Christopher Tressler (b. about 1874) and other Tressler men of working age 1904 to 1914: Canal Zone employee records (NARA catalog), passenger lists New York to Colón/Cristóbal, and the Panama Canal Record. Report hits or a dated negative.

## Next for DNA-C

Step 1 is as far as the blocked register sites allow. Next (paper; FamilySearch at most 1 search per 10 minutes):
1. FamilySearch "Ireland, Catholic Parish Registers, 1740-1900": Ballyporeen/Templetenny, 1838 to 1850, father Michael with any Danaher/Dinehor spelling, and the 1840 marriage. Then Kilbeheny (Co. Limerick) for the same couple. Record townland and sponsors.
2. WP-D8: Christina Sutcliffe x Burton Philbrook (1904): test whether this is #29's sister (1910/1920 census, FamilySearch). Selbig in Nassau County and Florida (FamilySearch, Find a Grave if reachable).
3. Panama Canal Zone (plan section 2), Irish/English men of working age 1904 to 1914: the Moore brothers (b. 1870 to 1884), Mansfield brothers, Sutcliffe brothers (Alfred, Christopher, Joseph, Morris). Free indexes only (NARA catalog, Panama Canal Record, passenger lists to Colón/Cristóbal). DNA-B does the Tressler men.

## Next for DNA-D

All page loads within the cap above; one sign-in try only. In this order:
1. Sign in once. Note which profiles the account holds (Pio, Diane, Dante, James?) and, for James, whether the raw-data download is requested or ready (report only, do not download).
2. Control test of the match search box on Pio's list ("Veroli"; expect at least 3 hits). If it does not search profile text, sweep by paging instead.
3. **WP-D2** (Pio): relatives in common for the three Parente cousins -> Umberto side; then the top Zeppieri, Recine and De Persis/Notarnicola matches. Tag the top 60. Keyword counts: Scifelli, Giglio, Sant'Angelo, Alatri, Ripi, Arnara, Torrice, Cerroni, **Cervoni, Bauco, Boville**, Campoli, Testa, Sirizzotti, Palma, Tulli, **Mizzoni, Mastronardi, Valeri**. Note which Zeppieri matches are Mizzoni-line (they do not test #18/#19; see `A_paniccia_side.md`).
4. **WP-D4** (James, if on the account): split Beck vs Marinyak/Rieder, keywords in `B_beck_side.md` section 1.
5. **WP-D5 steps 2 to 4** (Diane): keywords in the plan plus `C_irish_side.md` section 3 (Dunlea, Kilbeheny, Kilnamona, Kiltankin, Clogheen, Newcastle).
6. **WP-D7** keywords on Diane's list (`B_beck_side.md` section 2, incl. Kurz, Voege, Wolff, Sinzinger, Dambmann, Boll, Spath). **WP-D8**: the Sutcliffe match's tree (Hilton, Selbig).
7. **WP-D6** sweeps (Venezuela, Panama) and the 12th-of-month new-match check.

Write results to `research/dna/D_matches.md` by code only, with relationship range and tree surnames/places. Never names, initials, usernames, IDs, photos or exact per-match figures.
