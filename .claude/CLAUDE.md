# Autopush-Manager

TypeScript library that subscribes to Mozilla Autopush over a WebSocket and decrypts Web Push notifications. It runs in Node and in browsers.

## Critical Rules

- **NEVER** log the private key, the auth secret, or decrypted payloads. Log only through the injected `Logger`; lint blocks `console`.
- **ALWAYS** keep code working in both Node and browsers. Node-only code needs a browser fallback (see `isNode` in `src/util.ts`).
- Everything exported from `index.ts` is public API. Changing it is a breaking change.
- **ALWAYS** run `pnpm run build`, `pnpm run lint` and `pnpm test` before finishing, and fix any failure.
