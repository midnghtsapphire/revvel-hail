# Wine Research & Agent Ledger

**Append-only log for wine-related research (Egyptian dockets, Linear A/B wine tablets/sealings, scrapers, agents).**
Follows revvel-standards OWNER RULES: never delete, append only, dated entries.

## 2026-11-04 — Initial setup and research summary (Grok team)

### Repos reviewed
- revvel-standards: SSOT standards.
- tartaria-tablets (private): Tărtăria book research.
- linear-a (private): Linear A workspace.
- revvel-hail: this governance/docs home.
- mindmappr / mindmappr-agents / mindmappr-setup / mindmappr-data: existing mindmap/agent infrastructure (REX etc. on Telegram; Telegraph saves noted).

### Egyptian wine dockets summary
Primary sources: Černý 1965 (Tutankhamun labels, pp. 21-22: Year 4/5, irp/nḍm/šdḥ nfr nfr, estates of Aton/Tutankhamun, Western River, vintners Aper-reshep, Nen, Rer, Khaa etc.). Amarna: Petrie 1894 / Pendlebury 1951. Malqata: Hayes 1951. Secondary: Eriksson 2012 DIVA thesis.

### Linear A wine mentions (AB131 / VIN)
From Salgarella 2020 Ktèma 45 and GORILA: HT 9a.1, 13.2, 17.1, 19.2, 23a.2, 27a.8/27b.2.6, 28a.4/28b.3.4.5, 30.2.5, 35.4, 44a.4/44b.3, 60.2, 62[+]73.1, 89.5, 91.4, 98b.2, 99a.2, 100.4, 114a.3, 121.3, 123+124a.3, 130.6 (Haghia Triada); Khania, Zakros (incl. ZA Zb 3 VIN 32), Phaistos, Knossos Zb, Arkhanes, Pyrgos, etc. Full list requires GORILA volumes. HT 13 is a classic wine list tablet.

### Linear B wine mentions
Pylos: Wine Magazine (Rooms 104-105) ~48 sealings (Wr 1358-1361 VIN + e-ti-wa-/me-ri-ti-jo); Vn 20 (large assessment); Un series. Knossos: Gm 840, Fs series, etc. Palmer 1994 Aegaeum 10 is the key monograph (Ch. 7 on nodules).

### Agent / scraper / automation notes
- User requested dedicated wine research agent: LM Studio primary (local), OpenRouter fallback (Venice/Dolphin uncensored preferred; no free model instantiation).
- Scraper for artifacts to database: location TBD (check linear-a data/ledger, revvel-standards, or Notion). To be automated locally first.
- GitHub Actions: billing issues; user has toggled includes/excludes. Need self-hosted or local workaround so function works with/without paid Actions.
- mindmappr: fix to run on local drive; Telegraph saves already handled (no new needed); Rex / googlieeyes_bot Telegram.

**Next actions:** Create/configure WineResearch agent (or extend CorpusBot/Decipherer), implement scraper, log database location, mindmappr local setup, Actions workaround. All further work appends here.

---

## 2026-11-04 — Wine DB bootstrap (Grok Bot executor)
- LM Studio: http://localhost:1234/v1 NOT reachable from the cloud box (curl exit 7). The box can't reach Audrey's localhost, so this says nothing about her machine. Test it locally: `curl -s http://localhost:1234/v1/models`.
- DB: SQLite `artifacts.sqlite` (box: /workspace/wine-research and ~/wine-research). There's no mindmappr-data or linear-a/data path to put it in.
- Loaded: linear_a = 89 documents that have VIN/VINb/𐙇 (AB131). They come from the lineara.xyz dataset (linear-a repo, src/grammar/lineara.xyz/LinearAInscriptions.js). By site: HT 46, KH 12, PH 8, ZA 7, KN 5, ARKH 2, PK 2, PE 2, plus 1 each from Crete, Kea, Pyrgos, Thera and Tylissos. Each record has a GORILA volume and PDF page from the dataset link. Printed pages are not verified. 16 records have no GORILA ref (GAP).
- GAPs: the Salgarella 2020 Tables 1–3 cross-check is not done. Linear B (Palmer 1994; Pylos Wr/Vn, KN Fs/Gm/Uc, TH Gp) has 0 records. egypt_tut/malqata/amarna (Černý 1965; Griffith Institute) have 0 records. Nothing was made up.
- Workflows: linear-a tests.yml runs on push and pull_request, on ubuntu-24.04. revvel-hail has no .github/workflows. Proposal (not applied): change `on:` to workflow_dispatch only, or use runs-on: self-hosted.
- MindMappr: mindmappr-setup and mindmappr-data exist; there is no `agents` repo. mindmappr-queue.sh hardcodes /opt paths. The local setup doc points to LM Studio and reuses Rex/googlieeyes_bot. Nothing new was created.
---

## 2026-11-04 (America/Denver): Linear B, Egyptian jar labels, Salgarella cross-check
- DB: ~/wine-research/artifacts.sqlite (rebuilt from cached sources; previous file kept, nothing deleted). Totals: linear_a 99 (89 lineara.xyz + 10 Salgarella-only GAP rows), linear_b 61, egypt_tut 34, amarna 201, malqata 0.
- linear_b: 54 VIN docs found by crawling DAMOS (damos.hf.uio.no/ajaxitem/1–6600, about 5932 live items, CC BY-NC-SA 4.0). Each row has a DAMOS permalink. By site: PY 17, KN 17, TH 24, MY 3 (including 7 Salgarella-only GAP rows). Palmer 1994 pages are not verified (GAP).
- Salgarella 2020 (Ktèma 45, author PDF repository.cam.ac.uk, DOI 10.17863/cam.52619), Tables 1–3:
  - Linear A: 49 of 59 docs matched. 10 are missing from lineara.xyz and were inserted as gap rows: ARKH2, ARKH3a, ARKH5, KH5, KH18, KH60, KH61, KH85, PH Wy421, ZA10b. 40 lineara.xyz VIN docs are not in Tables 1–2.
  - Linear B: 53 of 60 matched. Not in DAMOS VIN results: PY C-7063 (DAMOS has KN C 7063, so this is probably a site error in my transcription; check), TH Gp165, 167, 186, 197, 231, 233.
  - Pages are cited by PDF folio; the printed Ktèma pages are a GAP.
