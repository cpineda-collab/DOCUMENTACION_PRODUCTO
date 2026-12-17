---
modulo: Validación de identidad
codigo: AUTH
fuente_confluence: https://appmaas.atlassian.net/wiki/spaces/PMA/pages/278003761
---

# [AUT] Validación de identidad · Control de cambios

## Datos del módulo

| Campo | Valor |
| --- | --- |
| Módulo | Validación de identidad (antes Registro e inicio de sesión) |
| Código | AUTH |
| PRD vigente | [PRD.md](PRD.md) |
| Versión vigente | 3 |
| Área › Dominio › Subdominio | Producto › Autenticación › No aplica |
| Tipo | Autenticación |
| Canales | App (iOS y Android) |
| Mercados activos | Colombia (mercado base). El selector de indicador de país admite otros países. |
| Etiquetas de mercado en Jira | mercado-co |
| Prestadores | Keycloak, Google, Apple, Smart Data (SMS), Meta (WhatsApp), AWS (correo) |
| Dependencias | \[CTA\] Deshabilitación de cuenta, \[CTA\] Legal, \[CTA\] Mi perfil, \[AUT\] Segundo método de autenticación, \[EXP\] Permisos de geolocalización, \[EXP\] Notificaciones y comunicaciones, \[EXP\] Home |
| Responsable | Equipo de Producto — Maas |
| Estado de migración | Migrado |

## Enlaces

| Recurso | Enlace |
| --- | --- |
| Épica PR | MAAS2-60 |
| Épica TI | \[Por completar\] |
| Flujos en Figma | [Diagrama de flujo](https://www.figma.com/board/icYqKm9HYTR7J85LZi69Qm/Diagramas-de-flujo-redise%C3%B1o?node-id=171-1405) |
| Pantallas en Figma | [Pantallas](https://www.figma.com/design/2EJXs8Tq5nAga11PiXNv0C/Maas---App-Screens?node-id=1-5) |
| PRD original (v1.9) | [03\_PRD-Auth-v1.9](https://appmaas.atlassian.net/wiki/spaces/PMA/pages/155287553/03_PRD-Auth-v1.9) |
| PRD 2.0 (formato anterior) | [03\_PRD-Auth-v2.0](https://appmaas.atlassian.net/wiki/spaces/PMA/pages/254967810/03_PRD-Auth-v2.0) |
| Documentación de TI | \[Por completar\] |

## Historial

| Fecha | Versión | Tipo de cambio | Descripción | Reglas afectadas | Origen | Versión anterior | Aprobó |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Junio 2026 | 1.9 | Creación | Versión original del PRD de Registro e inicio de sesión. | RN-AUTH-000 a 051 | Producto | — | — |
| Octubre 2026 | 2.0 | Alineación con historias | Alineación con las historias de la épica MAAS2-60 a partir del reporte de discrepancias: bloqueo de la cuenta por 24 horas, para todos los métodos, al tercer OTP fallido en total (se retiran el bloqueo por canal y el canal complementario); reconocimiento de leads del portal web fuera de alcance; creación simplificada del lead; pantalla personalizada con token expirado; registro de cada aceptación de T&C; Google con correo existente; escenarios de reactivación de cuenta deshabilitada; pantalla de estado del servicio ante caída total; proveedores y tarifas definidos. | RN-AUTH-000, 004, 005, 010-B, 011 a 018, 022, 023, 032, 035, 038, 042 a 044, 046, 048 a 051; RN-AUTH-019 a 021 y 028 a 031 retiradas | Revisión PRD vs. historias (MAAS2-60) | [03\_PRD-Auth-v1.9](https://appmaas.atlassian.net/wiki/spaces/PMA/pages/155287553/03_PRD-Auth-v1.9) | PO |
| 20/11/2026 | 3 | Migración a la arquitectura | Migración de forma y ubicación a la plantilla vigente como módulo \[AUT\] Validación de identidad, con código AUTH y sin renumerar las reglas. Se ajustan las referencias a módulos que hoy existen (Recuperación de cuenta, Carrusel de bienvenida, Segundo método de autenticación, Mi perfil y Deshabilitación de cuenta). Se retiran del documento O-04, KPI-11, KPI-17, KPI-18, R-MIG-02, R-SEC-05, R-LEG-03, CU-05, CU-06, CU-09B, CU-10 y el Paso 3 del subflujo, sin reasignar sus identificadores. Se retiran los riesgos resueltos R-SEC-04 y R-LEG-02 y la tabla de pendientes resueltos (P-05, 07, 09, 12 a 15, 17 y 18), cuyo resultado ya está en las reglas. Se agrega el pendiente P-22 (frames de Figma). Sin cambios en las reglas. | Ninguna (RN-AUTH-014, 015 y 035 con referencia de otros módulos) | Refactor de documentación (PC-727) | [03\_PRD-Auth-v2.0](https://appmaas.atlassian.net/wiki/spaces/PMA/pages/254967810/03_PRD-Auth-v2.0) | Cesar Pineda (PO) |
