# Mexico Companies Lista de empresas de Mexican 2026

Structured zero PII CC BY 4.0 sample of 50 records drawn from 72,545 verified entities in the SpecStream Mexico Empresas directory Mexico Companies Lista de empresas de Mexican 2026 . Includes clean company attributes, geography, domain signals, and verified source attribution.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **72,545 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (72,545 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/mx-empresas-lists/empresas-mexican-restaurants-mexico
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/mx-empresas-lists/empresas-mexican-restaurants-mexico.md
* **Browse all slices in this family:** https://specstream.ai/data/mx-empresas-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "company" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "global B2B directory 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `name` | Verified field from SpecStream |
| `category` | Verified field from SpecStream |
| `city` | Verified field from SpecStream |
| `region` | Verified field from SpecStream |
| `website` | Verified field from SpecStream |
| `status` | Verified field from SpecStream |
| `confidence` | Verified field from SpecStream |
| `source` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