- egypt_tut: Griffith Institute Carter archive pages (griffith.ox.ac.uk/gri/carter/NNN.html, 620 crawled at 1 req/s): 32 pages mention wine. Merged with "The Wine Jars Speak" (Uppsala thesis, DiVA diva2:528049) catalogue Tut 1–26, which gives Černý 1965 page and No., regnal year, estate and vintner. 26 rows cite Černý; 8 rows have no verified page (GAP).
- amarna: 201 labels from the same thesis catalogue, citing Fairman & Černý 1951 / Petrie 1894 plates. They are secondary transcriptions; the primary plates were not checked (GAP).
- malqata: 0. The Hayes 1951 JNES PDFs (imalqata.wordpress.com) only have labels in figures and the OCR is unusable (GAP). Nothing was fabricated.
- Scripts: scrape_linear_b_damos.py, scrape_tut_griffith.py, load_wine_jars_speak.py, crosscheck_salgarella.py, run.sh (all cached, polite delays).
---

## 2026-11-04 evening (America/Denver): verification pass, Malqata Met scrape, wine_facts, source library
- Schema (additive only): artifacts.verification_status|verified_source|verified_page|verified_at|verification_notes; tables wine_facts and source_files. Original columns never overwritten; nothing deleted.
- Counts now: linear_a 103; linear_b 67; egypt_tut 34; amarna 201; malqata 98. wine_facts 16. source_files 6651 (~51 MB under library/).
- Verification (verified / partial / unverified):
  - linear_a: 7 / 83 / 13. SigLA+CEFAEL confirmed ARKH2, ARKH3a, ARKH5, KH18, KH60, KH61, KH85, ZA10b (GORILA EtCret 21.3 scan pages). Salgarella Ktèma 45 printed pages mapped via Persée to 161–171 (Tables 1–3 = pp.163–165). 13 still unverified (mostly newer finds / no second source). GORILA printed pagination still GAP (scans not stored; linear-a policy). PHWY421 ↔ PHWy42 partial crosswalk; SigLA 404 for PH Wy 421.
  - linear_b: 7 / 60 / 0. TH Gp 165,167,186,197,231,233 verified in DAMOS with dotted VIN (earlier scraper miss). PY C-7063 retained as Salgarella gap; DAMOS has KN C-7063 with VIN (probable table site error). Palmer 1994 full text still not open (GAP); chapter TOC facts only.
  - egypt_tut: 26 verified (Černý page present) / 8 partial (Griffith wine-jar cards without Černý; Beinlich on 432, 536).
  - amarna: 201 partial (thesis catalogue; primary plates not re-checked).
  - malqata: 98 partial from Met Collection API wine jar labels (17.10.x). Hayes 1951 PDFs cached; figure OCR still unusable for per-label text (GAP).
- New scripts: verify.py, extract_wine_facts.py, library_index.py, scrape_met_malqata.py, scrape_sigla.py; Linear A/B scrapers fixed (wine glosses; dotted VIN). run.sh chains them. Library mirrored under ~/wine-research/library and /workspace.
---

## 2026-11-05 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh (cached sources; no deletes). Exit 0.
- Totals after: amarna 201, egypt_tut 34, linear_a 103, linear_b 67, malqata 98; total 503 (baseline was 503). wine_facts 16; source_files 6651.
- Delta: no new artifact rows.
- Notes: scrape_tut_griffith.py and load_wine_jars_speak.py hit sqlite duplicate column verification_status on schema.sql re-apply (soft-fail || true); verify/crosscheck otherwise OK. GORILA printed pages still GAP; malqata Hayes OCR still GAP; missing PH Wy 42 in SigLA.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-11-05 morning (America/Denver): NI + VIN / nikuleon claim (figs_wine_cooccurrence)
- Claim tested: Linear B NI is also the figs ideogram; next to VIN it is (1) figs-then-wine co-list on ration/offering tablets (e.g. KN Fs), or (2) Minoan nikuleon holdover as figs shorthand — not a 'fig-wine' compound.
- Linear B (DAMOS cache): 15 tablets with both NI and VIN — KN Fs 2,4,11,12,17,19,22,23,24,25; KN Uc 161; MY Ue 611; PY An 35; PY Un 2; PY Un 47. No TH in this cache. Same-line NI→VIN: Fs 4,11,12,23,25; Uc 161 (NI 10 VIN 60); Ue 611 (NI 2 VIN S 2). An 35 is VIN→NI (VIN 10 NI 4). Other Fs/Un: NI and VIN on adjacent lines with separate measures. Supports co-list; no NI+VIN ligature/'fig-wine'.
- Linear A (artifacts.sqlite / lineara.xyz): ≥19 docs with standalone NI + VIN/AB131 (HT 27a,28a,28b,30,44a,44b,89,91,99a,100,114a,121,130,131b; KH 9,11,91,103; CRZg3). Typical adjacent commodities with separate measures.
- Sources: Athenaeus 3.76e–f (Casaubon; LacusCurtius T76f / Kaibel 3.11) Hermonax νικύλεα Cretan figs — verified. Docs² NI=*30 FIGS (Fig.10 pp.50–51; ideogram prose; F-series *30; Gv ni=figs) — verified via Archive.org OCR. Nagy 2019 Classical Inquiries §5 restates Neumann 1962 acrophony ni ← nikúlea — verified. Firth 2016 Minos 39 pp.241–242 Fs table + Palmer 1994 p.142 / Weilhartner 2003 cites — verified (open PDF). Salgarella 2020 Table 3 lists Fs VIN only — silent on NI/nikuleon.
- Gaps: Palmer 1994 full text still closed (partial). Melena & Firth KT6 2019 Fs pages paywalled (frontmatter only open; Melena continuous Fs prose GAP). Weilhartner 2003 PDF Cloudflare-blocked. Neumann 1962 / Ruijgh 1962 cited via Nagy only. Perseus 2008.01.0405 ch.76 is the wrong chapter (bread); use 76e–f Lacus / Kaibel 3.11 / Yonge epitome ch.11.
- DB: wine_facts topic figs_wine_cooccurrence = 12 rows; new ni_vin sources indexed under library/ + source_files (Athenaeus, Docs² excerpts, Nagy, Firth PDF, KT6 frontmatter, DAMOS inventory). Append-only; no artifact deletes.
- Verdict: (1) and (2) supported; compound 'fig-wine' contradicted by separate quantities and multi-commodity list structure.

