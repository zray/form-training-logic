# Training knowledge pack

A machine-readable distillation of endurance-training practice, fetched by the [Form](https://github.com/zray/form) app over plain `raw.githubusercontent.com` — no auth, no server:

```
https://raw.githubusercontent.com/zray/form-training-logic/main/knowledge/index.json
```

It exists to do three jobs the app currently does with hardcoded constants and prompt prose:

1. **Compose long-range plans** — 12- and 16-week blocks with phases, not just a week at a time.
2. **Categorise workouts** — decide what a completed session actually *was*, from the rep structure and pace ratios the app already detects.
3. **Substitute and adjust in context** — pick a replacement session that preserves the original's purpose, and decide what the rest of the plan should do after a missed session, a bad week, or a race.

## Scope

Authored for a **5K-to-half-marathon athlete, 41, training 4-5 days a week around full-time work**. Marathon and ultra blocks are deliberately absent — the phase model would extend to them but none of the numbers here are tuned for that, and pretending otherwise would be the most dangerous kind of plausible.

Every number that departs from the generic textbook value does so because of a modifier in `athlete-modifiers.json`, which records both the change and the reason. The base documents stay recognisable as the standard prescriptions.

## Documents

| File | Contains |
|---|---|
| `index.json` | Manifest, scope, and the conventions every other file follows |
| `intensity-model.json` | Seiler 3-zone model, Daniels' 5 paces, pace anchors, intensity-distribution targets |
| `session-types.json` | 22 session types: intent, adaptations, prescription, recovery cost, and classification rules |
| `periodization.json` | Phase library + 6 macro templates (5K/10K/half × 12/16 weeks) |
| `progression-rules.json` | 18 machine-checkable bounds: ramp rate, long-run growth, hard-day spacing, deload, taper |
| `substitution.json` | Ranked alternatives per session type per constraint, with the transform to apply |
| `adjustment-policies.json` | Event-triggered policies: missed sessions, poor recovery, illness, compressed weeks, post-race |
| `athlete-modifiers.json` | Profile deltas (masters 40+, full-time work, 5K-half focus, fixed club sessions) |

## Conventions

- **`schema_version`** tracks the JSON *shape* — bump only on a breaking structural change.
- **`knowledge_version`** tracks *content* — bump in every file touched by a change, matching `index.json`'s own value, so a consumer holding one file can tell it's current without fetching the manifest. Consumers that cache a document (e.g. the app's bundled fallback copy) compare this field to detect drift rather than diffing bytes — see `form/FormKit/Sources/FormKit/Knowledge/TrainingKnowledgeStore.swift`.
- **IDs** are `snake_case` and stable. A retired id keeps its entry with `"deprecated": true` rather than disappearing.
- **Units** are in the field name: `_sec`, `_min`, `_hours`, `_km`, `_m`, `_fraction`, `_factor`, `_pct`.
- **Ranges** are `{"min": x, "max": y}`, inclusive. A bare number is exact, not a bound.
- **`pace_ratio_to_X`** = session pace ÷ anchor pace, both sec/km. **Below 1.0 is faster.** Easy ≈ 1.20-1.35, threshold ≈ 1.00, VO2max ≈ 0.90-0.95.
- **Emphasis weights** are relative scheduling weight in `[0, 1]`, not probabilities. `0.0` means never schedule here.
- **`volume_factor`** multiplies the athlete's own peak weekly volume. It is never an absolute distance — peak volume is derived from sustained history, not prescribed here.

## Mapping onto the app's types

The vocabulary was chosen to land on what already exists in `FormKit`, so this can be adopted incrementally rather than as a rewrite:

| Pack field | Swift type |
|---|---|
| `session_types[].session_role` | `SessionRole` (`long_run`, `key_session`, `easy_run`, `recovery_run`, `yoga`, `strength`) |
| `session_types[].activity_type` | `ActivityType` (`run`, `yoga`, `circuit_training`, `walk`, `other`) |
| `prescription.segments[].kind` | `StructuredSegmentKind` (`warmup`, `work`, `rest`, `cooldown`) |
| `prescription.segments[]` | `StructuredSegmentSpec` — `repeat_count`, `target_distance_meters`, `target_duration_seconds`, `target_pace_sec_per_km` |
| `classification.work_rep_class` | `TrainingCalculator.WorkRepClass` — same 360 s / 1600 m split |
| `classification.requires_detected_reps` | `TrainingCalculator.hasDetectedRepStructure` — 2+ `.work` segments |
| `pace_anchors[].app_mapping` | `TrainingPaces.easySecPerKm` / `.tempoSecPerKm` / `.intervalSecPerKm` |
| `progression_rules` params | `PlanShapePreferences` — `maxLongRunStepUpFraction`, `minEasyDaysBetweenHard`, `deloadFactor`, `longRunShareOfWeek`, `volumeToleranceFraction` |
| `substitution.constraints.venue_unavailable` | `SessionVenue.isBound` |

Two rules already in the app are deliberately reused rather than restated: a single whole-run `.work` segment is not evidence of reps, and threshold-vs-interval classification uses the existing 360 s / 1600 m rep split.

Two things the pack asks for that the app does not model yet:

- **Phase** — nothing on `PlannedSession` or the week records which phase a week belongs to. Everything in `periodization.json` needs it.
- **Session type** — `SessionRole` says a session is a `key_session`; it does not say whether that is a tempo, VO2max intervals, or hill repeats. `phase_emphasis`, `recovery_cost`, and the substitution matrix are all keyed on the finer distinction.

## Provenance

Compiled from established coaching literature and the training-science evidence base, chiefly:

- **Phase structure** — Lydiard's four-phase model (aerobic base → hills/strength → anaerobic → coordination); Pfitzinger's four-mesocycle structure (endurance → LT+endurance → race preparation → taper); Laura Norris's base+speed / fundamental / sharpening framing for 16-20 week blocks.
- **Session taxonomy and paces** — Daniels' five intensities (E/M/T/I/R) and the "every run has a purpose" premise; Pfitzinger's recovery / general aerobic / medium-long / LT / VO2max categories.
- **Intensity distribution** — Seiler's three-zone model and the polarized-vs-pyramidal literature, including the 16-week trial in well-trained runners that found the largest VO₂peak gain in the pyramidal→polarized switch; Fitzgerald's 80/20 popularisation.
- **VO2max prescription** — the ~2-minute time-to-VO2max constraint that makes 3-5 minute reps at 3K-5K pace the canonical form; the short-interval (30/30) alternative for accumulating z3 time at lower cost.
- **Taper** — the 27-study meta-analysis converging on ~2 weeks, volume down 41-60%, intensity and frequency maintained.
- **Progression and injury** — the unvalidated-but-useful 10% rule; ACWR with its 0.8-1.3 sweet spot and its genuinely mixed evidence in endurance running; the finding that single-session jumps (long run >110% of the 30-day best) predict injury better than weekly totals.
- **Masters adjustments** — VO2max decline of ~10%/decade from 40 tracking training volume more than age; 72-hour rather than 48-hour spacing between quality sessions; two quality sessions per week as the ceiling; two heavy strength sessions weekly to defend muscle mass, leg-spring stiffness and bone density.

Sources are listed with the research notes in the app repo. Where the evidence is genuinely contested — ACWR's predictive value, the 10% rule, polarized as a year-round default — the pack says so in the entry rather than presenting a number as settled.

## Editing

Hand-authored. On any content change, bump `knowledge_version` in `index.json` **and** in every document actually touched, to the same value — a consumer holding a single fetched file compares that field directly rather than fetching the manifest too. Bump `schema_version` only on a breaking shape change. Validate before committing:

```bash
python3 -c "import json,glob; [json.load(open(f)) for f in glob.glob('knowledge/*.json')]; print('ok')"
```
