---
name: preprod-security-audit
description: >
  Audita exhaustivamente la seguridad, detección, auditoría y continuidad de negocio (4 pilares) de cualquier repositorio antes de salir a producción, en modo solo lectura y con evidencia archivo:línea.
  Trigger: When auditing a repository before production, running a pre-production security review, checking production readiness, or the user asks for auditoría pre-producción, preprod security audit, 4 pilares, or go-live security review.
license: MIT
tags: [security, audit, preprod, resilience, compliance]
metadata:
  author: javi-ai
  version: "1.0"
  tags: [security, audit, preprod, resilience, compliance]
  category: analysis
allowed-tools: Read, Bash, Glob, Grep
---

# Auditoría de Seguridad y Resiliencia Pre-Producción

Realiza una auditoría **estrictamente de solo lectura** (sin modificar código ni hacer commits) sobre cualquier repositorio de software antes de salir a producción, estructurada en 4 pilares: **Prevención**, **Detección y Respuesta**, **Gestión de Crisis y Auditoría**, y **Continuidad de Negocio**.

## Purpose

Determinar, con evidencia verificable, si un repositorio está listo para producción. El resultado es un informe con veredicto (`LISTO`, `LISTO CON CONDICIONES` o `NO LISTO`), bloqueantes críticos y un plan de endurecimiento. Cada hallazgo cita `ruta/archivo:línea` u otra evidencia concreta del repositorio.

---

## When to Activate

- El usuario pide auditar un repositorio antes de salir a producción
- Revisión de production readiness, go-live, o checklist pre-deploy
- Pedidos como "auditoría pre-producción", "preprod security audit", "4 pilares", o "¿está listo para producción?"
- Antes de habilitar usuarios o clientes reales sobre un sistema nuevo o un cambio mayor

**Do NOT activate when:**
- El usuario pide implementar fixes, parches o commits (esta skill es solo lectura)
- El usuario pide un pentest ofensivo, exploits o payloads
- El alcance es solo review de un PR o un diff puntual (usar `pr-review` o `adversarial-review`)
- El usuario pide el harness multi-fase de hunting de vulnerabilidades (`security-audit`)

---

## Critical Rules

1. **Solo lectura:** no modificar código, no crear commits, no alterar configuración del repositorio auditado.
2. **Actualizar el código primero:** registrar rama y hash del commit auditado antes de leer el resto.
3. **Evidencia exacta:** cada hallazgo cita `ruta/archivo:línea`, endpoint, tabla, Dockerfile, workflow de CI o dependencia.
4. **Brecha verificada:** si un control no existe, reportarlo como ausente. No asumir cobertura externa sin evidencia en el repo.
5. **Sin material ofensivo:** describir el riesgo técnico y la remediación concreta. No generar exploits ni payloads.
6. **Prioridad por impacto real:** `CRÍTICO (bloquea producción)`, `ALTO (corregir en semana 1)`, `MEDIO` y `BAJO`.

---

## Paso 0 — Preparación y alcance

1. **Actualizar el código primero:** antes de leer nada, traer la última versión de la rama objetivo (`git fetch` / checkout limpio o lectura directa del commit más reciente del remoto) y registrar el nombre de la rama y el hash del commit auditado.
2. **Detectar el stack real:** inspeccionar la estructura del repositorio para identificar lenguajes, frameworks backend/frontend/móvil, bases de datos, almacenamiento de archivos, gateways/servicios auxiliares, contenedores/IaC y pipelines de CI/CD.
3. **Reglas de evidencia:**
   - Cada hallazgo debe citar evidencia exacta (`ruta/archivo:línea`, endpoint, tabla, Dockerfile, workflow de CI o dependencia).
   - Si un control no existe, reportarlo explícitamente como brecha verificada (nunca asumir que está cubierto afuera salvo evidencia en el repo).
   - Priorizar por impacto real en producción: `CRÍTICO (bloquea producción)`, `ALTO (corregir en semana 1)`, `MEDIO` y `BAJO`.
   - No generar exploits ni payloads ofensivos: describir el riesgo técnico y la remediación concreta.

