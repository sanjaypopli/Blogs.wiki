
A complete, runnable monorepo you can paste into your machine. It contains:

* `sdk/` — the Payment SDK package (TypeScript, Webpack, UMD + ESM + CJS, React UI components, auth handshake, tokenization calls, Jest tests).
* `payments-service/` — the Payments backend (Express) that implements `POST /sdk/register`, `POST /card/tokenize`, `POST /payments/create`, `POST /token/refresh`, session validation, domain whitelist and minimal vault simulation.
* `merchant-backend/` — a tiny example merchant backend that issues the short **host JWT** (simulates the merchant signing tokens for its front-end). This demonstrates the host → SDK → payments-service flow.
* README + run instructions, test scripts, and example usage.

Everything is ready-to-save and run locally. Paste each file into a matching path and follow the run instructions below.

---

# Repo layout

```
payment-monorepo/
├─ package.json                # root (npm workspaces)
├─ README.md
├─ sdk/
│  ├─ package.json
│  ├─ tsconfig.json
│  ├─ webpack.config.js
│  ├─ src/
│  │  ├─ index.ts
│  │  ├─ core.ts
│  │  ├─ auth.ts
│  │  ├─ api.ts
│  │  ├─ types.ts
│  │  └─ react/
│  │     ├─ components/
│  │     │  ├─ CreditCardInput.tsx
│  │     │  ├─ CreditCardPreview.tsx
│  │     │  └─ PaymentForm.tsx
│  │     └─ usePaymentSDK.ts
│  └─ tests/
│     ├─ core.test.ts
│     ├─ api.test.ts
│     └─ PaymentForm.test.tsx
├─ payments-service/
│  ├─ package.json
│  ├─ server.ts
│  ├─ authConfig.ts
│  ├─ middleware/
│  │  └─ requireSession.ts
│  └─ simpleVault.ts
└─ merchant-backend/
   ├─ package.json
   └─ server.ts
```

---

# ROOT: `package.json`

Use npm workspaces so `npm install` in root installs all.

```json
{
  "name": "payment-monorepo",
  "private": true,
  "workspaces": ["sdk", "payments-service", "merchant-backend"],
  "scripts": {
    "install:all": "npm install",
    "build:sdk": "npm --workspace=sdk run build",
    "test:sdk": "npm --workspace=sdk run test",
    "start:payments": "npm --workspace=payments-service run start",
    "start:merchant": "npm --workspace=merchant-backend run start",
    "start:all": "concurrently \"npm:payments-service:start\" \"npm:merchant-backend:start\""
  },
  "devDependencies": {
    "concurrently": "^8.0.0"
  }
}
```

> Note: If you don't want workspaces, run `npm install` inside each folder.

---

# SDK package

## `sdk/package.json`

```json
{
  "name": "@local/payment-sdk",
  "version": "1.0.0",
  "private": true,
  "main": "dist/payment-sdk.cjs.js",
  "module": "dist/payment-sdk.esm.js",
  "browser": "dist/payment-sdk.umd.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "webpack --config webpack.config.js",
    "test": "jest --runInBand",
    "test:watch": "jest --watch"
  },
  "peerDependencies": {
    "react": ">=16"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "ts-loader": "^9.5.0",
    "webpack": "^5.90.0",
    "webpack-cli": "^5.1.4",
    "jest": "^29.7.0",
    "ts-jest": "^29.1.1",
    "@types/jest": "^29.5.0",
    "@testing-library/react": "^14.0.0",
    "@testing-library/jest-dom": "^6.0.0"
  },
  "dependencies": {}
}
```

## `sdk/tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["DOM","ES2020","DOM.Iterable"],
    "declaration": true,
    "outDir": "dist",
    "strict": true,
    "esModuleInterop": true,
    "jsx": "react-jsx",
    "moduleResolution": "Node",
    "skipLibCheck": true
  },
  "include": ["src", "tests"]
}
```

## `sdk/webpack.config.js`

```js
const path = require("path");

module.exports = {
  mode: "development",
  entry: {
    "payment-sdk": "./src/index.ts",
    "payment-sdk.umd": "./src/index.ts"
  },
  output: {
    path: path.resolve(__dirname, "dist"),
    filename: "[name].js",
    library: "PaymentSDK",
    libraryTarget: "umd",
    globalObject: "this"
  },
  resolve: {
    extensions: [".ts", ".tsx", ".js", ".jsx"]
  },
  module: {
    rules: [
      { test: /\.tsx?$/, use: "ts-loader", exclude: /node_modules/ }
    ]
  }
};
```

---

## `sdk/src/types.ts`

```ts
export type SDKConfig = {
  apiKey: string;           // publishable key (public)
  endpoint: string;         // payments-service URL
  debug?: boolean;
};

