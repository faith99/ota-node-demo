# OTA Node Readiness Demo

This repo is a deliberately imperfect Node.js application designed to demo OTA's core promise: the repo says exactly what it needs, how to get ready, and which blocker should be fixed first.

OTA treats `ota.yaml` as the source of truth for readiness. The first pass should not be perfectly clean:

```powershell
ota doctor
ota validate
ota up --dry-run
ota run test
```

## Intentional Demo Blockers

This repo starts with a few fixable problems on purpose.

- `ota.yaml` asks for Node `23`, while many demo machines have Node `22`; `ota doctor` should make the toolchain mismatch obvious.
- `setup` uses `npm ci`, but the repo intentionally starts without a `package-lock.json`; once the runtime is corrected, setup should expose the missing lockfile.
- The app readiness report expects `DEMO_CUSTOMER`; without it, `/readiness` returns a blocked state that is easy to explain to stakeholders.

The app itself exposes a tiny readiness endpoint:

```powershell
npm start
Invoke-WebRequest http://127.0.0.1:3000/readiness
```

Set `DEMO_CUSTOMER` to move the app readiness report from blocked to ready:

```powershell
$env:DEMO_CUSTOMER = "Acme"
npm start
```

## Demo Repair Path

Use this sequence when presenting:

```powershell
ota doctor
```

Fix the runtime in `ota.yaml` from `23` to the local Node major version, then rerun:

```powershell
ota validate
ota up --dry-run
```

When setup points at the missing lockfile, generate it:

```powershell
npm install --package-lock-only
ota run test
```

## Why This Works As A Demo

- `package.json` shows the familiar Node scripts a developer expects.
- `ota.yaml` makes setup, checks, tests, safe agent tasks, protected paths, and the first blocker explicit.
- `src/readiness.js` gives the audience a concrete blocker, so `doctor first` feels practical rather than abstract.
- The tests pass without external services after the contract and setup blockers are resolved.
