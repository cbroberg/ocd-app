# F011 — Security gate baseline

## Why
The fleet security gate (cardmem F427, components' security-gate engine) runs in this repo on every push, every PR and nightly. Its newest run on main is RED. Owner, 20 Nov 2026: «Intet skal ud af huset der ikke er hermetisk lukket». Security is enforced centrally (D-db0927); the fixes are this repo's own.

Measured 6 Dec 2026 by cardmem (F427.3 baseline, cardmem_security_status): run https://github.com/cbroberg/ocd-app/actions/runs/47630419217 — failed checks: deps.

## Findings (from the run log, read with cardmem_ci_log)
```
### security / deps
deps-vuln       RED   blocking 29 · acknowledged 0
##[error][deps-vuln] GHSA-gpj5-g38j-94v9 drizzle-orm@0.45.1 (high) — Drizzle ORM has SQL injection via improperly escaped SQL identifiers
##[error][deps-vuln] GHSA-28wg-ghj8-5hjv nanoid@3.3.11 (high) — nanoid: non-secure generators can loop indefinitely with negative size
##[error][deps-vuln] GHSA-2v37-7h3g-55p8 nanoid@3.3.11 (high) — nanoid: custom generators can loop indefinitely when size is zero
##[error][deps-vuln] GHSA-xwg4-73v4-xw9w nanoid@3.3.11 (high) — nanoid: Integer Overflow or Wraparound
##[error][deps-vuln] GHSA-2464-fhr4-w9xw next@16.1.6 (critical) — Next.js: Unauthenticated Remote Code Execution in Image Optimization API when SVG files are used
##[error][deps-vuln] GHSA-267c-6grr-h53f next@16.1.6 (high) — Next.js has a Middleware / Proxy bypass in App Router applications via segment-prefetch routes
##[error][deps-vuln] GHSA-26hh-7cqf-hhc6 next@16.1.6 (high) — Next.js has a Middleware / Proxy bypass in App Router applications via segment-prefetch routes - Incomplete Fix Follow-Up
##[error][deps-vuln] GHSA-2xp9-vwfh-vxw4 next@16.1.6 (critical) — Next.js: Unauthenticated Remote Code Execution in Image Optimization API when AVIF files are used
##[error][deps-vuln] GHSA-36qx-fr4f-26g5 next@16.1.6 (high) — Next.js has a Middleware / Proxy bypass in Pages Router applications using i18n
##[error][deps-vuln] GHSA-492v-c6pp-mqqv next@16.1.6 (high) — Next.js has a Middleware / Proxy bypass through dynamic route parameter injection
##[error][deps-vuln] GHSA-673q-mjm6-r5xr next@16.1.6 (critical) — Next.js: Unauthenticated Remote Code Execution in `use cache` functions returning typed arrays
##[error][deps-vuln] GHSA-6gpp-xcg3-4w24 next@16.1.6 (high) — Next.js: Middleware / Proxy bypass in App Router applications using Turbopack and single locale
##[error][deps-vuln] GHSA-89xv-2m56-2m9x next@16.1.6 (high) — Next.js: Server-Side Request Forgery in Server Actions on custom servers
##[error][deps-vuln] GHSA-8h8q-6873-q5fj next@16.1.6 (high) — Next.js Vulnerable to Denial of Service with Server Components
##[error][deps-vuln] GHSA-c4j6-fc7j-m34r next@16.1.6 (high) — Next.js vulnerable to server-side request forgery in applications using WebSocket upgrades
##[error][deps-vuln] GHSA-cjq9-62q9-8jv4 next@16.1.6 (high) — Next.js has Server-Side Request Forgery in Image Optimization
##[error][deps-vuln] GHSA-m99w-x7hq-7vfj next@16.1.6 (high) — Next.js: Denial of Service in App Router using Server Actions
##[error][deps-vuln] GHSA-mg66-mrh9-m8jx next@16.1.6 (high) — Next.js vulnerable to Denial of Service via connection exhaustion in applications using Cache Components
##[error][deps-vuln] GHSA-p293-qw3h-jr36 next@16.1.6 (critical) — Next.js: Unauthenticated Remote Code Execution on windows-hosted servers
##[error][deps-vuln] GHSA-p3m5-59mp-jv5r next@16.1.6 (high) — Next.js: Denial of Service in App Router using Server Actions
##[error][deps-vuln] GHSA-p9j2-gv94-2wf4 next@16.1.6 (high) — Next.js: Server-Side Request Forgery in rewrites via attacker-controlled destination hostname
##[error][deps-vuln] GHSA-q4gf-8mx6-v5v3 next@16.1.6 (high) — Next.js has a Denial of Service with Server Components
##[error][deps-vuln] GHSA-6g55-p6wh-862q postcss@8.4.31 (high) — PostCSS: Arbitrary file read and information disclosure via attacker-controlled sourceMappingURL in CSS comments
##[error][deps-vuln] GHSA-r28c-9q8g-f849 postcss@8.4.31 (high) — PostCSS: Path Traversal in Previous Source 
```

## How to fix
- deps: lift the vulnerable package to a fixed version (the OSV id names it). A breaking major is its own decision — say so on this card.
- sast: fix the code Semgrep points at; a provable false positive is waived only in the gate's own config with the reason written there.
- workflows: zizmor — pin actions by SHA, narrow permissions, never interpolate untrusted input in run:.
- install / sbom: a frozen, committed lockfile that installs with scripts disabled.
Never a disabled check, never an exclusion of .github/ or a lockfile. An acknowledgement is .github/security-ack.json with id, reason (≥10 chars) and an expiry date.

## Re-measure
cardmem_security_status({ project: "ocd-app" }) — green on main is the only proof.
