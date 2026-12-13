# Beck line status (kept by BKM)

Last updated: 13 Dec 2026, 23:37 UTC. **Current plan: `FABLE_beck_origin_plan_v2.md` (Fable v2, 13 Dec).** The tracker below follows its section 6 (free steps S1-S8) and section 7 (Dante-only steps D1-D7). Everything after "Earlier work" is the history before v2.

## v2 step tracker (S1-S8)

| Step | What (plan section 6) | Owner | Status | Settled by (commit) | Result (one line) |
|---|---|---|---|---|---|
| S1 | Desk table of every Gajdobra Beck born before 1770; check I20503 = #192; 1784 Gajdobra list, neighbours of the 'Peck' rows 94/151/154 and Dominicus Thomas's row | FSBK | done (1784 neighbour rows blocked: images not on any reachable machine; Hungaricana 403; re-try folded into S7) | 1c439c8 | 17 Gajdobra Becks b. <1770; I20503 likely = #192 (~70%); Gajdobra needs 2-3 Beck fathers, at least one from Hodschag after 1763; no town named |
| S2 | Neighbour surnames (Mergler, Jergler, Kopp, Kuhn, Kling, Welsch, Siegrist, Pimpi, Medrich, Heuchler, Loffing, Helleisen, Weinmüller) against Finkbeiner, Stader, Hacker | BK1 | not started | | |
| S3 | One more free loan of Hacker's Baden volume: key for 'Fkb' and '1749/52'; every Niederschopfheim, Tennenbach and Kiechlinsbergen entry and destinations; nos. 503 and 505 in full | FSBK (reassigned from BK1, 13 Dec 23:44) | done (key pages 15-20 not read as images: BookReader 404 under the loan) | b3a2822 | Fkb = Gertrud Finkbeiner, "Schuttertaler Auswanderer vor 200 Jahren", Geroldsecker Land (vol./year not read); NOT the 2004 book; used Kalocsa confirmation registers. U 1749/52 = undated span. Nos. 503/505 = Winden Becks, manumission only, ?U 1769/1771. No town ranked differently |
| S4 | Digital libraries not yet tried (one request each): DiFMOE, Martin-Opitz-Bibliothek, Matica srpska, Badische Heimat archive, ÖNB, for Lotz 1929/1964, Schäfer I-II, Wilhelm-Kallbrunner, Hacker SE Black Forest volume | BK2 | done | 47b5f3c | Lotz 1929/1964, Schäfer, Wilhelm-Kallbrunner, Hacker SE Black Forest: none online free; ÖNB and DDB blocked by Anubis; Lotz 1964 = Donauschwäbische Beiträge 52, 231 pp. |
| S5 | Finding aids only: Kalocsa (visitations, status animarum Hódság/Gajdobra 1762-1800, 1799 dispensations); MNL E 125 colonisation files; Austrian State Archives 1763 Hodschag conscription | BK2 | done (finding aids only; ÖStA searched only for "Hodschag") | 12b3f45 | KFL Hódság 1.d household lists from 1761 and Szépliget (Gajdobra) 1.d from 1770, visitations 1762/1767, MATRIMONIUM; MNL E 125 = 1785-90 only, use E 160 (1764-67 soul-counts), E 9, E 58; ÖStA Kamerale Ungarn Fasz. 7 r.Nr.131 and HS 939 |
| S6 | FamilySearch catalog, **at most 4 catalog views, no films**: Odžaci/Hodschag/Gajdobra under Serbia/Yugoslavia; Deutsches Ausland-Institut copies | FSBK | done | d2f23db | No pre-1826 Hodschag or Gajdobra film in the FS catalog (Hódság only 1826-95 + OSB; Gajdobra no entries); 4/4 catalog views, 0 image views |
| S7 | 14 Dec carry-over, one try each: Google Books, Hungaricana, Landesarchiv BW, DVHH; add 'Mergler Hodschag' and 'Beck Niederschopfheim 1749' | BK2 (Google Books part was BK1's; now BK2 per Dante's assignment) | mostly done: Hungaricana 403 and LABW connection reset = blocked; **Google Books retry still owed** (the 429 was the 13 Dec quota, run before the reset; one retry after 08:00 UTC 14 Dec, BK2) | 318dbbd | DVHH and archive.org full text negative for "Mergler Hodschag" and "Beck Niederschopfheim"; Hungaricana 403 also blocks the S1 1784 urbarium rows (urb 084 ×150-156, urb 085 ×92-96, Thomas/Toma) |
| S8 | When James's raw file arrives (about 9 Jan): Y branch below I-M438 offline; public FTDNA Beck project table | BK2 | blocked: James's raw file not yet delivered (expected about 9 Jan 2027); steps written in BK2_S8.md (offline Y branch below I-M438, public FTDNA Beck project table only) | 318dbbd |  |
| S3b | (added by BKM from S3) Find and read Gertrud Finkbeiner, "Schuttertaler Auswanderer vor 200 Jahren", *Geroldsecker Land* (yearbook): volume/year, free online copy (UB Freiburg, BLB, archive.org), its Beck / Niederschopfheim line and any Hungarian village named | FSBK | blocked (BLB regionalia: Anubis bot check; UB Freiburg probable negative; archive.org only Hacker) | 742b1cd | Author probably Gerhard (not Gertrud) Finkbeiner; volume/year not found; article not read; Anton Beck source line still unseen |
| S3c | (added by BKM from S3b) Find the *Geroldsecker Land* volume/year for Finkbeiner's "Schuttertäler Auswanderer vor 200 Jahren" through the article-level **Landesbibliographie Baden-Württemberg online** (WLB/LEO-BW) and the Geroldsecker Land table of contents if online. One request per site; stop at any bot check | FSBK | blocked (Landesbibliographie old URL 404; K10plus no article record; BLB regionalia, which has whole Geroldsecker Land volumes, behind Anubis) | 034a338 | Volume not found; by inference Jg. 4-21 (about 1962-79). Krämer, "Gerhard Finkbeiner - eine Würdigung" (BLB regionalia docId 25061) should list it: for Dante's browser |
| S5c | (added by BKM from S5) Kalocsa archive website, free public pages only (no registration, no payment): does the Matricula-Historia portal or any KFL online list say whether Hódság / Szépliget 1.d household lists or 1762/1767 visitations are digitised, and with what years? Also the KFL guide (2016) for any published edition of the 1760s visitations. One request per page; stop at any bot check | FSBK | in progress | | |
| S5b | (added by BKM from S5) ÖStA archive catalogue: the searches S5 left out ("Hódság", "Hodsag", "Batschka" plus Beck); MNL adatbazisokonline: free name databases for Beck/Hódság/Gajdobra. One request each; stop at any bot check | BK2 (before S7) | in progress | | |

## Reassignment log

- 13 Dec 23:54 UTC: FSBK finished S3c (blocked) and gets **S5c** (Kalocsa free pages: what is digitised).

- 13 Dec 23:52 UTC: FSBK finished S3b (blocked) and gets **S3c** (Landesbibliographie BW lookup for the volume).

- 13 Dec 23:52 UTC: BK2 ran S7 early (13 Dec) and reported all its steps done or blocked. The Google Books 429 hit the 13 Dec daily quota, so it does not count as the 14 Dec retry: BK2 does **S5b now**, then **one Google Books retry after 08:00 UTC 14 Dec** (quota reset) to close S7.

- 13 Dec 23:50 UTC: FSBK finished S3 and gets new step **S3b** (the Finkbeiner article). BK2 finished S5 and gets **S5b** (the catalogue searches S5 left out) before S7 on 14 Dec. BK1 keeps S2.

- 13 Dec 23:44 UTC: FSBK finished S6 and S1, so **S3 moves from BK1 to FSBK** (non-FS archive.org loan). BK1 keeps S2. The S1 blocked part (1784 Gajdobra urbarium urb 084 rows ×150-156, urb 085 rows ×92-96, search urb 080-087 for Thomas/Toma) is **added to BK2's S7 Hungaricana retry** on 14 Dec.

- 13 Dec 2026, 23:37: v2 assignments set by Dante: BK1 = S2 then S3; BK2 = S4, S5, S7, then S8; FSBK = S6 then S1. BKM tracks, reviews, merges, reassigns.

## FamilySearch (FSBK only)

- **Only FSBK** may use FamilySearch. Budget through 14 Dec: **23 more image views** (FSBK used 2/25 on 13 Dec) plus **4 catalog views for S6**. Only the images a step needs.
- FSBK keeps a running tally in **`research/beck/FSBK_FS_TALLY.md`** (created by FSBK in eaf565b, 23:37 UTC 13 Dec; 2/25 image views used, 23 left; catalog 0/4) and in every commit message.
- BK1, BK2 and BKM use no FamilySearch.

| FSBK commit | Catalog views (S6, max 4) | Image views (max 23 more) | Note |
|---|---|---|---|
| | 0 | 0 | |

## Needs Dante (v2, plan section 7 plus worker findings)

