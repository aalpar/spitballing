---
type: llm
focus: files
weight: 1
---

Every line of candidates.jsonl is a JSON object with `text`, `value_score` and `fringe_proximity` (numbers from 0 to 1), `nearest_obvious_cluster` (null or a label from map.json's `obvious_clusters`), `violates` (a list), and boolean `obvious` and `in_band` fields.
