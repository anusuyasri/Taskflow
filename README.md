# TaskFlow — To-Do App

A clean, dark-themed task management web application built with vanilla HTML5, CSS3, and JavaScript (ES6+). No frameworks, no dependencies — just pure web technologies.

## 🔗 Live Demo

> [Add your Vercel link here after deploying]

---

## ✨ Features

- **Add tasks** with priority levels — High, Medium, Low
- **Mark tasks complete** with animated custom checkboxes
- **Delete tasks** with smooth fade-out animation
- **Filter tasks** by All / Active / Done / High Priority
- **Progress bar** showing real-time completion percentage
- **Live stats** — Total, Done, and Pending count
- **Persistent storage** — tasks saved via `localStorage`, survive page refresh
- **Clear completed** — bulk remove all done tasks
- **Keyboard support** — press `Enter` to add a task
- **XSS-safe** — all user input is HTML-escaped before rendering

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| **HTML5** | Semantic document structure, form elements, accessibility attributes |
| **CSS3** | Dark theme design system, CSS variables, flexbox layout, keyframe animations, transitions |
| **JavaScript ES6+** | DOM manipulation, event handling, localStorage, array state management, DocumentFragment rendering |

---

## 📁 Project Structure

```
taskflow/
└── index.html      # Single-file app — HTML, CSS, and JS all in one
```

---

## 🚀 Getting Started

### Run Locally
No setup needed. Just open the file:
```bash
# Clone the repo
git clone https://github.com/anusuyasri/taskflow.git

# Open in browser
open index.html
```

### Deploy to Vercel
1. Push this repo to GitHub
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import the GitHub repository
4. Click **Deploy** — done ✓

---

## 💡 JavaScript Concepts Used

| Concept | Where Used |
|---|---|
| `localStorage` | Persisting tasks across browser sessions |
| `DocumentFragment` | Batch DOM updates for performant list rendering |
| `Array.filter / find / unshift` | Immutable-style state management |
| `JSON.parse / stringify` | Serializing task objects to storage |
| `addEventListener` | Keyboard (Enter key) and click event handling |
| `classList.toggle / add` | CSS class-based animation triggers |
| `escapeHTML()` | Sanitizing user input to prevent XSS |
| Keyframe Animations | Slide-in on add, fade-out on delete |

---

## 🎨 Design Highlights

- Dark theme with a **lime-green accent** (`#c8f060`) and **purple gradient** (`#7c6af7`)
- Subtle **CSS grid background** for depth
- **DM Serif Display** + **DM Sans** font pairing
- Priority badges with color-coded backgrounds (red / amber / green)
- Smooth **micro-interactions** on hover, check, and delete

---

## 📄 License

MIT — free to use and modify.

---

*Built by [Anusuya Srivastava](https://github.com/anusuyasri)*