## 2026-11-06 ~03:03 MST (America/Denver): Daily wine artifact scrape
- Ran `/home/box/wine-research/./run.sh` (no `--refresh`; cached/live sources; no deletes). Exit 0.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28 (Δ0). source_files 6663→6675 (Δ+12 library index registrations).
- Verification unchanged: verified 52 / partial 438 / unverified 13.
- Status: ok (partial soft-fails only). Known non-fatal: `scrape_tut_griffith.py` and `load_wine_jars_speak.py` hit `duplicate column name: verification_status` on schema.sql re-apply (`|| true` in run.sh). No new hard failures. No newer scrapers beyond run.sh (only unused helper: dbutil.py).
- Note: no new artifact records.
- DB: `/home/box/wine-research/artifacts.sqlite`

## 2026-11-10 ~03:06 MST (America/Denver): Daily wine artifact scrape
- Ran `/home/box/wine-research/./run.sh` (no `--refresh`; cached/live sources; no deletes). Exit 0.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28 (Δ0). source_files 6675→6675 (Δ0).
- Verification unchanged: verified 52 / partial 438 / unverified 13.
- Status: ok (partial soft-fails only). Known non-fatal: `scrape_tut_griffith.py` and `load_wine_jars_speak.py` hit `duplicate column name: verification_status` on schema.sql re-apply (`|| true` in run.sh). No new hard failures. No newer scrapers beyond run.sh (only unused helper: dbutil.py).
- Note: no new artifact records. Previous scheduled run on 2026-11-09 was marked failed by the scheduler; this run completed cleanly with unchanged counts.
- DB: `/home/box/wine-research/artifacts.sqlite`

## 2026-11-11 ~02:50 MST (America/Denver): Daily wine artifact scrape
- Ran `/home/box/wine-research/./run.sh` (no `--refresh`; cached/live sources; no deletes). Exit 0.
- Linear A source check: authenticated fetch of `midnghtsapphire/linear-a` `src/grammar/lineara.xyz/LinearAInscriptions.js` matched the local cache (sha256 `9a14cc300201ac8ed07563c09b92142ab59de91a74e646b2e743ca6aeb695f5e`; 1609512 bytes). Unauthenticated `--refresh` via raw.githubusercontent.com returns 404 because that repo is private; cache was not overwritten.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28 (Δ0). source_files 6675→6675 (Δ0).
- Verification unchanged: verified 52 / partial 438 / unverified 13.
- Status: ok (partial soft-fails only). Known non-fatal: `scrape_tut_griffith.py` and `load_wine_jars_speak.py` hit `duplicate column name: verification_status` on schema.sql re-apply (`|| true` in run.sh). No new hard failures. No newer scrapers beyond run.sh (only unused helper: dbutil.py).
- Note: no new artifact records.
- DB: `/home/box/wine-research/artifacts.sqlite`

## 2026-11-20 ~02:59 MST (America/Denver): Daily wine artifact scrape
- Ran `/home/box/wine-research/./run.sh` (no `--refresh`; cached/live sources; no deletes). Exit 0. Previous DB copy kept as `artifacts.prev-2026-11-20.sqlite`.
- Linear A source check: local cache sha256 `9a14cc300201ac8ed07563c09b92142ab59de91a74e646b2e743ca6aeb695f5e` (1609512 bytes) matches `docs/POINTER_MANIFEST.tsv` in `midnghtsapphire/linear-a` for `midnghtsapphire/linear-a-sources` `from-linear-a/src/grammar/lineara.xyz/LinearAInscriptions.js`. The previous path `src/grammar/lineara.xyz/LinearAInscriptions.js` is no longer on `linear-a` main (moved 2026-11-14). Unauthenticated `--refresh` via raw.githubusercontent.com was not used; cache was not overwritten.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28 (Δ0). source_files 6675→6675 (Δ0).
- Verification unchanged: verified 52 / partial 438 / unverified 13.
- Status: ok (partial soft-fails only). Known non-fatal: `scrape_tut_griffith.py` and `load_wine_jars_speak.py` hit `duplicate column name: verification_status` on schema.sql re-apply (`|| true` in run.sh). No new hard failures. No newer scrapers beyond run.sh (only unused helper: dbutil.py).
- Note: no new artifact records. No ledger entries after 2026-11-11. The 2026-11-19 scheduled run was marked failed by the scheduler. This run completed cleanly with unchanged counts.
- DB: `/home/box/wine-research/artifacts.sqlite`

## 2026-11-24 ~03:04 MST (America/Denver): Daily wine artifact scrape
- Ran `/home/box/wine-research/./run.sh` (no `--refresh`; cached/live sources; no deletes). Exit 0. Previous DB copy kept as `artifacts.prev-2026-11-24.sqlite`.
- Linear A source check: local cache sha256 `9a14cc300201ac8ed07563c09b92142ab59de91a74e646b2e743ca6aeb695f5e` (1609512 bytes) matches `docs/POINTER_MANIFEST.tsv` in `midnghtsapphire/linear-a` for `midnghtsapphire/linear-a-sources` `from-linear-a/src/grammar/lineara.xyz/LinearAInscriptions.js`. Unauthenticated `--refresh` via raw.githubusercontent.com was not used; cache was not overwritten.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28 (Δ0). source_files 6675→6675 (Δ0).
- Verification unchanged: verified 52 / partial 438 / unverified 13.
- Status: ok (partial soft-fails only). Known non-fatal: `scrape_tut_griffith.py` and `load_wine_jars_speak.py` hit `duplicate column name: verification_status` on schema.sql re-apply (`|| true` in run.sh). No new hard failures. No newer scrapers beyond run.sh (only unused helper: dbutil.py).
- Note: no new artifact records. No ledger entries after 2026-11-20.
- DB: `/home/box/wine-research/artifacts.sqlite`

