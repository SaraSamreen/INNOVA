# Local setup

[Back to README](../README.md)

This guide maps the application services, development configuration, and launch commands. Instructions are based on source inspection; runtime verification is a separate step.

## Services and ports

| Component | Entry point | Current default | Proposed combined setup |
| --- | --- | --- | --- |
| React client | Root `npm start` | 3000 | 3000 |
| Express and Socket.IO | `server/server.js` | 5000 | 5000 |
| Market analysis | `backend/app.py` | 5000 | 5001 |
| Optional Python avatar/image prototype | `backend/avatar_server.py` | 5002 | 5002 |

The proposed market port requires changing the URL in `src/DesignProduct/MarketSearchAnalyzer.js` from port 5000 to 5001. Other frontend modules hardcode their own URLs; `src/api/config.js` is not a universal configuration switch.

## Prerequisites

- Git, Node.js and npm. The repository does not pin a Node version; check the lockfile dependencies' engine requirements before selecting and recording a supported runtime.
- Python: use an isolated environment. The broad requirements file contains older native/ML packages; no supported Python version has yet been verified.
- FFmpeg on PATH for video export, with H.264/AAC encoding and the filters used in `server/routes/video.js`.
- MongoDB for Express application data.
- Firebase configuration for the client and Google sign-in; Firebase Admin credentials for server token verification.
- Provider credentials as listed below. External generation can consume paid credits.

## Platform configuration

1. In `server/server.js`, the import `./routes/avatarVideoRoutes` must match the actual file `./routes/avatarVideoroutes.js`.
2. In `server/routes/chat.js`, the import `../models/Message` must match `../models/message.js`.
3. Do not use root `npm run backend`: it invokes `uvicorn product:app`, but the reviewed backend directory has no `product.py`.
4. For combined operation, run Flask on 5001 and update the market-analysis client URL as described above.
5. Review Supabase integration before enabling drafts. The client reads `REACT_APP_SERVICE_ROLE_KEY`. Never supply a service-role secret to a React build. Move privileged operations to an authenticated backend or implement a verified user-authentication/RLS design with a public client key. Merely renaming the variable does not enforce access control.

Apply these configuration adjustments to your checkout before launching the combined services.

## Install

From a fresh clone:

```bash
git clone https://github.com/SaraSamreen/INNOVA.git
cd INNOVA
npm ci
cd server
npm ci
cd ..
```

Record your Node/npm versions when setting up the development environment.

For the market service only, use a smaller environment matching its direct imports:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
python -m pip install Flask==3.0.3 Flask-Cors==4.0.1 pytrends==4.9.2
cd ..
```

On Windows, activate with `.venv\Scripts\Activate.ps1`. This minimal dependency set is source-derived, not a tested lockfile. The optional avatar/image service needs the broader `backend/requirements.txt`, cloud credentials, and a separate compatibility check.

## Configuration

Copy the examples, then fill in your own development credentials:

```bash
cp docs/config/frontend.env.example .env
cp docs/config/server.config.env.example server/config.env
```

Start Express from the `server` directory: its dotenv path is relative to the working directory. React embeds `REACT_APP_*` values in browser assets; use only public client configuration there.

| Feature | Configuration / external dependency |
| --- | --- |
| Application records and login | `ATLAS_URI` (or `MONGODB_URI`), strong `JWT_SECRET` |
| Google sign-in | Frontend Firebase config; server Firebase Admin credentials |
| Script generation | Server `OPENAI_API_KEY` |
| Avatar video | Server `HEYGEN_API_KEY`, provider access and credits |
| Image background integration | Server `CLIPDROP_API_KEY` where enabled |
| Hashtag suggestions | Server `GEMINI_API_KEY` |
| Premium template payments | Stripe test credentials only while evaluating |
| Password reset | `EMAIL_USER`, `EMAIL_PASS`, `FRONTEND_URL` |
| Instagram | `INSTAGRAM_ACCESS_TOKEN`, `INSTAGRAM_BUSINESS_ACCOUNT_ID`, externally reachable `SERVER_URL` for image retrieval |
| Supabase drafts | `drafts` table and storage bucket; schema and ownership policies still need documentation and verification |

Stripe and OpenAI clients are constructed during module loading. Treat their configuration as startup dependencies until initialization is made optional. A health response does not prove that these integrations work.

## Start in separate terminals

After the startup corrections and configuration:

```bash
# Terminal 1, repository root
npm start
```

```bash
# Terminal 2, repository root
cd server
npm start
```

```bash
# Terminal 3, repository root; virtual environment active
cd backend
python -m flask --app app run --host 127.0.0.1 --port 5001
```

The Flask CLI overrides the port in the direct-execution block. For a standalone market-service check without changing client code, use port 5000 with Express stopped.

The optional `avatar_server.py` is a separate D-ID/Vertex AI prototype, not the Express HeyGen implementation. It requires `backend/.env` with `ATLAS_URI`, `JWT_SECRET`, `GCP_PROJECT_ID`, optional `GCP_REGION`, `D_ID_API_KEY`, and valid Google cloud authentication. Its avatar filenames and cloud model API need verification before use.

## Smoke checks

```bash
curl --fail http://localhost:5000/api/health
curl --fail http://localhost:5001/api/health
curl --fail -X POST http://localhost:5001/api/analyze \
  -H 'Content-Type: application/json' \
  -d '{"query":"market analysis for running shoes"}'
```

Expect an Express `status: ok` response and a Flask `status: healthy` response. Inspect the analysis response for actual trends data; a successful HTTP response can still contain fallback or missing data.

Then follow [evaluation](EVALUATION.md) for browser and output checks. Do not use real payments or publish Instagram posts during a setup smoke test.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Module not found on Linux | Both case-sensitive imports above |
| Address already in use | Express/Flask port collision |
| MongoDB connection retries | URI, database access, network permissions |
| Firebase initialization warning | Matching project configuration and valid Admin private-key newline formatting |
| FFmpeg not found / export fails | PATH, codecs, filters, input media and writable output directories |
| Trends response has no data | Upstream throttling, query, network access; do not substitute invented results |
| Instagram cannot retrieve image | Localhost is not externally reachable; review server URL and image access |