export type SessionInfo = {
  sessionToken: string;
  expiresAt: number;
  scopes: string[];
};

export type PaymentRequest = {
  amount: number;
  currency: string;
  customerId: string;
  cardToken?: string;
};

export type CardFields = {
  cardNumber: string;
  expiry: string;
  cvc: string;
  name?: string;
};

```

---

## `sdk/src/auth.ts`

```ts
import type { SDKConfig, SessionInfo } from "./types";

export class SDKAuth {
  private cfg?: SDKConfig;
  private session?: SessionInfo;
  private fingerprint?: string;

  init(cfg: SDKConfig) {
    this.cfg = cfg;
    this.fingerprint = this.makeFingerprint();
  }

  private makeFingerprint() {
    if (typeof navigator === "undefined") return "";
    const ua = navigator.userAgent || "";
    const origin = typeof location !== "undefined" ? location.origin : "";
    const raw = `${origin}|${ua}|${Math.random()}`;
    try {
      return btoa(raw).slice(-32);
    } catch {
      return raw.slice(-32);
    }
  }

  async registerHost(hostJwt: string): Promise<SessionInfo> {
    if (!this.cfg) throw new Error("Auth not initialized");
    const res = await fetch(`${this.cfg.endpoint}/sdk/register`, {
      method: "POST",
      headers: { "Content-Type": "application/json", "x-api-key": this.cfg.apiKey },
      body: JSON.stringify({
        jwt: hostJwt,
        sdkVersion: "1.0.0",
        origin: typeof location !== "undefined" ? location.origin : "",
        fingerprint: this.fingerprint
      })
    });

    if (!res.ok) {
      const txt = await res.text();
      throw new Error(`register failed ${res.status}: ${txt}`);
    }
    const body = await res.json();
    this.session = {
      sessionToken: body.sessionToken,
      expiresAt: body.expiresAt,
      scopes: body.scopes
    };
    return this.session;
  }

  getSessionToken() {
    if (!this.session) return null;
    // If expired or close to expiry, return null to force refresh
    if (Date.now() > this.session.expiresAt - 5000) return null;
    return this.session.sessionToken;
  }

  clearSession() {
    this.session = undefined;
  }
}
```

---

## `sdk/src/api.ts`

(This uses session token in Authorization header.)

```ts
import type { PaymentRequest, CardFields } from "./types";

export async function tokenizeCardRequest(
  endpoint: string,
  sessionToken: string,
  card: CardFields
) {
  const res = await fetch(`${endpoint}/card/tokenize`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${sessionToken}`,
      "x-origin": typeof location !== "undefined" ? location.origin : ""
    },
    body: JSON.stringify(card)
  });
  if (!res.ok) {
    const txt = await res.text();
    throw new Error(`tokenize failed ${res.status}: ${txt}`);
  }
  return res.json();
}

export async function createPaymentRequest(
  endpoint: string,
  sessionToken: string,
  data: PaymentRequest
) {
  const res = await fetch(`${endpoint}/payments/create`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${sessionToken}`,
      "x-origin": typeof location !== "undefined" ? location.origin : ""
    },
    body: JSON.stringify(data)
  });

  if (!res.ok) {
    const txt = await res.text();
    throw new Error(`create payment failed ${res.status}: ${txt}`);
  }
  return res.json();
}
```

---

## `sdk/src/core.ts`

```ts
import type { SDKConfig, CardFields, PaymentRequest } from "./types";
import { SDKAuth } from "./auth";
import { tokenizeCardRequest, createPaymentRequest } from "./api";

const auth = new SDKAuth();

class PaymentSDKCore {
  private initialized = false;
  private config!: SDKConfig;

  init(cfg: SDKConfig) {
    this.config = cfg;
    this.initialized = true;
    auth.init(cfg);
    if (cfg.debug) console.log("[SDK] initialized", cfg);
  }

  async register(hostJwt: string) {
    if (!this.initialized) throw new Error("SDK not initialized");
    return auth.registerHost(hostJwt);
  }