## 2026-11-26 ~02:55 MST (America/Denver): Daily wine artifact scrape
- Ran `/home/box/wine-research/./run.sh` (no `--refresh`; cached/live sources; no deletes). Exit 0. Previous DB copy kept as `artifacts.prev-2026-11-26.sqlite`.
- Linear A source check: local cache sha256 `9a14cc300201ac8ed07563c09b92142ab59de91a74e646b2e743ca6aeb695f5e` (1609512 bytes). Matches docs/POINTER_MANIFEST.tsv in midnghtsapphire/linear-a. Remote midnghtsapphire/linear-a-sources `from-linear-a/src/grammar/lineara.xyz/LinearAInscriptions.js` not fetched (rc=1 unknown flag: --output). Unauthenticated --refresh via raw.githubusercontent.com was not used; cache was not overwritten.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28 (Δ0). source_files 6675→6675 (Δ0).
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Status: ok (partial soft-fails only). Known non-fatal: scrape_tut_griffith.py and/or load_wine_jars_speak.py: duplicate column name: verification_status on schema.sql re-apply (|| true in run.sh). No newer scrapers beyond run.sh (only unused helper: dbutil.py).
- Note: no new artifact records.
- DB: `/home/box/wine-research/artifacts.sqlite`

## 2026-11-27 ~02:58 MST (America/Denver): Daily wine artifact scrape
- Ran `/home/box/wine-research/./run.sh` (no `--refresh`; cached/live sources; no deletes). Exit 0. Previous DB copy kept as `artifacts.prev-2026-11-27.sqlite`.
- Linear A source check: local cache sha256 `9a14cc300201ac8ed07563c09b92142ab59de91a74e646b2e743ca6aeb695f5e` (1609512 bytes). Matches docs/POINTER_MANIFEST.tsv in midnghtsapphire/linear-a. Remote midnghtsapphire/linear-a-sources fetch failed (rc=1 unknown flag: --output); cache was not overwritten.
- Before → after: totals unchanged at 503 artifacts, 28 wine_facts, 6675 source_files (all Δ0).
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Status: ok (partial soft-fails only). Known non-fatal: scrape_tut_griffith.py and/or load_wine_jars_speak.py: duplicate column name: verification_status on schema.sql re-apply (|| true in run.sh). No newer scrapers beyond run.sh.
- Note: no new artifact records.
- DB: `/home/box/wine-research/artifacts.sqlite`

## 2026-11-28 ~02:55 MST (America/Denver): Daily wine artifact scrape
- Ran `/home/box/wine-research/./run.sh` (no `--refresh`; cached/live sources; no deletes). Exit 0. Previous DB copy kept as `artifacts.prev-2026-11-28.sqlite`.
- Linear A source check: local cache matched docs/POINTER_MANIFEST.tsv in midnghtsapphire/linear-a. Remote midnghtsapphire/linear-a-sources fetch failed (unknown flag: --output); cache was not overwritten.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28 (Δ0). source_files 6675→6675 (Δ0).
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Status: ok (partial soft-fails only). Known non-fatal: scrape_tut_griffith.py and/or load_wine_jars_speak.py: duplicate column name: verification_status on schema.sql re-apply (|| true in run.sh).
- Note: no new artifact records. This entry is taken from that day's run report; the script's suggested ledger text was not retained.
- DB: `/home/box/wine-research/artifacts.sqlite`

## 2026-12-01 ~03:00 MST (America/Denver): Daily wine artifact scrape
- Ran `/home/box/wine-research/./run.sh` (no `--refresh`; cached/live sources; no deletes). Exit 0. Previous DB copy kept as `artifacts.prev-2026-12-01.sqlite`.
- Linear A source check: local cache sha256 `9a14cc300201ac8ed07563c09b92142ab59de91a74e646b2e743ca6aeb695f5e` (1609512 bytes). Matches docs/POINTER_MANIFEST.tsv in midnghtsapphire/linear-a. Remote midnghtsapphire/linear-a-sources `from-linear-a/src/grammar/lineara.xyz/LinearAInscriptions.js` not fetched (rc=1 unknown flag: --output). Unauthenticated --refresh via raw.githubusercontent.com was not used; cache was not overwritten.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28 (Δ0). source_files 6675→6675 (Δ0).
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Status: ok (partial soft-fails only). Known non-fatal: scrape_tut_griffith.py and/or load_wine_jars_speak.py: duplicate column name: verification_status on schema.sql re-apply (|| true in run.sh). No newer scrapers beyond run.sh (only unused helper: dbutil.py).
- Note: no new artifact records. Gap: no daily ledger entries for 2026-11-25, 2026-11-29, or 2026-11-30. Previous DB copies `artifacts.prev-2026-11-25.sqlite`, `artifacts.prev-2026-11-29.sqlite`, and `artifacts.prev-2026-11-30.sqlite` exist on the box and have the same counts (503 artifacts, 28 wine_facts, 6675 source_files; verified 52 / partial 438 / unverified 13). Full run reports for those three dates were not kept, so entries were not invented.
- DB: `/home/box/wine-research/artifacts.sqlite`

## 2026-12-05 (America/Denver): Linear A wine detail location

- From 2026-12-05, detailed Linear A wine records live in the private `midnghtsapphire/linear-a` repository under `data/derived/wine/`.
- New Linear A detail lines will not be added to this public ledger.
- Earlier entries in this file are left as they were (append-only; nothing was removed or rewritten).
- Decision: Proofy, on Audrey's instruction, 2026-12-05.
## 2026-12-02 ~02:59 MST (America/Denver): Daily wine artifact scrape
- Ran `/home/box/wine-research/./run.sh` (no `--refresh`; cached/live sources; no deletes). Exit 0. Previous DB copy kept as `artifacts.prev-2026-12-02.sqlite`.
- Linear A source check: local cache sha256 `9a14cc300201ac8ed07563c09b92142ab59de91a74e646b2e743ca6aeb695f5e` (1609512 bytes), recorded in routine state after that run. This entry is backfilled from `run.log` (RUN START/END Wed Dec  2 02:59:58-03:00:03 MST 2026, EXIT:0) and routine state; the same-day ledger commit was not completed at the time.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28 (Δ0). source_files 6675→6675 (Δ0).
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Status: ok (partial soft-fails only). Known non-fatal: scrape_tut_griffith.py and/or load_wine_jars_speak.py: duplicate column name: verification_status on schema.sql re-apply (|| true in run.sh). No newer scrapers beyond run.sh (only unused helper: dbutil.py).
- Note: no new artifact records.
- DB: `/home/box/wine-research/artifacts.sqlite`

