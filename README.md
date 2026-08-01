# form-training-logic

Machine-readable endurance-training knowledge for the [Form](https://github.com/zray/form) app — the phase model, session taxonomy, progression bounds, substitution matrix and adjustment policies that drive plan generation, workout classification, and context-aware adjustment.

Public and static so the app can fetch it over plain `raw.githubusercontent.com` with no auth and no server:

```
https://raw.githubusercontent.com/zray/form-training-logic/main/knowledge/index.json
```

See [`knowledge/README.md`](knowledge/README.md) for the document map, conventions, how the vocabulary maps onto the app's types, and provenance.

## Why this is its own repo

It's deliberately separate from `form-plans`, which holds a specific club's spreadsheet-derived sessions. That data is one organisation's programme with its own provenance; this is general training knowledge compiled from published coaching literature and the training-science evidence base. Different origin, different licensing, different rate of change — and the app fetches them independently.

Nothing here is personal training data. It is reference material: thresholds, ranges, and rules.

## Not medical advice

This encodes general endurance-training practice, including points where the underlying evidence is genuinely contested — the entries say so where that's the case. It is not medical advice and is not a substitute for a coach or clinician.

## Validating

The documents cross-reference each other by id (session types, phases, constraints, transforms, pace anchors). Check both JSON validity and referential integrity before committing:

```bash
python3 -c "import json,glob; [json.load(open(f)) for f in glob.glob('knowledge/*.json')]; print('ok')"
```

On any content change, bump `knowledge_version` in `knowledge/index.json` **and** in every document touched, to the same value — see `knowledge/README.md`'s Conventions section for why. Bump `schema_version` only on a breaking shape change.
