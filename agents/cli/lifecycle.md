# Description: Standalone CLI self-update (--update [--check | --force]), uninstallation (--uninstall [--purge]), and install.sh lifecycle contract
- Unified self-update (`--update [--check | --force]`): Fold update checking
  into `--check` and force-reinstall into `--force` without separate
  `--check-update` / `check-update` commands or `--self-update` aliases. Verify
  the downloaded script's `# <repo>-repo: <owner>/<repo>` marker and syntax
  before atomically replacing the binary via a sibling temporary file (`0755`,
  atomic rename), and support overriding the remote URL via
  `<TOOL>_UPDATE_URL`.
- Safe uninstallation (`--uninstall [--purge]`): Verify
  `# <repo>-repo: <owner>/<repo>` repository marker ownership before unlinking
  the installed binary (never deleting a source checkout or foreign binary).
  Remove package caches or preserve user state by default, and for stateful
  CLIs support `--purge` to delete user state or configuration directories only
  when `--purge` is passed.
- Standalone `install.sh` contract: Support `-h|--help`, `--name CMD`,
  `--dir DIR`, `-y|--yes`, and `--uninstall` (plus `--purge` when the CLI
  persists state directories), detect command conflicts in `PATH`, and install
  from a sibling built executable or `<TOOL>_UPDATE_URL`.
