# Index Specification

The file `index.json` is the central catalog file of the PY16 App Store.

## Purpose

It defines the visible entries of the App Store and provides the metadata needed to describe games, applications, and assets.

## Entry structure

Each entry contains fields such as:

- `id`
- `name`
- `desc`
- `version`
- `author`
- `created`
- `license`
- `lang`
- `tags`
- `files`

## Example

```json
{
  "id": "py16casino",
  "name": "PY16CASINO",
  "desc": "A 5-IN-1 CASINO",
  "version": "1.0",
  "author": "PROFPLANLOZ/ CLAUDE/ GEMINI",
  "created": "2026-02-24",
  "license": "CC-BY-NC-4.0",
  "lang": ["EN", "DE", "ES", "PT", "RO"],
  "tags": ["GAME", "CART", "CASINO"],
  "files": [
    "carts/py16casino.pdf"
  ]
}
```

## Current role of the index

The index makes it possible to treat the repository as a structured software library rather than a random file dump.

It is useful for:

- app-store style listing
- filtering by type or tag
- future launcher integration
- building catalog views
- documenting content consistently

## Suggested maintenance rules

To keep the index useful:

1. Use stable, unique `id` values.
2. Keep `desc` short and clear.
3. Use consistent tags.
4. Keep `files` paths accurate.
5. Add new content to the index when it is added to the repository.