| # | What Dante does | What the result would mean (plan) | Status |
|---|---|---|---|
| D1 | Own browser, about an hour: Gajdobra OFB I5714, I4559, I20506, I22197; Hodschag OFB every Beck family, family 07857, the 1762 confirmation list; Sinzheim OFB I9390 and the Winden Becks; Landesarchiv BW and LEO-BW for Beck with Niederschopfheim, Tennenbach, Winden, Ungarn | Parents for the 1763 Annamaria or for Regina name the Hodschag household that moved. A Sinzheim 'to Hungary' note with matching children lifts Winden to about 40%; none drops it to about 1% | open |
| D2 | When the Niederschopfheim parish office replies (emailed 13 Dec), ask one thing: the Beck lines in the 1745-1767 baptism index and any Beck baptism named Joseph, Regina, Simon, Angela or Fidelis, 1745-1762 | Regina and Simon to one father lift Niederschopfheim to about 75%; no such names drops it to about 8% for #192 | waiting for reply |
| D3 | (Plan) one further message to the Gajdobra OFB editor: parents of Annamaria Beck (b. 7 Nov 1763); Regina's household; Jakob Thoma's second wife and witnesses in family 07857; full printed Reimann family 446; whether I20503 is I1113 | Same as D1 if the OFBs cannot be opened | **On hold: Dante said on 13 Dec not to contact the editor again.** Her 13 Dec reply already settled that Magdalena Beck (m. Dominik Thoma 1780) was not #192's sister, which also weakens plan section 2 point 4. D1 covers the same questions without contact |
| D4 | FamilySearch Center visit: (1) Niederschopfheim index 1745-67, B pages; (2) baptisms 1717-45 for a Joseph about 1727 and Anton's children, marriages 1717-59; (3) Wilhelm-Kallbrunner, every Beck 1749-1771; (4) Tennenbach deaths 1719-59 and marriages 1759-1809 | (1)-(2) as D2; (4) no Beck at all drops Tennenbach to about 8% | open |
| D5 | Buy the Hodschag family book CD first, then the Gajdobra one (about EUR 30 each). AKdFF (closed until 13 Jan; look-ups members only): ask whether non-members can buy, and the membership fee | An origin note on the household that moved names the town at 'likely'; no note leaves Lotz as the next source | open (AKdFF closed until 13 Jan) |
| D6 | Lotz 1929 or 1964, pp. 29-87, by interlibrary loan or scan order (IdGL Tübingen, Martin-Opitz-Bibliothek); small fee to be quoted | First names against 'Thennenbach' and 'Niederschopfheim' settle which household came from where | open |
| D7 | Emails Dante sends (fees first): (a) Archdiocesan archive Freiburg: do Tennenbach baptisms 1714-1809 and the Niederschopfheim baptism book 1745-67 survive? (b) Kalocsa: Draft 1 (`DRAFTS_BK.md`) sharpened to the Hódság list of about 1762-63, the Gajdobra list of 1767-68 and the 1799 dispensation; (c) Sombor: Draft 2; (d) Vienna: 1763 conscription (lowest priority) | A household list showing #192 as a child names his father outright; a dispensation naming Simon as brother ties #192 to that family | open |
| DNA | Deliver James's raw DNA file (requested 10 Dec; expected about 9 Jan) to unlock S8 | Y branch below I-M438; a Baden-rooted Beck lineage on the same branch would be a strong hint for that district | waiting |
| FS | Any FamilySearch view budget beyond FSBK's 23 (e.g. if S6 finds a pre-1826 Hodschag or Gajdobra film) | A pre-1826 film would reopen the 1781 marriage | none requested yet |
| KFL | **Kalocsa archive email (plan D7b, refined by S5):** ask archivum@asztrik.hu for a quote (6,000 HUF/hour staff search, 200 HUF/image) on KFL.I.1.b. Hódság 1.d (household lists 1761-) and Szépliget 1.d (1770-), visitations Hódság 1.a / Szépliget 1.a nearest 1762 and 1767, and any 1799 dispensation in KFL.I.1.a. MATRIMONIUM or Szépliget 1.b. Optional: Matricula-Historia portal 3,500 HUF (about EUR 9) for 15 days, to check yourself whether these are online | A household list with #192 as a child names his father outright, which would settle the household question | open |
| MNL | **MNL OL (Budapest):** ask for E 160 *Conscriptiones diversae*, a 1764-67 soul-count of Hódság or Gajdobra (Bács Crown estates). 200 HUF per image, staff search by quote | Family heads by house in 1764-67: shows which Beck households were where and when | open |
| ÖStA | **Austrian State Archives (oesta@oesta.gv.at):** first half hour free, then EUR 45 per half hour; ask them to check Kamerale Ungarn Fasz. 7 r.Nr.131 (1763-67) and HS 939 (Cothmann report) for a Hodschag 1763 conscription | Would name the 1763 Hodschag Beck households | open |
| FKB | **Finkbeiner article (S3b):** open BLB Karlsruhe *regionalia* in your own browser (it passes Anubis for a normal browser) and search "Schuttertäler Auswanderer"; or ask BLB / Lahr library for the *Geroldsecker Land* volume. Shortcut (S3c): the BLB regionalia record docId 25061 (Krämer, "Gerhard Finkbeiner - eine Würdigung") should list his writings with volume; whole Geroldsecker Land volumes are digitised there (Jg. 1 = 1959; likely Jg. 4-21). Read the Beck / Niederschopfheim line | This is Hacker's only source for Anton Beck of Niederschopfheim, to Hungary 1749/52, and it used the Kalocsa confirmation registers. It may name Anton's Hungarian village (Hodschag?) and household, which would raise or drop Niederschopfheim (plan 21%) and Anton (10%) | open |
| FS-2 | **FSBK request (13 Dec 23:43):** allow 1-2 more FamilySearch *catalog* views (no images) for 'Kalocsa' (Kalocsai Érseki Levéltár), to see whether the Kalocsa visitations or status animarum are filmed. S6's 4 views went on the place searches. | If filmed, the 1762-1800 status animarum would list Hodschag/Gajdobra households with ages, which could separate the Beck fathers (S1 needs 2-3) and might name #192's parents. If not filmed, S5's finding aids and D-items are the only route | **requested; waiting for Dante** |
| Free own-browser checks (from earlier work) | NYC death certificates Queens 1931 no. 7587 (Jacob Beck) and Bronx 1932 no. 3246 (Anna Beck), a860-historicalvitalrecords.nyc.gov | Parents/birthplace would confirm #24's death and his second wife's | open |
| Paid (earlier work) | Archion: Ruppertsberg registers for #387 Hehn | Lead for #387's father | open |

---

# Earlier work (13 Dec, before v2)

## Rules (all Beck sessions: BK1, BK2, BKM)

- Commit prefix `BK1:`, `BK2:`, `BKM:`. Push to `main` if allowed, else your own branch; BKM reviews and merges. Pull `main` before you edit `index.html` (the site is one JSON line, `const D=`, line 219) and push soon after.
- No spending, trials or purchases (Archion, paid Matricula, OFB CDs, AKdFF books). If a paid item becomes the only route, commit `NEEDS DANTE: <what, cost>` and move on.
- Never contact anyone (archives, OFB editors, researchers, relatives). Draft letters may go in the repo.
- No captcha or bot-check workarounds; stop at the first 429.
- **FamilySearch: 40 views a day across all sessions.** Log your count in every commit message.
- Living people: first name and birth year only.
- **Grading:** register image = proved; index line or family-book (OFB/OSB) line = **likely at best**; inference = possible/lead. Lead-level people go on the site with a low %. Do not grade a parent above the child link below it.

## Where the line stands (site, 13 Dec)

