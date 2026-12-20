<div align="center">

# 🦠 Small Viruses with Python

### 🧪 An educational sandbox for understanding malware concepts — safely.

[![Made with Python](https://img.shields.io/badge/Made%20with-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Educational-green?style=for-the-badge)](#-disclaimer)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg?style=for-the-badge)](#-contributing)

> ⚠️ **This project is for learning ONLY.** No real, destructive, or deployable malware code is included.

</div>

---

## 📖 About

**Small Viruses with Python** is a collection of tiny, harmless Python scripts that
demonstrate the *concepts* behind malware — replication, file scanning, payload
simulation, and basic evasion theory — inside a controlled, isolated sandbox.

If you're a student of cybersecurity, this is your playground to *understand*
how things work without ever touching anything dangerous.

---

## 📂 Projects

| # | Project | Concept | Status |
|---|---------|---------|:------:|
| 01 | [File Replicator](projects/01-file-replicator/) | Self-copying logic | ✅ |
| 02 | [Port Scanner Sim](projects/02-port-scanner-sim/) | Network probing theory | ✅ |
| 03 | [Payload Simulator](projects/03-payload-sim/) | Harmless payload demo | 🚧 |

---

## 🚀 Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/YOUR-USERNAME/Small-Viruses-with-Python.git
cd Small-Viruses-with-Python

# 2. Set up a virtual environment
python -m venv .venv
source .venv/bin/activate      # Linux / macOS
.venv\Scripts\activate         # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run any project
cd projects/01-file-replicator
python main.py