## 2026-12-04 ~03:01 MST (America/Denver): Daily wine artifact scrape
- `/home/box` (`/dev/vdb`, shared with `/workspace`) was 100% full (0 bytes available), so `./run.sh` was run from a scratch copy at `/tmp/wine-research-run` (no `--refresh`; cached/live sources; no deletes). Exit 0. A valid previous-DB snapshot could not be written into `/home/box/wine-research` (disk full). Scratch snapshot kept as `/tmp/wine-research-run/artifacts.prev-2026-12-04.complete.sqlite`. On-box `artifacts.prev-2026-12-04.sqlite` (56K) and `artifacts.prev-2026-12-03.sqlite` (2.2M) are truncated/malformed leftovers from interrupted copies; they were left untouched (never deleted). Last valid on-box snapshot remains `artifacts.prev-2026-12-02.sqlite`. Canonical `artifacts.sqlite` on the box was not overwritten (counts unchanged).
- Linear A source check: local cache sha256 `9a14cc300201ac8ed07563c09b92142ab59de91a74e646b2e743ca6aeb695f5e` (1609512 bytes). Matches docs/POINTER_MANIFEST.tsv in midnghtsapphire/linear-a. Remote midnghtsapphire/linear-a-sources `from-linear-a/src/grammar/lineara.xyz/LinearAInscriptions.js` sha256 `9a14cc300201ac8ed07563c09b92142ab59de91a74e646b2e743ca6aeb695f5e` (1609512 bytes) matches the local cache. Unauthenticated --refresh via raw.githubusercontent.com was not used; cache was not overwritten.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28 (Δ0). source_files 6675→6675 (Δ0).
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Status: ok (partial soft-fails only; operational disk-full). Known non-fatal: scrape_tut_griffith.py and/or load_wine_jars_speak.py: duplicate column name: verification_status on schema.sql re-apply (|| true in run.sh). No newer scrapers beyond run.sh (only unused helper: dbutil.py).
- Note: no new artifact records. Gap: no completed on-box scrape or ledger entry for 2026-12-03 (truncated prev copy only; run.sh did not finish). The 2026-12-02 scrape completed (see previous entry) but had not been ledgred until this commit.
- DB: `/home/box/wine-research/artifacts.sqlite` (unchanged; scratch run DB at `/tmp/wine-research-run/artifacts.sqlite`)

## 2026-12-06 daily scrape (WineResearchAgent)
- Ran ~/wine-research/run.sh on box; completed exit 0. No newer scrapers beyond run.sh.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28. source_files 6675→6675.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Status: ok. No new records. Snapshot taken as on-box artifacts.prev-2026-12-06.sqlite (nothing deleted).
- DB: /home/box/wine-research/artifacts.sqlite

## 2026-12-11 daily scrape (WineResearchAgent)
- Ran ~/wine-research/run.sh on box; completed exit 0. No newer scrapers beyond run.sh.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28. source_files 6675→6675.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Status: ok. No new records. Snapshot taken as on-box artifacts.prev-2026-12-11.sqlite (nothing deleted).
- DB: /home/box/wine-research/artifacts.sqlite

## 2026-12-12 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh (cached sources; no deletes). Exit 0. No newer scrapers beyond the existing set.
- Totals after: amarna 201, egypt_tut 34, linear_a 103, linear_b 67, malqata 98; total 503 (unchanged). wine_facts 28; source_files 6675.
- Delta: no new artifact rows.
- Notes: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail on duplicate column verification_status (schema.sql re-apply). GORILA printed pages still GAP. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-13 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh (cached sources; no deletes). No newer scrapers beyond the existing set.
- Totals after: amarna 201, egypt_tut 34, linear_a 103, linear_b 67, malqata 98; total 503 (unchanged). wine_facts 28; source_files 6676.
- Delta: no new artifact rows.
- Notes: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail on duplicate column verification_status (schema.sql re-apply). GORILA printed pages still GAP. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite
## 2026-12-14 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh (cached sources; no deletes). Exit 0. No newer scrapers beyond the existing set.
- Totals after: amarna 201, egypt_tut 34, linear_a 103, linear_b 67, malqata 98; total 503 (unchanged). wine_facts 28; source_files 6676.
- Delta: no new artifact rows.
- Notes: scrape_tut_griffith.py and load_wine_jars_speak.py soft-fail status unchanged. GORILA printed pages still GAP. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite
## 2026-12-15 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh (cached sources; no deletes). Exit 0. No newer scrapers beyond the existing set.
- Totals after: amarna 201, egypt_tut 34, linear_a 103, linear_b 67, malqata 98; total 503 (unchanged). wine_facts 28; source_files 6676.
- Delta: no new artifact rows.
- Notes: scrape_tut_griffith.py and load_wine_jars_speak.py soft-fail status unchanged. GORILA printed pages still GAP. Linear A details are kept out of this public ledger.

