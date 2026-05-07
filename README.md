# LoopLink Templates

Official seed template repository for [LoopLink](https://github.com/docuzare-eng/LoopLink).

## Structure

```
registry.json          # Template index (fetched by LoopLink client)
templates/             # Individual template detail JSONs
screenshots/           # Preview images served via jsDelivr CDN
```

## CDN URLs

- Registry index: `https://cdn.jsdelivr.net/gh/docuzare-eng/LoopLink-Templates@v1/registry.json`
- Template detail: `https://cdn.jsdelivr.net/gh/docuzare-eng/LoopLink-Templates@v1/templates/{id}.json`
- Screenshot: `https://cdn.jsdelivr.net/gh/docuzare-eng/LoopLink-Templates@v1/screenshots/{id}-1.png`

## Schema Version

Current: `1.0` — see `core/component_template/schema.py` in the main repo.