---

## Pilar 1 — Prevención (Exposición, Identidad y Cadena de Suministro)

1. **Superficie expuesta y red:**
   - Inventariar rutas HTTP/GraphQL/WebSocket/gRPC, reverse proxies, puertos expuestos en Docker Compose/Kubernetes/IaC y servicios internos.
   - Revisar CORS, headers de seguridad (CSP, HSTS, X-Frame-Options, X-Content-Type-Options), TLS/mTLS, límites de tamaño de payload y rate limiting (especialmente en login, registro, recuperación de contraseña y endpoints costosos).
   - Si hay carga/gestión de archivos o documentos: validar tipo MIME/magic bytes, límites de tamaño, sanitización de nombres, prevención de path traversal, descarga segura sin IDOR y aislamiento por usuario/tenant.
2. **Identidad, autorización y aislamiento:**
   - Auditar flujo de auth (JWT/sesiones, expiración, refresh, revocación, rotación, almacenamiento seguro en cliente, protección CSRF/XSS).
   - Si el sistema es multi-tenant o tiene roles: verificar en handlers, servicios y queries que `tenant_id` / `user_id` siempre provenga del contexto autenticado (nunca confiar en parámetros del cliente) y revisar controles de acceso (RBAC/ABAC/RLS) contra IDOR y escalación de privilegios.
   - Auditar **identidades no humanas**: cuentas de servicio, API keys, credenciales de dispositivos/edge/workers, tokens de terceros y secretos en `.env`, Dockerfiles, builds de frontend o pipelines de CI.
   - Verificar principio de mínimo privilegio en usuarios de base de datos, contenedores (evitar `root`), permisos de archivos y tokens de CI/CD.
3. **Dependencias, terceros y automatización de parches:**
   - Revisar manifiestos de dependencias presentes (`go.mod`, `Cargo.toml`, `package.json`, `pyproject.toml`/`requirements.txt`, `pom.xml`/`build.gradle`, imágenes base Docker): versiones obsoletas, pines faltantes y CVEs conocidos. Si hay scanners locales disponibles (`govulncheck`, `cargo audit`, `npm audit`, `pip-audit`, `trivy`, `gitleaks`, `semgrep`), ejecutarlos en modo lectura.
   - Revisar el CI/CD: qué checks de seguridad existen o faltan (secret scanning, SAST, SCA, escaneo de imágenes/Dockerfiles) y si las imágenes base están pineadas.
   - Inventariar integraciones de terceros y evaluar el impacto si se filtra una credencial o cae el proveedor.

---

## Pilar 2 — Detección, Respuesta y Contención (Asumir Compromiso)

1. **Logs de seguridad:**
   - Verificar logs estructurados (JSON) con `timestamp`, actor/identidad, tenant (si aplica), IP, acción y resultado para eventos críticos (logins fallidos, cambios de permisos/roles, exportaciones o descargas masivas, cambios de configuración sensible, errores de auth en servicios/edge).
   - Confirmar que los logs **no filtren secretos** (passwords, tokens, headers `Authorization`, datos sensibles).
2. **Alertas y palancas de contención:**
   - Verificar qué alertas existen ante anomalías (picos de 401/403, creación de admins, errores 5xx sostenidos, tráfico inusual).
   - Comprobar si existen palancas rápidas de contención implementadas (o marcar su ausencia): revocación inmediata de sesiones/tokens, bloqueo de usuarios/tenants/API keys, revocación de dispositivos/nodos comprometidos sin afectar al resto y rotación de secretos sin caída prolongada.

---

## Pilar 3 — Gestión de Crisis, Auditoría y Cumplimiento

