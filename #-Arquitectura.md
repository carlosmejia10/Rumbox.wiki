## Visión General
- **Mobile App (Expo RN)** → consume API
- **API (NestJS)** → auth, reservas, aforo, promos, ratings
- **Ingest** → procesa fuentes de aforo (QR, sensores, WiFi)
- **DB** → Postgres (datos persistentes) + Redis (cache/colas)
- **Auth** → Firebase Auth
- **Pagos** → Integración local (Nequi, PSE, tarjetas)
- **Observabilidad** → OpenTelemetry + logs estructurados

## Módulos API
- Auth
- Venues
- Capacity (aforo)
- Reservations
- Promotions
- Ratings