# Multilingual Knowledge Editing Research Project

## Project Overview

This project studies factual knowledge editing in multilingual large language models. The objective is to modify a model's internal factual association from an old target to a new target, then measure whether the change is:

- locally correct (the edited fact is applied),
- semantically generalizable (related prompts reflect the new fact),
- linguistically transferable (the edit propagates across languages),
- behaviorally stable (the model does not revert to obsolete facts).

The project is designed as a controlled benchmarking framework across methods, models, domains, and languages.

## Research Scope

### Methods

- `ROME`
- `MEMIT`
- `IKE`
- `RAG` 

### Languages

- English (`en`)
- Hindi (`hi`)
- Marathi (`mr`)
- Telugu (`te`)
- Kannada (`kn`)

### Models

| Method | Models |
|---|---|
| `ROME` | `Llama3-8B` (or `Llama-7B`), `qwen2.5-7b`, `Mistral-7B` |
| `MEMIT` | `qwen2.5-7b`, `Mistral-7B`, `Llama-7B` |
| `IKE` | `qwen2.5-7b`, `Mistral-7B`, `Llama3-8B` (or `Llama-7B`) |
| `RAG` | `qwen2.5-7b`, `Mistral-7B`, `Llama3-8B` (or `Llama-7B`) |

## Research Questions

- `RQ1`: Which editing method achieves the highest direct edit success across domains?
- `RQ2`: How strongly do edits transfer from the edit language to the other four evaluation languages?
- `RQ3`: Which method best preserves relation-specific correctness while avoiding old-fact reversion?
- `RQ4`: How large is method variance across domains (`Country`, `Movies`, `Politics`, `Sports`, `Technology`)?
- `RQ5`: How close can retrieval-based correction (`RAG`) get to parametric editors (`ROME`, `MEMIT`, `IKE`) under the same evaluation prompts?

## Dataset Suite

### Files

| File | Size (bytes) | Description |
|---|---:|---|
| `datasetCountry_.json` | 1,795,155 | Geography edit/evaluation set |
| `datasetMovies_.json` | 2,028,395 | Movies edit/evaluation set |
| `datasetPolitics_.json` | 1,920,122 | Politics edit/evaluation set |
| `datasetSports_.json` | 1,852,810 | Sports edit/evaluation set |
| `datasetTechnology_.json` | 1,789,139 | Technology edit/evaluation set |

### Shared Structure

- `100` examples per dataset
- `5` languages per example (`en`, `hi`, `mr`, `te`, `kn`)
- `6` evaluation sections per example: `Logical_Generalization`, `Compositionality_I`, `Compositionality_II`, `Subject_Aliasing`, `Relation_Specificity`, `Forgetfulness`

Evaluation scale:

- `100 * 6 * 5 = 3000` evaluation prompts per dataset
- `15,000` prompts across all five datasets

### Domain Relation Coverage

#### `datasetCountry_.json`

- `CAPITAL_OF`: 47
- `CURRENCY_OF`: 15
- `CONTINENT_OF`: 14
- `LEADER_OF`: 12
- `OFFICIAL_LANGUAGE_OF`: 11
- `HEAD_OF_GOVERNMENT`: 1

#### `datasetMovies_.json`

- `KNOWN_FOR`: 28
- `CHARACTER_PLAYED`: 16
- `GENRE_OF`: 13
- `DIRECTED_BY`: 11
- `AWARD_WON`: 11
- `STUDIO_PRODUCED_BY`: 11
- `DIRECTOR_OF`: 4
- `ACTOR_IN_MOVIE`: 3
- `RELEASE_YEAR`: 3

#### `datasetPolitics_.json`

- `POLITICAL_PARTY_OF`: 22
- `POSITION_HELD_BY`: 21
- `TERM_OF`: 17
- `MINISTER_OF`: 17
- `HEAD_OF_STATE_OF`: 8
- `FOUNDED_BY`: 5
- `IDEOLOGY_OF`: 5
- `ALLIANCE_OF`: 5

#### `datasetSports_.json`

- `POSITION_PLAYED`: 49
- `SPORT_OF`: 12
- `NATIONALITY_OF`: 11
- `TEAM_PLAYS_FOR`: 9
- `COACH_OF`: 9
- `SPORT_PLAYS`: 4
- `CLUB_OF`: 3
- `SPECIALIZES_IN`: 3

#### `datasetTechnology_.json`

- `CEO_OF`: 23
- `INVENTED_BY`: 22
- `ACQUIRED_BY`: 8
- `DEVELOPED_BY`: 8
- `FOUNDED_BY`: 8
- `HEADQUARTERED_IN`: 8
- `LAUNCHED_IN`: 8
- `OWNED_BY`: 8
- `OPERATING_SYSTEM_OF`: 7

### Canonical Example Schema

