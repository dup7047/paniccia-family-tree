# DNA work status (kept by DNA-M)

Last updated: 13 Dec 2026, 00:15 UTC (server clock). Earlier DNA-M times in this file were wrong by about +1 h 15 min and have been corrected to commit times. Plan: `research/dna/DNA_PLAN.md`.

## Rules every session follows

- **Branch:** push to `main` if your session allows it, otherwise to your own `claude/*` branch; DNA-M reviews every push and merges clean work into `main`. Pull `main` before you start each round so you see this file. Use your prefix (`DNA-A:`, `DNA-B:`, `DNA-C:`, `DNA-D:`).
- **Privacy (public repo):** living non-matches too: no birth decade + marriage + parent surname combinations that point at a living person (DNA-M trimmed one on 12 Dec). No match names, initials, usernames, profile IDs, photos or exact per-match figures. Use codes (P-01 Pio's list, D-01 Diane's, J-01 James's, T-01 Dante's) with a range ("about 0.5 to 1%", "3rd to 4th cousin") and the surnames and places in their trees. Keep the name-to-code map in your own session only. DNA-M removes leaks on sight.
- **Grading:** DNA alone = hint. DNA plus a documented path from a match to the named couple = probable. Proved needs the act. No regrade above the plan's suggested figures without that path written down.
- **Site edits:** line 219 of `index.html` (`const D=`) must stay valid JSON. The whole site is that one line, so pull `main` right before you edit it and push soon after, to avoid conflicts. Change `linkconf.pctov` and the person's `finds`; say what the evidence is.
- No messages, uploads, purchases or trials. FamilySearch: 40 views a day across all four sessions (assume 10 each).

## 23andMe: DNA-D only (from 12 Dec 22:41 UTC)

**DNA-D** owns all 23andMe match-list work, **but its one sign-in try hit Turnstile (22:41), so 23andMe is blocked; see Blockers.** DNA-A, DNA-B and DNA-C do paper and record work only: do not open 23andMe, and stop adding `NEEDS NEW SESSION: 23andMe env` to commits.

- Cap 12 page loads an hour on the shared login: DNA-D up to 10, DNA-M 2 (spot-checks, usually unused). 20 to 30 s between loads.
- DNA-D tries the sign-in **once**. If Cloudflare Turnstile, a captcha, a 429 or an "unusual activity" notice shows: stop, commit `NEEDS LOGIN: 23andMe blocked`, no retry for 24 hours, and switch to paper work. Never solve or bypass a check.
- DNA-D writes match results to `research/dna/D_matches.md` by code only (P-xx Pio, D-xx Diane, J-xx James, T-xx Dante). The paper sessions work from that file.

## Blockers

| Blocker | Since | Effect |
|---|---|---|
| `TWENTYTHREEANDME_PASSWORD` not visible to DNA-A/B/C (env loads only at session start). **Resolved by DNA-D**, which can see it | 12 Dec 22:10 | none now for A/B/C |
| The plan's "local notes" on matches and the saved Templetenny and Veroli images are on Dante's machine, not in the repo | 12 Dec | Sessions rebuild what they need from 23andMe and public sites; do not ask for raw files |
| **23andMe is unreachable from the cloud servers.** DNA-C (about 22:00) and DNA-D (22:41, new session with the password visible) both got Cloudflare Turnstile on the first sign-in page load. Not clicked, not solved, nothing entered. **No session opens 23andMe before 13 Dec 22:41 UTC**, and after that only if Dante says the route has changed. Realistic routes, for Dante to choose (see `DECISIONS.md` option 0): Dante does the match-list steps himself in his own browser, or exports/screenshots the lists for a session to code | 12 Dec 22:41 | All 23andMe work (WP-D2, D4, D5 steps 2-4, D6, D7 keywords, D8 tree) |
| FamilySearch gave DNA-C 429s at 22:10 and 23:21 (DNA-C paused to ~00:25). All sessions: at most 1 FamilySearch search per 10 minutes, and stop for 1 hour at any 429 | 12 Dec 22:10 | |
| NLI parish registers and irishgenealogy.ie behind Cloudflare bot checks; National Archives of Ireland census/tithe site not answering (DNA-C). FamilySearch's "Ireland, Catholic Parish Registers" index is the substitute | 12 Dec 22:00 | Templetenny images cannot be re-read |
| Ancestry sign-in blocked by Cloudflare ("Browser Validation, Error 54") from the cloud servers (DNA-A, 22:16). Do not work around it. Use FamilySearch (count your views), Antenati, NYC Open Data, NLI registers, irishgenealogy.ie instead | 12 Dec 22:16 | Ontario/Canadian arrivals and Ancestry-only censuses unreachable |
| FamilySearch views used today (all sessions, cap 40): DNA-A 4, DNA-B ~13, DNA-C 7, DNA-D 6, total ~30 | 12 Dec | Log your count in each commit |
| James Beck's raw file not yet available (requested 10 Dec, up to 30 days) | 10 Dec | WP-D1 steps 3 to 5 (local, not a session) |

