# ccf-ollama

Curated `Ollama` wrapper chart for the Cloudera Cloud Factory components catalog.

## Purpose

This chart packages upstream Helm dependencies with curated default values and a Rancher-style `questions.yaml` so it can be imported and installed more easily in CCF.

## Upstream Dependencies

- `ollama` from `https://helm.otwld.com/` at `1.95.0`

## Defaults

- Namespace: `ollama`
- Smoke profile: `needs-overrides`
- Image source choice: `upstream-official`
- Chart version: `0.1.3`
- App version: `0.40.14`

## Notes

Community chart. Default profile keeps networking internal and persistence enabled.

## Files

- `Chart.yaml`: chart metadata and any pinned upstream dependencies
- `values.yaml`: curated default values for CCF environments
- `questions.yaml`: catalog prompts exposed to operators
- `templates/NOTES.txt`: post-install guidance shown by Helm after install or upgrade

## References

- Source repository: `https://helm.otwld.com/`
- Project home: https://ollama.ai/
- Release notes: https://github.com/ollama/ollama/releases
- Icon: https://ollama.ai/public/ollama.png
