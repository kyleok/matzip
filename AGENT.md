# matzip — Agent Integration Guide

## What is matzip?

A CLI tool that queries Korean legislators' corporate card restaurant spending data. Use it to find restaurants near a location, look up where specific legislators dined, or explore spending patterns.

## Setup

Ensure `matzip` is in PATH or call it by full path. Requires: `jq`, `curl`, `python3`.

## Usage for Agents

**Always use `--json` flag** for structured, parseable output.

### Find restaurants near a location
```bash
# By Korean address (auto-geocodes)
matzip nearby 서울 여의도 --km 2 --json

# By coordinates
matzip nearby 37.53 126.92 --km 1 --json
```
Returns array of objects with: `name`, `addr`, `lat`, `lng`, `members`, `count`, `amount`, `avg`, `source`, `distance_km`.

### Search restaurants
```bash
matzip search 강남 --json
```

### Top restaurants
```bash
matzip top -n 5 --sort amount --json
# Sort options: members (legislators who visited), amount (total spent), count (visit count), avg (avg per visit)
```

### Restaurant details
```bash
matzip info 남도마루 --json
```
Returns restaurant object + `visitors` array with legislator names, parties, and visit dates.

### Legislator lookup
```bash
matzip member 김정재 --json
```
Returns array of restaurants the legislator visited, sorted by visit frequency.

### Geocode address
```bash
matzip geocode 서울 여의도 --json
# Returns: {"lat": 37.5219, "lng": 126.9245}
```

### Dataset stats
```bash
matzip stats --json
```

## Filter by data source

Use `--source` to filter: `assembly` (국회), `press` (언론), `jinsook` (이진숙), or `all` (default).

```bash
matzip top -n 5 --source assembly --json
```

## Example agent workflow

User asks: "What's the best restaurant near 여의도?"

```bash
# 1. Find nearby, sorted by popularity
matzip nearby 여의도 --km 1 --json | jq 'sort_by(-.members) | .[0]'

# 2. Get details on the top result
matzip info 남도마루 --json
```

## Rate limits

Address geocoding (`nearby` with address, `geocode`) uses Nominatim's free API: **max 1 request per second**. For repeated or bulk queries, geocode once and reuse the coordinates with `matzip nearby <lat> <lng>`.

## Data freshness

Data is bundled in the repo.
