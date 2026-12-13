# BK2 S7: carry-over retries (13 Dec 2026, evening; assigned for 14 Dec, run now)

Plan v2 step S7. One try each, stopping at the first block.
- Queries: "Mergler Hodschag" (Regina Beck's 1762 sponsor) and "Beck Niederschopfheim 1749".
- No FamilySearch. Nobody contacted.

| Route | Request | Result | Status |
|---|---|---|---|
| **Google Books API** | `googleapis.com/books/v1/volumes?q="Mergler" Hodschag` | **HTTP 429**: "Quota exceeded for quota metric 'Queries' and limit 'Queries per day'". Stopped at once; the other queries were not sent. | **Blocked** (shared daily quota). |
| **Hungaricana** (archives, urbarium search for Gajdobra, the c.1772 household-head list) | `archives.hungaricana.hu/hu/urbarium/search/results/?query=SZO%3D(Gajdobra)` | **HTTP 403 Forbidden** in a normal headless browser. | **Blocked.** |
| **Landesarchiv BW** online finding aids ("Beck Niederschopfheim") | `www2.landesarchiv-bw.de/ofs21/suche/ergebnis1.php?searchterm=Beck+Niederschopfheim` | Connection closed mid-exchange (no HTTP response), as on every earlier attempt. | **Blocked** (not reachable from this environment). |
| **DVHH** | `www.dvhh.org/?s=Mergler` | Page loads. "Sorry, but nothing matched your search terms." The rebuilt WordPress site has no village pages; an earlier search for "Hodschag" found only unrelated articles and "Gajdobra" found nothing. | Reached. **Negative.** |
| *(added, not blocked)* archive.org full text | "Mergler Hodschag", "Beck Niederschopfheim", "Mergler Ungarn" | "Mergler Hodschag": 2 hits, both *Deutsche Bibliographie* 1961-65 listing Lotz, *Hodschag* (1964) next to an unrelated Otto Mergler. "Beck Niederschopfheim": only Hacker's known line "Beck Anton, Niederschopfheim, nach U. — Fkb." and unrelated items. "Mergler Ungarn": unrelated. | Reached. **Negative.** |

**Net:**
- Nothing new on the Beck origin.
- Google Books, Hungaricana and Landesarchiv BW stay blocked for sessions; they are for Dante's own browser (plan D1).
- DVHH and archive.org are negative for both new queries.
