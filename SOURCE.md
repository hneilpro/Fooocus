# Source — Fooocus

- Source type: OWNER'S OWN GitHub fork (hneilpro) + upstream remote
- Origin: https://github.com/hneilpro/Fooocus
- Upstream: https://github.com/lllyasviel/Fooocus
- Branch: main — Fooocus v2.5.5. The fork's HEAD includes the latest
  upstream commit (verified by merge-base check at setup time) plus the
  owner's own custom commits listed in `docs/AI-CUSTOMISATIONS.md`.
- Updates flow: upstream -> local merge -> fork (see AGENTS.md)
- Runs from: H:\AI-Workspace\Repos\Fooocus (port 7865, fooocus.hneil.net)
- Note: `config.txt`, the `fooocus_env` virtual environment, `outputs`,
  and the repo-local `models` downloads are machine-local and NOT
  tracked by git — the fork does not back them up. Checkpoints and LoRAs
  live in the shared store H:\AI-Models, mapped in via `config.txt`.
