# 🧹 Laravel Duplicate Code Remover

> An intelligent Python tool that automatically detects and removes duplicate and unused code from Laravel PHP projects — keeping your codebase clean and maintainable.

---

## 🔍 Overview

**Laravel Duplicate Code Remover** is a developer utility that analyzes a Laravel PHP project, identifies duplicate code blocks and unused files/functions, generates a detailed report, and safely removes the redundancies — with automatic backups before any changes.

Built specifically for Laravel projects, it understands PHP class structures, Blade templates, and Laravel conventions.

---

## ✨ Features

- 🔍 **Duplicate Detection** — Finds duplicate code blocks across PHP files
- 🗑️ **Unused Code Detection** — Identifies unused classes, functions, and imports
- 📊 **Report Generation** — Outputs a detailed `unused_report.json` with all findings
- 💾 **Auto Backup** — Creates a `backups/` snapshot before making any changes
- 🧹 **Safe Cleanup** — `cleanup.py` removes confirmed duplicates after review
- 🎯 **Laravel-Aware** — Designed for Laravel project structure (app/, routes/, resources/)

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.10+ |
| Target Framework | Laravel (PHP) |
| Analysis | AST / Regex-based code analysis |
| Output Format | JSON report |
| Backup | Filesystem copy |

---

## 📁 Project Structure

```
Project dupalict remove code/
├── duplicate_code_remove.py    # Main analysis — detects duplicate & unused code
├── cleanup.py                  # Cleanup script — removes confirmed duplicates
├── unused_report.json          # Generated report of unused/duplicate code
├── backups/                    # Auto-backup of original files before cleanup
└── Laravel Project/            # Target Laravel project (analyzed)
    └── buildformula-broker-backend/
```

---

## ⚙️ Installation

```bash
# 1. Clone the repository
git clone https://github.com/chiragkoshiya/laravel-duplicate-remover.git
cd laravel-duplicate-remover

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt
```

---

## 🚀 Usage

### Step 1: Analyze the Laravel project

```bash
python duplicate_code_remove.py --path "Laravel Project/buildformula-broker-backend"
```

This generates `unused_report.json` with all findings.

### Step 2: Review the report

```bash
cat unused_report.json
```

### Step 3: Run cleanup (after reviewing)

```bash
python cleanup.py
```

> ⚠️ A backup is created in `backups/` before any files are modified.

---

## 📄 Sample Report Output

```json
{
  "duplicates": [
    {
      "file": "app/Http/Controllers/InquiryController.php",
      "duplicate_of": "app/Http/Controllers/LeadController.php",
      "lines": [45, 78]
    }
  ],
  "unused_imports": [...],
  "unused_functions": [...]
}
```

---

## 🗺️ Future Improvements

- [ ] Support for non-Laravel PHP projects
- [ ] HTML report output (with charts)
- [ ] VS Code extension integration
- [ ] CI/CD pipeline integration (GitHub Actions)
- [ ] Interactive CLI with confirmation prompts

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Chirag Koshiya**
- GitHub: [@chiragkoshiya](https://github.com/chiragkoshiya)
- Email: [koshiyachirag0000@gmail.com](mailto:koshiyachirag0000@gmail.com)

---

> ⭐ Star this repo if it helped you!
