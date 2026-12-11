# Auditoría de Seguridad Pre-Producción — `acme-saas-app`

> **Nota:** Este documento es un reporte de ejemplo generado sobre una aplicación 100% ficticia (`acme-saas-app`) para ilustrar el formato de salida de `/security-audit`.

## 1. Resumen Ejecutivo y Veredicto Go-Live

- **Veredicto:** `[🔴 BLOQUEADO - NO DESPLEGAR]`
- **Resumen de hallazgos:** `2 Críticos | 2 Altos | 1 Medio`
- **Fecha:** 2026-03-15

Se detectaron vulnerabilidades críticas de control de acceso (IDOR) y manipulación de campos (Mass Assignment) en endpoints autenticados de la API que permiten a cualquier usuario escalar privilegios y leer facturas de otras organizaciones. El despliegue a producción queda bloqueado hasta remediar los hallazgos `C-1` y `C-2`.

---

## 2. Alcance y Limitaciones

- **Auditado:** Repositorio monolítico `acme-saas-app` (Next.js App Router, API Routes en Node.js, Prisma + PostgreSQL, integración con Stripe y API de LLM).
- **Fuera de alcance:** Configuración de infraestructura en cloud (WAF, DNS, políticas IAM) y reglas de red del clúster de base de datos, no versionadas en este repositorio.

---

## 3. Hallazgos por Severidad

### CRÍTICO

#### `C-1` — IDOR en consulta de facturas por ID
- **Ubicación:** `src/app/api/invoices/[id]/route.ts:24`
- **Vector de ataque:** Un usuario autenticado puede iterar o sustituir el parámetro `id` para descargar facturas de otros tenants porque la consulta solo filtra por `id` sin validar `organizationId` contra la sesión activa.
- **Solución concreta:** Reemplazar `prisma.invoice.findUnique({ where: { id } })` por `prisma.invoice.findFirst({ where: { id, organizationId: session.orgId } })` y devolver `404` cuando no exista coincidencia.

#### `C-2` — Mass Assignment en actualización de perfil de usuario
- **Ubicación:** `src/app/api/users/me/route.ts:41`
- **Vector de ataque:** El endpoint pasa `req.json()` directamente a `prisma.user.update({ data: body })`, permitiendo que un atacante envíe `{"role": "ADMIN", "plan": "ENTERPRISE"}` y obtenga privilegios administrativos sin pagar.
- **Solución concreta:** Validar el payload con un esquema estricto (e.g., Zod) y construir un objeto explícito con solo los campos permitidos (`displayName`, `avatarUrl`) antes de invocar `prisma.user.update`.

---

### ALTO

#### `A-1` — Endpoint de generación con IA sin rate limiting ni cuota por usuario
- **Ubicación:** `src/app/api/ai/summarize/route.ts:15`
- **Vector de ataque:** Cualquier cuenta gratuita puede disparar miles de solicitudes concurrentes con payloads grandes hacia la API del proveedor LLM, generando denegación de servicio económica (Denial of Wallet).
- **Solución concreta:** Aplicar rate limiting por usuario/IP (e.g., 10 req/min), validar una longitud máxima de entrada (`max(8000)` caracteres) y verificar la cuota mensual en base de datos antes de invocar el modelo.

#### `A-2` — Exposición de stack traces internos en respuestas de error
- **Ubicación:** `src/lib/http/errorHandler.ts:19`
- **Vector de ataque:** El bloque `catch` devuelve `error.stack` y el mensaje crudo de Prisma en la respuesta HTTP `500`, revelando estructura de tablas, rutas internas del servidor y versiones de librerías.
- **Solución concreta:** Registrar el error completo únicamente en el logger estructurado del servidor (sanitizando tokens/PII) y retornar al cliente un JSON genérico `{ error: "Internal server error", requestId }`.

---

### MEDIO

#### `M-1` — Configuración CORS permisiva en rutas públicas de API
- **Ubicación:** `next.config.mjs:32`
- **Vector de ataque:** El encabezado `Access-Control-Allow-Origin: *` aplicado globalmente sobre `/api/*` amplía la superficie de abuso desde orígenes no confiables si algún endpoint expone datos sensibles.
- **Solución concreta:** Restringir `Access-Control-Allow-Origin` a una lista explícita de orígenes permitidos leída desde `process.env.ALLOWED_ORIGINS`.

---

### Estado General de los 7 Vectores

| # | Vector Auditado | Estado | Hallazgos |
| :-: | :--- | :---: | :--- |
| 1 | Secretos y Git | `[OK]` | — |
| 2 | Autenticación y Control de Acceso (IDOR / Rules / RLS) | `[FALLA]` | `C-1` |
| 3 | Manipulación de campos (Mass Assignment) | `[FALLA]` | `C-2` |
| 4 | Validación de Inputs | `[OK]` | — |
| 5 | Protección de Costos y Abuso | `[FALLA]` | `A-1` |
| 6 | Exposición en Producción | `[FALLA]` | `A-2`, `M-1` |
| 7 | Dependencias (`npm audit --omit=dev`) | `[OK]` | 0 High / 0 Critical |

---

## 4. Checklist Manual de Infraestructura (Fuera del código)

- [ ] **Backups automáticos:** Verificar snapshots diarios habilitados y prueba de restauración reciente en PostgreSQL.
- [ ] **Alertas de facturación y topes de IA:** Configurar budget alerts en el proveedor cloud y hard spending caps en la consola del proveedor LLM.
- [ ] **WAF y Rate Limiting perimetral:** Confirmar reglas anti-bot y límites de tasa en el CDN/edge frente a `/api/auth/*` y `/api/ai/*`.
- [ ] **Restricción de API Keys:** Limitar claves de terceros por IP de salida, dominio o scopes mínimos necesarios.
- [ ] **Headers de seguridad HTTP:** Validar `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options: nosniff` y `Referrer-Policy` en producción.
