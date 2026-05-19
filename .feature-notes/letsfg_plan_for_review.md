# Plan: Country/Region Filter for LetsFG (TO BE REVIEWED)

Fork: github.com/mneves75/LetsFG at ~/dev/LetsFG (in sync with upstream main)
Branch to create: feat/country-region-filter

## 1. Goal
Add --country and --region flags so users can restrict search to connectors serving a country. `--country BR` returns flights only from sources serving the Brazilian market (GOL, Azul, LATAM, Decolar, etc.). Default behavior unchanged.

## 2. Design decisions (locked)
1. CONNECTOR_COUNTRIES: dict[str, set[str]] (per-source set of country codes, not single value). Semantic = "markets this source serves" (not HQ).
2. --country BR,AR AND repeated --country BR --country AR both supported.
3. --region predefined only: latin-america, eu, mena, asia, africa, north-america, oceania.
4. Filter semantic: "sources serving country X" (kayak.com.br counts, kayak.com doesn't).
5. Backend (api.letsfg.co Cloud Run paid GDS) SKIPPED when country filter active.
6. Empty intersection = hard fail before search starts.
7. --mode fast --country BR = intersection (not override). Fail if empty.
8. GLOBAL_AGGREGATORS set (kiwi, skyscanner_meta, kayak_meta, momondo_meta) opt-in via --include-global.
9. Unknown source IDs: STRICT exclusion when filter active.
10. Tier 1 (~150 airline_direct sources): auto-derived from AIRLINE_COUNTRIES at line 402 of airline_routes.py.
11. Tier 2 (~25 OTAs/metas): manually curated in same PR.

## 3. File-by-file patch list
- PATCH 1: NEW sdk/python/letsfg/connectors/source_regions.py (~150 lines). Exports: CONNECTOR_COUNTRIES, REGIONS, GLOBAL_AGGREGATORS, normalize_country_codes(), resolve_country_filter(country, region) -> frozenset[str]|None, connector_matches(source_id, country_filter, include_global) -> bool.
- PATCH 2: MODIFY sdk/python/letsfg/models/flights.py FlightSearchRequest — add `country_filter: Optional[frozenset[str]] = None` and `include_global: bool = False`.
- PATCH 3: MODIFY sdk/python/letsfg/cli.py:336 search() — add typer options --country/-C (List[str]), --region (str), --include-global (bool). Call resolve_country_filter(), hard-fail with _err() if invalid region or empty intersection. Pass to search_local().
- PATCH 4: MODIFY sdk/python/letsfg/local.py:46 search_local() — add country_filter, include_global params; set on FlightSearchRequest.
- PATCH 5: MODIFY sdk/python/letsfg/connectors/engine.py:862 search_flights() — read req.country_filter, req.include_global.
- PATCH 6: MODIFY sdk/python/letsfg/connectors/engine.py:930-988 — apply connector_matches() predicate AFTER route relevance, BEFORE _FAST_MODE_SOURCES. Also gate special connectors (ryanair_direct, wizzair_direct, kiwi_connector) on same predicate.
- PATCH 7: MODIFY sdk/python/letsfg/connectors/engine.py:909 backend_available — skip backend when country_filter is set.
- PATCH 8: NEW sdk/python/tests/test_source_country_filter.py — 5 unit tests (see §5 of plan).
- PATCH 9: MODIFY README.md (root + sdk/python) — add --country / --region example to "Get started".
- PATCH 10: MODIFY CONNECTOR_STATUS.md — note country mapping is in source_regions.py.

## 4. CONNECTOR_COUNTRIES population strategy
Three tiers:
- Tier 1 (auto): for each airline_key in AIRLINE_COUNTRIES, emit `f"{airline_key}_direct" → AIRLINE_COUNTRIES[airline_key]`. Covers ~150 sources for free.
- Tier 2 (manual): OTAs/metas. Examples: despegar_ota → {AR, BR, MX, CL, CO, PE, UY, EC, BO, PY, VE, US}; tripcom_ota → broad Asia + global; easemytrip_ota → {IN, AE, US, GB, SG, AU}; almosafer_ota → {SA, AE, KW, QA, BH, OM}; etc.
- Tier 3 (global): kiwi_connector, skyscanner_meta, kayak_meta, momondo_meta, skiplagged_meta → in GLOBAL_AGGREGATORS set.

## 5. Test plan (test_source_country_filter.py)
- test_country_filter_brazil_keeps_brazilian_sources: country={BR} → gol_direct, azul_direct, latam_direct, despegar_ota all match.
- test_country_filter_excludes_unrelated_sources: country={BR} → ryanair_direct, indigo_direct excluded.
- test_include_global_admits_aggregators: kiwi_connector excluded by default, included with include_global=True.
- test_region_latin_america_resolves_countries: resolve_country_filter(region="latin-america") ⊇ {BR, AR, CL, CO, PE}.
- test_invalid_region_raises: resolve_country_filter(region="atlantis") raises ValueError.
- test_engine_intersects_country_with_fast_mode: req with country={BR} + mode=fast → only sources in both sets.

## 6. UX after change
```
letsfg search BSB SDU 2026-05-24 --country BR
letsfg search BSB SDU 2026-05-24 --country BR,AR
letsfg search GRU LIM 2026-06-15 --region latin-america
letsfg search BSB SDU 2026-05-24 --country BR --mode fast
letsfg search BSB SDU 2026-05-24 --country BR --include-global
letsfg search BSB SDU 2026-05-24 --country XX → hard fail listing valid codes
```

## 7. PR scope
- ~400 added LOC, ~30 changed (engine.py filter chain)
- 6 modified files, 2 new
- No breaking changes (all new flags default to None/False)
- CI risk: low (unit tests are self-contained, no network)
- Time: 2-3h impl + 1h Tier 2 curation
- Branch on fork → PR upstream to LetsFG/LetsFG main
