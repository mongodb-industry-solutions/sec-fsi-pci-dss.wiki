
## 🚀 Quick Start

### 📋 Prerequisites

- 🟢 Node.js 20 LTS or higher
- 🐳 Docker + Docker Compose
- 🍃 MongoDB Atlas cluster (M10 or higher; free tier does not support Queryable Encryption)
- 🔑 AWS KMS key **or** `KMS_PROVIDER=local` for offline development (see §1)

---

## 1. ⚙️ Configure Environment

Copy the example file and fill in your values:

```bash
cp .env.example .env
```

Open `.env` and set at minimum:

| Variable | Required | Notes |
|---|---|---|
| `MONGODB_URI` | Yes | Atlas connection string (`mongodb+srv://...`) |
| `MONGODB_DB_NAME` | Yes | e.g. `pci_dss_demo` |
| `KMS_PROVIDER` | Yes | `aws` (default) or `local` (offline dev) |
| `LOCAL_MASTER_KEY_BASE64` | When `KMS_PROVIDER=local` | Generate: `node -e "require('crypto').randomBytes(96).toString('base64')"` |
| `AWS_ACCESS_KEY_ID` | When `KMS_PROVIDER=aws` | IAM user with KMS Decrypt permission |
| `AWS_SECRET_ACCESS_KEY` | When `KMS_PROVIDER=aws` | (same IAM user as above) |
| `AWS_CMK_ARN` | When `KMS_PROVIDER=aws` | ARN of your Customer Master Key |
| `AWS_REGION` | When `KMS_PROVIDER=aws` | e.g. `us-east-1` |
| `JWT_SECRET` | Yes | Generate: `node -e "require('crypto').randomBytes(32).toString('hex')"` |
| `NEXT_PUBLIC_API_URL` | Yes | `http://localhost:3001` for local dev |

### 🔐 MongoDB QE Shared Library (`crypt_shared`)

MongoDB Queryable Encryption requires a shared library (`mongo_crypt_v1`) that is **not** bundled with the npm packages.

**Step 1:  Download the library:**

