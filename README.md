## Handl

Check username availability across social platforms so a startup can claim one consistent handle.

- Live app: https://sairohitp.github.io/handl/
- Project page: https://sairohitp.github.io/handl/project/
- All projects: https://sairohitp.github.io/portfolio/

### Features

- Pick the platforms to check
- See which handles are available
- Glass-style interface

### Tech stack

React, TypeScript, Vite and Tailwind CSS.

Features that call the Gemini API need a key. Create one in Google AI Studio and add `GEMINI_API_KEY=your-key` to a `.env.local` file before running locally. The hosted build runs without a key, so AI features there show an error or stay empty.

### About this project

#### Project Structure

```
/
├── components/
│   ├── Footer.tsx
│   ├── GlassPane.tsx
│   ├── MainContent.tsx
│   ├── Navbar.tsx
│   ├── ResultsPane.tsx
│   └── Sidebar.tsx
├── services/
│   └── geminiService.ts
├── App.tsx
├── index.html
├── index.tsx
├── metadata.json
├── types.ts
└── README.md
```

### Run locally

| Task | Command |
|---|---|
| Install | `npm install` |
| Run the dev server | `npm run dev` |
| Build | `npm run build` |
| Build the project page | `make site` |
| Preview the project page | `make serve`, then visit http://localhost:8000 |
| Run the tests | `make test` |
| Run in Docker | `make docker`, then visit http://localhost:8080 |

### Project structure

| Path | Contents |
|---|---|
| `App.tsx` | File |
| `LICENSE` | License |
| `README.md` | This file |
| `components` | UI components |
| `index.css` | File |
| `index.html` | App entry page |
| `index.tsx` | File |
| `metadata.json` | File |
| `package-lock.json` | File |
| `package.json` | npm scripts and dependencies |
| `postcss.config.js` | File |
| `services` | Folder |
| `tailwind.config.js` | File |
| `tsconfig.json` | File |
| `types.ts` | File |
| `vite.config.ts` | File |

### License

See [LICENSE](LICENSE).
