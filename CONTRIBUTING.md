# Contributing

Thanks for your interest! 💜

1. Fork the repo and create a branch: `git checkout -b feature/my-improvement`
2. Make your changes. If you edit the workflow, export it from n8n and **remove credentials** before committing.
3. Update the docs if behaviour changes.
4. Open a pull request describing *what* and *why*.

## Ideas welcome
See the roadmap in the [README](README.md#-known-limitations--roadmap).

## Before you commit a workflow export
- No credential IDs or secrets
- No personal database or instance IDs
- `"active": false`
- Valid JSON (`python -m json.tool file.json`)