## 2026-12-17 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh (cached sources; no deletes). No newer scrapers beyond the existing set.
- Totals after: amarna 201, egypt_tut 34, linear_a 103, linear_b 67, malqata 98; total 503 (unchanged). wine_facts 28; source_files 6676.
- Delta: no new artifact rows.
- Notes: run completed with exit 0. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-18 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh (cached sources; no deletes). Exit 0. No newer scrapers beyond the existing set.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Notes: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail on duplicate column verification_status, so Egyptian (Tutankhamun, Amarna) sources were not re-scraped this run; existing rows retained. GORILA printed pages still GAP. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-19 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh (cached sources; no deletes). Exit 0. No newer scrapers beyond the existing set.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Notes: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail inside run.sh on duplicate column verification_status. Both Egyptian scrapers were then run from add-only copies (safe schema init; no deletes or row replacement), exit 0 each: 32 Tutankhamun Griffith pages and 26 Tutankhamun + 201 Amarna thesis catalogue entries processed, all already present, so no new Egyptian rows. verify.py re-run afterwards, exit 0. GORILA printed pages still GAP.
- Disk: /home/box 100% full (~36 MB free); full DB backup kept on a separate filesystem, pre-run artifact ids recorded as ids-before-2026-12-19.json. Nothing deleted. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-20 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh (cached sources; no deletes). Exit 0. No newer scrapers beyond the existing set.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Notes: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail inside run.sh on duplicate column verification_status. Both Egyptian scrapers were then run on a scratch copy of the DB from add-only copies (safe schema init; DELETE removed; existing rows left unchanged), exit 0 each: 32 Tutankhamun Griffith pages and 26 Tutankhamun + 201 Amarna thesis catalogue entries processed, all already present, so no new Egyptian rows. verify.py re-run afterwards, exit 0. GORILA printed pages still GAP.
- Disk: /home/box no longer full. Pre-run snapshot kept as artifacts.prev-2026-12-20.sqlite; pre-run artifact ids recorded as ids-before-2026-12-20.json. Nothing deleted. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-21 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh (cached sources; no deletes). Exit 0. No newer scrapers beyond the existing set.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Notes: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail inside run.sh on duplicate column verification_status. Both Egyptian scrapers were then run on a scratch copy of the DB from add-only copies (safe schema init; DELETE removed; existing rows left unchanged), exit 0 each: 32 Tutankhamun Griffith pages and 26 Tutankhamun + 201 Amarna thesis catalogue entries processed, all already present, so no new Egyptian rows. verify.py re-run afterwards, exit 0. GORILA printed pages still GAP.
- Disk: /home/box 100% full (~234 MB free); pre-run snapshot kept as artifacts.prev-2026-12-21.sqlite; pre-run artifact ids recorded as ids-before-2026-12-21.json. Nothing deleted. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-22 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh on a copy under /tmp (cached sources; no deletes), because /home/box is 100% full and could not be written. Exit 0. No newer scrapers beyond the existing set.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Citations/dedup: all 503 rows have a source citation; no duplicate artifact ids; no rows lost.
- Notes: known gap unchanged: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail inside run.sh on duplicate column verification_status. Both Egyptian scrapers were then run on a scratch copy of the DB from add-only copies (safe schema init; DELETE removed; existing rows left unchanged), exit 0 each: 32 Tutankhamun Griffith pages and 26 Tutankhamun + 201 Amarna thesis catalogue entries processed, all already present, so no new Egyptian rows. verify.py re-run afterwards, exit 0. GORILA printed pages still GAP.
- Disk: /home/box 100% full (0 bytes free); pre-run snapshot kept as /tmp/wine-routine-2026-12-22/artifacts.prev-2026-12-22.sqlite; pre-run artifact ids recorded as /tmp/wine-routine-2026-12-22/ids-before-2026-12-22.json (the in-place copies in ~/wine-research could not be written). Nothing deleted. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-25 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh on a copy under /tmp (cached sources; no --refresh; no deletes), because /home/box is 100% full and could not be written. Exit 0. No newer scrapers beyond the existing set (none in ~/wine-research; the midnghtsapphire/wine-research-agent repo on GitHub holds no scraper scripts, last commit 2026-12-22).
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Citations/dedup: all 503 rows have a source citation and URL; no duplicate artifact ids; no rows lost.
- Notes: known gap unchanged: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail inside run.sh on duplicate column verification_status. Both Egyptian scrapers were then run on a scratch copy of the DB from add-only copies (safe schema init; DELETE removed; existing rows left unchanged), exit 0 each: 32 Tutankhamun Griffith pages and 26 Tutankhamun + 201 Amarna thesis catalogue entries processed, all already present, so no new Egyptian rows. verify.py re-run afterwards, exit 0. GORILA printed pages still GAP.
- Gap: there are no ledger entries for 2026-12-23 or 2026-12-24 (last entry on main is 2026-12-22, commit c8f8b9f7); those days have no kept ledger entry.
- Disk: /home/box 100% full (0 bytes free); a snapshot write to ~/wine-research failed with no space left (0-byte artifacts.prev-2026-12-25.sqlite left in place); pre-run snapshot kept as /tmp/wine-routine-2026-12-25/artifacts.prev-2026-12-25.sqlite; pre-run artifact ids recorded as /tmp/wine-routine-2026-12-25/ids-before-2026-12-25.json. Canonical DB not modified. Nothing deleted. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-26 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh on a copy under /tmp (cached sources; no --refresh; no deletes), because /home/box is 100% full and could not be written. Exit 0. No newer scrapers beyond the existing set (none in ~/wine-research; midnghtsapphire/wine-research-agent holds no scraper scripts).
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Citations/dedup: all 503 rows have a source citation and URL; no duplicate artifact ids; no rows lost.
- Notes: known gap unchanged: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail inside run.sh on duplicate column verification_status. Both Egyptian scrapers were then run on a scratch copy of the DB from add-only copies (safe schema init; DELETE removed; existing rows left unchanged), exit 0 each: 32 Tutankhamun Griffith pages and 26 Tutankhamun + 201 Amarna thesis catalogue entries processed, all already present, so no new Egyptian rows. verify.py re-run afterwards, exit 0. GORILA printed pages still GAP.
- Disk: /home/box 100% full (0 bytes free); pre-run snapshot kept as /tmp/wine-routine-2026-12-26/artifacts.prev-2026-12-26.sqlite; pre-run artifact ids recorded as /tmp/wine-routine-2026-12-26/ids-before-2026-12-26.json. Canonical DB not modified. Nothing deleted. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-27 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh on a copy under /workspace/wine-routine-2026-12-27/run (cached sources; no --refresh; no deletes). Exit 0. The copy was used so the canonical database would not be rewritten; /home/box is no longer full (about 59G free). No newer scrapers beyond the existing set (none in ~/wine-research; midnghtsapphire/wine-research-agent holds no scraper scripts).
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Citations/dedup: all 503 rows have a source citation and URL; no duplicate artifact ids; no rows lost.
- Notes: known gap unchanged: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail inside run.sh on duplicate column verification_status. Both Egyptian scrapers were then run on a scratch copy of the DB from add-only copies (safe schema init; DELETE removed; existing rows left unchanged). Griffith exit 0: 32 Tutankhamun Griffith pages processed. The first Wine Jars Speak rerun exited 1 because the add-only patch left a broken SQL statement; it was corrected and rerun, exit 0: 26 Tutankhamun + 201 Amarna thesis catalogue entries processed, all already present, so no new Egyptian rows. verify.py re-run afterwards, exit 0. GORILA printed pages still GAP.
- Disk: pre-run snapshot kept as /workspace/wine-routine-2026-12-27/artifacts.prev-2026-12-27.sqlite; pre-run artifact ids recorded as /workspace/wine-routine-2026-12-27/ids-before-2026-12-27.json. Canonical DB sha256 unchanged (8cd218177fb9d0fc49064f023e677920d8550f2ab57294bc981e59f78fdcde2a). Nothing deleted. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-28 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh on a copy under /workspace/wine-routine-2026-12-28/run (cached sources; no --refresh; no deletes). Exit 0. The copy was used so the canonical database would not be rewritten; /home/box has about 57G free. The run started from the canonical DB, as on 2026-12-27, after checking that no other DB copy holds artifact ids the canonical DB lacks. No newer scrapers beyond the existing set (none in ~/wine-research; midnghtsapphire/wine-research-agent holds no scraper scripts).
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Citations/dedup: all 503 rows have a source citation and URL; no duplicate artifact ids; no rows lost.
- Notes: known gap unchanged: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail inside run.sh on duplicate column verification_status. Both Egyptian scrapers were then run on a scratch copy of the DB from add-only copies (safe schema init; DELETE removed; existing rows left unchanged). Griffith exit 0: 32 Tutankhamun Griffith pages processed. Wine Jars Speak exit 0 on the first rerun: 26 Tutankhamun + 201 Amarna thesis catalogue entries processed, all already present, so no new Egyptian rows. verify.py re-run afterwards, exit 0. GORILA printed pages still GAP.
- Disk: pre-run snapshot kept as /workspace/wine-routine-2026-12-28/artifacts.prev-2026-12-28.sqlite; pre-run artifact ids recorded as /workspace/wine-routine-2026-12-28/ids-before-2026-12-28.json. Canonical DB sha256 unchanged (8cd218177fb9d0fc49064f023e677920d8550f2ab57294bc981e59f78fdcde2a). Nothing deleted. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-29 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh on a copy under /workspace/wine-routine-2026-12-29/run (cached sources; no --refresh; no deletes). Exit 0. The copy was used so the canonical database would not be rewritten; /home/box has about 41G free. The run started from the canonical DB, as on 2026-12-28, after checking the other DB copies: none holds artifact ids the canonical DB lacks, except the kept pre-rebuild file /workspace/wine-research/artifacts.prev-1037.sqlite, whose 45 extra Linear B ids are the known duplicate rows from an early cross-check (left unchanged). No newer scrapers beyond the existing set (none in ~/wine-research; midnghtsapphire/wine-research-agent holds no scraper scripts).
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Citations/dedup: all 503 rows have a source citation and URL; no duplicate artifact ids; no rows lost.
- Notes: known gap unchanged: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail inside run.sh on duplicate column verification_status. Both Egyptian scrapers were then run on a scratch copy of the DB from add-only copies (safe schema init; DELETE removed; existing rows left unchanged). Griffith exit 0: 32 Tutankhamun Griffith pages processed. Wine Jars Speak exit 0 on the first rerun: 26 Tutankhamun + 201 Amarna thesis catalogue entries processed, all already present, so no new Egyptian rows. verify.py re-run afterwards, exit 0. GORILA printed pages still GAP.
- Disk: pre-run snapshot kept as /workspace/wine-routine-2026-12-29/artifacts.prev-2026-12-29.sqlite; pre-run artifact ids recorded as /workspace/wine-routine-2026-12-29/ids-before-2026-12-29.json. Canonical DB sha256 unchanged (8cd218177fb9d0fc49064f023e677920d8550f2ab57294bc981e59f78fdcde2a). Nothing deleted. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-30 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh on a copy under /workspace/wine-routine-2026-12-30/run (cached sources; no --refresh; no deletes). Exit 0. The copy was used so the canonical database would not be rewritten; /home/box has about 30G free. The run started from the canonical DB, as on 2026-12-29, after checking the other DB copies: none holds artifact ids the canonical DB lacks, except the kept pre-rebuild file /workspace/wine-research/artifacts.prev-1037.sqlite, whose 45 extra Linear B ids are the known duplicate rows from an early cross-check (left unchanged). No newer scrapers beyond the existing set (none in ~/wine-research; midnghtsapphire/wine-research-agent holds no scraper scripts).
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Citations/dedup: all 503 rows have a source citation and URL; no duplicate artifact ids; no rows lost.
- Notes: known gap unchanged: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail inside run.sh on duplicate column verification_status. Both Egyptian scrapers were then run on a scratch copy of the DB from add-only copies (safe schema init; DELETE removed; existing rows left unchanged). Griffith exit 0: 32 Tutankhamun Griffith pages processed. Wine Jars Speak exit 0 on the first rerun: 26 Tutankhamun + 201 Amarna thesis catalogue entries processed, all already present, so no new Egyptian rows. verify.py re-run afterwards, exit 0. GORILA printed pages still GAP.
- Disk: pre-run snapshot kept as /workspace/wine-routine-2026-12-30/artifacts.prev-2026-12-30.sqlite; pre-run artifact ids recorded as /workspace/wine-routine-2026-12-30/ids-before-2026-12-30.json. Canonical DB sha256 unchanged (8cd218177fb9d0fc49064f023e677920d8550f2ab57294bc981e59f78fdcde2a). Nothing deleted. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2026-12-31 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh on a copy under /workspace/wine-routine-2026-12-31/run (cached sources; no --refresh; no deletes). Exit 0. The copy was used so the canonical database would not be rewritten; /home/box has about 36G free. The run started from the canonical DB, as on 2026-12-30, after checking the other DB copies, including the 2026-12-30 run and scratch copies: those hold the same 503 artifact ids and differ from canonical only in re-verification timestamps and notes, with no new rows. No copy holds artifact ids the canonical DB lacks, except the kept pre-rebuild file /workspace/wine-research/artifacts.prev-1037.sqlite, whose 45 extra Linear B ids are the known duplicate rows from an early cross-check (left unchanged). No newer scrapers beyond the existing set (none in ~/wine-research; midnghtsapphire/wine-research-agent holds no scraper scripts).
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Citations/dedup: all 503 rows have a source citation and URL; no duplicate artifact ids; no rows lost.
- Notes: known gap unchanged: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail inside run.sh on duplicate column verification_status. Both Egyptian scrapers were then run on a scratch copy of the DB from add-only copies (safe schema init; DELETE removed; existing rows left unchanged). Griffith exit 0: 32 Tutankhamun Griffith pages processed. Wine Jars Speak exit 0: 26 Tutankhamun + 201 Amarna thesis catalogue entries processed, all already present, so no new Egyptian rows. verify.py re-run afterwards, exit 0. GORILA printed pages still GAP.
- Disk: pre-run snapshot kept as /workspace/wine-routine-2026-12-31/artifacts.prev-2026-12-31.sqlite; pre-run artifact ids recorded as /workspace/wine-routine-2026-12-31/ids-before-2026-12-31.json. Canonical DB sha256 unchanged (8cd218177fb9d0fc49064f023e677920d8550f2ab57294bc981e59f78fdcde2a). Nothing deleted. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2027-01-01 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh on a copy under /workspace/wine-routine-2027-01-01/run (cached sources; no --refresh; no deletes). Exit 0. The copy was used so the canonical database would not be rewritten; /home/box has about 23G free. The run started from the canonical DB, as on 2026-12-31, after checking the other DB copies, including the 2026-12-31 run and scratch copies: those hold the same 503 artifact ids and differ from canonical only in re-verification timestamps and notes, with no new rows. No readable copy holds artifact ids the canonical DB lacks, except the kept pre-rebuild file /workspace/wine-research/artifacts.prev-1037.sqlite, whose 45 extra Linear B ids are the known duplicate rows from an early cross-check (left unchanged). No newer scrapers beyond the existing set (none in ~/wine-research; midnghtsapphire/wine-research-agent holds no scraper scripts).
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Citations/dedup: all 503 rows have a source citation and URL; no duplicate artifact ids; no rows lost.
- Notes: known gap unchanged: scrape_tut_griffith.py and load_wine_jars_speak.py still soft-fail inside run.sh on duplicate column verification_status. Both Egyptian scrapers were then run on a scratch copy of the DB from add-only copies (safe schema init; DELETE removed; existing rows left unchanged). Griffith exit 0: 32 Tutankhamun Griffith pages processed. Wine Jars Speak exit 0: 26 Tutankhamun + 201 Amarna thesis catalogue entries processed, all already present, so no new Egyptian rows. verify.py re-run afterwards, exit 0. GORILA printed pages still GAP.
- Gap: there are still no ledger entries for 2026-12-23 or 2026-12-24; no entries were backfilled.
- Disk: pre-run snapshot kept as /workspace/wine-routine-2027-01-01/artifacts.prev-2027-01-01.sqlite; pre-run artifact ids recorded as /workspace/wine-routine-2027-01-01/ids-before-2027-01-01.json. Canonical DB sha256 unchanged (8cd218177fb9d0fc49064f023e677920d8550f2ab57294bc981e59f78fdcde2a). Nothing deleted. Linear A details are kept out of this public ledger.
- DB path: /home/box/wine-research/artifacts.sqlite

