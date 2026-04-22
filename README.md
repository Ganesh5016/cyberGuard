# ⬡ CyberGuard AI v2 — Intelligent Network Intrusion Detection System

Real-time IDS powered by CNN-LSTM deep learning + live system telemetry (psutil).

## ✨ New in v2
- **Real system metrics** — CPU, RAM, Disk, Network I/O via psutil
- **Live System Analysis** — maps real OS metrics to KDD features for inference
- **System Monitor page** — live gauges, per-core CPU, process tree, network connections
- **Rule-based anomaly layer** — threshold alerts on top of ML predictions
- **Hourly heatmap** — visual threat density by hour of day
- **Threat score ring** — composite severity indicator
- **Sparklines** — mini trend charts in sidebar
- **5-page dashboard** — Dashboard / Sys Monitor / Detection / Logs / Alerts

## 📁 Structure

```
cyberguard_v2/
├── backend/
│   ├── app.py                # Flask API (JWT, MongoDB, IDS endpoints)
│   ├── system_metrics.py     # Real psutil collector (CPU/RAM/Net/Disk/Procs)
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   └── index.html            # Standalone React SPA (no build step)
├── model/                    # Place .h5 + scaler.pkl here
├── data/                     # Place NSL-KDD dataset here
├── scripts/
│   ├── run_backend.sh
│   └── run_frontend.sh
├── render.yaml               # Render.com deployment
├── vercel.json               # Vercel deployment
└── README.md
```

## 🚀 Quick Start

```bash
# 1. Backend
cd backend
pip install -r requirements.txt
cp .env.example .env          # edit as needed
python app.py                 # starts on :5000

# 2. Frontend
# Just open frontend/index.html in your browser!
# Or serve it:
npx serve frontend -p 3000
```

**Login:** `admin` / `admin123`

## 🔌 Real System Metrics API

```
GET  /api/system/snapshot   → full psutil snapshot (CPU/RAM/Disk/Net/Procs/Conns)
POST /api/system/analyze    → run IDS on current live system state
```

The `system/analyze` endpoint:
1. Calls psutil to get live metrics
2. Maps them to a 41-dim KDD feature vector
3. Runs CNN-LSTM inference
4. Applies threshold-based rule alerts
5. Returns attack classification + SHAP values

## 🧠 Feature Extraction from Real System

| KDD Feature | Real System Source |
|---|---|
| `duration` | CPU utilization / 10 |
| `src_bytes` | `net_io.bytes_sent` / 1MB |
| `dst_bytes` | `net_io.bytes_recv` / 1MB |
| `count` | `active_connections` |
| `srv_count` | `ESTABLISHED` connections |
| `serror_rate` | `net.errin / connections` |
| `hot` | `process_count / 50` |

## 🛡️ Attack Classes

| Class | Color | Examples |
|---|---|---|
| Normal | 🟢 | Legitimate traffic |
| DoS | 🔴 | neptune, smurf, teardrop |
| Probe | 🟠 | ipsweep, nmap, portsweep |
| R2L | 🟡 | ftp_write, guess_passwd |
| U2R | 🟣 | buffer_overflow, rootkit |

## 📡 All API Endpoints

| Method | Path | Description |
|---|---|---|
| POST | /api/auth/login | Login → JWT |
| POST | /api/auth/register | Register user |
| GET | /api/system/snapshot | Live psutil snapshot |
| POST | /api/system/analyze | IDS on real system |
| POST | /api/predict | IDS on manual features |
| POST | /api/predict/csv | Batch CSV analysis |
| POST | /api/simulate | Generate traffic |
| GET | /api/logs | Detection history |
| GET | /api/logs/stats | Aggregated stats |
| GET | /api/health | Health + system status |

## ☁️ Deploy

**Backend → Render:**
1. Push to GitHub
2. New Web Service → Build: `pip install -r backend/requirements.txt`
3. Start: `cd backend && gunicorn app:app`

**Frontend → Vercel:**
```bash
npx vercel --prod
```
Or drag `frontend/` to vercel.com.
