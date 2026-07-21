---
name: augrented-buildings
description: >-
  How to use the Augrented Buildings MCP server effectively across all supported cities.
  Use this skill whenever the user asks about residential buildings, housing violations,
  code enforcement, 311 complaints, landlord portfolios, building risk scores, or anything
  requiring building data in NYC, San Francisco, Los Angeles, Austin, or Chicago.
  Also use it when interacting with tools that have names starting with `nyc_`, `sf_`,
  `la_`, `austin_`, or `chicago_`, or when the user mentions BBL, blocklot, APN, geo_id, PIN, or building addresses.
---

# Augrented Buildings Agent Guide

## Overview

Read-only MCP tools for discovering residential buildings, inspecting risk and complaint metrics, and comparing landlord portfolios across NYC, San Francisco, Los Angeles, Austin, and Chicago.

**Server endpoint:** Streamable HTTP at `/.well-known/mcp-server-card`

**Supported cities:** `nyc`, `sf`, `la`, `austin`, `chicago`

**Session model:** The MCP server stores a `selected_city` in session state. Generic tools (`find_buildings`, `get_building_profile`, etc.) route to the right city automatically. If no city is selected, the tool elicits one.

**Capabilities per city:**
- `building-search` — find/select a building by address or parcel ID
- `building-profile` — grouped profile (ownership, risk, complaints, violations)
- `building-records` — raw records from city-specific datasets
- `landlord-search` / `landlord-portfolio` — find landlords and list their buildings

---

## Generic Tools (city-routed)

These tools automatically dispatch to the correct city implementation based on session state or an explicit `city` parameter.

### `find_buildings(query, city=None, limit=10)`
Search and select a building. Returns candidates and offers to select one.

### `get_selected_building()`
Return the currently selected building for the active city.

### `get_building_profile(city=None, building_id=None)`
Return a grouped profile. `building_id` is city-specific:
- **NYC** — BBL (10 digits)
- **SF** — blocklot
- **LA** — APN
- **Austin** — geo_id
- **Chicago** — PIN (Cook County Property Index Number, 14 digits)

### `get_building_records(dataset_name, city=None, building_id=None, limit=20)`
Fetch raw records from a named dataset for the selected building.

### `find_landlords(name, city=None, limit=10)`
Search landlord/owner names.

### `select_landlord(name, city=None)`
Select a landlord by name, eliciting only when ambiguous.

### `list_landlord_buildings(city=None, landlord_name=None, limit=10)`
List a landlord's buildings sorted by violations.

### `select_city(city=None)` / `get_selected_city_tool()`
Explicitly set or inspect the session's selected city.

---

## NYC Tool Reference (`nyc_*`)

**Parcel ID:** BBL (borough-block-lot, 10 digits)

### nyc_find_buildings(query, limit=10)
Search by address fragment, street name, or exact BBL. Elicits selection when ambiguous.

**Best query formats:**
1. **Exact BBL** — `"1013840069"` (always best)
2. **House number + street** — `"2 East 70th Street"`, `"235 Troy Ave"`
3. **Add borough/ZIP if ambiguous** — `"2 East 70th Street Manhattan 10021"`

**Important:** The DB uses both full and abbreviated suffixes. If the first search fails, retry with the alternate suffix.

**Queens addresses:** Preserve hyphenated house numbers exactly (`"36-05 108th Street"`).

**Multi-address buildings:** `address_concat` contains comma-separated frontage addresses. If one frontage fails, retry another.

### nyc_get_building_profile(bbl=None)
Grouped profile including:
- `ownership`, `physical_profile`, `risk_forecast`
- `complaints_and_violations` — HPD violations, 311 calls, DOB complaints/ECB
- `habitability` — bedbug data
- `enforcement_and_financial` — emergency repairs, liens, marshal evictions

### nyc_get_building_records(dataset_name, limit=20, bbl=None)
**Supported datasets:**
- `311` / `service_requests_311`
- `dob_violations`
- `hpd_complaints` / `housing_maintenance_code_complaints_and_problems`
- `hpd_violations` / `housing_maintenance_code_violations`

### nyc_find_landlords(name, limit=10)
### nyc_select_landlord(name)
### nyc_list_landlord_buildings(landlord_name=None, limit=10)
Sorted by HPD class B + C violations.

---

## San Francisco Tool Reference (`sf_*`)

**Parcel ID:** blocklot (numeric block + lot)

### sf_find_buildings(query, limit=10)
Search by address fragment, street name, or exact blocklot. Elicits selection when ambiguous.

### sf_get_building_profile(blocklot=None)
Grouped profile including:
- `identity` — blocklot, block, lot, address
- `physical_profile` — units, stories, year built, area, lat/lon
- `risk_forecast` — DBI NOV probability predictions
- `complaints_and_violations` — DBI complaints, DBI NOVs, second NOVs, final warnings, director hearings, city attorney cases, 311 calls, fire incidents
- `regulatory` — permits, permit costs
- `peer_context` — neighborhood rank/decile

### sf_get_building_records(dataset_name, limit=20, blocklot=None)
**Supported datasets:**
- `building_permits`
- `plumbing_permits`
- `electrical_permits`
- `soft_story`
- `building_violations` (NOV)
- `dbi_complaints`
- `planning_project`
- `planning_non_project`
- `calls_311`

### sf_find_landlords(name, limit=10)
### sf_select_landlord(name)
### sf_list_landlord_buildings(landlord_name=None, limit=10)
Sorted by DBI NOV count.

---

## Los Angeles Tool Reference (`la_*`)

