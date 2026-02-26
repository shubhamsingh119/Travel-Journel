# TravelJournal (Data-Driven React)

A small React app (Vite) that displays travel journal entries from a local data file. Built as a learning project to practice component-based design and data-driven rendering.

**Status:** Finished demo app — runs locally with Vite

**Tech stack:** React, Vite, JavaScript, HTML, CSS

**Key files:**

- `App.jsx`: App root and main layout
- `index.jsx`: React entry point
- `index.html`, `index.css`: HTML and global styles
- `data.js`: sample travel entries (data-driven UI)
- `components/Entry.jsx`: Entry card component
- `components/Header.jsx`: App header

## Getting started

1. Install dependencies

```bash
npm install
```

2. Start dev server

```bash
npm run dev
```

3. Open the app in your browser at the address shown by Vite (usually `http://localhost:5173`).

## Usage

- The app reads entries from `data.js` and renders them using the `Entry` component.
- To add or edit entries, update `data.js` and save — Vite will hot-reload the page.

## Project structure

```
.
├─ App.jsx
├─ index.jsx
├─ index.html
├─ index.css
├─ data.js
├─ package.json
├─ components/
│  ├─ Entry.jsx
│  └─ Header.jsx
└─ images/
```

## Contributing

- Open an issue or submit a PR for improvements.

## License

- This project is for learning purposes. Add a license if you want to share it publicly.

If you'd like, I can also add a small screenshots section or update `package.json` scripts.