1. **Audit trail:** verificar si las operaciones sensibles de negocio (borrados, cambios de permisos, cambios de parámetros críticos, exportaciones) dejan registro inmutable de quién, cuándo y qué cambió.
2. **Privacidad y retención:** identificar datos personales o confidenciales, cifrado en tránsito y reposo, y políticas de retención/borrado.
3. **Playbooks operativos:** señalar documentación mínima ausente antes de salir a producción (fuga de credenciales, compromiso de cuenta/nodo, caída de base de datos, notificación a usuarios/clientes).

---

## Pilar 4 — Continuidad de Negocio y Resiliencia Operativa

1. **Backups y restauración:** revisar scripts, cronjobs o configuraciones de backup de bases de datos y archivos. Verificar cifrado, almacenamiento fuera del mismo host/disco, retención y **si existe un procedimiento probado de restore**.
2. **RTO y RPO:** estimar RTO/RPO reales que soporta la arquitectura actual y señalar cuellos de botella (migraciones manuales, infra no versionada, ausencia de healthchecks o restart policies).
3. **Resiliencia y degradación elegante:** revisar qué ocurre ante pérdida de conectividad (en clientes, workers o edge: buffering, backoff, integridad al reconectar) o caída de servicios secundarios (ML, almacenamiento, APIs externas) respecto de la operación crítica del sistema.

---

## Decision Tree

| Condición | Acción |
|-----------|--------|
| Hay al menos un hallazgo `CRÍTICO` | Veredicto `NO LISTO` |
| No hay críticos, pero hay `ALTO` que condicionan el go-live | Veredicto `LISTO CON CONDICIONES` |
| No hay críticos ni altos bloqueantes | Veredicto `LISTO` |
| Un control no aparece en el repo | Reportar brecha verificada; no asumir cobertura externa |
| Un scanner local no está instalado | Seguir con revisión manual de manifiestos y CI; anotar la herramienta ausente |

---

## Formato obligatorio del informe

1. **Resumen ejecutivo (máx. 10 líneas):** rama y commit auditado, veredicto (`LISTO`, `LISTO CON CONDICIONES` o `NO LISTO`) y los 5 riesgos principales.
2. **Bloqueantes de producción (CRÍTICO):** tabla con `ID | Pilar | Componente (archivo:línea) | Riesgo concreto | Remediación exacta | Esfuerzo estimado`.
3. **Plan de endurecimiento post-lanzamiento (ALTO / MEDIO / BAJO):** agrupado por los 4 pilares.
4. **Automatizaciones recomendadas para CI/CD:** checks concretos (secret scanning, SAST, SCA, Docker/IaC scan) adaptados al stack detectado.
5. **Checklist pre-deploy (máx. 15 ítems):** puntos binarios sí/no para verificar antes de habilitar usuarios o clientes en producción.

---

## Commands

```bash
git fetch origin                          # traer la última versión del remoto
git rev-parse --abbrev-ref HEAD           # registrar la rama auditada
git rev-parse HEAD                        # registrar el hash del commit auditado
git status --short                        # confirmar árbol de trabajo (solo lectura)

# Stack y superficie (ajustar al repo)
ls -la
rg --files -g 'Dockerfile*' -g 'docker-compose*.yml' -g '*.tf' -g '.github/workflows/*' -g '.gitlab-ci.yml'

# Scanners locales en modo lectura, solo si ya están instalados
govulncheck ./...
cargo audit
npm audit --omit=dev
pip-audit
trivy fs --scanners vuln,secret,misconfig .
gitleaks detect --no-git --source .
semgrep --config auto --quiet
```

No instalar scanners ni modificar el repositorio para completar la auditoría. Si una herramienta no está disponible, continuar con revisión manual y dejar constancia.

---

## Anti-Patterns

- Modificar código, configs o pipelines durante la auditoría
- Reportar un control como cubierto sin evidencia en el repositorio
- Omitir `archivo:línea` u otra cita concreta
- Incluir exploits, payloads o pasos ofensivos
- Emitir `LISTO` cuando existe un hallazgo `CRÍTICO`
- Asumir backups, restore, alertas o audit trail porque "suelen existir" en producción