Go to [mongodb.com/try/download/enterprise](https://www.mongodb.com/try/download/enterprise)  
→ Select your platform → **"Cryptography Library (crypt_shared)"**

**Step 2:  Add to `.env`:**

```bash
# Windows
MONGODB_CRYPT_SHARED_LIB_PATH=C:/Program Files/MongoDB/Shared Library/bin/mongo_crypt_v1.dll

# macOS
MONGODB_CRYPT_SHARED_LIB_PATH=/usr/local/lib/mongo_crypt_v1.dylib

# Linux
MONGODB_CRYPT_SHARED_LIB_PATH=/usr/lib/mongo_crypt_v1.so
```

> If `MONGODB_CRYPT_SHARED_LIB_PATH` is not set, the backend will try common default install paths automatically. If the library is not found anywhere, it logs a warning with download instructions.

---

### 🔑 Local KMS (no AWS required)

Use the built-in generator,  it produces the correct 96-byte key in a single command:

```bash
npm run setup:key
```

The command prints the exact line ready to paste into your `.env`:

```
LOCAL_MASTER_KEY_BASE64=YKwocS2+PYvY...  ← copy this line
```

Then set:

```bash
KMS_PROVIDER=local
LOCAL_MASTER_KEY_BASE64=<paste the generated value>
```

---

## 2. 📦 Install Dependencies

```bash
npm run setup
# Installs root + frontend + backend node_modules
```

---

## 3. 🗄️ Set Up the Database

```bash
npm run setup:db     # Creates QE collections, key vault, indexes; run once per cluster
npm run setup:seed   # Inserts synthetic BIAN-compliant demo data (idempotent)
```

> ⚠️ **Note:** `setup:db` requires a live Atlas cluster with QE-compatible tier (M10+) and valid KMS credentials.

---

## 4. ▶️ Start the Application

```bash
# Option A: Development mode with hot reload (recommended)
npm run dev
# Starts backend on :3001 and frontend on :3000 concurrently

# Option B: Docker Compose (full containerised stack)
docker compose up
```

Open [http://localhost:3000](http://localhost:3000) to view the demo.

---

## 5. 🧪 Running the Tests

The test suite is organised in three levels following the IST demo testing pyramid. All tests live in `test/` at the repository root.

```
test/
├── setup.ts                        ← global Vitest setup
├── backend/
│   ├── unit/services/              ← service layer, mocked DB, no Atlas required
│   └── integration/routes/         ← API routes, requires TEST_MONGODB_URI
└── frontend/
    ├── unit/lib/                   ← auth helpers, constants, API client
    └── e2e/                        ← Playwright browser flows
```

### 5.1 Unit Tests

Run against mocked dependencies. **No Atlas connection required**.

```bash
npm run test:unit
# Runs Vitest on test/backend/unit/ and test/frontend/unit/
```

What is covered:

| File | What it tests |
|---|---|
| `test/backend/unit/services/auth.service.test.ts` | JWT signing, bcrypt compare, 401 cases, no password hash in response |
| `test/backend/unit/services/cardTransaction.service.test.ts` | Fraud trigger logic, threshold env var, Level-1 field stripping |
| `test/backend/unit/services/customerAgreement.service.test.ts` | QE field stripping from response, search predicate correctness |
| `test/backend/unit/services/paymentCard.service.test.ts` | Card creation, ADR-003 token stored as surrogate |
| `test/backend/unit/services/fraudDiagnosis.service.test.ts` | Case creation, audit log entry, pagination filters |
| `test/frontend/unit/lib/auth.test.ts` | Cookie read/write/clear, JWT decode, expiry check |
| `test/frontend/unit/lib/constants.test.ts` | All 5 demo users defined, role labels, severity/status color maps |

### 5.2 Integration Tests

Spin up a real Fastify app against a test Atlas cluster with QE active.

**Requires `TEST_MONGODB_URI` to be set**. Tests skip gracefully when the variable is absent, so CI can run without Atlas.

```bash
# Set the test cluster URI (separate from your demo cluster is recommended)
export TEST_MONGODB_URI="mongodb+srv://..."
export TEST_MONGODB_DB_NAME="pci_dss_test"

npm run test:integration
# Runs Vitest on test/backend/integration/ and test/frontend/integration/
```

What is covered:

| File | FR coverage |
|---|---|
| `test/backend/integration/routes/auth.test.ts` | FR-v1-05: login 201/401, user list, auth guard, public routes |
| `test/backend/integration/routes/cardTransaction.test.ts` | FR-v1-03/04: POST transaction, fraud auto-creation (amount + MCC), GET by ID (Level-1 projection), POST card, GET cases paginated |

### 5.3 Run Unit + Integration Together

```bash
npm test
# Equivalent to: npm run test:unit && npm run test:integration
```

### 5.4 Watch Mode (during development)

```bash
npm run test:watch
# Vitest reruns affected tests on every file save
```

### 5.5 🎭 E2E Tests (Playwright)

Browser-driven tests covering the primary demo flows. **Requires the frontend dev server**. Playwright starts it automatically when running locally.

```bash
# One-time browser install (first run only)
npx playwright install chromium

# Run all E2E tests
npm run test:e2e

# Interactive UI mode (recommended for debugging)
npm run test:e2e:ui

# Debug a single test with browser inspector
npm run test:e2e:debug
```

What is covered:

| Spec file | Flow |
|---|---|
| `test/frontend/e2e/simulator-payment.spec.ts` | FR-v1-01: Simulator 3-step checkout, card masking, PCI DSS note, fraud alert |
| `test/frontend/e2e/simulator-investigation.spec.ts` | FR-v1-02: Search by QE field, case table, case detail, encryption badges, raw document toggle |
| `test/frontend/e2e/demo-auth.spec.ts` | FR-v1-05: Login, role-based redirect (analyst → investigation, customer → payment), auth guard, sign out |
| `test/frontend/e2e/demo-payment.spec.ts` | FR-v1-03: Authenticated checkout, fraud alert on creation, error state |
| `test/frontend/e2e/demo-investigation.spec.ts` | FR-v1-04: Case table, severity badges, case detail, audit log, raw document toggle |

**E2E against staging:**

```bash
BASE_URL=https://my-demo.staging.example.com npm run test:e2e
```

### 5.6 Full Test Suite (all levels)

```bash
npm test && npm run test:e2e
```

### 5.7 ✅ CI Quality Gate

Before merging or releasing, confirm:

- [ ] `npm test` passes with zero failures
- [ ] Every non-trivial service function has a unit test
- [ ] Every API route has an integration test covering the happy path
- [ ] Primary demo flow covered by an E2E test
- [ ] At least one error state covered by an E2E test

---

## 6. 📋 Available Commands Reference

| Command | Description |
|---|---|
| `npm run setup` | Install root + frontend + backend dependencies |
| `npm run setup:key` | **Generate a 96-byte `LOCAL_MASTER_KEY_BASE64`** for offline/local KMS |
| `npm run setup:db` | Create QE collections, provision DEKs and indexes |
| `npm run setup:seed` | Insert synthetic demo data (auto-generates JSON files if missing; idempotent) |
| `npm run setup:data` | Re-generate fresh JSON seed data files via `bin/generate.ts` (use before re-seeding with new data). Note: manual files (`authDomains.json`, `customerCreditRatings.json`) are never overwritten. |
| `npm run dev` | Start frontend and backend concurrently (hot reload) |
| `npm run dev:frontend` | Start only the Next.js frontend (:3000) |
| `npm run dev:backend` | Start only the Fastify API (:3001) |
| `npm run build` | Build frontend and backend for production |
| `npm run test` | Run unit + integration tests (Vitest) |
| `npm run test:unit` | Unit tests only  -  no Atlas required |
| `npm run test:integration` | Integration tests  -  requires `TEST_MONGODB_URI` |
| `npm run test:e2e` | Playwright E2E tests |
| `npm run test:e2e:ui` | Playwright interactive UI mode |
| `npm run test:e2e:debug` | Playwright debug mode |
| `npm run test:watch` | Vitest watch mode |
| `npm run type-check` | TypeScript type check (no emit) |

---

## 7. 🐛 Debugging

VS Code debug configurations are provided in `.vscode/launch.json`:

| Configuration | What it does |
|---|---|
| `Backend: Debug (ts-node-dev)` | Launches Fastify with `--inspect` on port 9229 |
| `Frontend: Debug Next.js` | Launches Next.js with `--inspect` on port 9230 |
| `Full Stack: Backend + Frontend` | Compound: starts both simultaneously |
| `Backend: Run Jest Unit Tests` | Runs `test:unit` with the VS Code debugger attached |
| `Backend: Run Jest Integration Tests` | Runs `test:integration` with the VS Code debugger attached |
| `Backend: Attach to Running (port 9229)` | Attach to an already-running backend process |
| `Frontend: Attach to Running (port 9230)` | Attach to an already-running Next.js process |

Set breakpoints in any TypeScript source file and launch the relevant configuration from the **Run and Debug** panel (`Ctrl+Shift+D` / `⇧⌘D`).

---

## 8. 💻 Admin Panel

The demo ships with a lightweight data-administration panel at `/admin` for managing seed data and running setup operations during development. It is not part of the demo narrative and should not be shown to prospects.

Access is gated by two environment variables in `.env`:

```bash
ADM_USER=admin          # admin username
ADM_PASS=<sha256-hash>  # SHA-256 hash of the admin password
```

Generate the hash for your chosen password:

```bash
echo -n "mypassword" | sha256sum   # Linux / macOS
# or
node -e "require('crypto').createHash('sha256').update('mypassword').digest('hex')" | Write-Host
```

These variables are optional. If absent, the admin login always returns 401.
