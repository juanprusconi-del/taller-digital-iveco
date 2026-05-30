# 🏗️ ARQUITECTURA TÉCNICA

---

## 📐 DIAGRAMA ALTO NIVEL

```
┌─────────────────────────────────────────────────────────┐
│   Admin Dashboard | Cliente PWA | App Técnicos          │
│   (React + TS)    (React)      (React Native)           │
└──────────────┬────────────┬──────────────┬──────────────┘
               │            │              │
      ┌────────▼────────┬───▼────────┬─────▼──────┐
      │  REST API       │ WebSocket  │ WhatsApp   │
      │  (CRUD)         │ (Real-time)│ (Meta API) │
      └────────┬────────┴───┬────────┴─────┬──────┘
               │            │              │
      ┌────────▼──────────────────────────▼──┐
      │   Node.js + Express                   │
      │   (Lógica de negocios)                │
      └────────┬──────────────────────────┬──┘
               │                          │
      ┌────────▼──────────┬──────────────▼──┐
      │ PostgreSQL        │ Redis            │
      │ (Datos)           │ (Cache/Sessions) │
      └───────────────────┴──────────────────┘
```

---

## 🖥️ STACK DETALLADO

### **Backend**
```
Node.js 20 LTS
├─ Express.js (servidor web)
├─ TypeScript (tipado fuerte)
├─ PostgreSQL (Sequelize/TypeORM)
├─ Redis (cache + sessions)
├─ JWT + 2FA (autenticación)
├─ Socket.io (WebSocket)
├─ Bull Queue (jobs)
├─ Helmet (seguridad)
└─ Winston (logging)
```

### **Frontend - Admin**
```
React 18 + TypeScript
├─ Vite (bundler rápido)
├─ React Router v6 (routing)
├─ Zustand (estado global)
├─ React Query/SWR (data fetching)
├─ Material-UI / Tailwind + shadcn/ui
├─ Recharts (gráficos)
├─ React Hook Form (formularios)
└─ Jest + Cypress (testing)
```

### **Frontend - Cliente**
```
React PWA
├─ Service Workers (offline)
├─ Push notifications
├─ QR scanning
└─ Responsive design
```

### **DevOps**
```
Docker + Docker Compose (desarrollo)
Kubernetes (producción)
GitHub Actions (CI/CD)
AWS (cloud)
├─ RDS (PostgreSQL)
├─ ElastiCache (Redis)
├─ ECS (containers)
├─ S3 (storage)
└─ CloudFront (CDN)
```

---

## 📦 ESTRUCTURA DE CARPETAS

```
backend/
├─ src/
│  ├─ config/          # Configuración
│  ├─ controllers/      # API controllers
│  ├─ models/           # BD models
│  ├─ services/         # Business logic
│  ├─ routes/           # API routes
│  ├─ middleware/       # Auth, validation
│  ├─ utils/            # Helpers
│  ├─ jobs/             # Scheduled jobs
│  └─ app.ts
├─ migrations/          # DB migrations
├─ tests/
└─ package.json

frontend-admin/
├─ src/
│  ├─ pages/            # Componentes página
│  ├─ components/       # Reutilizables
│  ├─ hooks/            # Custom hooks
│  ├─ services/         # API calls
│  ├─ store/            # Estado global
│  └─ types/            # TypeScript types
├─ public/
└─ package.json

frontend-client/
├─ src/
├─ public/
├─ service-worker.js    # PWA offline
└─ manifest.json        # PWA config
```

---

## 🔐 SEGURIDAD

- HTTPS/TLS 1.3
- JWT + 2FA (TOTP)
- CSRF protection
- SQL injection prevention
- XSS protection
- Rate limiting (Redis)
- Encriptación en reposo (AWS KMS)
- Logs de auditoría
- Backups automáticos diarios

---

## 📈 PERFORMANCE TARGETS

| Métrica | Target | Herramienta |
|---------|--------|-------------|
| API response | <200ms p95 | DataDog |
| Page load | <2s | Lighthouse |
| Uptime | 99.9% | Statuspage |
| Error rate | <0.5% | Sentry |
| WebSocket latency | <100ms | Metrics |

---

## 🚀 DEPLOYMENT

```
Development (local)
    ↓
Staging (réplica de prod)
    ↓
Production (multi-region)
    ├─ Blue-green deployment
    ├─ Auto-rollback
    └─ Health checks
```

---

**Última Actualización**: 2026-05-30