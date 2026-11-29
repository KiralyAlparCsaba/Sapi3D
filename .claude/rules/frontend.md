---
paths:
  - "frontend/**"
---

# Frontend
React 19 + Vite, Three.js via `@react-three/fiber` and `drei`, JavaScript
(no TypeScript).

- `src/App.jsx`, `src/main.jsx`: routes and entry point
- `src/pages/`: one component per page
- `src/components/`: UI by area (`auth/`, `layout/`, `admin/`, `hero/`,
  `achievements/`)
- `src/components/three/`: the 3D scene (first-person controls, GLB loading,
  collision, performance metrics, multiplayer). `ThreeScene.jsx` is the
  container, `Building.jsx` loads the model, `PlayerMovement.js` the controls,
  `Metrics.js` the performance tracking
- `src/services/api.js`: API client (axios)
- `src/context/AuthContext.jsx`: auth state
- `src/styles/`: all CSS

## Adding a component
Create it under `src/components/`, put its CSS in `src/styles/`, import it in
the parent, and check it at http://localhost:3000 (hot reload).

More: `docs/coordinate-system.md` (scene coordinates and named objects),
`docs/development-guide.md#frontend-development`.
