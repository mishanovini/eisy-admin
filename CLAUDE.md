# eisy-admin — Claude Code Guide

## Critical Gotchas
- `boolAttr(value)` from `@/utils/xml-parser.ts` for ALL XML boolean checks — `true == 'true'` is FALSE in JS
- `String(value)` before `.replace()`, `.split()` on parsed XML fields — fast-xml-parser coerces numbers
- Z-Wave prefixes: not just `ZW` — use `/^z[wylr]\d+/i` (covers ZY, ZL, ZR)
- Tree auto-expand: use `useEffect` + `useRef(hasAutoExpanded)` — `useState` initializer runs before async data
- XML nodes may be missing depending on device firmware — always use optional chaining on parsed XML

## Resilience
- eisy device can be unreachable — all API calls need timeout + user-facing error states, never silent failures
- WebSocket `/rest/subscribe` can drop — implement reconnection with backoff, surface connection status to user

## Tech Stack
- React 18 + TypeScript 5.7 + Vite 6 + Bun
- State: Zustand | Data fetching: TanStack Query | Styling: Tailwind 4
- XML: fast-xml-parser (with parseAttributeValue: true)
- Path alias: `@/*` → `./src/*`

## Code Conventions
- Section dividers: `// ─── Section Name ────`
- Functional components with hooks, no class components
- Zustand stores in `src/stores/`, one store per domain
- API clients in `src/api/`, typed request/response interfaces
- Shared UI components in `src/components/common/`
- Custom hooks in `src/hooks/`

## PowerShell
- **Keep `.ps1` string literals ASCII-only.** This repo's `.ps1` files are UTF-8 *without* a BOM (verified: `install.ps1` has no BOM; the `irm | iex` install pipeline would strip one anyway if it were added), and Windows PowerShell 5.1 reads a BOM-less file using the system codepage (Windows-1252), not UTF-8. A multi-byte UTF-8 sequence inside a string literal gets misread and can break the parser, with a confusing error far from the real line. Comments and box-drawing section headers are fine — the parser skips comments — but never put a curly quote, em-dash, or other non-ASCII character inside a quoted string (e.g. `Write-Host "..."`). Use `--` for a dash and a plain `'`/`"` for quotes instead. Don't fix this by adding a BOM — it breaks `irm | iex` distribution. `install.sh` has no equivalent restriction (bash handles UTF-8 natively).
- **`SecurityProtocol` is a `[Flags]` enum — combine with `-bor`, never overwrite with `=`.** `[System.Net.ServicePointManager]::SecurityProtocol = Tls12` *disables* every other protocol, including older TLS versions some eisy firmware still needs — a TLS-1.2-only client can silently fail the handshake against older firmware. Always OR the values in, and guard `Tls13` with `[System.Enum]::IsDefined` since the enum member doesn't exist on older .NET 4.6/4.7 hosts (referencing it directly throws `InvalidCastException`):
  ```powershell
  $protocols = [System.Net.SecurityProtocolType]::Tls -bor `
               [System.Net.SecurityProtocolType]::Tls11 -bor `
               [System.Net.SecurityProtocolType]::Tls12
  if ([System.Enum]::IsDefined([System.Net.SecurityProtocolType], 'Tls13')) {
      $protocols = $protocols -bor [System.Net.SecurityProtocolType]::Tls13
  }
  [System.Net.ServicePointManager]::SecurityProtocol = $protocols
  ```
  Known violation to fix: `install.ps1:48` still sets `SecurityProtocol = Tls12` with a plain `=`.

## Commands
- `bun run dev` — Start dev server (port 5173)
- `bun run build` — Typecheck + production build
- `bun run typecheck` — TypeScript check only
- `bun run lint` — ESLint check
- `bun run deploy` — Deploy to eisy device
- `bun run deploy:dry` — Dry-run deploy

## Environment
- eisy device connection is auto-discovered at dev startup and persisted to `.env`
- Configure manually via `.env`: `VITE_EISY_HOST`, `VITE_EISY_PORT`, `VITE_EISY_PROTOCOL`, `VITE_EISY_USER`, `VITE_EISY_PASS`
- Default: `192.168.4.123`, port auto-discovered (known ports: 8443, 8080, 443, 80), Basic Auth `admin/admin`
- Vite proxies: `/rest/*`, `/services/*`, `/program/*`, `/file/*` → eisy (auto-configured)
- WebSocket: `/rest/subscribe` proxied with self-signed cert support
- Portal API: `https://my.isy.io/api/*`
- Port discovery: `scripts/discover-eisy.ts` (Node), `src/utils/discover-eisy.ts` (browser)
