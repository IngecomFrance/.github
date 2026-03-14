# 🛠 Project Naming Convention

To ensure optimal consistency and readability across our GitHub organization, we are adopting a standardized naming convention for all repositories.

---

## 📂 Repository Name Structure

All repository names must follow the format below:
`AANN-Project-Name-TYPE`

### Breakdown of Elements

| Element | Format | Description |
| :--- | :--- | :--- |
| **AA** | 2 Digits | Year of creation (e.g., `26` for 2026) |
| **NN** | 2 Digits | Incremental project number for the year (`01`, `02`, `03`...) |
| **Project-Name** | Letters & Hyphens | Descriptive name of the project |
| **TYPE** | 2-3 Letters | Project type (Upper Case - see table below) |

---

## 🏷 Project Types

Please use the following codes as suffixes:

| Code | Meaning |
| :--- | :--- |
| **FW** | Firmware |
| **SW** | Software |
| **EMB** | Embedded (Embarqué) |

---

## 📏 Naming Rules

1.  **Separators**: Use hyphens `-` as separators. **Do not** use spaces or underscores `_`.
2.  **Capitalization**:
    * **Project-Name**: Use PascalCase (start each word with a Capital letter).
    * **TYPE**: Always use **UPPER CASE**.
3.  **Reset Rule**: The incremental project number (`NN`) resets to `01` at the start of every new year.

---

## 📝 Examples

| Repository Name | Description |
| :--- | :--- |
| `2601-UWB-FW` | 1st project of 2026, UWB Firmware |
| `2602-CapteurVibration-SW` | 2nd project of 2026, Vibration Sensor Software |
| `2603-SmartAlert-SW` | 3rd project of 2026, Smart Alert Software |
| `2604-IngeTrack-SW` | 4th project of 2026, IngeTrack Software |

---

## 🚩 Implementation Policy

* **New Projects**: This convention applies to all new repositories created from **March 2026** onwards.
* **Existing Projects**: Legacy repositories will be renamed progressively during their next significant
