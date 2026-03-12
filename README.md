# 🌱 Habit Tracker with Streaks

A beautiful, fully-featured habit tracker with GitHub-style heatmap, streak counters, progress bars, and dark mode. Built with pure HTML, CSS, and JavaScript — no frameworks, no dependencies.

---

## ✨ Features

### ✅ Daily Check-ins
- Add habits with a custom **emoji** and **color**
- Click a habit card to mark it complete for today
- Cards highlight with a green glow when checked
- Color-coded left border per habit for instant recognition

### 🔥 Streaks
- Live streak counter on every habit card
- 🔥 Fire badge appears after 3+ consecutive days
- Best streak tracked across all habits
- Streak resets if you miss a day

### 📊 GitHub-Style Heatmap
- 26-week (6 month) activity heatmap
- Color intensity reflects how many habits you completed that day
- Filter heatmap by individual habit
- Hover any cell for an exact date + count tooltip
- Today's cell is always outlined

### 📈 Progress Bars
- Visual 30-day streak goal bar per habit
- Sorted by current streak (most consistent on top)
- Total completion count shown alongside streak

### 📋 Stats Overview
- Done today / Best streak / Total habits / Today's completion rate

### 🌙 Dark Mode
- Smooth ☀️ / 🌙 toggle — dark theme uses deep forest greens
- Preference saved to `localStorage`

### 💾 Persistence
- All habits and completion history saved to `localStorage`
- Data persists across sessions indefinitely

---

## 🚀 Getting Started

No install needed:

```bash
git clone https://github.com/YOUR_USERNAME/habit-tracker.git
cd habit-tracker
open index.html
```

Or serve locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

---

## 🗂️ Project Structure

```
habit-tracker/
├── index.html   — Full app (HTML + CSS + JS in one file)
└── README.md
```

---

## 💡 How to Use

1. **Add a habit** — pick an emoji, pick a color, type the habit name, click **+ Add**
2. **Check in daily** — click any habit card to mark it done for today
3. **Watch your streaks grow** — the 🔥 badge appears after 3 days in a row
4. **Explore your heatmap** — scroll the 6-month view, hover cells for details, filter by habit
5. **Track progress** — the progress bar section shows your 30-day streak goal per habit

---

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| HTML5 | Structure |
| CSS3 | Styling, animations, dark mode via `data-theme` |
| Vanilla JavaScript | Habit logic, streak calc, heatmap rendering |
| CSS Custom Properties | Dynamic theming and habit colors |
| localStorage | Persistent habit and completion data |
| Google Fonts | Fraunces (serif) + DM Sans |

---

## 📄 License

MIT — free to use and modify.