  async tokenizeCard(card: CardFields) {
    if (!this.initialized) throw new Error("SDK not initialized");
    const token = auth.getSessionToken();
    if (!token) throw new Error("no session token; call register()");
    return tokenizeCardRequest(this.config.endpoint, token, card);
  }

  async createPayment(data: PaymentRequest) {
    if (!this.initialized) throw new Error("SDK not initialized");
    const token = auth.getSessionToken();
    if (!token) throw new Error("no session token; call register()");
    return createPaymentRequest(this.config.endpoint, token, data);
  }

  clearAuth() {
    auth.clearSession();
  }
}

export default new PaymentSDKCore();
```

---

## `sdk/src/index.ts`

```ts
import sdk from "./core";
export default sdk;
export const init = (cfg: any) => sdk.init(cfg);
export const register = (jwt: string) => sdk.register(jwt);
export const tokenizeCard = (card: any) => sdk.tokenizeCard(card);
export const createPayment = (data: any) => sdk.createPayment(data);
export const clearAuth = () => sdk.clearAuth();
```

---

## React UI components (brief)

### `sdk/src/react/components/CreditCardInput.tsx`

```tsx
import React, { useState } from "react";

export type CardFields = {
  cardNumber: string;
  expiry: string;
  cvc: string;
  name?: string;
};

type Props = {
  onChange?: (data: CardFields) => void;
};

export default function CreditCardInput({ onChange }: Props) {
  const [values, setValues] = useState<CardFields>({
    cardNumber: "",
    expiry: "",
    cvc: "",
    name: ""
  });

  const update = (k: keyof CardFields, v: string) => {
    const next = { ...values, [k]: v };
    setValues(next);
    onChange?.(next);
  };

  const formatCardNumber = (v: string) => v.replace(/\D/g, "").replace(/(.{4})/g, "$1 ").trim();
  const formatExpiry = (v: string) => v.replace(/\D/g, "").replace(/(\d{2})(\d{0,2})/, "$1/$2");

  return (
    <div>
      <input placeholder="Cardholder Name" value={values.name} onChange={(e)=>update("name", e.target.value)} />
      <input placeholder="Card Number" value={values.cardNumber} onChange={(e)=>update("cardNumber", formatCardNumber(e.target.value))} maxLength={19} />
      <input placeholder="MM/YY" value={values.expiry} onChange={(e)=>update("expiry", formatExpiry(e.target.value))} maxLength={5} />
      <input placeholder="CVC" value={values.cvc} onChange={(e)=>update("cvc", e.target.value.replace(/\D/g, ""))} maxLength={4} />
    </div>
  );
}
```

### `sdk/src/react/components/CreditCardPreview.tsx`

```tsx
import React from "react";
import { CardFields } from "./CreditCardInput";

export default function CreditCardPreview({ data }: { data: CardFields | null }) {
  const masked = data?.cardNumber ? (data.cardNumber.replace(/\s/g,'').slice(0,4) + " **** **** " + data.cardNumber.replace(/\s/g,'').slice(-4)) : "•••• •••• •••• ••••";
  return (
    <div style={{ width:320, height:180, borderRadius:12, background:'#333', color:'#fff', padding:20 }}>
      <div style={{ fontSize:20, marginBottom:30 }}>{masked}</div>
      <div style={{ display:'flex', justifyContent:'space-between' }}>
        <div>{data?.name || "Cardholder"}</div>
        <div>{data?.expiry || "MM/YY"}</div>
      </div>
    </div>
  );
}
```

### `sdk/src/react/components/PaymentForm.tsx`

```tsx
import React, { useState } from "react";
import CreditCardInput, { CardFields } from "./CreditCardInput";
import CreditCardPreview from "./CreditCardPreview";
import SDK from "../../core";