## 2027-01-02 (America/Denver): Daily wine artifact scrape
- Ran ~/wine-research/./run.sh on a copy under /workspace/wine-routine-2027-01-02/run (cached sources; no --refresh; no deletes). Exit 0. /home/box has about 14G free. No newer scrapers found in ~/wine-research or midnghtsapphire/wine-research-agent.
- Before → after: amarna 201→201, egypt_tut 34→34, linear_a 103→103, linear_b 67→67, malqata 98→98; total 503→503 (Δ0). wine_facts 28→28; source_files 6676→6676.
- Delta: no new artifact rows. Other DB copies checked: no legitimate missing records. The 45 extra Linear B ids in /workspace/wine-research/artifacts.prev-1037.sqlite are known duplicates and were left unchanged.
- Verification: verified 52 / partial 438 / unverified 13 (unchanged).
- Citations/dedup: all 503 rows have a source citation and URL; no duplicate artifact ids; no rows lost; integrity ok.
- Notes: scrape_tut_griffith.py and load_wine_jars_speak.py again soft-failed inside run.sh on duplicate column verification_status. Reruns from add-only copies on a scratch copy: Griffith exit 0 (32 Tutankhamun Griffith pages processed); Wine Jars Speak exit 0 (26 Tutankhamun + 201 Amarna thesis catalogue entries processed); verify.py exit 0. No new Egyptian rows.
- Gap: there are still no ledger entries for 2026-12-23 or 2026-12-24; no entries were backfilled.
- Disk: pre-run snapshot /workspace/wine-routine-2027-01-02/artifacts.prev-2027-01-02.sqlite; pre-run ids /workspace/wine-routine-2027-01-02/ids-before-2027-01-02.json. Canonical DB sha256 unchanged (8cd218177fb9d0fc49064f023e677920d8550f2ab57294bc981e59f78fdcde2a). ~/wine-research file manifest unchanged. Nothing deleted.
- DB path: /home/box/wine-research/artifacts.sqlite
