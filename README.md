# T.I.T.A.N — Solana Devnet MVP

T.I.T.A.N is a cold-chain / supply-chain telemetry backend. It anchors workflow events and selected sensor readings on **Solana Devnet** using the Memo Program. SQLite stays the operational store; the chain only holds a SHA-256 digest plus minimal event metadata, never raw sensor data or personal data.

## Architecture

- **Node.js + Express API** (`application/`): supplier onboarding, delivery workflow, limits, sensor buffer, audit/report endpoints.
- **SQLite**: full sensor history, supplier/sensor mapping, thresholds, delivery status, retry queue.
- **Solana Devnet**: immutable anchors for workflow changes and selected telemetry (every second reading, plus every alarm).
- **Seed simulator** (`scripts/seed.js`): five delivery profiles (A–E), 50 readings each, including temperature and humidity alarms.

## Requirements

| Tool | Version | Notes |
|------|---------|-------|
| Node.js | 20+ (22 LTS recommended) | Includes npm |
| A Solana Devnet keypair | – | Created in step 4 |
| Devnet SOL | ~1 SOL | Free from the faucet, step 5 |

The Solana CLI is **optional**. Windows users do not need WSL.

## Setup

All commands are shown for PowerShell (Windows). On macOS/Linux use the same commands with `cp` instead of `copy` and `rm` instead of `Remove-Item`.

### 1. Get the code

```
git clone https://github.com/soupy-0/T.I.T.A.N_project.git
cd T.I.T.A.N_project
```

(Downloading the ZIP works too. The folder is then called `T.I.T.A.N_project-main`.)

### 2. Install dependencies

```
cd application
npm install
```

Recent npm versions block dependency install scripts and print a warning for `sqlite3`, `bufferutil` and `utf-8-validate`. `sqlite3` is required, so approve it and rebuild:

```
npm install-scripts approve sqlite3 bufferutil utf-8-validate
npm rebuild sqlite3
node -e "require('sqlite3'); console.log('sqlite ok')"
```

The last command must print `sqlite ok`.

The seed script lives in `scripts/` and needs `axios`, which Node resolves from the project root, not from `application/`. If `npm run seed` reports `Cannot find module 'axios'`, run once from the project root:

```
cd ..
npm init -y
npm install axios
cd application
```

### 3. Create the configuration file

```
copy .env.example .env
```

Keep `.env` out of source control.

### 4. Create a Devnet wallet

Pick **one** option. Store the keypair outside the repository, for example in `C:/Users/YOUR_NAME/titan-wallet/`.

**Option A: Solana CLI** (macOS, Linux, or Windows inside WSL)

```
solana-keygen new --outfile ~/titan-devnet.json
solana config set --url devnet
solana address
```

Install instructions: https://solana.com/docs/intro/installation

**Option B: Node only** (works natively on Windows, no CLI needed)

```
mkdir $HOME\titan-wallet
cd $HOME\titan-wallet
npm init -y
npm install @solana/web3.js@1
```

Create `keygen.js` with this content:

```js
const { Keypair } = require("@solana/web3.js");
const fs = require("fs");
const k = Keypair.generate();
fs.writeFileSync("titan-devnet.json", JSON.stringify(Array.from(k.secretKey)));
console.log("Address:", k.publicKey.toBase58());
```

Run it once:

```
node keygen.js
```

Use `@solana/web3.js@1`: version 2.x has a different `Keypair` API and the script fails with `TypeError: undefined is not iterable`. Do not run the script again after the key exists, it would overwrite it with a new one.

The printed address is public. The file `titan-devnet.json` is the secret: never share or commit it.

### 5. Fund the wallet

Open https://faucet.solana.com, select **Devnet**, paste your address and request SOL. With the CLI you can use `solana airdrop 1` instead. Check the balance at `https://explorer.solana.com/address/YOUR_ADDRESS?cluster=devnet`.

### 6. Point the app at the wallet

In `application/.env` set the absolute path with forward slashes:

```
SOLANA_KEYPAIR_PATH=C:/Users/YOUR_NAME/titan-wallet/titan-devnet.json
```

Alternative: `SOLANA_SECRET_KEY` as a JSON array of the secret-key bytes. Do not use this on shared machines. The keypair used for the airdrop must be the one configured here.

### 7. Start the API

```
cd application
npm start
```

Check the API in a second terminal:

```
curl http://localhost:3000/health
curl http://localhost:3000/api/dev/health
```

The second endpoint reports whether the wallet is configured. Keep the API terminal open.

### 8. Run the simulation

In a second terminal:

```
cd application
npm run seed
```

