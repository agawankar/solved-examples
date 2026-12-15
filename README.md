# JavaScript DSA Study Library

An interactive study library of **508 data structures & algorithms problems** with JavaScript solutions, organised into 11 interview patterns.

**Live site:** https://agawankar.github.io/solved-examples/

## What's inside

Every problem has its own study page with:

- An **optimized** JavaScript solution and a **brute-force** baseline
- A plain-language explanation of each approach
- A step-by-step **dry run**
- **Time and space complexity**
- **Edge cases** and interview notes
- A link to the original problem on LeetCode

### Topics

| Topic | Problems |
| --- | ---: |
| Sliding Window | 44 |
| Two Pointers | 43 |
| Binary Search | 45 |
| Monotonic Stack | 42 |
| Heap & Priority Queue | 47 |
| Graph BFS & DFS | 69 |
| Union Find | 40 |
| Topological Sort | 32 |
| Backtracking | 48 |
| Trie | 32 |
| Dynamic Programming | 66 |
| **Total** | **508** |

## Features

- **Global search** across every topic by problem number, title, pattern or topic. Press `/` to jump to search, `Esc` to clear.
- **Difficulty filter** for Easy, Medium and Hard.
- **Optimized / brute-force toggle** with one-click copy.
- **Progress tracking**: mark problems complete; progress is saved in your browser (local storage), no account needed.
- Responsive layout for desktop and mobile.

## Run locally

Requires Node.js 18 or newer.

```bash
git clone https://github.com/agawankar/solved-examples.git
cd solved-examples
npm install
npm run dev
```

Then open the local URL Vite prints (usually http://localhost:5173).

### Production build

```bash
npm run build     # outputs to dist/
npm run preview   # serves the production build locally
```

## Deployment

The site deploys to GitHub Pages automatically through GitHub Actions (`.github/workflows/deploy.yml`) on every push to `main`.

One-time setup: in the repository go to **Settings → Pages** and set **Source** to **GitHub Actions**.

## Project structure

```
├── index.html                  # Vite entry point
├── vite.config.js              # Vite config (relative base for GitHub Pages)
├── src/
│   ├── main.jsx                # React app: topic list, search, problem pages
│   ├── problems.json           # Problem index and all solution records
│   └── styles.css              # Styling
└── .github/workflows/deploy.yml
```

## Tech stack

React 18 · Vite 6 · lucide-react icons

## Disclaimer

This project is for **educational purposes only**.

- All problems referenced here are from [LeetCode](https://leetcode.com). Problem titles, numbers and the original problem statements are the property of LeetCode, which holds all rights to that content. This site does not reproduce problem statements; each problem page links to the original on LeetCode.
- This project is **not affiliated with, sponsored by, or endorsed by LeetCode**.
- The solutions, explanations, dry runs and notes are original study material written to help with interview preparation. Please practise on LeetCode itself and respect its [Terms of Service](https://leetcode.com/terms/).

If you are a rights holder and would like any content changed or removed, please open an issue.