**Parcel ID:** APN (Assessor's Parcel Number)

### la_find_buildings(query, limit=10)
Search by address fragment, neighborhood, ZIP, or exact APN. Elicits selection when ambiguous.

### la_get_building_profile(apn=None)
Grouped profile including:
- `identity` — APN, PIN, address, neighborhood, ZIP
- `physical_profile` — units, year built, total area, lat/lon, zoning, use code
- `ownership` — owner name, owner address
- `sales` — last sale amount and date
- `risk_forecast` — violation probability with clean/moderate/severe breakdown
- `complaints_and_violations` — violations, complaints, 311 calls, foreclosures, inspections
- `regulatory` — permits and permit valuation
- `peer_context` — neighborhood rank/decile

### la_get_building_records(dataset_name, limit=20, apn=None)
**Supported datasets:**
- `code_enforcement_cases`
- `code_enforcement_closed`
- `building_permits`
- `electrical_permits`
- `mechanical_permits`
- `calls_311` (MyLA311 Service Requests)
- `building_safety_requests_closed`
- `foreclosures`

### la_find_landlords(name, limit=10)
### la_select_landlord(name)
### la_list_landlord_buildings(landlord_name=None, limit=10)
Sorted by violation count.

---

## Austin Tool Reference (`austin_*`)

**Parcel ID:** geo_id (TCAD parcel ID, also called parcelid/tcad_id)

### austin_find_buildings(query, limit=10)
Search by address fragment, ZIP, or exact geo_id. Elicits selection when ambiguous.

### austin_get_building_profile(geo_id=None)
Grouped profile including:
- `identity` — geo_id, address, street name, neighborhood (ZIP), ZIP
- `physical_profile` — units, building count, year built, total area, size sq ft, lat/lon, property type
- `ownership` — owner name, owner address, agent name, agent address
- `assessed_values` — appraised and assessed value
- `risk_forecast` — violation probability with clean/moderate/severe breakdown
- `complaints_and_violations` — complaints, violations, ROP violations/deficiencies/activity, fire incidents, 311 calls
- `regulatory` — permits and permit valuation
- `peer_context` — neighborhood rank/decile

### austin_get_building_records(dataset_name, limit=20, geo_id=None)
**Supported datasets:**
- `code_complaints`
- `building_permits`
- `construction_permits`
- `rop_activity` (Repeat Offender Program)
- `rop_deficiencies`
- `rop_violation_cases`
- `calls_311` (Austin 311 Service Requests)
- `affordable_housing`

### austin_find_landlords(name, limit=10)
### austin_select_landlord(name)
### austin_list_landlord_buildings(landlord_name=None, limit=10)
Sorted by violation count.

---

## Chicago Tool Reference (`chicago_*`)

Chicago is a live, supported city (buildings are browsable under `augrented.com/chicago/...`). The generic city-routed tools (`find_buildings`, `get_building_profile`, `get_building_records`, `find_landlords`, etc.) all route to Chicago when the selected city is `chicago` or `city="chicago"` is passed explicitly.

**Parcel ID:** PIN (Cook County Property Index Number, 14 digits)

### chicago_find_buildings(query, limit=10)
Search by address fragment, street name, ZIP, or exact PIN. Elicits selection when ambiguous. The same substring-match caveats apply as for other cities — see Common Pitfalls (send a house number + street, and retry with the alternate street-suffix form if the first attempt fails).

### chicago_get_building_profile(pin=None)
Grouped profile in the same shape as the other cities (identity, physical profile, ownership, risk forecast, complaints and violations, regulatory/permits, and peer context).

### chicago_get_building_records(dataset_name, limit=20, pin=None)
Fetch raw records from a named Chicago dataset for the selected building. Available `dataset_name` values follow the same building-permits / violations / 311 pattern as the other cities; discover the exact set from a building profile rather than assuming, since the Chicago dataset catalog is still being finalized.

### chicago_find_landlords(name, limit=10)
### chicago_select_landlord(name)
### chicago_list_landlord_buildings(landlord_name=None, limit=10)
Sorted by violation count.

---

## Agent Workflow Patterns

### Pattern 1: Find → Profile → Records (any city)
1. Call the city-specific `find_buildings` with the most specific address or parcel ID.
2. If status is `selected`, call `get_building_profile` without an explicit ID.
3. Call `get_building_records` without an explicit ID to inspect raw records.

### Pattern 2: Retry with alternate suffix
If `find_buildings` returns `not_found` or selects the wrong building:
- Retry with the abbreviated/full alternate of the street suffix.
- Example: `"2 East 70th Street"` → `"2 East 70th St"`.

### Pattern 3: Parcel ID-first for precision
When a user mentions an exact parcel ID (BBL, blocklot, APN, or geo_id), always prefer passing it directly over address text.

### Pattern 4: Generic tool with explicit city
If the user hasn't selected a city yet, you can call `find_buildings(query, city="nyc")` (or `sf`, `la`, `austin`) to avoid elicitation.

---

## Common Pitfalls

- **Do not** send only borough, neighborhood, or ZIP without a house number and street — the search does substring matching on address fields, not geocoding.
- **Do not** append a trailing city/state qualifier or comma to a house-number + street query (e.g. `"274 Lexington St, San Francisco"`). Because matching is substring-based, the extra text prevents a match against the stored address (which may also be a range like `"272-274 Lexington St"`). Send the bare house number + street, and retry with the alternate street-suffix/direction form (`St`↔`Street`, `W`↔`West`) if the first attempt returns nothing.
- **Do not** assume a building has a single address — many buildings span multiple frontages. The `selected_building` result only shows the primary address, but the full profile contains the parcel ID needed for records lookup.
- **Do not** pass an explicit parcel ID to profile/record tools unless the user explicitly overrides — let session state handle the selected building.
- **Do not** mix city prefixes — after calling `nyc_find_buildings`, only `nyc_*` tools will work on the selected building. If the user switches cities, call `select_city` or the new city's `find_buildings`.