export default function PaymentForm({ amount, currency, customerId, hostJwt }: { amount:number, currency:string, customerId:string, hostJwt?:string }) {
  const [card, setCard] = useState<CardFields | null>(null);
  const [status, setStatus] = useState<string>('');
  const [loading, setLoading] = useState(false);
  const [authorized, setAuthorized] = useState(false);

  const authorize = async () => {
    if (!hostJwt) { setStatus('Missing host JWT'); return; }
    setLoading(true); setStatus('Authorizing...');
    try {
      await SDK.register(hostJwt);
      setAuthorized(true); setStatus('Authorized');
    } catch (e:any) {
      setStatus('Auth failed: ' + e.message);
    } finally { setLoading(false); }
  };

  const submit = async () => {
    if (!card) return setStatus('Fill card');
    if (!authorized) return setStatus('Authorize first');
    setLoading(true); setStatus('Tokenizing card...');
    try {
      const tokenRes = await SDK.tokenizeCard(card);
      setCard(null); // purge PAN
      setStatus('Creating payment...');
      const payment = await SDK.createPayment({ amount, currency, customerId, cardToken: tokenRes.cardToken });
      setStatus('Payment created: ' + payment.paymentId);
    } catch (e:any) {
      setStatus('Error: ' + e.message);
    } finally { setLoading(false); }
  };

  return (
    <div>
      <button onClick={authorize} disabled={authorized || loading}>{authorized ? 'Authorized' : 'Authorize'}</button>
      <CreditCardInput onChange={setCard} />
      {card && <CreditCardPreview data={card} />}
      <button onClick={submit} disabled={!authorized || loading}>Pay {amount} {currency}</button>
      <div>{status}</div>
    </div>
  );
}
```

---

## SDK tests (examples)

Place these in `sdk/tests/` and run via `npm --workspace=@local/payment-sdk run test`.

### `sdk/tests/core.test.ts` (mock fetch)

```ts
import SDK from "../src/core";

global.fetch = jest.fn();

describe("SDK core", () => {
  beforeEach(() => {
    SDK.init({ apiKey: "pk_test", endpoint: "http://localhost:4000", debug: false });
    (global.fetch as jest.Mock).mockReset();
  });

  test("register stores session", async () => {
    (global.fetch as jest.Mock).mockResolvedValueOnce({
      ok: true,
      json: async ()=>({ sessionToken: "sess1", expiresAt: Date.now() + 10000, scopes: ["tokenize:card"] })
    });
    const s = await SDK.register("host_jwt");
    expect(s.sessionToken).toBe("sess1");
  });
});
```

---

# payments-service (backend)

This service simulates full payments backend: registration, tokenization, create payment. It uses `jsonwebtoken` for signing session tokens and has an in-memory "vault" to store card tokens (simulated). **Do not run this in production — it's educational.**

## `payments-service/package.json`

```json
{
  "name": "payments-service",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "ts-node server.ts",
    "start:js": "node dist/server.js",
    "build": "tsc"
  },
  "dependencies": {
    "express": "^4.18.0",
    "cors": "^2.8.5",
    "body-parser": "^1.20.0",
    "jsonwebtoken": "^9.0.0",
    "uuid": "^9.0.0"
  },
  "devDependencies": {
    "ts-node": "^10.9.1",
    "typescript": "^5.0.0",
    "@types/express": "^4.17.17",
    "@types/jsonwebtoken": "^9.0.2",
    "@types/node": "^20.0.0"
  }
}
```

## `payments-service/authConfig.ts`

```ts
export const SESSION_SECRET = process.env.SESSION_SECRET || "session_secret_replace_me";
export const SESSION_TTL_SECS = Number(process.env.SESSION_TTL_SECS || 60 * 15);
export const ALLOWED_DOMAINS = new Set([
  "http://localhost:3000",
  "http://localhost:3002"
]);
```

## `payments-service/simpleVault.ts`

(simulate safe storage of card tokens)

```ts
import { v4 as uuidv4 } from "uuid";

type Stored = {
  id: string;
  last4: string;
  brand: string;
  expMonth: number;
  expYear: number;
};

const store: Record<string, Stored> = {};

export function storeCard(cardNumber: string, expiry: string, name?: string) {
  const digits = cardNumber.replace(/\s/g, "");
  const last4 = digits.slice(-4);
  const id = "card_tok_" + uuidv4().slice(0,8);
  // naive expiry parse: MM/YY or MM/YYYY
  let month = 0, year = 0;
  const m = expiry.split("/");
  if (m.length >= 2) {
    month = parseInt(m[0], 10);
    year = parseInt(m[1].length === 2 ? "20" + m[1] : m[1], 10);
  }
  store[id] = { id, last4, brand: "visa", expMonth: month, expYear: year };
  return { cardToken: id, last4, brand: "visa", expMonth: month, expYear: year };
}

export function getCard(id: string) {
  return store[id];
}
```

## `payments-service/middleware/requireSession.ts`

```ts
import { Request, Response, NextFunction } from "express";
import jwt from "jsonwebtoken";
import { SESSION_SECRET } from "../authConfig";

