# UCSF Versa Model Zoo

The full list of Versa models, with prices, lives in one place on scs:

`/data/rauschecker2/jkw/aria/dev/src/utils/versa_models.py`

Print it with `python /data/rauschecker2/jkw/aria/dev/src/utils/versa_models.py`. Add new models
there, not here, so the list never drifts between projects.

## What autofeeder uses

| Role | Model ID | Set in |
|------|----------|--------|
| Summarize and triage | `us.anthropic.claude-opus-5-5` | `config.toml` `model`, `triage_model` |
| Fallback on a refusal | `us.anthropic.claude-opus-4-8` | `config.toml` `fallback_model` |

Cheaper options if cost matters: `us.anthropic.claude-sonnet-5-5` (half the Opus price) and
`us.anthropic.claude-haiku-5-5` (about 1/40 of the Opus price, added 2026-11-09). Neither is wired in.
