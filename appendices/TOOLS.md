# Tools

The tools this roadmap uses, what each is for, and how to install it. All are free or have a free edition.

> Install tools only from their official site or your operating system's package manager. Fake installers for popular security tools are a common way to deliver malware.

## Lab foundation (Day 0)

| Tool | Purpose | Get it |
|---|---|---|
| VirtualBox | Run virtual machines | [virtualbox.org](https://www.virtualbox.org) |
| Kali Linux | Attacker VM with most offensive tools preinstalled | [kali.org](https://www.kali.org) — download the prebuilt VirtualBox image |
| Ubuntu | Target and server VM | [ubuntu.com](https://ubuntu.com) |
| Windows evaluation | Windows target and analysis VM | [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/) |
| Git | Version control | [git-scm.com](https://git-scm.com/docs) |
| Obsidian | Offline notes | [obsidian.md](https://obsidian.md) |
| draw.io / Excalidraw | Network diagrams | [drawio.com](https://www.drawio.com) · [excalidraw.com](https://excalidraw.com) |

**Lab safety defaults:** NAT or host-only networking for anything offensive · take a snapshot before each lab · give each VM 2 GB RAM and run one at a time on an 8 GB laptop.

**Low-spec options:** Windows users can run Linux without a VM using WSL (`wsl --install` in an administrator PowerShell). [GitHub Codespaces](https://docs.github.com/en/codespaces/about-codespaces/what-are-codespaces) gives a free Linux environment in the browser.

## Installing on each system

**Kali** — most tools below are already installed. Add a missing one with:

```bash
sudo apt update && sudo apt install -y <package>
```

**Ubuntu / Debian:**

```bash
sudo apt update
sudo apt install -y nmap wireshark tshark tcpdump git python3 python3-pip python3-venv john hashcat docker.io
```

**Python tools** — recent Linux releases refuse system-wide `pip install`. Use a virtual environment:

```bash
python3 -m venv ~/sec-venv
source ~/sec-venv/bin/activate
pip install checkov bandit prowler volatility3
```

**Windows** (PowerShell, with winget; run `winget search <name>` to find other packages):

```powershell
winget install Git.Git
winget install Python.Python.3.12
winget install Oracle.VirtualBox
winget install WiresharkFoundation.Wireshark
winget install Microsoft.VisualStudioCode
```

**macOS** (with Homebrew):

```bash
brew install nmap git python
brew install --cask wireshark
```

## Per-tool quick reference

In progress. Until it is added, each day in the phase files names the tool to use, the first command to run and a link to its official documentation.