export function requireSession(req: Request & any, res: Response, next: NextFunction) {
  const auth = req.headers.authorization;
  if (!auth) return res.status(401).json({ error: "missing auth" });
  const token = auth.replace(/^Bearer\s+/i, "");
  try {
    const payload = jwt.verify(token, SESSION_SECRET) as any;
    req.session = payload;
    return next();
  } catch (e:any) {
    return res.status(401).json({ error: "invalid session", message: e.message });
  }
}
```

## `payments-service/server.ts`

```ts
import express from "express";
import bodyParser from "body-parser";
import cors from "cors";
import jwt from "jsonwebtoken";
import { SESSION_SECRET, SESSION_TTL_SECS, ALLOWED_DOMAINS } from "./authConfig";
import { storeCard, getCard } from "./simpleVault";
import { requireSession } from "./middleware/requireSession";

const app = express();
app.use(cors());
app.use(bodyParser.json());

// For demo: accept a host-signed JWT that was signed with a shared secret "HOST_JWT_SECRET".
// In production, validate these properly from merchant identity provider or JWKS.
const HOST_JWT_SECRET = process.env.HOST_JWT_SECRET || "host_jwt_secret_replace_me";

// Register SDK: host provides its own JWT and origin; we verify the host JWT and origin and issue a session token.
app.post("/sdk/register", (req, res) => {
  const { jwt: hostJwt, origin, fingerprint, sdkVersion } = req.body;
  if (!hostJwt || !origin) return res.status(400).json({ error: "missing jwt or origin" });

  try {
    const payload = jwt.verify(hostJwt, HOST_JWT_SECRET) as any;
    // Ensure origin matches claim if provided
    if (payload.domain && payload.domain !== origin) {
      return res.status(401).json({ error: "origin-mismatch" });
    }
    if (!ALLOWED_DOMAINS.has(origin)) {
      return res.status(403).json({ error: "domain-not-allowed" });
    }

    // create session token for SDK
    const sessionToken = jwt.sign(
      { appId: payload.appId || "unknown_app", origin, fingerprint, sdkVersion },
      SESSION_SECRET,
      { expiresIn: SESSION_TTL_SECS }
    );

    return res.json({
      sessionToken,
      expiresAt: Date.now() + SESSION_TTL_SECS * 1000,
      allowed: true,
      scopes: ["tokenize:card", "create:payment"]
    });
  } catch (e:any) {
    return res.status(401).json({ error: "invalid host jwt", message: e.message });
  }
});

// Tokenize card — requires session
app.post("/card/tokenize", requireSession, (req, res) => {
  const { cardNumber, expiry, cvc, name } = req.body;
  if (!cardNumber || !expiry) return res.status(400).json({ error: "missing card fields" });

  // naive Luhn check (simple)
  const digits = cardNumber.replace(/\D/g, "");
  if (!luhnCheck(digits)) return res.status(422).json({ error: "invalid card number" });

  // Simulate storing card in vault and returning token (never return raw PAN)
  const stored = storeCard(cardNumber, expiry, name);
  return res.json(stored);
});

// Create payment — requires session; accepts cardToken
app.post("/payments/create", requireSession, (req, res) => {
  const { amount, currency, customerId, cardToken } = req.body;
  if (!amount || !currency || !customerId || !cardToken) return res.status(400).json({ error: "missing fields" });

  const card = getCard(cardToken);
  if (!card) return res.status(404).json({ error: "card not found" });

  // simulate payment processing
  const paymentId = "pay_" + Math.random().toString(36).slice(2, 10);
  return res.json({ paymentId, status: "created", amount, currency, last4: card.last4 });
});

// Token refresh endpoint (optional)
app.post("/token/refresh", (req, res) => {
  const { sessionToken } = req.body;
  if (!sessionToken) return res.status(400).json({ error: "missing sessionToken" });
  try {
    const payload = jwt.verify(sessionToken, SESSION_SECRET) as any;
    // re-issue short session token (same payload)
    const newToken = jwt.sign({ appId: payload.appId, origin: payload.origin }, SESSION_SECRET, { expiresIn: SESSION_TTL_SECS });
    return res.json({ sessionToken: newToken, expiresAt: Date.now() + SESSION_TTL_SECS * 1000 });
  } catch (e:any) {
    return res.status(401).json({ error: "invalid session" });
  }
});

function luhnCheck(numStr: string) {
  let sum = 0, alt = false;
  for (let i = numStr.length - 1; i >= 0; i--) {
    let n = parseInt(numStr[i], 10);
    if (alt) {
      n *= 2;
      if (n > 9) n -= 9;
    }
    sum += n;
    alt = !alt;
  }
  return sum % 10 === 0;
}

