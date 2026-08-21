# Trade Show Exhibitor Data (samples)

Open sample data of trade show and conference **exhibitor lists** — who exhibited at which event, with booth numbers where the organiser published them.

The samples in this repo come from the public event previews on [ExhibitorLens](https://exhibitorlens.com/), a searchable index of 637 trade show exhibitor lists covering 5,648 exhibiting companies across 25 verticals, with cross-event search and CSV export.

## What's in here

[`sample-exhibitor-lists.csv`](sample-exhibitor-lists.csv) — 10 exhibitors from each of these events:

| Event | Vertical |
| --- | --- |
| FABTECH 2026 | Metal forming & fabricating |
| Commercial UAV Expo 2026 | Drones / UAV |
| MRO Americas 2026 | Aviation maintenance |

## Schema

| Column | Meaning |
| --- | --- |
| `event` | Event edition slug |
| `company` | Exhibiting company name, as published by the organiser |
| `domain` | Company website domain, where published |
| `booth` | Booth/stand number, where published |
| `country` | Company country, where published |

Empty cells mean the organiser did not publish that field for that exhibitor.

## Use cases

- B2B prospecting: companies that exhibit are actively selling into that vertical
- Event marketing research: compare exhibitor rosters across editions
- Enriching a CRM with booth-level event presence

## Full dataset

Every event on [exhibitorlens.com](https://exhibitorlens.com/) previews 10 exhibitors without an account; the full index is searchable across all events and exports to CSV.

## License

The sample data in this repo is released under [CC0](https://creativecommons.org/publicdomain/zero/1.0/) — use it for anything, no attribution required. Company names and booth numbers are facts published by the respective event organisers.