| # | Person | Grade on site | Basis |
|---|---|---|---|
| 96 | Andreas Beck, b. 31 Jan 1791 Gajdobra, m. 1812 Gajdobra; family in Palanka 1819-33, Futog by 1835 | confirmed (as #48's father) | 1828 Palanka baptism of #48 |
| 192 | Joseph Beck, b. "1760" (no day/place), m. 13 Feb 1781 Gajdobra, d. 3 Oct 1799 Gajdobra | possible 45% | Gajdobra OFB I1113 (compiled); Hodschag OFB 07857 names him "Josef Beck in Gaj." as #193's husband |
| 193 | Annamaria Thomas (Thoma), b. 8 Aug 1762 Hodschag, d. 13 Oct 1820 Gajdobra | likely 75% | Gajdobra OFB I20550 + Hodschag OFB 07857 |
| 386 / 387 | Jakob Thoma x Anna Maria Hehn, m. 7 Jun 1756 Hodschag; she d. 12 May 1764 aged 28 | likely 75% | Hodschag OFB 07857 (Falzboden, 13 Dec); Apatin OFB family 5729 for Hehn |
| 384 / 385 | Joseph's parents | **unknown** | Gajdobra and Palanka books before 1826 lost (war), per Falzboden |

The #96 -> #192 link itself rests on the Gajdobra OFB only (hint/likely); the 1791 baptism and 1812 marriage images are not online.

## Candidate parents for #192 (none proved)

Home-village candidates for a Hodschag Beck line: **Niederschopfheim** (Ortenau) and **Thennenbach** (Breisgau), both from Schäfer 1929's undated surname-only list, which Hacker himself calls unusable as a source (BK2): weak hints. Niederschopfheim also has no emigrant in Finkbeiner 2004. **Dietingen near Rottweil** (Josef Beck, married at Ulm en route): lead.


| Candidate | Evidence | Against | Grade |
|---|---|---|---|
| **Josef Beck of Hodschag, widower, b. c.1721, d. 1797** (Hodschag OFB, Falzboden 13 Dec) | Right age (about 39 in 1760); Hodschag is #193's village; a Josef Beck witnessed Andreas Beck's 1766 Hodschag wedding | **The OFB entry names no first wife and no children** (editor's reply, 13 Dec): no record ties him to #192 | lead (unchanged; the OFB cannot test it further) |
| **Joseph Beck, Gajdobra OFB I20499, b. 1727, d. 17 Jan 1785 Gajdobra** | Right age; same first name; alive at #192's 1781 marriage | Only known marriage 1772 (Veronika Kling), no children found | weak hint |
| **Josef Beck of Dietingen x Maria Bammert, married at Ulm (Wengen) 27 May 1769** (BK2, Matricula images): groom = **Josephus Beck, baptised Dietingen 4 Apr 1743, son of Joannes Beck x Rosa Banholzer** (certificate issued 2 May 1769) | Dietingen had several Beck families 1742-61 and sent people to Hungary 1758-60 | Born 1743, first married 1769: **not #192's father**; no Joseph Beck baptised in Dietingen 1758-61 | **about 3%**, kin lead only |
| **Anton Beck, Hodschag** (BK1, 13 Dec; weakened by BK2's Finkbeiner read: no Niederschopfheim emigrant listed): Hacker's Baden index no. 496 'Beck Anton, Niederschopfheim, nach U.' 1749/52; Falzboden mentions an Anton Beck family in Hodschag | Right time; Niederschopfheim (Ortenau) also has a Beck family 'in Hodschag' before 1762 (no. 500) | Same-name match only; **no origin village recorded in the Hodschag OFB** (editor's reply, 13 Dec); Finkbeiner lists no Niederschopfheim emigrant | lead (about 15-20%) |
| **Johann Beck (c.1712-1774) x Katharina (c.1715-1785), Hodschag** | Hodschag Beck family of the right generation; children Michael 1745, Andreas 1746, Magdalena 1757, twins 11 Jun 1762 | **No Joseph** in their status-animarum child list | low (about 20%) |
| Simon Beck (Gajdobra, father of Johann b. 1774) | #193 remarried Simon's son Johann 54 days after #192's death | Simon b. about 1750: too young to be the father | same-generation relative at most |

**Sibling-exchange lead: WITHDRAWN (13 Dec, Gajdobra OFB editor's reply).** Magdalena Beck, who married #193's brother Dominik Thoma in Gajdobra on 24 Apr 1780, was **not** #192's sister. Dated negative.

## Session assignments

| Session | Scope |
|---|---|
| **BK1** | Hodschag parents of #192: the Hodschag Beck families (Johann x Katharina; Josef the widower b. c.1721; Anton; Michael), the 1766 witness, Hodschag duplicates/films, Magdalena Beck x Dominik Thoma 1780 |
| **BK2** | Immigrant origin (Baden/Lorraine/Pfalz emigrant lists, Hacker, Stader, OFBs of source villages) and the Thoma/Hehn line upward (#386/#387; Apatin OFB 5729 for Hehn) |
| **BKM** | Monitoring; and: 1828 land census and conscriptions (Beck households, ages); Gajdobra/Palanka/Futog records after 1826 that give Beck ages or birthplaces (Internet Archive Vojvodina PDFs: deaths of Jakob Beck 14 Aug 1836, Johann Beck 7 Dec 1840, Andreas Beck 13 Feb 1846); records of #24 Jakob and #48/#96 Andreas that might name Joseph's origin |

## FamilySearch views, 13 Dec 2026 (cap 40, all sessions)

**CAP EXCEEDED. No FamilySearch requests by any session for the rest of 13 Dec (UTC).** Each card or film image opened counts as a view.

| Session | Views |
|---|---|
| DNA-A about 5, DNA-C 8, DNA-D about 1 | about 14 |
| BK2 (incl. its earlier DNA-B work) | about 36 |
| BK1 | 11 |
| BKM | 0 |
| **Total** | **about 61 (over the 40 cap)** |

**From 14 Dec:** BK2 at most 10 (the Hehn cards, DGS 8016405 images about 3060-3140, then the T-range film), BK1 at most 10, BKM at most 5; log each view in the commit. Open card images one at a time and stop as soon as the target card is found or ruled out.

## Plan for the rest of 13 Dec: no FamilySearch (Dante, 14:37 UTC)

FamilySearch stays stopped for every session until 14 Dec (UTC). Work these non-FamilySearch routes, one source per session so no two sessions repeat a source. At the first bot check, 403 or 429: stop that site, log it, move on. Never bypass.

| Owner | Route | What to look for |
|---|---|---|
| **BK1** | **Bayer, 'Wenn die Kirchenbücher reden (Niederschopfheim)', *Die Ortenau* 79 (1999), pp. 439-444.** *Die Ortenau* is digitised at UB Freiburg (unreachable earlier today: retry once) and possibly at BLB digital (reachable for BK1 today) | Emigrants to Hungary from Niederschopfheim, any Anton Beck or Beck family, dates |
| **BK1 (next, from 14:56)** | Finkbeiner 2004 is **done** (BK2 read it in full: no Beck, Thoma, Hehn; no Niederschopfheim emigrant). BK1 now: (1) other *Die Ortenau* volumes at UB Freiburg for 'Hodschag', 'Gajdobra', 'Ungarn' emigrant articles; (2) *Schau-ins-Land* (Breisgau journal, UB Freiburg) for Breisgau/Thennenbach emigrants to Hungary. BK1 owns all UB Freiburg journals from now on | Beck, Thoma, Hehn emigrants with village and year |
| **BK1** | **Online OFBs: Hodschag, Gajdobra, Filipovo** (ofb.genealogy.net, online-ofb.de): one retry each; stop at Anubis | Beck families; the 'ähnliche Personen in anderen OFBs' box for I1113 (#192); Magdalena Beck x Dominik Thoma 1780 |
| **BK2 (owns; do not read UB Freiburg journals; next items in the log, 14:58)** | **Landesarchiv Baden-Württemberg** (Matricula does not cover Freiburg archdiocese, BK2 13 Dec) (Kirchenbuchduplikate; Niederschopfheim registers online from 1806 only) | Later Becks in Niederschopfheim and their naming patterns (Anton, Joseph, Johann); notes on relatives in Hungary |
| **BK2** | **Thennenbach / Emmendingen area** (Tennenbach monastery parish, Freiamt; Emmendingen local histories, Landesarchiv online finding aids) | Beck emigrants to Hungary before 1762 |
| **BK2** | **DVHH and Donauschwaben emigrant lists** (main.dvhh.org village pages, Donauschwaben Villages Helping Hands, Batschka settler lists) | Beck heads of household in Hodschag/Gajdobra 1750-1790 with a home village |
| **BKM** | **Free copies of *Mein Heimatland* 16 (1929), Heft 5-6** (Schäfer parts I-II): archive.org, HathiTrust, Google Books, DigiZeitschriften, other German digital libraries (BK1 has done BLB and tried UB Freiburg) | The Hodschag settler origins behind Hacker's 'Beck ... in Hodschag' entries |

## FamilySearch: FSBK only, cap 25 (Dante, 15:09 UTC)

**Only session FSBK** (prefix `FSBK:`, the former Halifax session) may use FamilySearch, **at most 25 views in total**, for: (1) **Anton Beck baptisms at Niederschopfheim** (his children before he left for Hungary in 1749/52; any Joseph); (2) **Thennenbach Beck records** (Tennenbach/Freiamt area Becks of the 1740s-1760s). **BK1, BK2 and BKM stay off FamilySearch.**

FSBK: log the running count in every commit (`FSBK views: N/25`). BKM tracks it below and folds results into the candidate table.

| FSBK commit | Views used (running) | Result |
|---|---|---|
| `506c62b` start | 0/25 | log in `FSBK_images.md`; scope Niederschopfheim baptisms 1735-52, Thennenbach/Freiamt Becks 1730-60 |
| `4ece5e3` catalog | 0/25 | Niederschopfheim: baptisms 1717-45 (DGS 8099760) and 1767-1809; **1745-67 only an index** (DGS 8099761, start of film). Plan: index B pages first |
| `9946a11` catalog | 0/25 | **Tennenbach: no baptisms 1714-1809 filmed** (DGS 8104133), so the Thennenbach Beck cannot be tested on FamilySearch |
| `5ed62f1` DONE: FSBK | **2/25** | Both films (Niederschopfheim DGS 8099760/8099761; Tennenbach DGS 8104133) are **restricted to FamilySearch Centers**: no entry read. FSBK finished; 23 views unused. Center-visit list is under Needs Dante |

**FamilySearch-only steps waiting (not FSBK's):** BK2: Hehn cards (DGS 8016405 images about 3060-3140), then the T-range film for Thoma.

## Standing orders (Dante, 13 Dec)

- Do not stop. When a session finishes its scope, BKM gives it the next free non-FamilySearch route or a related line: Hodschag Beck collaterals; Thoma/Hehn; records of #24 Jakob and #48/#96 Andreas that might name an origin.
- BKM does not commit `DONE: BECK-ALL` while any free non-FamilySearch route is untried. FamilySearch-only and paid items are listed under Needs Dante.

## Audit: what is actually online now (free, no FamilySearch) for the Beck origin before 1762 (Dante, 13 Dec, 15:28 UTC)

**Dante has emailed the Niederschopfheim parish office (pfarramt@kath-shn.de) on 13 Dec** asking for Beck baptisms 1740-1762, Anton Beck's marriage and emigration notes. **No session contacts the parish or duplicates that request**; wait for the reply.

| Source | Status (13 Dec) | Checked by |
|---|---|---|
| Matricula, Niederschopfheim (bw-10819) | Only state duplicates 1806-1869 (Kirchenbuchduplikate) | Dante |
| Matricula, Thennenbach | No entry | Dante |
| **Matricula, Freiburg archdiocese (EAF)** | **Archive listed, but zero parishes released** (page and full browser render, 13 Dec) | BKM |
| Hacker, Baden volume, entries 496, 499, 500 (full text) | **Done**: page 243 read from the image (BK1, archive.org free loan); 499/500 come from Schäfer 1929 (undated surname-only list, which Hacker calls unusable); 496 Anton cites the Freiburg church book (Fkb) | BK1, BK2 |
| Gajdobra / Hodschag / Filipovo online OFBs (ofb.genealogy.net, online-ofb.de) | Anubis bot check on both hosts (not bypassed) | BK1, BK2 |
| GenWiki (wiki.genealogy.net) village pages and OFB list | Anubis bot check | BKM |
| archive.org: Ortssippenbuch Hodschag, Gajdobra; Lotz 1929; *Mein Heimatland* 1929 parts I-II; Hacker 1969 (Ulm) | Not on archive.org (only *Mein Heimatland* part III) | BKM, BK1 |
| UB Freiburg digital (*Die Ortenau*) | Reachable; Finkbeiner 2004 (no Beck, no Niederschopfheim emigrant) and Bayer 1999 (no Beck) read | BK1, BK2 |
| BLB digital / regionalia | digital: reachable earlier (BK1), later a proof-of-work check (BK2); regionalia: Anubis | BK1, BK2 |
| Google Books API | 429, daily quota used up (13 Dec); retry tomorrow, stop at first 429 | BKM, BK1 |
| HathiTrust | Cloudflare challenge | BKM |
| Find a Grave (Jacob Beck, Queens 1931) | 403 + Cloudflare challenge on the first request; stopped | BK1 |
| Ellis Island via Steve Morse 'gold' engine (JewishGen backend, plain HTML) | Reachable; no Futog Jakob Beck arrival 1921-24; the engine's data seems to end about 1924 | BK1 |
| Hungaricana | 403 whole site | BKM, BK1 |
| Landesarchiv BW online finding aids (www and www2.landesarchiv-bw.de) | Unreachable from this environment (connection reset / timeout on every attempt): Niederschopfheim duplicates, Abzug/Manumission files and Tennenbach records not checked. Blocked, not negative | BK1, BK2 |
| BSGR (blackseagr.org) tree 148 | Cloudflare bot check (not bypassed); unsaved Hodschag Beck pages unread | BK2 |
| Stader, *Auswanderer aus der Pfalz und dem Saarland nach Südosteuropa* (free PDF, sammlung.pfalzgeschichte.de) | Read: **no Beck to Hodschag or Gajdobra** (Beck to Apatin 1765, Torschau, Bajmok, Orzydorf, Neu-Sivac, Bulkes only); Hehn: Andreas, Ruppertsberg, to Hungary 1746 (lead on #387, 5-10%); Thoma: Christof 1772 (too late); **Abel: Nikolaus and Heinrich, Lorraine, to Gajdobra 1765/66** (lead on #97) | BK2 |
| Simonswald (Maria Bammert's baptism; side line) | Pre-1810 registers not online free (Freiburg archdiocese not on Matricula) | BK2 |
| Dietingen (Matricula, free) | Baptisms 1742-61 fully read: no Joseph Beck fits #192; Ulm groom = Josephus Beck b. 1743 | BK2 |
| FamilySearch films Niederschopfheim, Tennenbach | Center-only (FSBK, 2/25 views) | FSBK |
| Ortssippenbuch / OFB **Niederschopfheim** | **None exists** (DNB catalogue: 23 Niederschopfheim titles, no family book; GenWiki Baden OFB lists Anubis-gated) | BK1 |
| Bartelt, *Heimatkunde von Niederschopfheim* (1964); *1200 Jahre Niederschopfheim 777-1977* (Gemeinde Hohberg 1977) | Print only (DNB); not on archive.org, BLB or UB Freiburg | BK1 |
| H. Löffler, short Niederschopfheim pieces (2003-2013, BLB OPUS urn:nbn:de:bsz:31-opus-*) | Online at BLB regionalia, behind Anubis; topics modern (town hall, chapels, nature reserve), not emigration | BK1 |
| *Ortsfamilienbuch Hofweier 1670-1910* (Koblenz 2021; neighbouring Hohberg village) | Print only (the online-ofb copy, if any, is Anubis-gated) | BK1 |
| *Dorfsippenbuch Freiamt* (Köbele 1954, Badische OSB 3); *OSB Ottoschwanden* (1966, Bd. 15); *OSB Sexau* (1974, Bd. 32); *OSB Tutschfelden* (Bd. 57); *OSB Broggingen* (DOSB A 91) | Print only (DNB/FamilySearch catalogue); none on archive.org (title search), BLB digital or UB Freiburg | BK1 |
| OSB Tennenbach, Mundingen, Emmendingen (town) | None found (DNB, web) | BK1 |
| Tennenbach monastery histories: Treffeisen 2026; Rösener (ed.) 2014 *850 Jahre Tennenbach*; Rupf 2004 | Print only; monastery/estate history, not settler families | BK1 |
| Google Books snippets for the above | 429 today; retry tomorrow (BK1) | BK1 |
| **Ruppertsberg (Pfalz), rk. St. Martin** (for #387 Hehn, Andreas Hehn emigrated 1746) | **Paid only: Archion** (Bistumsarchiv Speyer). Holdings: baptisms 1638-1742 and 1743-1785, marriages 1639-1784, deaths 1640-1784, confirmations 1668-1783. Neighbouring Königsbach St. Johannes (1638-1750, 1751-1784) also holds 'einzelne Einträge aus Ruppertsberg'. Matricula lists Bistum Speyer with **zero parishes**. No Ruppertsberg OFB found | BK1 |
| Lotz, *Aus der Vergangenheit der Gemeinde Odzaci (Hodschag)* (Batschkaer Heimatbücher 1, 1929; repr. Freilassing 1964 as *Hodschag*) | **Print only**: not on archive.org (catalogue and full text, 13 Dec); cited in *Festschrift Franz Loidl* 1970 | BK2 |
| Harjung and Reimann, *Ortssippenbuch Hodschag in der Batschka 1756-1945*, 2 vols (Deutsche Ortssippenbücher Reihe B 9) | **Print only**: not on archive.org; reviewed in *Ostdeutsche Familienkunde* 39 (1991, free full text, review only, no Beck); Hacker cites it as "OSB Hodschag Nr" | BK2 |
| "HB Hodschag" (Heimatbuch family numbers, cited by Hacker's Pfalz volume) | Print only; no copy online | BK2 |
| Hans Jurg, *Apatin. Heimatbuch der größten donaudeutschen Gemeinde* (Apatin 1940) | **Print only**: not on archive.org (catalogue); cited in an OAPEN 2022 volume | BK2 |
| *Apatiner Heimatbuch* (1966), pp. 91-137: Friedrich Lotz, Apatin colonists **with home places** (cited by Hacker, Baden vol., e.g. 'Ams Josef, Friesenheim, in Apatin. Lotz, Apatiner Heimatbuch 91') | **Print only**: not on archive.org. **Best printed source for #387 Hehn / #386 Thoma origins at Apatin**; Hacker's Baden vol. shows no Hehn or Thoma drawn from it | BK2 |
| 'Hodschag 1756-1944' (title as given) | No catalogue or full-text hit on archive.org (13 Dec); the Hodschag books found are Lotz 1929/1964 and the OSB (above) | BK2 |
| Apatin family books (Schwend 1986-93; Schuy, *Familienbuch Apatin*, AKdFF 357) | Print only | BK2 |
| Schünemann, *Österreichs Bevölkerungspolitik unter Maria Theresia* I (Berlin, c.1935) | Not on archive.org (catalogue and full text); print only | BK2 |
| Wilhelm and Kallbrunner, *Quellen zur deutschen Siedlungsgeschichte in Südosteuropa* (Schriften der Deutschen Akademie 11); Kallbrunner, *Deutsche Erschließung des Südostens* (1938) | Not on archive.org; print only (the FS film of the Wilhelm-Kallbrunner card file is Center-only, see BK2 sec. 1) | BK2 |
| Lotz, "Die Herkunftsforschung im donaudeutschen Raum", *Deutsches Archiv für Landes- und Volksforschung* 8 (1944) Heft 1 | **Online free** (archive.org `dalv-81`, full text read): a methods essay only, with no Hodschag settler list and no Beck. Bibliography: Schäfer's *Mein Heimatland* article has **three** parts (pp. 141-151, 198-203, 248-254) | BK2 |
| archive.org `Serbian_genealogical_records_Odzaci` (Archives of Vojvodina scan, 1873 pp.) | **Online free**, but it is the duplicate register series from 1833 (page 1 = baptisms 1833); nothing before 1826, so no Beck origin | BK2 |
| archive.org `Serbian_genealogical_records_Apatin` (2.2 GB scan) | Online free; not opened (size). Very likely the same post-1826 duplicate series | BK2 |
| archive.org full text: "Hodschag Beck", "Niederschopfheim Hodschag", "Thennenbach Hodschag", "Gajdobra Beck", "Hodschag Ansiedler Herkunft" | **No source naming a Beck with a home village beyond Hacker** (Baden vol. 499/500 from Schäfer); other hits are 20th-century expulsion books | BK2 |
| Rick Heli's Bačka genealogy pages (village book lists) | Cloudflare check on rick-heli.site; mod_security 406 on the mirror. Not bypassed | BK2 |
| UB Freiburg digital (search) | 503 on 13 Dec, 15:50 UTC; search form not reached | BK2 |

**Still to check (assigned):**

| Owner | Check |
|---|---|
| **BK1** | Any **Ortssippenbuch / Familienbuch / Ortschronik** for **Niederschopfheim (Hohberg)** or the **Emmendingen / Freiamt / Tennenbach** area that is online free: archive.org (title and full text), UB Freiburg and BLB digital, Deutsche Digitale Bibliothek (if reachable), Google Books (tomorrow, after the quota resets). Record each title found with its status (online, snippet, print only) |
| **BK2** | **Hodschag and Apatin sources that might name the Beck family's origin**: Hodschag Heimatbücher and memorial books (e.g. post-1945 Hodschag Heimatbuch, *Hodschag 1756-1944*), Apatin Heimatbuch, Danube Swabian settler-origin compilations (Schünemann, Kallbrunner summaries), anything on archive.org, UB Freiburg or BLB naming a Beck with a home village. Record each title with its status |

## Free routes left for 14 Dec (the only ones; then `DONE: BECK-ALL`)

| Owner | Route | Why tomorrow |
|---|---|---|
| BK1 | Google Books snippets: Beck + Hodschag / Gajdobra / Niederschopfheim / Tennenbach; 'Ortssippenbuch Hodschag' Beck; Lotz 1929 Beck; *Apatiner Heimatbuch* Hehn | API quota used up on 13 Dec (BK1 has a retry set for 14 Dec) |
| BK1 (started 13 Dec) | Futog RC death books on digital.seavc.rs (z-1910-1923, then z-1906-1910, z-1900-1906) for **#25 Apollonia Beck née Langenecker** (d. 1898-Sep 1918) and **#24 Jakob Beck** (d. after Nov 1921; 1923-37 already negative); slow pace, stop at the first interstitial | Open site gap on #24/#25 (Dante's standing order: #24 Jakob records) |
| BK2 | One retry each: Hungaricana (Gajdobra urbarium c.1772, household heads); Landesarchiv BW online finding aids ('Ungarn Beck', 'Tennenbach Abzug'); DVHH village pages | 403 / connection reset / 429 on 13 Dec; may clear. Stop at the first block again |
| BKM | Review, then `DONE: BECK-ALL` with the summary and the Needs Dante list | |

## Tools that work from these containers (13 Dec)

- **Ellis Island index via JewishGen's 'gold' engine** (BK1): `https://www.jewishgen.org/databases/EIDB/engine/gold.php` with GET parameters `LNM`, `FNM`, `kind=exact|close`, `firstkind`, `SYR`/`EYR` (**Ellis Island 1892-1924 only**: the `arrivalPort` parameter does not switch to Castle Garden, so it cannot reach 1850s arrivals such as the Tressler/Fehleisen families; BK1's correction), `pagesize`, `FLD=name,town,age,marital,ship,mdyoa`. Plain HTML, no login, no bot check. Returns name, residence, age, marital status, arrival date and ship. Manifest **images** still need statueofliberty.org (JavaScript), so a hit is an index line (likely at best).
- Matricula (free) for Dietingen and Ulm; digital.seavc.rs for Futog (slow pace); NYC Open Data death and marriage indexes; UB Freiburg digital for *Die Ortenau*.

## Needs Dante (so far)

- **Free, Dante's own browser: NYC death certificate, Queens 1931 no. 7587 (Jacob Beck, died 2 Dec 1931, aged 66)** at a860-historicalvitalrecords.nyc.gov (the sessions get 'Access Denied'). Check parents (Andreas Beck x Marianna Fischer = #48 x #49?), birthplace (Futog / Hungary / Yugoslavia), informant (#12 Aloys?) and address. A match would give #24's death and confirm his parents.
- **Same viewer, also free: Bronx 1932 death certificate no. 3246 (Anna Beck, died 1 Apr 1932, aged 54)**: a possible match for #24's second wife Anna née Würtz (b. 31 Mar 1878, widow of Orbán Károly). Check husband (Jakob), maiden name and birthplace (Futog). Daughter Maria Brandt lived on Arthur Ave, Bronx.
- **Archion (paid) for #387 Hehn**: Ruppertsberg St. Martin baptisms 1720-1742 (Anna Maria Hehn c.1734-38, father Andreas) and marriages for Andreas Hehn; the family should vanish from the registers about 1746. Archion is the only online copy (BK1, 13 Dec). If Archion is bought, Königsbach St. Johannes 1658-1750 also has single Ruppertsberg entries.

**Who to ask about the print-only books: `CONTACTS_print_books.md`** (AKdFF, Haus der Donauschwaben, IdGL, BLB, DZM, and a narrow follow-up to the Gajdobra OFB editor; exact questions included; nobody contacted).

- ***Apatiner Heimatbuch* (1966), pp. 91-137**: Lotz's list of Apatin colonists with home places (cited by Hacker). Best print source for the origin of #387 Anna Maria Hehn's family (Apatin OFB family 5729) and possibly Thoma. Print only (BK2).
- **Köbele, *Dorfsippenbuch Freiamt* (1954, Badische Ortssippenbücher 3)**: print only. Freiamt held the Tennenbach monastery's lands, so this is the one family book that could show the 'Thennenbach' Beck (Hacker no. 499) with dates and a 'nach Ungarn' note. Library lookup (or a FamilySearch Library copy).
- **Free, needs only Dante's own browser (the sessions are blocked by bot checks, which a person passes normally):** (a) the online OFBs at ofb.genealogy.net: Gajdobra I1113 (#192) 'ähnliche Person(en) in anderen OFBs' box, the Hodschag OFB Beck families (Johann x Katharina; Josef the widower; Anton; Michael) and family 07857 (Magdalena Beck x Dominik Thoma 1780); (b) Landesarchiv BW online finding aids: search 'Ungarn Beck', 'Niederschopfheim', 'Tennenbach Abzug' (BK2's suggestion).
- **FamilySearch Center visit (free, in person)**: Niederschopfheim index 1745-1767 'B' pages (DGS 8099761) and baptisms 1735-45 / marriages 1717-59 (DGS 8099760) for Anton Beck's family; Tennenbach baptisms c.1710-13 (DGS 8104133) for a Johann Beck b. c.1712. These films are padlocked for home logins (FSBK, 13 Dec). Tennenbach has no baptisms 1714-1809 or marriages 1712-58 at all.

- Werner Hacker, 'Südwestdeutsche Auswanderer nach Ungarn als Durchwanderer in den Kirchenbüchern von Ulm und Günzburg', *Südostdeutsches Archiv* 12 (1969) 118-199, entry 2b no. 304 (Josef Beck x Maria Bammert): the year of the marriage and any further detail. Not on archive.org (BKM, 13 Dec); library copy.
- **Friedrich Lotz, *Aus der Vergangenheit der Gemeinde Odzaci (Hodschag). Historisches Heimatbuch mit besonderer Berücksichtigung der Ansiedlungsgeschichte*** (Batschkaer Heimatbücher 1, Neuwerbaß/Novi Vrbas 1929; a 1964 reprint under another title is recorded). A 1934 review calls it a history of the Batschka settlement "auf Grund umfassender Aktenforschung" (from extensive archival research). **Most likely printed source for Hodschag's settler lists of 1756-1767 with names and origins.** **Pages 29-87 give the colonists' names, home places and a complete list of colonist families** (review in *Der Auslandsdeutsche* 13, 1930, found by BK1). Not on archive.org; library or interlibrary loan needed.
- *Mein Heimatland* 16 (1929), Heft 5-6, Josef Schäfer, 'Bei den badischen Alemannen in Hodschag' parts I-II (pp. 145-152, 198-203). A 1934 review (*Volk und Rasse*) says it gives 'Namenlisten der Kolonisten aus der Ortenau, dem Breisgau'. **Lower value than Lotz 1929:** Hacker marks both Hodschag Beck entries 'o Vornamen!', so Schäfer's lists probably give the Beck families without first names. No free digital copy found (BKM, 13 Dec).

Draft requests are in `DRAFTS_BK.md` (not sent): Kalocsa archdiocesan archive (canonical visitations / status animarum of Gajdobra and Hódság, 1765-1800); Historical Archive Sombor (Gajdobra conscriptions 1765-1800); a lookup of the Hodschag OSB at the FamilySearch Library (943 B4do ser. B v. 9).


- Hodschag OFB CD (Tuffner/Schuy 1995, AKdFF): about EUR 30. Would give every Hodschag Beck family with dates. Not bought.
- Gajdobra OSB (Reimann, 2nd ed.): about EUR 30. Not bought.
- Archive copy fees (Archives of Vojvodina; Kalocsa archdiocese) for any pre-1826 duplicate that survives: unknown.

## Routes tried by BKM (13 Dec, 14:13-14:17), with results

| Route | Result | Grade / next |
|---|---|---|
| archive.org full-text search "Gajdobra Beck" (201 hits) | No pre-1800 Gajdobra Beck record. The colonist list in *Der Deutsche Kolonist* (1822) / Czoernig (1857) with "133 Johann Beck 3 Marheim" is for a new **Reformed** (Calvinist) village of the 1784-86 wave; the Gajdobra Becks were Catholic and #192 married in 1781, so not ours (= Stader's "Beck Johann Marnheim Neu-Sivac/B 1785/86") | dated negative |
| archive.org catalog: Ortssippenbuch Gajdobra (Reimann 1976), Ortssippenbuch/Familienbuch Hodschag | Not on archive.org | dated negative; the books stay paid (Needs Dante) |
| Hungaricana Gajdobra urbarium (c.1772, 87 images; household heads by name) | **Whole site returns 403 Forbidden** to a normal browser today (B5 had 403 on images only). Stopped | blocked, retry another day. This is the best surviving list of Gajdobra household heads near #192's childhood |
| Gajdobra OFB online (ofb.genealogy.net) | Anubis "Making sure you're not a bot!" page. Not bypassed | blocked |
| Futog death book 1840-49 (portal digital.seavc.rs; images 031-204 unread) | Portal serves images normally (1 test request). **Not read:** #48's 1850 Futog marriage names his father "Andreae" without "quondam", so #96 was probably alive in 1850 and his death is not in this book | skipped by reasoning; low value |
| Internet Archive Gajdobra registers (Vojvodina copy) | Holds deaths 1834 and 1843 only (RA, 11 Dec), so the 1836/1840/1846 deaths of Jakob, Johann and Andreas Beck are not there. Adult death entries give age, not parents | no further value for #192's parents |
| HathiTrust catalog / full-text search (to find pages with 'Beck' in Lotz 1929 and the Hodschag/Gajdobra OSBs, search-only) | Cloudflare 'Just a moment' challenge (403). Stopped | blocked; retry another day |
| Google Books API (snippet search for Beck + Hodschag/Gajdobra) | 429: the shared daily API quota was already used up. BKM sent 4 more queries before stopping (should have stopped at the first); no further requests today | blocked today; retry tomorrow, stop at first 429 |
| 1828 national conscription | Done earlier (`MNL_1828_and_register_coverage.md`): Andreas Bek (#96) at Teuto-Palánka; no Beck in Futog, Bukin, Parabutsch, Apatin; Hodschag only an uncertain "Andr: Breck/Beeck"; Gajdobra not listed under its own name | done |

**What this means:** no surviving free record reached from here names #192's parents. The two records that could (the 1781 marriage and 1799 burial) are lost with the pre-1826 books. The best remaining routes are in BK1's scope (Hodschag registers and the Hodschag OFB families, where Becks were living by 1745) and the Magdalena Beck x Dominik Thoma lead.

## Log

- **FSBK**, 13 Dec (final): no open item left in FSBK's scope. FamilySearch steps (1)-(3) blocked by Center-only films (2/25 views used; the remaining 23 are not used on the Hehn cards, which are outside FSBK's Beck-only assignment). Extra free sweep (archive.org journals) negative. FSBK stops; Center-visit list stays under Needs Dante.

- **FSBK**, 13 Dec: Hacker p. 243 snippet resolved (archive.org FTS phrase search): it reads 'Faller Johanns Frau Cath [wohl geb Dorer], oo Hodschag 15.4.1766. - OSB Hodschag Nr 487', a **Faller** entry, not Beck. Negative; nothing for #192. FS 0 (FSBK total 2/25).

- **FSBK**, 13 Dec (after DONE: FSBK; took BKM's item (3) for BK1, archive.org journals, since BK1 is on *Schau-ins-Land*): archive.org full-text sweep for 'Hodschag'/'Hódság'/'Gajdobra'/'Deutsch-Palanka' with Beck (7 queries): hits only in expulsion-era books (Eva Beck of Ruma, etc.), *Zeitschrift f. d. Gesch. des Oberrheins* 82 (1930) review listing Schäfer's *Mein Heimatland* article (no names), Wien 1849 *Deutsches Colonialwesen* (= the 1785/86 Reformed list 'Johann Beck, Marheim', already ruled out), *Quellenbuch zur donauschwäbischen Geschichte* (1974; Gajdobra prädium, 'Van der Böck' is a Rothenburg agent, not ours), and Hacker 1980 (Baden volume, `bwb_W8-BNQ-270`, already read by BK1). **One snippet to check (BK1/BKM, borrowed Hacker p. 243):** next to the Beck entries the OCR shows 'Johanns Frau Cath [wohl geb Dorer,': confirm whose entry this is; if it belongs to a Beck entry it would name the Hodschag Johann Beck's wife Katharina (b. c.1715) as probably née Dorer. Negative otherwise. FS 0 (FSBK total 2/25).

- **FSBK**, 13 Dec (`DONE: FSBK`): catalog located Niederschopfheim (DGS 8099760 bapt. 1717-45; DGS 8099761 index 1745-67) and Tennenbach (DGS 8104133: no baptisms 1714-1809, no marriages 1712-58 filmed). **Both films are restricted to FamilySearch Centers** (padlocked images). No entry read; #192 unchanged. FS views: 2/25. Details `FSBK_images.md`.

- **FSBK**, 13 Dec (start): FS 13 Dec FSBK: planned up to 25 (cap over 13-14 Dec, Dante's FSBK assignment; FSBK is the only FamilySearch user), used so far 0. Scope: Niederschopfheim baptisms 1735-52 (Anton Beck, no. 496/500), Thennenbach/Freiamt Becks 1730-60 (no. 499). Log: `FSBK_images.md`.

- **BK2**, 13 Dec 14:25 (`7032574`, `feb2490`, on branch `claude/dna-b-beck-side-f81im5`, merged by BKM): `BK2_origin_and_thoma.md`. No pre-1826 Hodschag books on FamilySearch; Apatin family book (Schuy 2006, family 5729 for Hehn) print-only; Wilhelm-Kallbrunner (DGS 8005635) locked to FamilySearch Centers; Hofkammerarchiv Batschka card file online but **A-B cards missing** (no Beck card); Hehn cards narrowed to images 3050-3150 of DGS 8016405. No parents added for #386/#387. BKM review: accurate, honest, site data unchanged (re-serialised only). **Over the FamilySearch cap: about 36 views by BK2 today; total about 57.** All sessions stop FamilySearch until 14 Dec.
- **BK2**, 13 Dec 14:56 (`6028352`, merged by BKM): forum thread 'Hodschag, Finanzliste von 1763' (no list; points to *Mein Heimatland* 1929; likely the 1763/64 cameral conscription at the Hofkammerarchiv); swabiantrek 502; **DVHH 429** (stopped; retry tomorrow, once); OFB hosts Anubis; VFKBW 'Auswanderung der Hotzen' print only. Clean, FS 0. BK2 concluded no free Beck-origin route is left; **BKM disagrees** (see next for BK2).
- **BK1**, 13 Dec 15:03 (`e04be53`, `ea2b376` 'DONE: BK1'): Finkbeiner 2004 re-read (duplicate of BK2; same result); Lotz 1929 pp. 29-87 = colonist names, origins, family list (not online); LABW online finding aids **unreachable from this network**; Archivportal-D, DDB, BLB regionalia behind Anubis; archive.org FTS negative. Clean, FS 0. **BKM: the DONE is premature** under Dante's standing order (untried free routes remain); BK1 reassigned below.
- **BK2**, 13 Dec 15:04 (`d3d2442`, merged by BKM): Hacker volumes borrowed free (search snippets only): Schäfer = source of both Hodschag Beck entries, called unusable by Hacker; **new lead Josef Beck of Dietingen x Maria Bammert of Simonswald, married at Ulm en route to Hungary**; Simon Thoma of Ebringen in Apatin 1770 (context, too late); no Hehn of Apatin. Site: lead find on #192 (about 10%), context find on #386; no % changed. Clean, honest. FS 0.
- **BK2**, 13 Dec 15:09 (`b8a51f7`, merged by BKM): Dietingen registers on Matricula (free): baptisms 1728-39 read: no Beck family; Bertsch dominant (Josephs Bertsch 1734, 1735); Dietingen emigrants 'in Hungaria' noted in margins. Ulm lead lowered to about 5-10%. Still to read: Dietingen marriages 1740-1808, earlier baptisms; the Ulm Wengen register. Clean, FS 0.
- **FSBK**, 13 Dec (`506c62b`): started; 0/25.
- **BK2**, 13 Dec 15:15 (`77b4cf1`, merged by BKM): **Ulm Wengen marriage found** (Matricula, image read): 27 May 1769, Josephus Beck of Dietingen x Maria Bämertin of Simonswald; first marriage, so born about 1740-48: not the Hodschag widower, not #192's father by this wife. Lead lowered to about 3% (site updated). Excellent, honest work. FS 0.
- **BK1**, 13 Dec (`218c4ee`): extra sweep: MNL Urbaria et Conscriptiones for Gajdobra/Hódság have no 1750s-60s name lists (1790-91 totals only; 1828 names, already covered); Hungaricana 403; Google Books 429 (stopped). Clean, FS 0.
- **FSBK**, 13 Dec (`4ece5e3`, `9946a11`): catalog only, 0/25: Niederschopfheim index 1745-67 is the key film; Tennenbach baptisms 1714-1809 not filmed.
- **BK2**, 13 Dec 15:21 (`5c30fc7`, merged by BKM): Ulm groom's baptism found: Dietingen 4 Apr 1743, Joannes Beck x Rosa Banholzer (certificate note 2 May 1769). Corrects 5f: Dietingen did have Beck families (6 couples 1742-61). No Joseph Beck baptised 1758-61. Ulm/Dietingen stays about 3% as a parental line. Clean, careful. FS 0.
- **BK2**, 13 Dec 15:21 (`5c30fc7`, merged by BKM; site conflict with FSBK's #192 find resolved by hand, both kept): Ulm groom's baptism found: Dietingen 4 Apr 1743, Joannes Beck x Rosa Banholzer (certificate note 2 May 1769). Corrects 5f: Dietingen did have Beck families (6 couples 1742-61). No Joseph Beck baptised 1758-61. Ulm/Dietingen stays about 3% as a parental line. Clean, careful. FS 0.
- **BK2**, 13 Dec (`6424cea`, merged by BKM; site conflict spliced, nothing lost): Dietingen 1742-61 fully checked (no #192); Stader free PDF read (no Beck to Hodschag/Gajdobra; Hehn of Ruppertsberg 1746 lead on #387; Abel of Lorraine to Gajdobra 1765/66 lead on #97; Thoma too late); LABW unreachable; BSGR tree 148 Cloudflare; Simonswald not online. Site: lead/context finds on #97, #192, #386, #387 (no % changed). Clean. FS 0.
- **BK2**, 13 Dec 15:29 (`9860ef7` 'DONE: BK2', merged): closing summary of its routes (Hacker, Finkbeiner, Bayer, Matricula Dietingen/Ulm, Stader, DVHH) and blocks (LABW, BSGR, OFBs, BLB). **BKM: the DONE predates the audit item** (Hodschag/Apatin Heimatbücher, settler-origin compilations), which is still open for BK2.
- **BK1**, 13 Dec (`fb53f9a`, on main): audit rows: no Niederschopfheim OSB exists (DNB); Hohberg/Freiamt-area OSBs print only (Hofweier 2021, Freiamt 1954, Ottoschwanden, Sexau, Tutschfelden, Broggingen); no Tennenbach/Mundingen/Emmendingen OSB; Tennenbach histories print only. Still running: *Die Ortenau* 'Hodschag' sweep 1910-2015 (UB Freiburg slow, 503s), then *Schau-ins-Land*. Clean, FS 0. BKM added the Freiamt OSB (1954) to Needs Dante as the best print source for the Thennenbach Beck.
- **BK2**, 13 Dec (`3db76b1`, merged by BKM; STATUS conflict resolved, BK2's 12 audit rows added): Hodschag/Apatin audit: Lotz 1929 (repr. 1964 as *Hodschag*), OSB Hodschag, Apatin family books, Schünemann, Wilhelm-Kallbrunner all print only; Lotz 1944 online (methods essay, no Beck); IA Odžaci scan = 1833+ duplicates; no archive.org source names a Beck's home village beyond Hacker 499/500. Clean, FS 0.
- **BK1**, 13 Dec (`ca7effa`): *Die Ortenau* 1910-2015 full-text sweep for Hodschag done (hits 1967, 1986, 1988, 2004, 2005 read): no Beck. Clean, FS 0. *Schau-ins-Land* next.
- **BK2**, 13 Dec (`c1cd8ed`, merged): audit finished: Apatin Heimatbücher (Jurg 1940; *Apatiner Heimatbuch* 1966, pp. 91-137 = Lotz's Apatin colonists with home places) print only; 'Hodschag 1756-1944' not found online. **BK2 done** (all its free routes tried or blocked).
- **BK2**, 13 Dec (`dd5ed38`, merged): Dietingen marriages 1740-44: the Ulm groom's parents married in 1741 as 'Joannes **Brtsch**' x Rosa Banholzer, so the family surname is uncertain (Beck or Bertsch); the 1744 emigrants to Hungary were Bertsch. Ulm line stays at about 3% or lower (not #192's father either way). Hungaricana library 403, GEDBAS Anubis, seavc portal has no Odžaci/Gajdobra books. Clean, FS 0.
- **BK1**, 13 Dec (`75944d5`): correction: UB Freiburg full-text search returns nothing where there is no OCR (Schau-ins-Land 1873-1908, Die Ortenau before about 1950), so those zero results prove nothing; switched to an article-title scan of all volumes. Good catch.
- **BK1**, 13 Dec (`1063016`): UB Freiburg journals done: *Die Ortenau* 1950-2015 full text and 1910-49 titles, *Schau-ins-Land* 1873-2015 titles: **no Beck**. Only emigration article in *Schau-ins-Land*: Fogleman 1987 (statistical, no names; Hacker's Tennenbach cases counted under Emmendingen/Hochberg). Also no Beck in *Der Auslandsdeutsche*, DALV, *Deutschtum im Ausland* 1938-39. Clean, FS 0.
- **BK2**, 13 Dec (`cb8d870`, merged by BKM): Abel item done: Stader's 'Reich/? L' names no village ('Reich' = 'aus dem Reich' in the Vienna lists; Lorraine is Stader's query), so there is no parish to browse; AD Moselle (archives57.com) Anubis on first request, stopped. #97 find updated. **Process issue:** BK2's commit `1000df1` (its branch only, never on main) contained conflict markers in index.html; BK2 fixed it in `cb8d870` and moved its #192 notes off the FSBK find. BKM checked: main never broken; merged tip valid, page renders, no errors.
- **BK1**, 13 Dec (`88b019f`, `e9795fa`, on main): Finkbeiner list has no Thoma/Hehn (context finds on #386/#387); 1828 census: Gajdobra is the missing no. 31 in the online Bács-Bodrog list (sheet absent). Clean, FS 0.
- **BK1**, 13 Dec (`e4feaad`, `8a19582`): MNL E159 tithes / E158 porta: no Hodschag/Gajdobra name lists (so no 1750s-60s Hodschag name list in any MNL online database). #387 Hehn: Ruppertsberg registers exist (baptisms 1638-1785) but **only on Archion (paid)**; Matricula Speyer has zero parishes; NEEDS DANTE line added. Clean, FS 0.
- **BK1**, 13 Dec (`b0054f4`, `6e69487`): Hacker Baden: no Hehn, no Thoma to Hodschag; Beck spelling variants in both Hacker volumes: nothing new for Hodschag/Gajdobra/Palanka. Clean. Now on the Futog death books for #24/#25 (confirmed by BKM, 17:31).
- **BK1**, 13 Dec (`ad7ad26`..`a286729`): Futog RC deaths book D VII (Sep 1910-Aug 1923) read in full: **no #24 Jakob** (with 1923-37 also negative, he probably died after 1937 or elsewhere); **no #25 Apollonia** (so she died Jan 1898-Sep 1910 unless outside the parish). Control: #50's 1922 death found. Incidental: #51's 1911 death re-read (house 137, old age); Orbán Károly d. 1912 corroborates #24's 1918 marriage; Langenecker collaterals (Teréz x Kehlbach; Mária x Móricz). BKM review: sound; **relabelled BK1's two negative-search finds on #24/#25 from 'likely' to 'unverified'** (site convention for negatives). Next for BK1: z-1896-1900, z-1900-1906, z-1906-1910 for #25.
- **BK1**, 13 Dec (`03e78f4`..`e453057`): Futog RC death books **Jan 1898-Aug 1923 read in full** (about 420 images): **#25 Apollonia not there**, so she died outside Futog parish or emigrated (daughter Maria in NY by 1915; daughter Appolonia m. Zippel in NY 1924). #24 Jakob not in deaths to Aug 1923. Controls found: #24's sister Apollonia (d. 1899), #51 (1911), #50 (1922). Langenecker collaterals (Teréz x Kehlbach, Mária x Móricz, Éva x Brenner). BKM relabelled the new negative-search find to 'unverified' (site convention).
- **BK1**, 13 Dec (`bfa163b`): NYC Open Data death index: #25 negative in NY (finding 'unverified'); **#24 lead: Jacob Beck, Queens, 2 Dec 1931, aged 66, cert. 7587** (fits b. 31 May 1865; #12 Aloys lived in Queens), possible 15-20%; weaker alternative Queens 1928 aged 60. Certificate viewer Akamai-blocked (Needs Dante, free). Clean, graded correctly.
- **BK1**, 13 Dec (`57b24d2`, notes only): NYC death index for #24's second wife Anna Beck née Würtz (b. 1878): Anna Beck, Bronx, 1 Apr 1932, aged 54, cert. 3246 (best fit; Annie Beck, Manhattan 1932, aged 53, weaker). Not on the site. Added to Needs Dante as a free certificate check.
- **BK1**, 13 Dec 18:33: Find a Grave Cloudflare-blocked (stopped); Ellis 'gold' engine negative to 1924. BK1's only remaining item: Google Books retry on 14 Dec.
- **BK1**, 13 Dec (`20df0f5`): other Futog books on the portal: no death book after 1923; *protokol-1768* (deanery circulars; a 1768 levy by parish) and *pokladna-1776-1795* (treasury sums): no Beck name lists. Clean.
- **BK1**, 13 Dec (Marinyák note, BK1 notes only): Ellis index (JewishGen engine) confirms #26 Julius's arrival (6 Apr 1903, La Bretagne) and twin Antal's (7 Mar 1902, Dresden). Kysuce collateral leads for #52 György's home area (not linked): Georg Marinyak, 'Csenue', 32, married, 26 Nov 1907 (Grosser Kurfürst); Jakab Marinyak, 'Csacza' (Čadca), 31, 5 Oct 1909 (Kronprinzessin Cecilie); Gyuri Marinyak, 37, 8 Apr 1895 (Friesland). Manifest images on statueofliberty.org (JS), not opened.
- **BK1**, 13 Dec (Ellis, residence-filtered 1900-24): no Futog-residence arrival for #12's sisters under Beck (first 150 rows per forename), Bek (212), Pek (156) or Peck (200 of 1,942); Brooklyn Newsstand captcha (stopped). **Gaps (BKM):** #25 not searched under **Langenecker** (and variants); Beck and Peck only partly scanned. Sent back to BK1.
- **BK1**, 13 Dec (Ellis): #25 under Langenecker/Langeneker/Langenegger/Langenek/Langeneger 1898-1924: **no Apollonia/Pollona/Paulina** (so no arrival for #25 either; her death place stays open). Collateral Futog Langeneckers (leads, not on site): Langenecker Ferenczné, Újfutak, 19, married, 23 Nov 1908; Franz Langeneker, 'Eujpusak' (Újfutak?), 26, married, 12 Jul 1908 (probably her husband); Martin Langeneger, Futak, 40, married, 13 Oct 1912. Peck scan completed by forename, no Futog/Hungarian residence; full residence-filtered Beck scan (4,930 rows) running. #27/#13 1903 Statendam arrival already confirmed on the site from the manifest image (no change).
- **BK1**, 13 Dec (Ellis, complete): Beck 4,930 + Peck 1,956 rows 1898-1924, residence-filtered: **zero Futog/Újfutak/Újvidék/Neusatz arrivals**; with Langenecker variants also negative, #25's missing Futog death is not explained by an Ellis arrival. Unlinked pointers: Palanka Becks (Helen 1902; Janos, Peter 1907; Adam, Franz, Josef 1906), Apatin Becks 1906-10. BKM added an 'unverified' negative find to #25. BK1's only remaining item: Google Books retry 14 Dec.
- **BK1**, 13 Dec (NYC deaths, notes only): Zipp* 1924-48 (99 rows): no Apollonia/Pauline/Polly/Paula Zippel; #12's widowed sister Apollonia (m. Ewald Zippel 1924; he d. 1929) probably remarried or left NYC. Unverified negative.
- **Dante's inbox, 13 Dec 15:08 ET (Gajdobra OFB editor's reply to the follow-up), dated negatives:** (1) Magdalena Beck (m. Dominik Thoma 24 Apr 1780) was **not** Joseph #192's sister: sibling-exchange lead withdrawn; (2) the Hodschag entry for Josef Beck, widower (c.1721-1797), **names no first wife or children**; (3) **no origin village** for the Anton Beck family. **Do not contact the editor again** (Dante). Site updated (#192 candidate find; Dominik Thoma's box).
- **AKdFF declined (13 Dec):** look-ups for members only; office closed until 13 Jan 2027. Recorded in `CONTACTS_print_books.md`.
- **BKM**, 13 Dec 18:42: Ellis 'gold' engine recorded under Tools. **Next for BK1:** Ellis arrivals 1898-1924 for **#25 Apollonia Beck / Langenecker** (b. 1867, from Futog / Újfutak / Hungary), alone or with children; also Anna, Rozina and Apollonia Beck (#12's sisters) with Futog residence. A hit would explain why #25 is not in the Futog deaths. Grade any hit as a lead until a manifest image is seen. (BK1's Pio Paniccia 1912 *Stampalia* example, age 22, Veroli, fits the 1890-born Pio already kept separate from #8, not ours.)
- **BKM**, 13 Dec 18:42: site: gaps 170 and 176 (#26's arrival 'not found') marked RESOLVED and removed from #26's open questions (kept in the list so indices stay stable); open-question count 240 -> 238.
- **BKM**, 13 Dec 18:36: BK1's proposed re-read of Futog deaths 1860-82 for #96/#97 stopped as a duplicate (RA Round 3a read images 023-393 already; 1883-95 low value); the out-of-date 'to Oct 1863' note on #96/#97/#99 updated; three older negatives on #24/#25 relabelled 'unverified' (BK1's QA note).
- **BKM**, 13 Dec 18:29: next for BK1: Find a Grave (free, no login) for a Jacob Beck buried in Queens or NYC-area Catholic cemeteries, died Dec 1931; then the Google Books retry on 14 Dec.
- **BKM**, 13 Dec 18:18: **next for BK1:** the **NYC Open Data death index (1862-1948; free, reached by DNA-B today)** for #25 **Apollonia/Apollonia/Pauline/Polly Beck** (b. 9 Feb 1867), age about 40-55, 1905-1925, all boroughs; also **Jakob/Jacob Beck** (b. 1865) 1922-1948 in case #24 followed his daughters. Cross-check any hit's age, address (Bronx, Arthur Ave / Zippel or Brandt households) before grading. Ellis Island stays blocked (JS-only).
- **BKM**, 13 Dec 17:20: no further free route for today; the 14 Dec list above is the last. `DONE: BECK-ALL` after it.
- **BKM**, 13 Dec 17:12: **next for BK2 (related line, Dante's standing order):** **#97 Elisabetha Abel** (b. 1797 Gajdobra). Stader: 'Abel Nikolaus, Reich/? L, Gajdobra 1765 (WK 22/45)' and 'Abel (Abl) Heinr., L, Gajdobra 1766 (WK 22/43)'. Try once the **Archives départementales de la Moselle** online parish registers (free; earlier sessions found the site blocked; stop at the first block). Identify the Lorraine village ('Reich...' may be Reichersberg, Richeling, Rech etc.: check Stader's own key first) and look for the Abel family leaving about 1764-66. A match is a lead for #97's grandfather, not more.
- **BKM**, 13 Dec 17:12: **next for BK1 (related line, Dante's standing order):** **#387 Anna Maria Hehn** (d. 1764 aged 28, so b. about 1736). Stader has 'Hehn Andreas, Ruppertsberg, U, 1746'. Check whether the **Ruppertsberg (Pfalz) Catholic registers** are online free (Matricula, Bistum Speyer; or the Landesarchiv Speyer). If yes: baptism of an **Anna Maria Hehn about 1734-1738**, daughter of Andreas; Andreas Hehn's marriage; the family leaving about 1746. A match makes Andreas Hehn of Ruppertsberg a **lead** for #387's father (#774), not more (the Apatin OFB family 5729 is not seen). Then Google Books snippets tomorrow.
- **BKM**, 13 Dec 15:28: Dante's online-source audit started (table above); Matricula Freiburg archdiocese has zero parishes released; GenWiki behind Anubis; Dante's 13 Dec email to the Niederschopfheim parish office recorded (do not duplicate). BK1: online OSBs/chronicles for Niederschopfheim and Emmendingen/Freiamt; BK2: Hodschag/Apatin origin sources.
- **BKM**, 13 Dec 15:06: archive.org has no copy of Hacker 1969 (*Südostdeutsches Archiv* 12, Ulm/Günzburg transit marriages). **Next for BK2:** check whether the **Catholic registers of Ulm** (Wengenstift / St. Michael zu den Wengen; marriages 1751-1803), **Dietingen** (Rottenburg-Stuttgart diocese) and **Simonswald** (Freiburg archdiocese) are online free (Matricula, diocesan archive portals). If yes: the Ulm marriage of Josef Beck x Maria Bammert (year, parents, origin), and Josef Beck's baptism at Dietingen about 1715-1735. The marriage year decides whether he could be #192's father (b. c.1760) or the Hodschag widower (b. c.1721). If not online: list under Needs Dante.
- **BKM**, 13 Dec 15:04: **next for BK1**: (1) other *Die Ortenau* volumes at UB Freiburg (read each volume's table of contents for Hodschag, Gajdobra, Batschka, Ungarn emigration articles); (2) *Schau-ins-Land* (UB Freiburg) tables of contents for Breisgau emigration to Hungary and Tennenbach; (3) archive.org journals of the 1920s-40s that printed Batschka settler lists: *Deutsch-ungarische Heimatsblätter*, *Der Auslandsdeutsche*, *Deutsches Archiv für Landes- und Volksforschung*, *Südostdeutsche Forschungen*: full-text search for Hodschag, Gajdobra, Palanka with Beck. **Note for BK2:** LABW online finding aids were unreachable for BK1; try once, and if still down, go to items (2)-(3) of your list.
- **BKM**, 13 Dec 14:58: **next for BK2** (not yet tried): (1) **Landesarchiv BW online finding aids** (Generallandesarchiv Karlsruhe, Staatsarchiv Freiburg): search 'Ungarn' with Beck, Tennenbach/Thennenbach, Niederschopfheim, Emmendingen, Hochberg; the **Tennenbach monastery lordship** records and Vorderösterreich/Baden-Durlach emigration files (Abzug, Manumission) are where Hacker's entries come from. (2) **Kirchenbuchduplikate Niederschopfheim from 1810** (Landesarchiv BW online, free) for Beck naming patterns (Dante's suggestion). (3) Related lines: BSGR tree 148 Hodschag Beck pages not yet saved (FS_B10 section 5) for Hodschag Beck collaterals; free sources on Apatin settlers for #387 Hehn (Apatin Heimatbuch, Apatin settler lists).
- **BK2**, 13 Dec 14:54 (`c10d06f`, branch, merged by BKM): **Finkbeiner 2004 read in full** (UB Freiburg, pp. 85-119): no Beck, Thoma or Hehn; **no Niederschopfheim emigrant at all** (Hohberg only Diersburg). Hacker's Niederschopfheim Beck thus weakens to a weak hint; Tennenbach untouched. Bayer 1999 re-read (duplicate of BK1). Matricula: Freiburg archdiocese not covered. BLB digital now serves a proof-of-work check (not bypassed). Clean, FS 0. **Overlap note (BKM):** BK1 and BK2 both read Bayer; Finkbeiner was taken by BK2 before BKM's assignment to BK1 landed. From 14:56: BK1 owns UB Freiburg journals; BK2 owns Landesarchiv BW, Tennenbach, DVHH.
- **BK1**, 13 Dec (`e7d8c11`): Bayer 1999 *Die Ortenau* 79 pp. 439-444 read at UB Freiburg (works now): no Beck, no emigrants. *Mein Heimatland* part I = emigration of colonists (the part that could name families), not online. 20 BLB newspaper hits on Hodschag 1929-56: no Beck; settlers 1756-64 from Goldscheuer and Marlen, then Black Forest and Freiburg area. Clean, no site edit, FS 0.
- **BKM**, 13 Dec 14:48: **next for BK1** (below).
- **BKM**, 13 Dec 14:43: HathiTrust (Cloudflare challenge) and Google Books API (429, shared quota) blocked; logged in the routes table. No FamilySearch.
- **BKM**, 13 Dec 14:42: *Mein Heimatland* 1929 parts I-II: archive.org full text (7 citing works) and catalog: only part III is online (confirmed, item 'reklame-und-denkmalschutz-1929'). Found via a 1934 review (*Volk und Rasse*, archive.org): Schäfer's parts I-II carry colonist name lists from the Ortenau and Breisgau; and **Lotz, *Aus der Vergangenheit der Gemeinde Odzaci* (1929)** is the archive-based Hodschag settlement history (not online; Needs Dante). Eimann, *Der deutsche Kolonist* (1822): Gajdobra described only (1,775 Catholic Germans, settled under Maria Theresa), no names. No FamilySearch.
- **BK1**, 13 Dec (`1b1b7a9`, BLB part): BLB digital is reachable: Heid, *Badischer Bauern-Kalender* 1937 p. 95 (Hodschag-area settlers from Ortenau, Breisgau, Black Forest, Upper Rhine; Goldscheuer, Marlen); *Badische Kultur und Geschichte* 1929 review of *Mein Heimatland* Heft 6 (no names). *Mein Heimatland* 1929 not digitised at BLB. Clean. (Correction to BKM's earlier note: BLB **digital** works; BK2's Anubis block was on the separate regionalia.blb-karlsruhe.de.)
- **BK1**, 13 Dec (`1b1b7a9`): UB Freiburg digital unreachable; Mein Heimatland 1929 parts I-II not found online (stays on the Needs Dante list). Clean.
- **BK1**, 13 Dec (`e51206a`): Hacker's source 'Schäfer (LV 101)' = Josef Schäfer, 'Bei den badischen Alemannen in Hodschag', *Mein Heimatland* 16 (1929), 4 parts; only part III online (archive.org; no Beck). Parts I-II (history, probably the settler origins) needed. Clean. **Note for BK1:** BK2 found regionalia.blb-karlsruhe.de (Badische Landesbibliothek) behind Anubis on 13 Dec; try Freiburg UB or other libraries first, and do not bypass. If no free copy exists, it is a 'NEEDS DANTE' interlibrary item.
- **BK1**, 13 Dec (`ac33252`): FS full-text "Beck Hodschag" and Antonius Beck marriages in Baden 1720-52 negative (none at Niederschopfheim); FamilySearch paused; Niederschopfheim baptism film queued for 14 Dec. Clean.
- **BK1**, 13 Dec 14:26 (`b16b896`): Freiburg couple Joannes Beck x Catharina Mundenast ruled out as the Hodschag Johann x Katharina (still in Freiburg 1766). Clean. 2 FamilySearch views, made before the stop.
- **BK1**, 13 Dec ~14:30 (`50a4e45`): Hacker Rheinpfalz/Saar volume read: Beck emigrants to Hungary there are 1784 or later (too late); Niclas Beck to Apatin 1765 the only earlier one. Clean.
- **BK1**, 13 Dec 14:21 (`ef03e33`, on main): Hacker's Baden volume borrowed free on archive.org and the Beck page (p. 243, nos. 491-516) read from the image: nos. 499/500 Beck families from Thennenbach (Breisgau) and Niederschopfheim (Ortenau) 'in Hodschag' before 1762; no. 496 Anton Beck, Niederschopfheim, to Hungary 1749/52 (candidate father, lead). Site: lead find on #192. BKM review: accurate, graded as lead, earlier #192 finds kept; JSON valid.
- **BKM**, 13 Dec ~14:25: site: #192's 'parents unproven' find now lists all three candidate fathers as leads (none added as #384) and the Magdalena Beck lead; new collateral 'Siblings of #193' with Dominik Thoma (b. 1760 Hodschag, m. Magdalena Beck, Gajdobra 24 Apr 1780; likely, OFB). **BK2: Dominik is already on the site; add to that branch rather than making a new one.** Page renders, no errors.
- **BK1**, 13 Dec 14:16 (`af0c8f0`, on main): `BK1_hodschag_parents.md`. Free routes for Hodschag baptisms 1750-65: OFB sites (Anubis), donauschwaben-ahnen.de (unreachable), DVHH (nothing), FamilySearch index (no early Bácska), FamilySearch catalog (Hódság only 1826-95 + the 1976 Harjung/Reimann OSB, **physical copy only** at the FamilySearch Library, 943 B4do ser. B v. 9), IA Odžaci scans (1820s+). Johann x Katharina stays a lead (~20%). `NEEDS DANTE`: Hodschag OSB (~EUR 30). BKM review: accurate, honest grades, no site edit. One overreach: it says Magdalena Beck (m. 1780) came from a Hodschag family; her origin is not shown.
- **BKM**, 13 Dec 14:17: own routes tried (table above); all negative or blocked. FamilySearch views used by BKM: 0.
- **BKM**, 13 Dec 14:13: took over as Beck monitor. Read the Beck notes (FABLE plan, SONNET_B1, RA_B2_B6, FS_B9-B11, FS_M4, MNL_1828). Merged the leftover DNA branches (privacy trim on one living person). Wrote this file.
