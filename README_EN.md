# sc_cyberdefense_win_lin

Interactive installer for **recommended cyberdefense tools** on **Windows** and **Linux**, with documentation in **Spanish**, **English** and **Asturian (Bable)**, an automatic bidirectional GitHub ⇄ GitLab mirror and a ZIP release.

[![Mirror GitHub → GitLab](https://github.com/BENDER35/sc_cyberdefense_win_lin/actions/workflows/mirror-to-gitlab.yml/badge.svg)](https://github.com/BENDER35/sc_cyberdefense_win_lin/actions/workflows/mirror-to-gitlab.yml)
[![Pipeline GitLab → GitHub](https://gitlab.com/BENDER_5000/sc_cyberdefense_win_lin/badges/main/pipeline.svg)](https://gitlab.com/BENDER_5000/sc_cyberdefense_win_lin/-/pipelines)

- GitHub: <https://github.com/BENDER35/sc_cyberdefense_win_lin>
- GitLab: <https://gitlab.com/BENDER_5000/sc_cyberdefense_win_lin>

## Principles

- **Legal sources only**: distro repositories, Flathub, official stores and open-source project sites.
- **No cracks, no keys, no pirate repositories**.
- **Nothing is installed without confirmation**: use `--dry-run` / `-DryRun` to preview the plan.
- **Idempotent**: running it again does not duplicate installations.

## Catalog

| ID | Program | Type | Linux | Windows |
|----|------|------|-------|---------|
| `fail2ban` | Fail2ban | Open source | Package | Official download |
| `ufw` | UFW | Open source | Package | Official download |
| `nftables` | nftables | Open source | Package | Official download |
| `auditd` | auditd | Open source | Package | Official download |
| `aide` | AIDE | Open source | Package | Official download |
| `suricata` | Suricata | Open source | Package | Official download |
| `lynis` | Lynis | Open source | Package | Official download |
| `clamav` | ClamAV | Open source | Package | Official download |
| `gufw` | GUFW | Open source | Package | Official download |
| `wireshark` | Wireshark | Open source | Package | Official download |
| `clamtk` | ClamTk | Open source | Package | Official download |
| `keepassxc` | KeePassXC | Open source | Paquete / Flatpak | Official download |
| `zaproxy` | OWASP ZAP | Open source | Paquete / Flatpak | Official download |
| `winget` | App Installer (winget) | Launcher | Package manager | winget `Microsoft.AppInstaller` |
| `store` | Microsoft Store | Launcher | Package manager | winget `Microsoft.WindowsStore` |

## Quick start

### Linux

```bash
git clone https://github.com/BENDER35/sc_cyberdefense_win_lin.git
cd sc_cyberdefense_win_lin
chmod +x install_cyberdefense.sh
./install_cyberdefense.sh --list --lang en
./install_cyberdefense.sh --dry-run --install fail2ban,ufw --lang en
./install_cyberdefense.sh --install fail2ban,ufw --lang en
```

Options: `--list`, `--check`, `--install ID[,ID...]`, `--all`, `--dry-run`, `--yes`, `--lang es|en|ast`, `--help`.

### Windows

PowerShell (5.1 or 7+):

```powershell
.\install_cyberdefense.ps1 -List -Lang en
.\install_cyberdefense.ps1 -All -DryRun -Yes -Lang en
.\install_cyberdefense.ps1 -Install fail2ban,ufw,winget -Lang en
```

Options: `-List`, `-Check`, `-Install ID[,ID...]`, `-All`, `-DryRun`, `-Yes`, `-Lang es|en|ast`, `-Version`, `-Help`.

> On Windows the script uses `winget` for launchers and opens the official link for each program. If `winget` is missing, install **App Installer** from the Microsoft Store.

## Tests

```bash
make test          # bash -n + Linux tests + PowerShell tests (pwsh)
make lint          # shellcheck (when available)
```

The PowerShell suite (`tests/test_windows.ps1`) runs with `pwsh` and validates the catalog, dry run, languages, parameters and exit codes.

## Bidirectional mirror

| Direction | Mechanism | Required secret |
|-----------|-----------|-----------------|
| GitHub → GitLab | GitHub Actions `.github/workflows/mirror-to-gitlab.yml` | `GITLAB_TOKEN` (repository secret on GitHub) |
| GitLab → GitHub | GitLab CI `.gitlab-ci.yml` | `GH_TOKEN` (CI/CD variable on GitLab) |

`scripts/mirror.sh` pushes branches and tags **without `--force`**, refuses diverged refs and prevents loops with the `[mirror-skip]` marker. Verification mode:

```bash
bash scripts/mirror.sh --to gitlab --verify
bash scripts/mirror.sh --to github --verify
```

## Documentation

- [Tutorial (Spanish)](GUIA_DIDACTICA.md)
- [Tutorial (English)](GUIA_DIDACTICA_EN.md)
- [Tutorial (Asturian)](GUIA_DIDACTICA_AST.md)
- [README (Spanish)](README.md)
- [README (Asturian)](README_AST.md)
- [Release notes](RELEASE_NOTES.md)

## License

MIT. Programs and services belong to their respective authors; this project only automates official links and installers.