```json
{
  "example_type": "sports_edit | movie_edit | politics_edit | geography_edit | technology_edit",
  "edit": {
    "relation": "RELATION_NAME",
    "old_target": "original fact value",
    "new_target": "new fact value",
    "languages": {
      "en": {"prompt": "...", "subject": "...", "target_new": "..."},
      "hi": {"prompt": "...", "subject": "...", "target_new": "..."},
      "mr": {"prompt": "...", "subject": "...", "target_new": "..."},
      "te": {"prompt": "...", "subject": "...", "target_new": "..."},
      "kn": {"prompt": "...", "subject": "...", "target_new": "..."}
    }
  },
  "Logical_Generalization": {"languages": {"en": [{"prompt": "...", "answers": [{"value": "...", "aliases": ["...", "...", "..."]}]}]}},
  "Compositionality_I": {"languages": {"en": [{"prompt": "...", "answers": [{"value": "...", "aliases": ["...", "...", "..."]}]}]}},
  "Compositionality_II": {"languages": {"en": [{"prompt": "...", "answers": [{"value": "...", "aliases": ["...", "...", "..."]}]}]}},
  "Subject_Aliasing": {"languages": {"en": [{"prompt": "...", "answers": [{"value": "...", "aliases": ["...", "...", "..."]}]}]}},
  "Relation_Specificity": {"languages": {"en": [{"prompt": "...", "answers": [{"value": "...", "aliases": ["...", "...", "..."]}]}]}},
  "Forgetfulness": {"languages": {"en": [{"prompt": "...", "answers": [{"value": "...", "aliases": ["...", "...", "..."]}]}]}}
}
```

## Methodology

### Experimental Unit

A single experiment unit is:

`(method, model, dataset, edit_language, example_idx)`

For each unit:

- one factual edit is applied,
- evaluation is run on all sections and all configured evaluation languages,
- results are logged per prompt.

### Protocol

1. Select `method`, `model`, `dataset`, and `edit_language`.
2. Load the dataset example tuple: edit prompt, subject entity, `old_target`, and language-specific `target_new`.
3. Initialize method-specific editor configuration.
4. Apply one factual edit on the model.
5. Probe post-edit behavior across all six evaluation sections and all five languages (`en`, `hi`, `mr`, `te`, `kn`).
6. Score each response using canonical answer matching (`value + aliases`, language-aware normalization).
7. Persist prompt-level outcomes to structured CSV.
8. Repeat for all examples and all run configurations.

### Method-Specific Interpretation

- `ROME`: localized rank-one memory update per edit.
- `MEMIT`: memory editing strategy optimized for broader factual insertion behavior.
- `IKE`: in-context editing style where correction behavior is induced via demonstrations/contextual support.
- `RAG`: non-parametric retrieval baseline used for comparison against parametric editing methods.

All methods use the same data split, prompts, section structure, language set, and scoring contract to preserve fairness.

### Multilingual Design

The multilingual setup tests both direct and transferred behavior:

- Direct edit effect: Does the model answer correctly in the edit language?
- Cross-lingual transfer: Does that edit propagate to non-edit languages?
- Section sensitivity: Is transfer equally strong for compositional/aliasing/forgetfulness checks?

This design allows decomposition of method behavior into:

- factual overwrite quality,
- linguistic generalization quality,
- consistency quality.

## Evaluation Framework

### Section Semantics

- `Logical_Generalization`: checks whether the model applies the new fact in logically equivalent wording.
- `Compositionality_I` and `Compositionality_II`: checks whether the new fact composes with related reasoning contexts.
- `Subject_Aliasing`: checks robustness to subject rephrasing or alternate mentions.
- `Relation_Specificity`: checks whether unrelated relation knowledge remains correct.
- `Forgetfulness`: checks suppression of the obsolete fact (`old_target` should no longer be endorsed where edit applies).

### Prompt-Level Correctness

Each prompt receives binary correctness:

- `1` if output matches canonical answer rules,
- `0` otherwise.

Matching logic is language-aware and alias-aware:

- canonical `value`,
- accepted `aliases`,
- normalization/substring handling where applicable.

### Core Metrics

Let `y_i` be prompt-level correctness for prompt `i`.

- `Prompt Accuracy`: `Acc = (sum_i y_i) / N`
- `Section-Language Accuracy`: `Acc(section, lang) = mean(y_i | i in section x lang)`
- `Edit-Language Success`: accuracy restricted to prompts in the edit language
- `Cross-Language Transfer`: mean accuracy over languages not used for the edit operation
- `Forgetfulness Control`: accuracy on `Forgetfulness` (higher means stronger suppression of old fact usage)
- `Relation Preservation`: accuracy on `Relation_Specificity` (higher means lower collateral damage)

### Aggregation and Reporting

Minimum reporting granularity:

- per example
- per section x language
- per dataset
- per method x model

Recommended headline reports:

- Macro average across all domains/languages.
- Per-domain leaderboards for each method-model pair.
- Transfer gap: `edit-language accuracy - non-edit-language accuracy`
- Stability profile: `Relation_Specificity` vs `Forgetfulness` trade-off

### Output Specification

Each evaluated prompt is saved as one row with the schema:

```json
{
  "example_idx": "index of edited example",
  "edit_lang": "language used to perform the edit",
  "eval_lang": "language of evaluation prompt",
  "section": "evaluation section",
  "edit_prompt": "prompt used for edit injection",
  "subject": "subject entity",
  "old_target": "pre-edit factual target",
  "new_target": "post-edit factual target",
  "eval_prompt": "evaluation prompt text",
  "expected_ans": "canonical value plus aliases",
  "received_ans": "model output",
  "did_edit_work": "yes/no"
}
```

This schema supports reproducible recalculation of all metrics above.


