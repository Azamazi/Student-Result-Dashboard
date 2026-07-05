# 📊 Student Results Dashboard — CS301

An automated, formula-driven Excel dashboard for tracking and visualizing student performance in **CS301 – Data Structures & Algorithms** (Crestwood University, Spring 2026).

Built entirely with native Excel formulas (no macros/VBA), so grades update live the moment raw scores change.

![Dashboard Preview](dashboard_preview.png)

## ✨ Highlights

- **Live KPI cards** — class average, top score, pass rate, enrollment, and class GPA, all formula-driven.
- **Grade distribution & pass/fail breakdown** with matching bar and pie charts.
- **Component-wise class averages** across Quiz 1, Quiz 2, Assignments, Midterm, and Final Exam.
- **Full class leaderboard — all 30 students**, not just the top 5, ranked automatically with:
  - 🥇🥈🥉 medal markers for the top 3
  - Color-coded letter grades (A–F)
  - In-cell percentage data bars
  - Pass/Fail highlighting
  - Tie-safe ranking (handles students with identical scores correctly)
- Clean, color-banded, print-ready layout with a consistent navy/gold theme.

## 📁 File Structure

| File | Description |
|---|---|
| `student_results_dashboard_enhanced.xlsx` | The main workbook (see sheets below) |
| `dashboard_preview.png` | Static preview image of the Dashboard sheet |
| `README.md` | This file |

### Workbook sheets

1. **Dashboard** — the visual summary: KPIs, charts, and the full 30-student ranked results table.
2. **Class Roster** — student ID, name, program, year level, email, enrollment status.
3. **Results** — raw component scores (Quiz 1 & 2, Assignments, Midterm, Final) plus calculated totals, percentages, letter grades, GPA points, pass/fail result, and class rank.

## 🧮 How It Works

- `Results` sheet holds all raw scores. Everything else derives from it — edit a score there and the whole dashboard recalculates.
- Letter grades and GPA points are looked up via a small grading scale table (`VLOOKUP` with approximate match).
- The Dashboard's full student table uses a **tie-safe ranking formula**:
  `Total Score + (row number ÷ 10,000,000)` as a unique sort key, combined with `LARGE` + `INDEX`/`MATCH`, so students are ranked correctly and consistently even when totals are identical.
- Conditional formatting drives all the color coding (grade badges, pass/fail text, percentage data bars) — no hardcoded colors on data cells.

## 🚀 Using This Dashboard

1. Open `student_results_dashboard_enhanced.xlsx` in Excel or LibreOffice Calc.
2. Update raw component scores in the **Results** sheet (columns D–H).
3. The **Dashboard** sheet — KPIs, charts, grade distribution, and the full ranked table — updates automatically.
4. To track a new cohort, update the **Class Roster** sheet and extend the Results range accordingly (update the formula ranges from `5:34` to match your new row count).

## 🛠️ Adapting for Your Own Class

- Change the grading scale in `Results!P5:R9` to match your institution's cutoffs.
- Adjust component weights/max scores directly in the column headers and `K12:K16` on the Dashboard.
- Grade colors and thresholds can be edited under **Home → Conditional Formatting → Manage Rules** on the Dashboard sheet.

## 📷 Preview

See `dashboard_preview.png` for a full-resolution snapshot of the dashboard, including the complete 30-student results table and all charts.

---

*Built with openpyxl-compatible formulas — 100% formula-based, zero macros, fully portable across Excel and LibreOffice Calc.*
