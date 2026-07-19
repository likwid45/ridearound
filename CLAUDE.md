# ridearound

One sentence: what this site does, who it's for.

## Stack
- Framework: Next.js
- Language: [TypeScript / JavaScript]
- Styling: [Tailwind / CSS Modules / vanilla CSS]
- Deployment: [Vercel / Netlify / GitHub Pages]
- Package manager: [npm / pnpm]

## Commands
- `npm run dev` — local dev server
- `npm run build` — production build
- `npm run lint` — lint + format check
- `npm test` — run tests

## Structure
src/
  components/  — reusable UI
  pages/       — route pages
  lib/         — utilities, API clients
  styles/      — global styles
public/        — static assets

## Conventions
- Named exports, not default exports
- Component files: PascalCase. Utilities: camelCase
- All API calls go through src/lib/api.ts
- Prefer composition over inheritance

## Do Not
- Do not modify lock files manually
- Do not add dependencies without stating why
- Do not put logic outside src/
- Do not use inline styles; use the project's styling system
- Do not commit .env files
