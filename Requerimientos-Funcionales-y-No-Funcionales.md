# Requerimientos Funcionales y No Funcionales

### Funcionales
- Gestión de usuarios (RF-001 a RF-003, RF-023–024)
- Exploración (RF-004 a RF-006, RF-025)
- Aforo (RF-007 a RF-009, RF-026)
- Reservas y QR (RF-010 a RF-012, RF-027–029)
- Promociones (RF-013–014, RF-030)
- Ratings (RF-015–017, RF-031)
- Backoffice (RF-018–020, RF-032–033)
- Notificaciones (RF-021–022, RF-034–035)

### No Funcionales
- Rendimiento: APIs <500ms (P95)
- Disponibilidad 99.5% mensual
- Seguridad: OWASP, PCI-DSS
- Privacidad: Habeas Data (COL) y GDPR
- Observabilidad: logs, métricas, trazas
- Accesibilidad: WCAG 2.1 AA
- Offline: validación de QR en modo sin conexión
- Escalabilidad: ≥100 validaciones/min por venue grande