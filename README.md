# matzip

국회의원들이 법인카드로 어디서 밥을 먹는지 찾아보는 CLI 도구입니다.

CLI to explore where Korean legislators dine on the government's card.
Wraps public transparency data from [restaurant.coroke.net](https://restaurant.coroke.net/).

---

## Install

```bash
git clone https://github.com/kyleok/matzip.git
cd matzip
chmod +x matzip
```

Requires: `jq`, `curl`, `python3` (standard on macOS/Linux).

Optionally add to PATH:
```bash
ln -s "$(pwd)/matzip" ~/.local/bin/matzip
```

## Find restaurants near you

```bash
# By address
matzip nearby 서울 여의도 --km 3

# By coordinates
matzip nearby 37.39 127.05 --km 1
```

This is the main thing. Give it an address (or lat/lng), get back restaurants that legislators visited nearby, sorted by distance.

## Other commands

```bash
matzip search 강남              # Search by name or address
matzip top -n 10                # Top restaurants (--sort members|amount|count|avg)
matzip info 남도마루             # Restaurant details + visitor list
matzip member 김정재             # Where did a legislator eat?
matzip geocode 서울 여의도       # Address → coordinates
matzip stats                    # Dataset summary
```

## Options

- `--json` — JSON output (for scripts and agents)
- `--source {all,assembly,press,jinsook}` — Filter by dataset
- `-n N` — Limit results
- `--km K` — Search radius for `nearby` (default: 3km)

## Agent integration

If you use an AI agent (OpenClaw, Claude Code, etc.), just ask it to set up matzip as a skill. See [AGENT.md](AGENT.md) for details.

## Data

Korean legislators use government corporate cards (법인카드) for official meals. This spending is public record. All data from [restaurant.coroke.net](https://restaurant.coroke.net/), compiling public transparency data originally reported by [OhmyNews](http://www.ohmynews.com/) and [NewsRapa](https://www.newsrapa.com/). Geocoding via [Nominatim / OpenStreetMap](https://nominatim.openstreetmap.org/).

## Special Thanks

- [@rainygirl_](https://x.com/rainygirl_) for building [restaurant.coroke.net](https://restaurant.coroke.net/)

## License

MIT
