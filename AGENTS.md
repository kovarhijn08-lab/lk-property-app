# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

**Araya Home** — property management SaaS (React 19 + Vite 7 frontend, Firebase backend). Single product, not a monorepo. See `docs/product_spec_v1.md` for the full product spec.

### Running the app locally

1. **Firebase emulators** (Auth, Firestore, Storage): `npx firebase emulators:start --project demo-project`
2. **Vite dev server**: `npm run dev` (default port 5173)

The `--project demo-project` flag avoids needing real Firebase credentials; the emulators run entirely locally. The app must have `VITE_USE_FIREBASE_EMULATOR=true` in `.env.local` to connect to emulators instead of production Firebase.

### Key gotchas

- **`.env.local` is required** — copy from `.env.local.template` and set `VITE_USE_FIREBASE_EMULATOR=true`. Without it the app tries to connect to production Firebase and fails. Dummy values for `VITE_FIREBASE_*` keys are fine when using emulators.
- **Java is required** for Firebase emulators (Firestore and Storage emulators are Java-based). Java 11+ works.
- **Node engine mismatch** in `functions/` — `package.json` declares `"node": "20"` but Node 22 works fine; the warning is harmless. Firebase emulators handle the functions runtime.
- **ESLint has 169 pre-existing errors** in the codebase (mainly `no-undef` in serverless/functions code that uses `process`/`require`/`exports`, and `no-dupe-keys` in locale files). These are not regressions.
- **Capacitor (iOS/Android)** — scaffolded but not needed for web development/testing.

### Standard commands

| Action | Command |
|--------|---------|
| Dev server | `npm run dev` |
| Build | `npm run build` |
| Lint | `npm run lint` |
| Firebase emulators | `npx firebase emulators:start --project demo-project` |
| Functions lint | `cd functions && npm run lint` |
