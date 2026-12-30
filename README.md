# WorkerConnect

WorkerConnect is a responsive service and skilled-work marketplace. The web client is based on the supplied Figma frames, and the API is FastAPI with PostgreSQL.

## Repository structure

- `frontend/` — React 18, TypeScript, Vite web application.
- `frontend/src/tokens/tokens.json` — design token source. `npm run build` generates the CSS variables and Tailwind theme from this file.
- `frontend/src/components/ui/` — shared accessible controls, cards, buttons and bottom sheets.
- `frontend/src/features/` — role, auth, theme and UI state stores plus domain types.
- `frontend/src/screens/` — routed screen components; `frontend/src/motion/presets.ts` contains reusable motion values.
- `frontend/src/mocks/` — fallback service and job data for offline/demo use.
- `frontend/mobile/` — Expo Go client.
- `backend/app/endpoint/v1/` — FastAPI routers grouped by feature; `backend/app/main.py` composes the versioned API.

## Run the web application

From the repository root:

```bash
npm install
npm run dev
```

Open `http://localhost:5173`. To point the web client at a different API, set `VITE_API_URL` (include the `/api` prefix), for example `http://localhost:8000/api`.

## Run the backend

Create `backend/.env` from `backend/.env.example`, configure PostgreSQL, then start the API from the repository root:

```bash
python -m pip install -r backend/requirements.txt
uvicorn app.main:app --reload --app-dir backend
```

The API health endpoint is `http://localhost:8000/api/health`; OpenAPI docs are at `http://localhost:8000/docs`. Docker Compose is also available with `docker compose up --build`.

## Expo Go

See [`frontend/mobile/README.md`](frontend/mobile/README.md). Set the mobile app's API URL to the development computer's LAN address before scanning its Expo QR code.

## Checks

```bash
npm run build
npm run test:e2e
```

Playwright covers responsive layouts at 360, 768 and 1280 pixels, booking sheet access, profile/address editing, manual and GPS-pinned locations, account setup order, development worker login, agency login/sign-out, saved theme/reduced motion, LangGraph support navigation, and a throttled 3G production preview.

The notification center reads the signed-in user's stored booking/account events, refreshes the unread badge every 30 seconds while the app is visible, and supports marking individual or all notifications as read. Agency account management supports soft deactivation/reactivation with an audit reason; self-deactivation and accounts with active bookings are blocked.

GitHub Actions runs the desktop/mobile Playwright suite, including its axe accessibility check, on pushes, pull requests, manual dispatch, and weekly; backend syntax compilation runs alongside it.

## Integrations

- Development OTP codes are logged by the API. Configure a real SMS provider for delivery outside development.
- Development-only email/password test accounts can be enabled by the API configuration; they are disabled in production.
- Set `AI_BASE_URL`, `AI_MODEL` and (where required) `AI_API_KEY` in the backend environment to enable AI search and the LangGraph support workflow at `/api/ai/chat`. The key remains server side; if no model is configured, support uses a safe non-AI help response and local page shortcuts.
- Speech input/output uses browser-provided Web Speech APIs and depends on browser support and microphone permission.
- Customer invoice checkout uses Razorpay in INR when test credentials and a webhook secret are configured on the backend. A verified Razorpay `payment.captured` webhook is required before an invoice is marked paid; browser checkout callbacks alone do not mark payment complete. Agency users can initiate idempotent partial/full refunds, with invoice status updated only after Razorpay confirmation. Keep keys in backend secrets and start with test credentials. Live keys are rejected unless `RAZORPAY_LIVE_PAYMENTS_ENABLED=true`. Automated cancellation-based refund rules and dispute handling are not implemented.
- Workers explicitly start/stop continuous browser geolocation sharing while viewing an active booking; updates use the existing authenticated live-location channel and customers see them over WebSocket. Location sharing requires browser permission and HTTPS outside localhost. OpenStreetMap is the default map (`VITE_MAP_PROVIDER=openstreetmap`). To use Google Maps, set `VITE_MAP_PROVIDER=google` and a domain-restricted `VITE_GOOGLE_MAPS_EMBED_API_KEY`; the key is public in the browser bundle and must be restricted in the provider console. Google directions/ETA opens externally when Google Maps is selected. OSM currently shows the shared marker; it does not calculate an ETA.
- Customers can edit their profile and manage saved service addresses manually or with an explicitly requested GPS pin. The street address remains manually entered or confirmed, and GPS coordinates are not sent to a reverse-geocoding provider. Workers can edit their service area text and optionally save a manual or GPS profile pin; that pin is private and is not included in public worker listings.
- Worker identity documents are private uploads (PDF/JPG/PNG, up to 5 MB). Workers can list and delete their own files; agency users can download or delete them through authenticated routes. The local upload directory is not encrypted by the application. Production deployments must use private, encrypted storage and define a retention/deletion policy appropriate to local law before accepting real identity documents. No OCR vendor is configured.

## Coimbatore sample directory

`backend/app/data/coimbatore_sample_providers.json` is a privacy-filtered import from the supplied 1000-row Coimbatore workbook. The API exposes it through `GET /api/sample-providers` with category, region, availability and text filters. `coimbatore_services.json` contains the 312-row sample service catalogue and 26 service categories. Workbook dummy contact numbers are omitted. Sample addresses, provider names, availability, prices and ratings are illustrative. These records are labeled as sample profiles, are not verified and cannot be booked.

## Remaining integrations and operational work

Routed ETA, outbound notification channels, encrypted document storage and retention enforcement, cancellation/rescheduling/dispute policy, and OCR (optional) remain future work. Agency service management, account deactivation/reactivation with audit logs, worker-document review/deletion, live location display, Razorpay checkout/webhook verification and agency refund management, invoice status/PDF, and automated axe checks are available. GitHub Actions now runs browser/accessibility checks weekly and on code changes.