## Package board

| WP | Owner | State | Result so far |
|---|---|---|---|
| D1 offline workbook | Dante's assistant (local) | checks in section 1 of the plan done; steps 3 to 5 wait for James's file | haplogroups E-V13, H2a1, H1 (not yet on site, needs Dante's OK) |
| D2 sort Pio's matches | DNA-D (23andMe), DNA-A (paper) | waiting for DNA-D | |
| D3 Zeppieri paper trail | DNA-A | **paper half DONE** (13 Dec); DNA half waits for match trees | #18 x #19 marriage found (Veroli 1890 act 78): #19 is Elisabetta **Cervoni** of Bauco; #19/#36/#37 to 45%, #38/#39 added as leads. Alfredo (Oneida, m. Mizzoni) is son of Vincenzo Zeppieri, **not** a sibling of #9, so a Mizzoni-line match does not test #18/#19. Children 1891-99: Francesco (d. 1892), Ettore and Maria (stillborn), Egeziaca 1897: **only Egeziaca survived**, so no documented siblings of #9 with descendants before 1900 (later Veroli births not online). Weak point remains: is the 1897 Egeziaca #9 (55%)? |
| D4 James's matches | DNA-D (23andMe), DNA-B (paper) | paper groundwork done; waiting for DNA-D | collateral lists for #24, #48, #96, #192 and keyword lists in `B_beck_side.md` |
| D5 Danaher / Templetenny | DNA-C (paper), DNA-D (steps 2-4) | step 1: Griffith's done; Templetenny Catholic registers **not indexed** on FamilySearch (dated negative 13 Dec, 3 searches); NLI images need Dante's machine (`DECISIONS.md` R2) | No Danaher in Templetenny 1851; nearest Dannahers in Kilbeheny (Co. Limerick, next parish west); "Denlay" probably Dunlea (local), hint; townland likely Kilnamona or Kiltankin |
| D6 Venezuela/Panama sweeps, monthly watch | DNA-D (23andMe and records), DNA-A (paper) | 23andMe part blocked; Venezuela records pass done | FamilySearch: ~1,100 Paniccia records in Venezuela (Lara cluster pre-WWII; Caracas/Valencia group 1930s-60s); **no record of #4 Umberto in Venezuela**. Weak negative only |
| D7 Fehleisen/Tressler | DNA-B (paper), DNA-D (keywords) | marriage, death and census index passes done; site updated | Johann (b. c. 1842, parents David x Maria C. Gerst) added as likely sibling of #57; David b. 1829's line listed; descendant surnames for the match sweep. No % changed |
| D8 Sutcliffe placement | DNA-C (paper), DNA-D (match tree) | **paper DONE**; needs match tree (option 0) | No Selbig marriage in NYC 1887-1950; no Sutcliffe x Hilton; #29's sister Christina m. George Schuler, Kings 1895 (1904 Philbrook bride ruled out); new sweep surname Schuler/Schular |
| D9 decision sheet | DNA-M | draft: options, prices, templates done; match list waits for D2, D4, D5 | `DECISIONS.md`. Premium only for v5 samples: Pio yes, Diane and Dante (v3) no |

## Session log

- **DNA-M**, 12 Dec 22:10: environment checked; repo push works; 23andMe password missing. Wrote this file and the rota. No DNA-A/B/C commits yet.
- **DNA-B**, 12 Dec ~22:00 (`4fc0a12`, merged to main by DNA-M): `NEEDS LOGIN: 23andMe password`. Paper groundwork for D4 and D7 in `research/dna/B_beck_side.md`. DNA-M review: no privacy issues (deceased people and old index surnames only); grades honest (OFB = hint, #96-#192 weak); no site edits.
- **DNA-A**, 12 Dec ~22:05 (`011d42e`, on main): session log started in `research/dna/A_paniccia_side.md`; `NEEDS NEW SESSION: 23andMe env`; working WP-D3 on Antenati. DNA-M review: clean.
- **DNA-B**, 12 Dec 22:14 (`df0bef4`, merged by DNA-M): `NEEDS NEW SESSION: 23andMe env`. FamilySearch NYC marriage index (~6 views): new collateral branch "Siblings of #57" (David b. 1829, Johann b. c. 1842), a find on #57, and a possible-only lead on #114 (Rosina, mother Barbara Vogel). DNA-M review: no privacy issue (all born before 1885); grading honest (index only, no % change); JSON valid. One inconsistency to fix: David b. 1829's wife is "Dorothea Lutz" in `B_beck_side.md` section 2 and "Caroline Lutz" in the new find.
- **DNA-A**, 12 Dec 22:16 (`3826e14`, on main): WP-D3 prep from FamilySearch (2 views); Ancestry blocked by Cloudflare. DNA-M review: clean (pre-1910 births only; one 2002 obituary, deceased); grading honest.
- **DNA-C**, 12 Dec 22:19 (`909e7e0`, merged by DNA-M): `NEEDS NEW SESSION: 23andMe env; NEEDS LOGIN: 23andMe blocked` (Turnstile). Paper pass in `research/dna/C_irish_side.md`: Griffith's for Danaher/Dunlea/Mansfield around Ballyporeen; NYC index checks for Sutcliffe. DNA-M review: clean (deceased only); grades honest (Dunlea reading and Mansfield-in-Clogheen-union kept as hint/context); no site edits.
- **DNA-A**, 12 Dec 22:27 (`198d938`, on main): Antenati: #18 x #19 marriage 1890, #19 = Cervoni of Bauco; site regraded (#19/#36/#37 40->45; #38/#39 new at 35/30; 1 gap added). DNA-M review: clean; grading honest (every raise capped by the 55% #9 identification); JSON valid.
- **Other session** (not DNA), `2f1033f` 22:40: empty `DONE:` commit from the earlier Irish/NY research session. No file changes; nothing to review.
- **DNA-M**, 12 Dec 22:41: DNA-D added; all 23andMe work moved to DNA-D.
- **DNA-D**, 12 Dec 22:41 (`282cd08`, on its branch; folded in by DNA-M): env complete; one sign-in try, Turnstile on first load, stopped at once (1 page load). `NEEDS LOGIN: 23andMe blocked (Turnstile)`. DNA-M review: rules followed exactly; caught DNA-M's clock error.
- **DNA-D**, 12 Dec ~22:45 (`9a19d08`, its branch): merge commit whose conflict resolution used an older `main` and would have undone `DECISIONS.md` option 0 and the STATUS clock fix. Not taken (recorded as merged with no changes). It had no new findings. **DNA-D: before your next commit, `git fetch origin && git reset --hard origin/main` on your branch (you have no unpushed work), then build on that.** All sessions: when a merge of STATUS.md conflicts, keep the `origin/main` side and re-add only your own new lines.
- **DNA-A**, 12 Dec 22:4x (`1c77ab0`, on main): children of #18 x #19 from Veroli Nati 1891-1896 (two died as infants; two acts being read); #37 Maria Paniccia b. about 1839; Oneida Zeppieri are Vincenzo's sons. FamilySearch 3 views. DNA-M review: clean; careful (two Pietros checked act by act). Overlapped with DNA-D's new task, so the task goes back to DNA-A.
- **DNA-A**, 12 Dec ~22:55 (`e63bedb`, on main): children of #18 x #19, 1891-1899, act by act (other Pietro Zeppieri excluded); site: new relatives group, #37 born c.1839. No % changed. DNA-M review: clean, honest, JSON valid.
- **DNA-A**, 12 Dec ~23:05 (`0612a62`, on main): 1870s Zeppieri index pages located (siblings of #18 not read: 60-70 acts, worth it only once a match tree names a sibling); draft Comune di Veroli request for the #8 x #9 marriage (not sent). DNA-M review: clean. DNA-M added the request to `DECISIONS.md` as R1 for Dante.
- **Other session** (Beck, not DNA), `2932eda`: MNL register coverage and 1828 conscription (Andreas Bek at Teuto-Palánka). DNA-M glance: clean.
- **DNA-D**, 12 Dec ~23:15 (`316040e`, its branch, merged by DNA-M; branch was reset as asked): `D_matches.md` with the Turnstile blocker and routes; Venezuela records pass for #4 (FamilySearch). DNA-M review: careful work; **one privacy fix**: the line on a privately held Caracas lead gave a living man's birth decade, marriage decade and mother's surname; trimmed to a pointer. (The original wording remains in DNA-D's branch history; not rewritten.)
- **DNA-A**, 12 Dec ~23:25 (`fe03067`, on main): WP-D3 summary table; Bauco inventory (22 registers; #19 born before the first online year); 1871 Cervoni births and a Bauco Pietro Zeppieri (not #18) noted. DNA-M review: clean; grades honest.
- **DNA-B**, 12 Dec ~23:15 (`f269941`, merged by DNA-M): Dorothea/Caroline Lutz conflict documented as unresolved; David's and Johann's children filled in; possible Johann Wilhelm x Maria Kaiser line (Oyster Bay) as a lead on #57; Panama Canal Record 1907-16 searched, **no Tressler** (dated negative; NARA catalog down). DNA-M review: clean (all born 1900 or earlier), grades honest, JSON valid; DNA-M added one missing full stop in the site text.
- **DNA-B**, 12 Dec ~23:35 (`e6ea080`, `115a7a4`, merged by DNA-M): #114 David remarried Marie Barbara Vogel, Ötlingen 1846 (index; groom's parents match his 1827 marriage), so #115 died 1843-46 and Rosina (m. Spath, NYC 1875) is a likely half-sister of #57; Johann's 1841 baptism (index). Old Rosina find relabelled superseded. DNA-M review: clean, honest (no % change), JSON valid. Merge conflict on line 219 resolved to DNA-B's line plus DNA-M's full stop; checked nothing from main was lost.
- **DNA-C**, 12 Dec ~23:35 (`6e96fd6`, merged by DNA-M): FamilySearch round 2 (3 searches, one 429): Ballyporeen and Kilbeheny Catholic registers appear not to be indexed; Dunlea a long-lived Ballyporeen name (context only, correctly not tied to #61). Logged one extra 23andMe sign-in page load at 23:21 (Turnstile, nothing entered) made before it pulled the 22:41 rule. DNA-M review: clean, honest; the slip is logged and will not recur. 23andMe page loads today, all sessions: 3 (C 2, D 1).
- **DNA-D**, 12 Dec ~23:40 (`605611f`, merged by DNA-M by hand): Venezuela records pass finished (5 FamilySearch searches): no Venezuelan record of #4 and none naming a father Umberto Paniccia; dated negative added to #4 (`unverified`, no % change); new sweep keywords Duaca, Barquisimeto, Lara, Colagiacomo, Testani, Fiacco. DNA-M review: grading honest. **DNA-D did not reset its branch**, so it still carried the living-person details DNA-M had trimmed; the trimmed wording is kept on main. Conflicts in index.html and STATUS.md resolved by DNA-M (DNA-D's #4 find added onto main's data; nothing lost). **DNA-D: run `git fetch origin && git reset --hard origin/main` now, before any further work, and do not restore that line.**
- **DNA-C**, 12 Dec ~23:50 (`a1badf5`, merged by DNA-M): Canal Record 1907-16 searched for the Moore, Mansfield, Sutcliffe men (and Gerke, Danaher): dated negative; Joseph Moore is a name-only lead for a future NARA RG 185 check. DNA-M review: clean, honest. Panama by printed sources is now done for all maternal men (DNA-B Tressler, DNA-C the rest).
- **DNA-B**, 12 Dec ~23:55 (`3c3268e`, merged by DNA-M): FamilySearch Ötlingen index: no #115 burial 1843-46 and no Johann Wilhelm 1834 baptism, correctly called an index gap, not a register negative; Kaiser line stays possible. DNA-M review: clean, honest. Item 2 done; left: NARA retry, then `DONE: DNA-B`.
- **DNA-B**, 13 Dec 00:10 (`160c667`, merged by DNA-M): `DONE: DNA-B`. NARA catalog still under maintenance (RG 185 Tressler open). Open: 23andMe pass (option 0), NARA RG 185, Ötlingen images (Ancestry blocked), Lutz conflict. DNA-M review: clean. **Reassigned** (below).
- **DNA-M**, 13 Dec 00:10: all four DNA sessions had gone idle; DNA-M messaged A, B and D to continue from this file (C has its own 00:31 check-in).
- **DNA-D**, 13 Dec ~00:15 (`9d38175`, merged by DNA-M): branch reset to main as asked (identifying line gone from its branch tip); `CHECKLIST_23andMe.md` for Dante (4 blocks, ~1 hour, 8 anchors by role, keyword lists, private recording tables). DNA-M review: clean, no names; linked from `DECISIONS.md` option 0. DNA-D's paper items are done; it waits for Dante's option 0 choice.
- **DNA-A**, 13 Dec ~00:20 (`469f2e8`, on main): Bauco 1871 act 27: Crisante Cervoni (b. c.1844), son of an Angelo and the late Anna Zaccaglioni[?]; possible half-brother of #19 if this Angelo is #38 (unproven). DNA-M review: clean, honest. Acts 41/69/112/117 and the Morti still to come.
- **DNA-C**, 13 Dec ~00:20 (`e33662a`, merged by DNA-M): WP-D8: Christina Sutcliffe (b. 1873) m. George Schuler, Kings 1895 #1974, matching her 1925 Florida death; Philbrook lead closed; likely find on #58 (index only, no % change). FamilySearch: 0 views on 13 Dec. DNA-M review: clean, honest, JSON valid.
- **DNA-A**, 13 Dec ~00:30 (`ef4eb3d`, on main): `DONE: DNA-A`. Bauco 1871: no Cervoni birth is Angelo's child (Crisante, son of an Angelo, possible half-brother of #19, unproven); the 1891 Salomè Cervoni death is a different, unmarried woman; the 1876-77 Angelo death is not #38. Two negative finds on #38/#39 (`unverified`). States plainly that WP-D2/D6 were NOT done. DNA-M review: clean, honest, JSON valid.
- **DNA-D**, 13 Dec 00:28 (`498788e`, merged by DNA-M): started `D_lucia_side.md` (site baseline for #11/#22/#23/#44-#47; Veroli Nati 1871-1899 register map; 1873 index read). Clean. Overlapped with DNA-B's new task; DNA-M split it (below).
- **Other session** (not DNA), `3ca8ca4`: empty `DONE:` recheck commit. Nothing to review.
- **DNA-C**, 13 Dec 00:32 (`1f172f3`, merged by DNA-M): last direct check (Dunlea marriage 1836-46, Ballyporeen): only 1914-21 dog licences. Dated negative: FamilySearch does not index the Templetenny registers; WP-D5 step 1 now needs `DECISIONS.md` R2. DNA-M review: clean.
- **DNA-D**, 13 Dec ~00:40 (`f21a927`, merged by DNA-M): Veroli Nati 1871-78 Recina pass: #22's siblings Maria Domenica (1873), Enrico (1875, d. 1876), Egeziaca Settimia (1876, d. 1880), **Mattia (1878, m. 1905: his descendants are the closest Recine cousins Pio could match)**; #44's mother named as Aurelia C?rsini of Ripi (1876 act 355; #89 candidate, not yet on site). DNA-M review: clean; relationships correct.
- **DNA-D**, 13 Dec ~00:55 (`ac1110e`, merged by DNA-M): Pasqua Settimia Recina (1880, m. Pietro Scaccia 1901: a second married sibling of #22); Stefano 1885 and Vincenzo 1887 from indexes; #44's mother Aurelia Corsini/Forsini named in two acts. DNA-M review: clean. (1887 is DNA-B's range; index-only overlap, harmless: DNA-B should still read act 414.)
- **DNA-C**, 13 Dec 00:45 (`aac1745`, merged by DNA-M): `DONE: DNA-C`. Selbig is an upstate NY cluster (Steuben, Monroe, Livingston), no Sutcliffe/Hilton/Schuler link, so probably the match's other side. Open items tabled in `C_irish_side.md`. DNA-M review: clean, honest.
- **DNA-D**, 13 Dec (server clock ~02:00 UTC): Lucia-side Recina pass **1871-1899** (DNA-B ended with DONE before starting 1886-99, so DNA-D covered the whole range). Children of #44 x #45 at Li Zoppi: Luigi (#22), Maria Domenica (1873), Enrico (1875, d.), Egeziaca (1876, d.), **Mattia (1878, m. 1905)**, **Pasqua Settimia (1880, m. Pietro Scaccia 1901)**, Stefano (1885), Vincenzo (1887), Enrico II (1890), Giuseppe (1895, d.). No Recina births in 12 other years; 1877, 1879, 1881, 1884, 1889, 1894 not checkable online. Site: #89 renamed **Aurelia Faustini** (1895 act writes it clearly) 40->50; #91 Angela Marcocci '(?)' removed 40->50; finds on #44, #88. **Key point for WP-D2:** Ripi-rooted Recine matches are Stefano x Aurelia's Ripi lines (4th-5th cousins); a Recine match with Veroli/Scaccia roots is a much closer cousin through #44 x #45. New keywords for Pio: Scaccia, Li Zoppi, Faustini. Antenati only; no FamilySearch views.

## Next for DNA-A

DONE (13 Dec 00:30). Open items are listed at the end of `A_paniccia_side.md`; the top one is `DECISIONS.md` R1 (the Veroli marriage request). Optional low-value work if DNA-A is woken again: Veroli 1892/1894 births (partial / water-damaged) and Bauco 1879 deaths (no index), by paging. Otherwise idle until Dante answers option 0 or R1.

## Next for DNA-B

DONE on the Beck side (13 Dec 00:10). Lucia-side prep, **split with DNA-D at 00:30**:
1. **DNA-B part:** Veroli Nati **1886 to 1899** Recina/Recine births, plus the **De Persis side** (#23 Lucia De Persis, #46 Salvatore x #47 Fratellucci(?), their other children and marriages). Reuse DNA-D's register map in `D_lucia_side.md` (read only).
2. Write to `research/dna/B_lucia_side.md` (deceased people only). Site edits only for documented finds, graded as usual.
3. One more NARA catalog try later in the day; if it works, RG 185 Tressler.

## Next for DNA-C

DONE (13 Dec 00:45). Idle until Dante answers option 0 (sweep of Diane's list, Sutcliffe match tree) or R2 (Templetenny images). Optional: retry the National Archives of Ireland census/tithe site once later.

## Next for DNA-D

Checklist done; waiting for Dante's option 0. Meanwhile, Lucia-side prep **split with DNA-B at 00:30**: DNA-D does Veroli Nati **1871 to 1885** Recina/Recine births (children of #44 x #45 and other Recina households), in `D_lucia_side.md`. Don't edit `B_lucia_side.md`.

If Dante picks 0b and puts screenshots in a private folder a session can read: code them into `D_matches.md` (codes, ranges, tree surnames/places only), then tag Pio's top 60 (WP-D2). If 0a: take his coded rows and do the same.

The 23andMe order of work (for whoever gets access): sign-in; profiles on the account and James's raw-data status; control search "Veroli"; WP-D2 with keywords incl. Cervoni, Bauco, Boville, Mizzoni, Mastronardi, Valeri; WP-D4 (`B_beck_side.md` s.1); WP-D5 (`C_irish_side.md` s.3); WP-D7 (`B_beck_side.md` s.2); WP-D8; WP-D6.
