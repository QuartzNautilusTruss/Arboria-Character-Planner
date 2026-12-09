# Arboria-Character-Planner

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-9333ea?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-16a34a?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0369a1?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-1d4ed8?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-b45309?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

Arboria-Character-Planner is a comprehensive, open‑source tool designed to help tabletop role‑playing game enthusiasts, dungeon masters, and character designers create, manage, and evolve their characters with precision and ease. Whether you’re running a one‑shot, a long‑term campaign, or simply experimenting with character concepts, Arboria provides a flexible, data‑driven workflow that keeps every detail in sync and ready for play.

---

## Overview

At its core, Arboria-Character-Planner is a **web‑based character management system** that emphasizes modularity, extensibility, and an intuitive user experience. The application stores character data in JSON files that are fully editable by hand or through the UI, making it ideal for both quick edits and long‑term version control. It supports multiple game systems, character classes, skill trees, and equipment sets, and it can be customized to match your homebrew rules or a specific tabletop edition.

Key aspects of the project:

- **System‑agnostic**: Built on a plugin architecture that lets you add or replace game systems without touching core code.
- **Data‑first**: All character sheets, class templates, and rule sets are represented as JSON, so you can version‑control them in Git or share them with your group.
- **Responsive UI**: A clean, mobile‑friendly interface that adapts to desktop, tablet, and phone screens.
- **Extensible**: A robust API and plugin interface allow developers to introduce new mechanics, import/export formats, or UI widgets.
- **Open‑source community**: The project encourages community contributions, with a clear contribution guide, issue template, and pull request workflow.

Arboria is perfect for:

- Dungeon masters who want a ready‑made character database for their campaign.
- Players who want to experiment with different builds, track progression, and export sheets for use in virtual tabletop platforms.
- Game designers who wish to prototype new classes or rule variants.

---

## Key Features

- **Multi‑system support**
 - Default support for 5th Edition D&D, Pathfinder 2nd Edition, and a generic “Custom” system.
 - Add new systems via the plugin API or JSON templates.

- **Dynamic character sheet**
 - Auto‑calculation of modifiers, hit points, skill checks, and spell slots.
 - Real‑time preview of the printable sheet in PDF format.

- **Skill tree and ability progression**
 - Drag‑and‑drop skill selection with prerequisite enforcement.
 - Visual timeline showing level‑up milestones.

- **Equipment and inventory management**
 - Weight tracking, encumbrance calculation, and item categorization.
 - Bulk import from CSV or JSON for large gear lists.

- **Customizable character templates**
 - Pre‑built templates for common archetypes (e.g., “Fighter‑Wizard Hybrid”).
 - Ability to create your own templates and share them via GitHub Gists.

- **Export & Import**
 - JSON export for backing up or sharing.
 - Import from common formats (e.g., Roll20 character sheets, Foundry VTT tokens).

- **Version control friendly**
 - Each character is a single JSON file; changes can be tracked with Git.
 - Diff view in the UI to see what changed between revisions.

- **Responsive design**
 - Mobile‑first layout ensures smooth navigation on any device.

- **Extensible plugin system**
 - Write plugins in JavaScript/TypeScript to add new UI panels, calculators, or data validators.
 - Plugins are sandboxed to avoid interfering with core logic.

- **Accessibility**
 - Keyboard navigation, ARIA labels, and high‑contrast themes.

- **Localization**
 - Supports multiple languages; add translations via JSON files.

---

## Configuration

Arboria is configured through a combination of **environment variables**, **JSON files**, and **UI settings**. Below is a step‑by‑step guide to set up a local development environment and customize the application to fit your needs.

### 1. Environment Variables

Create a `.env` file in the root directory:

```dotenv
# Server configuration
PORT=3000
BASE_URL=http://localhost:3000

# Database configuration (SQLite by default)
DB_TYPE=sqlite
DB_PATH=./data/arboria.db

# Optional: Enable debug logging
DEBUG=true
```

> **Tip**: The SQLite backend is sufficient for local use; for production, you can switch to PostgreSQL or MySQL by adjusting `DB_TYPE` and providing the corresponding connection string.

### 2. System and Plugin Configuration

All system definitions and plugins live under the `systems/` and `plugins/` directories. Each system is a JSON schema that defines:

- **Abilities**: Strength, Dexterity, etc.
- **Class structure**: Base classes, subclasses, and progression tables.
- **Rules**: Combat mechanics, spellcasting, etc.

Plugins are JavaScript modules that export a `register` function. For example, a simple “Custom Dice Roller” plugin might look like:

```js
// plugins/custom-dice-roller.js
export function register(app) {
 app.addPanel({
    name: 'Dice Roller',
    component: DiceRollerComponent
 });
}
```

### 3. UI Settings

Open the **Settings** panel from the top‑right menu. Here you can:

- Switch between light and dark themes.
- Adjust font size for accessibility.
- Configure default export format (PDF, JSON, CSV).
- Enable or disable specific plugin panels.

---

## Usage Steps

Below is a practical workflow for creating and managing a character using Arboria.

### 1. Launch the Application

```bash
npm install
npm run dev
```

Open your browser at `http://localhost:3000`. You should see the dashboard with a list of existing characters.

### 2. Create a New Character

1. Click **Create Character**.
2. Choose a system (e.g., “5e Dungeons & Dragons”).
3. Fill in the basic information: name, race, class, level.
4. The wizard will auto‑populate base stats and hit points.

### 3. Customize the Build

- **Skills**: Drag skills from the skill pool to the character sheet. The UI will enforce prerequisites and show available skill points.
- **Equipment**: Use the inventory panel to add weapons, armor, and consumables. The weight calculator will update the encumbrance status.
- **Features**: Select class features, feats, and special abilities. The system will calculate bonuses and restrictions.

### 4. Track Progression

- When leveling up, click **Level Up**. The UI will prompt you to allocate ability score increases, hit points, and new features.
- The timeline view displays each level’s milestones, making it easy to see where you are in the progression path.

### 5. Export and Share

- Click **Export** → choose PDF, JSON, or CSV.
- The PDF preview shows a printable character sheet.
- The JSON file can be committed to a Git repository or shared with teammates.

### 6. Import Existing Sheets

1. Navigate to **Import** → select a file.
2. Choose the target system (the import will attempt to map fields automatically).
3. Review the preview and confirm.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Application fails to start | Missing dependencies | Run `npm install` and ensure Node.js ≥ 18 |
| Database connection error | Incorrect `DB_TYPE` or credentials | Verify `.env` variables and database availability |
| Plugin panel does not appear | Plugin not exported correctly | Ensure `export function register(app)` exists and the file is in `plugins/` |
| Skill prerequisites not enforced | System schema missing `prerequisites` field | Edit the system JSON to include required fields |
| PDF export shows empty fields | Missing template | Check that the `templates/` folder contains the correct PDF layout for the chosen system |
| Character sheet not saving | Write permissions | Ensure the `data/` directory is writable by the process |

If the issue persists, consult the **Logs** panel accessible from the top‑right menu, or open an issue on GitHub with the relevant stack trace.

---