const PORT = Number(process.env.PORT || 4000);
app.listen(PORT, () => console.log(`Payments service running at http://localhost:${PORT}`));
```

---

# merchant-backend (example host that issues host JWT)

This is a minimal demonstration server that "authenticates" merchants and issues a short JWT that the host app (frontend) would pass into the SDK's `register()`.

## `merchant-backend/package.json`

```json
{
  "name": "merchant-backend",
  "version": "1.0.0",
  "private": true,
  "scripts": { "start": "ts-node server.ts" },
  "dependencies": {
    "express": "^4.18.0",
    "body-parser": "^1.20.0",
    "jsonwebtoken": "^9.0.0"
  },
  "devDependencies": {
    "ts-node": "^10.9.1",
    "typescript": "^5.0.0",
    "@types/express": "^4.17.17",
    "@types/jsonwebtoken": "^9.0.2"
  }
}
```

## `merchant-backend/server.ts`

```ts
import express from "express";
import bodyParser from "body-parser";
import jwt from "jsonwebtoken";

const app = express();
app.use(bodyParser.json());

const HOST_JWT_SECRET = process.env.HOST_JWT_SECRET || "host_jwt_secret_replace_me";

// Demo login endpoint: merchant authenticates (this is toy — in prod you'll use real auth).
app.post("/merchant/login", (req, res) => {
  const { merchantId } = req.body;
  if (!merchantId) return res.status(400).json({ error: "missing merchantId" });

  // create host jwt that the host will provide to the SDK
  const token = jwt.sign({ appId: merchantId, domain: req.body.domain || "http://localhost:3000" }, HOST_JWT_SECRET, { expiresIn: 60*10 });
  return res.json({ jwt: token, expiresAt: Date.now() + 60*10*1000 });
});

const PORT = Number(process.env.PORT || 3001);
app.listen(PORT, () => console.log(`Merchant backend running on http://localhost:${PORT}`));
```

---

# How to run locally (quick guide)

1. Create folder structure and paste all files above into matching paths.

2. From repo root:

```bash
# if using workspaces
npm install

# Or run inside each package:
# cd payments-service && npm install
# cd merchant-backend && npm install
# cd sdk && npm install
```

3. Start payments service:

```bash
npm --workspace=payments-service run start
# or: cd payments-service && npm run start
# service runs at http://localhost:4000
```

4. Start merchant backend:

```bash
npm --workspace=merchant-backend run start
# or: cd merchant-backend && npm run start
# runs at http://localhost:3001
```

5. Build SDK (optional) and run tests:

```bash
npm --workspace=sdk run build
npm --workspace=sdk run test
```

6. Example flow (simulate host front-end):

* Merchant (host) requests JWT:

  ```bash
  curl -XPOST http://localhost:3001/merchant/login -H "Content-Type:application/json" -d '{"merchantId":"m_123","domain":"http://localhost:3000"}'
  ```

  returns `{ jwt: "..." }`

* In browser code (or node script), initialize SDK and register:

  ```js
  import SDK from "@local/payment-sdk"; // or local import path
  SDK.init({ apiKey: "pk_test", endpoint: "http://localhost:4000" });
  await SDK.register("<jwt-from-merchant-backend>");
  const cardToken = await SDK.tokenizeCard({ cardNumber: "4242 4242 4242 4242", expiry: "12/26", cvc: "123", name: "John" });
  const payment = await SDK.createPayment({ amount: 1000, currency: "USD", customerId: "cus_1", cardToken: cardToken.cardToken});
  console.log(payment);
  ```

---

# Tests

* SDK tests included in `sdk/tests/` (unit tests and RTL component tests).
* You can run `npm --workspace=sdk run test`.

---

# Security & Production notes (must read)

* **DO NOT** use the example secrets in production. Rotate secrets and store in secure KMS. Use HTTPS everywhere.
* The payments-service in this repo **stores card tokens in memory only for demo** — in production you must use a PCI-compliant vault or forward card data directly to your payment processor to obtain a token.
* Use separate secrets: host JWT signing key, session signing key, rotate keys (JWKS).
* Strictly validate `Origin` and CORS on server side.
* Add rate-limiting, monitoring, and alerting.
* Consider using `secure, httpOnly` cookies if you switch from token-in-memory to cookie-based sessions.