The seed registers suppliers and deliveries, sets limits, confirms them, then sends 50 timestamped readings per profile. **This takes several minutes**: roughly 250 readings are sent and about 130 or more are anchored as real Devnet transactions (every second reading, every alarm, and the workflow events), each waiting for confirmation. Transaction activity in your wallet history means it is working.

## Verify on-chain data

1. Open a transaction from your wallet history on https://explorer.solana.com (cluster **Devnet**) and scroll to the **Memo Program** instruction. Example:

   ```json
   {"app":"TITAN","version":1,"type":"SENSOR_ALARM","eventId":"LOG-192","digest":"3983...ef38","at":"2026-12-09T10:43:00.325Z"}
   ```

2. `eventId` `LOG-192` refers to row `id = 192` in the `sensor_logs` table:

   ```sql
   SELECT * FROM sensor_logs WHERE id = 192;
   ```

3. The **transaction signature** is not part of the memo. It is the ID of the transaction containing the memo (shown at the top of the Explorer page). The app stores it in `sensor_logs.solana_signature` after a successful write.

4. The `digest` is the SHA-256 of a canonical event built by the app (see `application/services/IntegrityVerifier.js`). It reads the memo by signature and compares the digest with the one recomputed from SQLite. Hashing a raw database row by hand will normally not reproduce the digest, because the canonical field set and order are defined in code.

Readings with `sync_status = 'PENDING'` are stored but not yet anchored. A background worker retries them every 30 seconds.

## Reset the database

Stop the API, then delete the SQLite file and start again. This is required after any schema change, because `CREATE TABLE IF NOT EXISTS` does not modify existing tables.

```
Get-ChildItem -Recurse -File -Include *.db,*.sqlite,*.sqlite3 | Where-Object { $_.FullName -notmatch "node_modules" } | Remove-Item
```

## Troubleshooting

| Symptom | Cause and fix |
|---------|---------------|
| `Cannot find module 'axios'` when running `npm run seed` | The seed script is outside `application/`. Install axios in the project root (step 2). |
| `SQLITE_ERROR: no such column: solana_signature` | `sensor_logs` must contain `solana_signature TEXT`. Add it to the table definition in `application/services/DatabaseService.js`, then reset the database. |
| `ECONNREFUSED ::1:3000` during seed | The API is not running or crashed. Check the API terminal first. |
| Seed seems stuck | Devnet confirmations are slow. If new transactions appear in your wallet history, wait. If not, check the balance and the API terminal for RPC errors. |
| Readings stay `PENDING` | Wallet not configured or no SOL. Check `/api/dev/health`, the `SOLANA_KEYPAIR_PATH` and the balance. |
| `TypeError: undefined is not iterable` in `keygen.js` | Wrong `@solana/web3.js` version. Use `npm install @solana/web3.js@1`. |
| `node` or `npm` not recognized | Install Node.js LTS from https://nodejs.org and open a new terminal. |
| `0x80370114` when installing WSL | Virtualization or the Windows features "Virtual Machine Platform" / "Windows Subsystem for Linux" are not enabled. WSL is not needed for this project (use Option B in step 4). |

## Key API behavior

- The sensor API key is sent in the `x-api-key` header; query-string keys are rejected.
- `POST /api/buffer` validates readings and timestamps (maximum age 5 minutes by default; future timestamps beyond 60 seconds are rejected).
- SQLite stores every accepted reading.
- Every second reading and every out-of-range reading is anchored on Devnet.
- If a chain write fails, the reading stays in SQLite as `PENDING` and is retried every 30 seconds when a wallet is configured.
- Without a wallet the workflow runs in local-only mode: no transaction is sent and selected readings stay `PENDING`.

## What goes on-chain

A canonical event is hashed with SHA-256. A Memo Program transaction records `app`, `version`, event `type`, `eventId`, the `digest` and a timestamp (`at`). Full temperature, humidity and GPS data stays in SQLite. Transaction responses include a Solana Explorer URL where available.

## Security

- Never commit `.env`, wallet JSON files or the SQLite database.
- Use a dedicated Devnet wallet, never a wallet that holds real funds.
- The seed creates demo API keys and a default admin. Rotate them before any real use.
- Before production: move secrets to a secret manager, add HTTPS termination, stronger rate limits and request authentication, and run integration tests against a funded Devnet wallet.

## MVP limitations

- Devnet is a test network, not production infrastructure.
- Workflow mutations are recorded as signed Solana memo events, while SQL remains the queryable state source. This is not a custom Solana program.
- Memos for some workflow events (for example `FinalizeDelivery`) currently carry `"eventId": null`, so they cannot be matched to a database row by ID. Sensor events carry `LOG-<id>`.

## License

MIT, see `LICENSE`./youtu.be/nqDty2X2tB0 
