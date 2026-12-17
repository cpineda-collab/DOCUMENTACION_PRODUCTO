---
modulo: Validación de identidad
codigo: AUTH
version: 3
estado: Vigente
mercados: [CO]
etiquetas_jira: [mercado-co]
fuente_confluence: https://appmaas.atlassian.net/wiki/spaces/PMA/pages/279019521
---

# [AUT] Validación de identidad · PRD

| Campo | Valor |
| --- | --- |
| **Módulo** | Validación de identidad (antes Registro e inicio de sesión) |
| **Código** | AUTH |
| **Ubicación** | Producto › Autenticación |
| **Mercados** | Colombia (mercado base). El selector de indicador de país admite otros países. |
| **Etiquetas de mercado en Jira** | `mercado-co` |
| **Versión** | 3 |
| **Fecha de esta versión** | 20/11/2026 |
| **Estado** | Vigente |
| **Responsable** | Equipo de Producto — Maas |
| **Aprobado por** | \[Por completar\] |
| **Ficha de control de cambios** | [CHANGELOG.md](CHANGELOG.md) |
| **Épicas** | PR: MAAS2-60 · TI: \[Por completar\] |
| **Diseño en Figma** | [Pantallas](https://www.figma.com/design/2EJXs8Tq5nAga11PiXNv0C/Maas---App-Screens?node-id=1-5) |

## 1. Definición del servicio

Este módulo es el punto de entrada único al ecosistema de Maas. Al abrir la app, primero valida la integridad del dispositivo: si está rooteado (Android) o en modo desarrollador, bloquea el registro y el inicio de sesión. Si el dispositivo es íntegro, verifica si tiene una sesión previa y personaliza la pantalla de entrada: con un método previo muestra una pantalla personalizada con ese método y la opción de usar otra cuenta; sin sesión previa muestra la pantalla unificada de selección de método. Desde cualquiera de las dos, el usuario se identifica o crea su cuenta con su teléfono, su correo o una cuenta social, sin formularios extensos. Los métodos se adaptan al sistema operativo: en Android, teléfono, correo y Google; en iOS, además, Apple ID. El flujo es el mismo para quien se registra y para quien retoma su sesión, y si el usuario no existe en ningún canal, se crea automáticamente como usuario lead con el método elegido.

> El módulo reduce la fricción de entrada, unifica la experiencia con el nuevo branding de Maas y consolida en un solo flujo el registro y el inicio de sesión de todos los métodos.

## 2. Actores del ecosistema

| Actor | Rol | Responsabilidades clave |
| --- | --- | --- |
| Maas | Propietario del producto | Gestiona la experiencia, almacena los datos de la cuenta y emite el token de sesión para todos los módulos de la app. Es la cara visible ante el usuario. |
| Keycloak | Proveedor de identidad | Reemplaza a AWS Cognito. Gestiona la autenticación con Google y Apple ID mediante flujos OAuth embebidos y el flujo de OTP por correo; entrega a Maas un token de identidad validado. |
| Google | Identity Provider | Provee la autenticación OAuth de las cuentas Google; es visible para el usuario al elegir el método. |
| Apple | Identity Provider | Provee la autenticación con Apple ID mediante Face ID o, si no está configurado o falla, con el código de seguridad del dispositivo. Solo en iOS. |
| Smart Data | Proveedor de mensajería SMS | Entrega los OTP de un solo uso al teléfono del usuario por mensaje de texto. |
| Meta (WhatsApp Business API) | Proveedor de mensajería WhatsApp | Entrega los OTP de un solo uso al teléfono del usuario por WhatsApp. |
| AWS | Proveedor de correo electrónico | Entrega los OTP de un solo uso al correo del usuario. |
| Equipo de Infraestructura Maas | Operador interno | Administra y monitorea la infraestructura de autenticación y gestiona las alertas de intentos fallidos, bloqueos y caídas del servicio. |

El usuario nunca ve Keycloak ni a los proveedores de mensajería. Google y Apple solo son visibles en la pantalla de selección del método. Maas es el único actor con relación directa con el usuario.

## 3. Objetivos del producto

| # | Objetivo | Descripción |
| --- | --- | --- |
| O-01 | Reducir el costo operativo de autenticación | Disminuir 20 % el costo por autenticación al migrar de Cognito a Keycloak. |
| O-02 | Establecer la línea base de métricas del flujo | Instrumentar el funnel de registro completo para tener datos de abandono, distribución de métodos y tiempo de completitud, que hoy no existen. |
| O-03 | Unificar la experiencia de autenticación y registro | Consolidar en un solo flujo, coherente con el nuevo branding, lo que hoy son experiencias separadas de registro y de inicio de sesión, para todos los métodos, incluido el correo. |

## 4. Métricas de éxito (KPIs)

### 4.1 Adopción y uso

| KPI | Descripción | Frecuencia | Herramienta |
| --- | --- | --- | --- |
| KPI-01 | Usuarios lead registrados por día: nuevos usuarios que completan el flujo y quedan como lead. | Semanal | CleverTap / GA4 |
| KPI-02 | Distribución de métodos: % de usuarios que se autentican por teléfono (SMS o WhatsApp), correo, Google y Apple ID. | Semanal | CleverTap / GA4 |
| KPI-03 | Tasa de completitud: % de usuarios que inician el flujo y llegan al Home o a la pantalla de bienvenida. | Semanal | CleverTap / GA4 |
| KPI-04 | Usuarios retornantes: usuarios que inician sesión con una cuenta ya creada. | Semanal | CleverTap / GA4 |
| KPI-05 | Time-to-home: segundos promedio desde que el usuario abre el flujo hasta que llega al Home. | Semanal | CleverTap / GA4 |
| KPI-06 | Conversión de lead a usuario completo: % de leads que completan sus datos en 24 horas, 7 y 30 días. | Semanal | CleverTap / GA4 |
| KPI-07 | Reactivación: usuarios inactivos por más de 30 días que retoman la sesión después del rediseño. | Mensual | CleverTap / GA4 |

### 4.2 Calidad del servicio

| KPI | Descripción | Frecuencia | Herramienta |
| --- | --- | --- | --- |
| KPI-08 | Entrega de OTP por canal: % de OTP entregados con éxito por SMS, WhatsApp y correo. | Semanal | CleverTap / GA4 |
| KPI-09 | Tiempo promedio de completitud: desde la selección del método hasta el Home o la bienvenida. | Semanal | CleverTap / GA4 |
| KPI-10 | Bloqueos por intentos fallidos: cuentas bloqueadas por día. | Semanal | CleverTap / GA4 |
| KPI-12 | Error por método: reintentos registrados por canal. | Semanal | CleverTap / GA4 |
| KPI-13 | Abandono por paso: pantalla del flujo donde el usuario sale. | Semanal | CleverTap / GA4 |
| KPI-19 | Aceptación de notificaciones push en el onboarding de permisos. | Semanal | CleverTap / GA4 |
| KPI-20 | Aceptación del permiso de llamadas en el onboarding de permisos. | Semanal | CleverTap / GA4 |

### 4.3 Salud financiera y riesgo

| KPI | Descripción | Frecuencia | Herramienta |
| --- | --- | --- | --- |
| KPI-14 | Cuentas bloqueadas por intentos fallidos en 24 horas. | Semanal | CleverTap / GA4 |
| KPI-15 | Intentos de registro con un número, correo o cuenta social que ya existe. | Semanal | CleverTap / GA4 |
| KPI-16 | Leads sin conversión: % de leads que no completan sus datos después de 30 días. | Mensual | CleverTap / GA4 |

Los KPI se miden por mercado mediante las propiedades de mercado y ciudad de la analítica (sección 13).

## 5. Propuesta de valor

### Para el usuario

Accede a todo el ecosistema de movilidad de Maas sin recordar contraseñas ni llenar formularios extensos. En menos de 60 segundos, con su teléfono, su correo o una cuenta Google o Apple, entra a la app y empieza a planear sus rutas.

### Para el negocio

Un flujo sin fricción reduce el abandono en el primer contacto y aumenta la base de usuarios activos. La migración de Cognito a Keycloak proyecta un ahorro de 20 % en el costo de autenticación, y medir el funnel desde el primer día permite iterar con datos reales.

## 6. Alcance del producto

### 6.1 Funcionalidades incluidas

| ID | Nombre | Descripción | Origen / Responsable |
| --- | --- | --- | --- |
| SVC-00 | Validación de integridad del dispositivo | Al abrir la app, antes de cualquier otra acción, verifica si el dispositivo está rooteado o en modo desarrollador y, si es así, bloquea el acceso con un mensaje de error (RN-AUTH-000-SEC). | Equipo de seguridad y backend |
| SVC-01-A | Validación de sesión previa por dispositivo | Verifica si el dispositivo tiene una sesión previa y muestra la pantalla personalizada o la unificada (RN-AUTH-000 y 001-A a 001-C). | Producto y Frontend |
| SVC-01-B | Selección de método de autenticación | Pantalla inicial adaptada al sistema operativo (RN-AUTH-010). | Producto y Diseño |
| SVC-02 | Autenticación por teléfono vía SMS | Selector de indicador de país, número y OTP autocompletable por SMS. | Maas + Smart Data |
| SVC-03 | Autenticación por teléfono vía WhatsApp | Selector de indicador de país, número y OTP autocompletable por WhatsApp. | Maas + Meta |
| SVC-04 | Autenticación con Google | Flujo OAuth embebido mediante Keycloak. | Maas + Keycloak |
| SVC-05 | Autenticación con Apple ID | Flujo OAuth embebido mediante Keycloak, con Face ID o código de seguridad del dispositivo. Solo en iOS. | Maas + Keycloak |
| SVC-06 | Autenticación por correo electrónico | Ingreso del correo y OTP enviado a esa dirección, con 3 intentos de digitación por OTP. | Maas + Keycloak + AWS |
| SVC-07 | Subflujo 1.2: estado del usuario y términos legales | Subflujo común después de la autenticación: evalúa el estado del usuario, lo crea como lead si no existe y gestiona T&C y onboarding de permisos. | Producto y Backend |
| SVC-08 | Aceptación de T&C y política de datos | Aceptación obligatoria de los Términos y Condiciones y la Política de Tratamiento de Datos Personales cuando hay pendientes. | Legal |
| SVC-09 | Onboarding de permisos del dispositivo | Solicitud secuencial después de los T&C: notificaciones push, llamadas y ubicación. | Producto |
| SVC-10 | Pantalla de bienvenida | Pantalla final del flujo para los usuarios nuevos antes del Home. | Diseño |
| SVC-11 | Estado de usuario lead | Acceso restringido al planeador de rutas y al contenido informativo hasta completar los datos personales. | Producto |
| SVC-12 | Bloqueo por intentos fallidos | Control de OTP: 3 intentos de digitación por OTP y bloqueo de la cuenta por 24 horas, para todos los métodos, al acumular 3 OTP fallidos entre teléfono y correo. | Backend |
| SVC-13 | Persistencia del estado del flujo | El flujo retoma donde el usuario lo dejó si cierra la app. | Frontend y Backend |
| SVC-15 | Estado del servicio ante caída total | Pantalla de error con Reintentar cuando todos los métodos están caídos, con alertas automáticas a infraestructura. | Frontend e Infraestructura |

### 6.2 Procesos incluidos

| Proceso | Descripción |
| --- | --- |
| Validación de integridad del dispositivo | Verifica al abrir la app si el dispositivo está rooteado o en modo desarrollador y bloquea el acceso si es así. |
| Validación de sesión previa por dispositivo | Verifica, después de la integridad, si el dispositivo tiene una sesión previa para personalizar la pantalla de entrada. |
| Autenticación y registro unificado | Un solo flujo de entrada seguido del subflujo 1.2, que evalúa el estado del usuario y determina su camino. |
| Validación de OTP | Generación, envío y validación de OTP por teléfono (SMS o WhatsApp) y correo, con vigencia de 5 minutos (parametrizable) y 3 intentos de digitación. |
| Autenticación social con Keycloak | Flujo OAuth de Google y Apple ID gestionado por Keycloak. |
| Gestión de T&C y documentos legales | Presentación y registro de la aceptación de T&C y política de datos, incluida la re-aceptación ante actualizaciones. |
| Onboarding de permisos del dispositivo | Solicitud secuencial de notificaciones push, llamadas y ubicación. |
| Gestión de bloqueos de cuenta | Control de los intentos y bloqueo de la cuenta por 24 horas al acumular 3 OTP fallidos entre teléfono y correo. |
| Creación de usuario lead | Alta automática del usuario con acceso restringido cuando completa la autenticación sin datos personales. |

### 6.3 Fuera del alcance

| Fuera de alcance | Nota / Razón |
| --- | --- |
| Cierre de sesión manual | Lo cubre \[CTA\] Cierre de sesión; no forma parte del flujo de entrada. |
| Formulario de datos personales | Lo cubren \[AUT\] Segundo método de autenticación (captura de los datos) y \[CTA\] Mi perfil (edición). Es el destino del usuario lead, pero no parte de este flujo. |
| Deshabilitación de cuenta | Lo cubre \[CTA\] Deshabilitación de cuenta. Este módulo solo aplica sus escenarios de reactivación al iniciar sesión (9.2). |
| Recuperación de cuenta | Lo cubre \[AUT\] Recuperación de cuenta. |
| Carrusel explicativo | Lo cubre \[EXP\] Carrusel de bienvenida. |
| Vinculación de un segundo método de autenticación | Lo cubre \[AUT\] Segundo método de autenticación. Se hace al completar el perfil, no en el flujo inicial. |
| Reconocimiento de leads del portal web | Desestimado (HU-013, MAAS2-81). La app no identifica ni valida leads creados desde el portal web de recargas digitales. |
| Gestión de leads del portal web | El portal web tiene su propio PRD. |

## 7. Modelo de revenue y conciliación

### 7.1 Modelo de revenue

El módulo no genera ingresos directos: su impacto es de costo operativo, que se mide por autenticaciones al mes y se revisa mensualmente.

| Concepto | Descripción | Mercado | Estado |
| --- | --- | --- | --- |
| Ingresos directos | No aplica. | Todos | Definido |
| Autenticación con Keycloak (Google, Apple y correo) | Costo por autenticación gestionada por Keycloak, con meta de reducir 20 % frente a Cognito. | Colombia | ⚠ PENDIENTE (P-11) |
| OTP por SMS | $5 COP por mensaje enviado. Proveedor: Smart Data. | Colombia | Definido |
| OTP por WhatsApp | $2,60 COP por mensaje enviado. Proveedor: Meta (WhatsApp Business API). | Colombia | Definido |
| OTP por correo | $0,35 COP por correo enviado. Proveedor: AWS. | Colombia | Definido |

### 7.2 Flujo de conciliación

No aplica: el módulo no concilia transacciones.

## 8. Riesgos

### 8.1 Migración e infraestructura

| ID | Riesgo | Prob. | Impacto | Severidad | Mitigación |
| --- | --- | --- | --- | --- | --- |
| R-MIG-01 | La migración de Cognito a Keycloak genera inconsistencias en cuentas existentes: usuarios que pierden el acceso o quedan en un estado inválido. | Alta | Crítico | CRÍTICO | Definir una estrategia de migración con rollback y ejecutarla en staging con datos reales anonimizados antes de producción. Responsable: Infraestructura. |

### 8.2 Disponibilidad del servicio

| ID | Riesgo | Prob. | Impacto | Severidad | Mitigación |
| --- | --- | --- | --- | --- | --- |
| R-DIS-01 | Caída simultánea de todos los métodos de autenticación: el usuario no puede acceder a la app por ningún medio. | Baja | Crítico | ALTO | Cubierta por SVC-15 y RN-AUTH-048: pantalla de estado del servicio con Reintentar y alertas automáticas a Infraestructura. |
| R-DIS-02 | Baja tasa de entrega de OTP por SMS en zonas con mala cobertura móvil. | Media | Alto | ALTO | Ofrecer WhatsApp y correo como canales alternos y monitorear el KPI-08 por región. |

### 8.3 Seguridad

| ID | Riesgo | Prob. | Impacto | Severidad | Mitigación |
| --- | --- | --- | --- | --- | --- |
| R-SEC-01 | Registro masivo de cuentas con teléfonos o correos desechables. | Media | Alto | ALTO | Limitar la frecuencia por IP en los endpoints de solicitud de OTP. |
| R-SEC-02 | Enumeración de usuarios existentes por un comportamiento distinto del sistema. | Media | Medio | MEDIO | Homogenizar los tiempos de respuesta, exista o no el usuario. |
| R-SEC-03 | Intercepción del OTP por SMS (SIM swapping). | Baja | Alto | MEDIO | Riesgo asumido en esta versión. |
| R-SEC-06 | El control de intentos fallidos y el bloqueo de Google y Apple ID quedan fuera del control de Maas: los gestiona el proveedor de identidad. | Media | Medio | MEDIO | Riesgo asumido. Monitorear los logs de Keycloak y evaluar alertas ante patrones anómalos. |
| R-SEC-07 | Un usuario desactiva el modo desarrollador o revierte el root después de que la app inició y evade la validación de integridad. | Baja | Alto | MEDIO | La validación corre en cada apertura. Evaluar validaciones adicionales en momentos clave, como antes de completar la autenticación. |

### 8.4 Regulatorio y legal

| ID | Riesgo | Prob. | Impacto | Severidad | Mitigación |
| --- | --- | --- | --- | --- | --- |
| R-LEG-01 | Usuarios menores de edad (desde 14 años en el perfil objetivo) sin tratamiento diferenciado bajo la Ley 1581. | Alta | Crítico | CRÍTICO | ⚠ PENDIENTE (P-04): definir con Legal si se restringe a mayores de 18 o se pide consentimiento del tutor. |

## 9. Reglas de negocio

Las reglas de 9.1 aplican a todos los mercados del encabezado.

### 9.1 Reglas propias del módulo

#### A. Integridad del dispositivo y sesión previa

| ID | Regla | Condición / Excepción | Referenciada por |
| --- | --- | --- | --- |
| RN-AUTH-000-SEC | Al abrir la app, el sistema valida la integridad del dispositivo antes de cualquier otra acción del flujo de autenticación. | Esta validación tiene prioridad sobre cualquier otro paso. | — |
| RN-AUTH-000-SEC-A | Si el dispositivo está rooteado (Android) o en modo desarrollador (Android o iOS), el acceso queda bloqueado y se muestra un mensaje de error: el dispositivo no cumple los requisitos de seguridad y no se puede continuar. | Sin excepción: aplica al registro y al inicio de sesión, y el usuario no puede omitir la validación. | — |
| RN-AUTH-000-SEC-B | Si el dispositivo supera la validación de integridad, el flujo sigue con la verificación de sesión previa (RN-AUTH-000). | Solo si se cumplen a la vez no estar rooteado y no estar en modo desarrollador. | — |
| RN-AUTH-000 | Superada la integridad, el sistema verifica si el dispositivo tiene registrada localmente una sesión previa. | La verificación es local, no contra el backend. La pantalla personalizada se muestra aunque el token haya expirado en el servidor. | \[CTA\] Cierre de sesión |
| RN-AUTH-001-A | Con sesión previa en el dispositivo, se muestra la pantalla personalizada con el método usado antes. | Incluye un botón principal para autenticarse con el método previo y un botón secundario para iniciar con otra cuenta. | \[CTA\] Cierre de sesión |
| RN-AUTH-001-B | Sin sesión previa en el dispositivo, se muestra directamente la pantalla unificada de selección de método. | Sin excepción: un dispositivo nuevo siempre ve la pantalla unificada, tenga o no cuenta el usuario. | \[EXP\] Splash Screen, \[EXP\] Carrusel de bienvenida |
| RN-AUTH-001-C | El botón secundario "Iniciar con otra cuenta" lleva a la pantalla unificada de selección de método. | Desde ahí el usuario puede usar cualquier método disponible para su sistema operativo. | — |

#### B. Condiciones de acceso al flujo

| ID | Regla | Condición / Excepción | Referenciada por |
| --- | --- | --- | --- |
| RN-AUTH-001 | El usuario debe tener instalada la versión más reciente de la app. | Sin excepción: la app fuerza la actualización si detecta una versión desactualizada. | — |
| RN-AUTH-002 | El usuario necesita conexión activa a internet para iniciar y completar el flujo. | Sin excepción: no hay modo sin conexión. Sin internet se muestra un mensaje con Reintentar. | — |
| RN-AUTH-003 | Para autenticarse con Apple ID, el usuario debe tener Face ID configurado o conocer el código de seguridad del dispositivo. | Si Face ID no está configurado o falla, Apple permite ingresar el código de seguridad del dispositivo. | — |
| RN-AUTH-004 | Para autenticarse por teléfono vía SMS, el usuario debe tener acceso activo a la red móvil del número ingresado. | El canal se elige antes de solicitar el OTP. Una vez solicitado, para cambiar de canal el usuario vuelve a la pantalla de ingreso del número. | — |
| RN-AUTH-005 | Para autenticarse por teléfono vía WhatsApp, el usuario debe tener acceso activo a la cuenta de WhatsApp del número ingresado. | El canal se elige antes de solicitar el OTP. Una vez solicitado, para cambiar de canal el usuario vuelve a la pantalla de ingreso del número. | — |
| RN-AUTH-048 | Si todos los métodos de autenticación están caídos, se muestra una pantalla de estado del servicio con Reintentar. | Se generan alertas automáticas al equipo de infraestructura. | — |

#### C. Usuario nuevo y existente

| ID | Regla | Condición / Excepción | Referenciada por |
| --- | --- | --- | --- |
| RN-AUTH-006 | Completada la autenticación con cualquier método, el sistema lleva al usuario al subflujo 1.2 (FL-AUTH-006), sea nuevo o existente. | El subflujo 1.2 determina el estado del usuario y su camino. | — |
| RN-AUTH-007 | Un usuario está "activo" cuando tiene al menos un método de autenticación vinculado y completó el formulario de datos personales. | Un lead (sin datos personales completos) no es activo, aunque tenga un método vinculado. | \[MOV\] Estaciones y paradas, \[MOV\] Planeador de rutas |
| RN-AUTH-008 | Un usuario activo que se autentica con éxito va directo al Home desde el subflujo 1.2, sin T&C ni permisos. | Excepción: si hay T&C actualizados pendientes desde su última sesión, se pide la re-aceptación antes del Home. | — |

#### D. Métodos de autenticación

| ID | Regla | Condición / Excepción | Referenciada por |
| --- | --- | --- | --- |
| RN-AUTH-009 | Un usuario puede tener hasta dos métodos de autenticación vinculados a su cuenta. | El segundo método solo se vincula al completar los datos personales del perfil. | — |
| RN-AUTH-010 | Los métodos disponibles se adaptan al sistema operativo. Android: teléfono (SMS o WhatsApp), correo y Google. iOS: teléfono (SMS o WhatsApp), correo, Google y Apple ID. | Apple ID no se muestra en Android en ninguna circunstancia. | — |
| RN-AUTH-010-B | El usuario puede cambiar de método en cualquier punto del flujo sin reiniciar. | El contador de OTP fallidos es global por cuenta y se conserva entre teléfono y correo. Si el usuario vuelve a un método, retoma el OTP activo con su cuenta regresiva. | — |

#### E. OTP por teléfono

| ID | Regla | Condición / Excepción | Referenciada por |
| --- | --- | --- | --- |
| RN-AUTH-011 | Dentro del método teléfono, el usuario elige el canal del OTP: SMS o WhatsApp. Ambos cuentan en el mismo contador global de OTP. | El sistema no distingue entre SMS y WhatsApp para el conteo. | \[AUT\] Segundo método de autenticación, \[AUT\] Recuperación de cuenta |
| RN-AUTH-012 | El OTP por SMS puede autocompletarse en la app. Si no, el usuario lo ingresa a mano. | El autocompletado no garantiza la entrega. Si el OTP no llega, el usuario pide uno nuevo cuando venza la vigencia del anterior. | \[AUT\] Recuperación de cuenta |
| RN-AUTH-013 | El OTP por WhatsApp puede autocompletarse en la app. Si no, el usuario lo ingresa a mano. | El autocompletado no garantiza la entrega. Si el OTP no llega, el usuario pide uno nuevo cuando venza la vigencia del anterior. | \[AUT\] Recuperación de cuenta |
| RN-AUTH-014 | El OTP tiene una vigencia de 5 minutos (300 segundos) desde su generación, parametrizable desde la configuración del sistema. La app muestra un contador regresivo y, al expirar, un mensaje de OTP expirado. | Si el OTP expira sin validarse, el usuario debe pedir uno nuevo. La expiración por tiempo cuenta como OTP fallido. | \[AUT\] Segundo método de autenticación, \[AUT\] Recuperación de cuenta |
| RN-AUTH-015 | El usuario tiene 3 intentos de digitación para validar un OTP recibido. Si falla los 3, el OTP expira y debe generar uno nuevo. | La expiración por agotar los intentos cuenta como OTP fallido. | \[AUT\] Segundo método de autenticación, \[AUT\] Recuperación de cuenta |
| RN-AUTH-049 | El OTP es de 6 dígitos numéricos y se ingresa con el teclado numérico nativo. | Aplica a teléfono y correo. | — |
| RN-AUTH-022 | Al acumular 3 OTP fallidos en total entre teléfono y correo en 24 horas, la cuenta se bloquea 24 horas para todos los métodos, incluidos Google y Apple ID. | El desbloqueo es automático a las 24 horas. Con la cuenta bloqueada, el sistema rechaza pedir un nuevo OTP sin generarlo. Los fallos con Google o Apple ID no suman al contador. | \[AUT\] Segundo método de autenticación |

#### F. OTP por correo electrónico

| ID | Regla | Condición / Excepción | Referenciada por |
| --- | --- | --- | --- |
| RN-AUTH-016 | El usuario ingresa su correo y el sistema envía un OTP a esa dirección. | El OTP se ingresa a mano; no hay autocompletado. | — |
| RN-AUTH-017 | El OTP del correo tiene una vigencia de 5 minutos (300 segundos), parametrizable desde la configuración del sistema. La app muestra un contador regresivo y, al expirar, un mensaje de OTP expirado. | Igual que RN-AUTH-014. La expiración por tiempo cuenta como OTP fallido. Si el OTP no llega, el usuario pide uno nuevo cuando venza la vigencia del anterior. | — |
| RN-AUTH-018 | El usuario tiene 3 intentos de digitación para validar un OTP de correo. Si falla los 3, el OTP expira y debe generar uno nuevo. | La expiración por agotar los intentos cuenta como OTP fallido. Igual que RN-AUTH-015. | — |

#### G. Métodos sociales: Google y Apple ID

| ID | Regla | Condición / Excepción | Referenciada por |
| --- | --- | --- | --- |
| RN-AUTH-023 | El control de intentos con Google y Apple ID es responsabilidad del proveedor de identidad (Keycloak o el tercero). Maas no cuenta intentos ni ofrece métodos complementarios para ellos. | Ver R-SEC-06. Si la cuenta está bloqueada por OTP fallidos (RN-AUTH-022), tampoco se puede entrar con Google ni Apple ID mientras dure el bloqueo. | — |
| RN-AUTH-024 | La autenticación con Google está disponible en Android e iOS. La de Apple ID, solo en iOS. | Apple ID no se muestra en Android en ninguna circunstancia (RN-AUTH-010). | — |
| RN-AUTH-051 | Si el usuario se autentica con Google con un correo que ya pertenece a una cuenta existente, el sistema inicia sesión en esa cuenta. | No se muestra error de usuario existente (MAAS2-1050). | — |

#### H. Subflujo 1.2: estado del usuario

| ID | Regla | Condición / Excepción | Referenciada por |
| --- | --- | --- | --- |
| RN-AUTH-026 | El subflujo 1.2 se ejecuta para todos los usuarios después de autenticarse con éxito por cualquier método. | Sin excepción. | — |
| RN-AUTH-027 | El primer paso del subflujo 1.2 evalúa si el usuario está activo (al menos un método vinculado y el formulario de datos personales completo). | Si está activo y no tiene T&C pendientes, va directo al Home. Si no está activo, el subflujo continúa. | — |
| RN-AUTH-032 | Si el usuario no está activo y no existe en la base de datos, el sistema lo crea como lead y continúa a la validación de T&C pendientes. | Si no se obtiene el país, se asigna Colombia (CO) por defecto (MAAS2-1260). Si el método es Google, se almacenan los nombres y apellidos que entrega el proveedor. | — |
| RN-AUTH-050 | Si el usuario se autentica con un método asociado a una cuenta deshabilitada, se aplican los escenarios de reactivación de \[CTA\] Deshabilitación de cuenta (9.2): reactivación completa, reactivación como lead o pantalla de error si la desvinculación está en curso. | El detalle de cada escenario está en el PRD de Deshabilitación de cuenta (MAAS2-3043). | — |

Identificadores sin uso: RN-AUTH-019 a 021 y RN-AUTH-028 a 031.

#### I. Subflujo 1.2: términos y condiciones

| ID | Regla | Condición / Excepción | Referenciada por |
| --- | --- | --- | --- |
| RN-AUTH-033 | El sistema evalúa si el usuario tiene términos legales pendientes de aceptación (T&C y Política de Tratamiento de Datos Personales). | Hay pendientes por ser usuario nuevo o por una actualización de los documentos desde la última aceptación. | — |
| RN-AUTH-034 | Si el usuario no tiene T&C pendientes, va directo al Home. | Sin excepción. | — |
| RN-AUTH-035 | Si el usuario tiene T&C pendientes, se presentan los documentos y debe aceptar ambos para continuar. | Si no acepta uno o ambos, el flujo se detiene. Cada aceptación registra fecha, hora, versión del documento y método de autenticación (Ley 1581). La pantalla no tiene botón atrás (MAAS2-2173). | \[CTA\] Legal, \[MOV\] Carros |
| RN-AUTH-036 | Aceptados los T&C, el sistema valida si el usuario ya completó antes el onboarding de permisos. | Si ya lo completó, va directo al Home. Si no, sigue al onboarding de permisos (sección J). | — |

#### J. Subflujo 1.2: onboarding de permisos

| ID | Regla | Condición / Excepción | Referenciada por |
| --- | --- | --- | --- |
| RN-AUTH-037 | Después de aceptar los T&C, el sistema pide los permisos en este orden fijo: (1) notificaciones push, (2) llamadas, (3) ubicación. | El orden no es configurable y los tres se piden en la misma sesión. Comportamiento del permiso de llamadas en iOS: ⚠ PENDIENTE (P-21). | — |
| RN-AUTH-038 | Si el usuario rechaza las notificaciones push, el flujo continúa al permiso de llamadas sin pantalla de error. | El rechazo no bloquea el avance. | — |
| RN-AUTH-039 | Si el usuario rechaza el permiso de llamadas, el flujo continúa al permiso de ubicación sin advertencia. | Sin excepción: el rechazo no bloquea ni genera mensaje adicional. | — |
| RN-AUTH-040 | Si el usuario rechaza el permiso de ubicación, el flujo continúa sin pantalla de error a la pantalla de bienvenida. | El rechazo no bloquea el avance. | — |
| RN-AUTH-041 | Completado el onboarding de permisos, el usuario va a la pantalla de bienvenida. | Quien ya completó el onboarding antes y tiene T&C pendientes va al Home tras aceptarlos, sin repetirlo. | — |

#### K. Gestión de sesión

| ID | Regla | Condición / Excepción | Referenciada por |
| --- | --- | --- | --- |
| RN-AUTH-042 | La sesión activa expira automáticamente tras 60 días de inactividad. | La inactividad es no abrir la app en ese período. Con el token expirado, el usuario se autentica de nuevo desde la pantalla personalizada (RN-AUTH-001-A). | \[EXP\] Home |
| RN-AUTH-043 | El token de sesión es compartido por todos los módulos de la app (Carros, Parqueadero, Tu Llave, Planeador de rutas). | No hay tokens independientes por módulo. Un módulo que recibe un token inválido o expirado redirige al flujo de autenticación. | \[MOV\] Estaciones y paradas, \[CTA\] Preguntas frecuentes, \[CTA\] Mis direcciones, \[CTA\] Avatar, tema y redes, \[MOV\] Planeador de rutas |
| RN-AUTH-044 | Si el usuario cierra la app en medio de la autenticación, al reabrirla el sistema retoma el flujo donde lo dejó. | Si el OTP expiró, se ofrece pedir uno nuevo. Los intentos consumidos se conservan. Si el estado guardado es inválido, se reinicia desde la selección de método sin error. | — |

#### L. Estado de usuario lead

| ID | Regla | Condición / Excepción | Referenciada por |
| --- | --- | --- | --- |
| RN-AUTH-045 | Un usuario lead solo tiene acceso al planeador de rutas de Transmilenio y a los botones informativos de la app. | Sin excepción: cualquier intento de entrar a un módulo transaccional abre el modal de completitud de perfil. | \[MOV\] Estaciones y paradas, \[MOV\] Planeador de rutas |
| RN-AUTH-046 | Cuando un lead intenta usar una funcionalidad bloqueada, se muestra un modal que indica que debe completar sus datos personales, con un acceso directo al formulario. | El modal es un overlay que se puede cerrar; el usuario permanece en la pantalla de origen. | — |
| RN-AUTH-047 | El estado lead solo cambia cuando el usuario completa todos los campos requeridos de datos personales en el módulo de perfil. | Los campos requeridos están definidos en \[AUT\] Segundo método de autenticación (RN-2FA-005). | — |

### 9.2 Reglas de otros módulos que aplica

| Regla | Módulo dueño | Resumen | Cómo aplica en este módulo |
| --- | --- | --- | --- |
| RN-CANCEL-033 a 035 | \[CTA\] Deshabilitación de cuenta | Escenarios de reactivación de una cuenta deshabilitada al iniciar sesión. | RN-AUTH-050. |
| RN-TYC-004 | \[CTA\] Legal | Los documentos legales y el momento de su aceptación. | RN-AUTH-033 a 036. |
| RN-PERFIL-017 | \[CTA\] Mi perfil | Edición de los diez campos de datos personales. | Destino del acceso directo del modal de completitud (RN-AUTH-046). |
| RN-2FA-001, 002, 005 y 032 | \[AUT\] Segundo método de autenticación | Intercepción del lead, campos del formulario y paso de Lead a Activo. | RN-AUTH-007, 009, 046 y 047. |
| Por asignar al migrar el módulo dueño | \[EXP\] Permisos de ubicación | Solicitud y estado del permiso de ubicación. | Último paso del onboarding de permisos (RN-AUTH-037 y 040). |
| Por asignar al migrar el módulo dueño | \[EXP\] Notificaciones y comunicaciones | Permiso y preferencias de notificaciones push. | Primer paso del onboarding de permisos (RN-AUTH-037 y 038). |
| FL-HOME-001 | \[EXP\] Home | Carga del Home. | Destino del usuario autenticado (RN-AUTH-008, 034 y 036). |
| RN-CS-004 y 005 | \[CTA\] Cierre de sesión | Cierre automático por 60 días de inactividad y por vencimiento del token (90 días). | Sesión y token (RN-AUTH-042 y 043). |

### 9.3 Datos de la configuración del mercado

| Dato | Dónde se define | Para qué lo usa el módulo |
| --- | --- | --- |
| Indicadores de país para el teléfono | CMS · Mercado | Selector de país del flujo por teléfono (FL-AUTH-002) |
| País por defecto | Mercado · Colombia | RN-AUTH-032 |

### 9.4 Particularidades por mercado

Sin particularidades.

## 10. Flujos del producto

> Diseño en Figma: [Diagrama de flujo](https://www.figma.com/board/icYqKm9HYTR7J85LZi69Qm/Diagramas-de-flujo-redise%C3%B1o?node-id=171-1405)

### 10.1 Validación de sesión previa por dispositivo

| Campo | Valor |
| --- | --- |
| ID | FL-AUTH-000 |
| Tipo | Principal |
| Mercados | Todos |
| Frame en Figma | \[Por enlazar\] |
| Reglas que aplica | RN-AUTH-000-SEC, 000-SEC-A, 000-SEC-B, 000, 001-A a 001-C, 042 |

#### Precondiciones

- La app está instalada y el usuario la abre.
- El dispositivo tiene conexión activa a internet.

#### Paso 1 · Validación de integridad del dispositivo

Antes de mostrar cualquier pantalla de autenticación, el sistema verifica si el dispositivo está rooteado (Android) o en modo desarrollador (Android o iOS).

| Variante | Comportamiento |
| --- | --- |
| Dispositivo rooteado (Android) | Se bloquea el acceso con un mensaje de error: el dispositivo no cumple los requisitos de seguridad y no se puede registrar ni iniciar sesión. El flujo termina. |
| Dispositivo en modo desarrollador | Igual que el anterior. |
| Dispositivo íntegro | Continúa al Paso 2. |

#### Paso 2 · Verificación de sesión previa

El sistema verifica localmente si el dispositivo tiene una sesión previa.

| Variante | Comportamiento |
| --- | --- |
| Sin sesión previa | Pantalla unificada de selección de método. Continúa en FL-AUTH-001. |
| Con sesión previa | Pantalla personalizada con el método usado antes. Continúa al Paso 3. |
| Con sesión previa y token expirado | Se muestra igual la pantalla personalizada y el usuario debe autenticarse de nuevo con su método previo (RN-AUTH-042). Continúa al Paso 3. |

#### Paso 3 · Pantalla personalizada

| Variante | Comportamiento |
| --- | --- |
| Botón principal (método previo) | Continúa al flujo del método registrado: FL-AUTH-002 (teléfono), 003 (correo), 004 (Google) o 005 (Apple ID). |
| "Iniciar con otra cuenta" | Pantalla unificada de selección de método. Continúa en FL-AUTH-001. |

La verificación de sesión previa es local. Quien reinstala la app o cambia de dispositivo siempre ve la pantalla unificada, tenga o no cuenta.

### 10.2 Selección de método de autenticación

| Campo | Valor |
| --- | --- |
| ID | FL-AUTH-001 |
| Tipo | Principal |
| Mercados | Todos |
| Frame en Figma | \[Por enlazar\] |
| Reglas que aplica | RN-AUTH-001, 002, 010, 048 |

#### Precondiciones

- La app está en la versión más reciente de la tienda.
- El dispositivo tiene conexión activa a internet.
- El usuario no tiene sesión activa (sesión expirada o primera vez).

#### Paso 1 · Pantalla de selección de método

Android: teléfono, correo y Google. iOS: teléfono, correo, Google y Apple ID.

| Variante | Comportamiento |
| --- | --- |
| Teléfono | Continúa en FL-AUTH-002. |
| Correo electrónico | Continúa en FL-AUTH-003. |
| Google | Continúa en FL-AUTH-004. |
| Apple ID | Continúa en FL-AUTH-005. |
| Sin conexión a internet | Mensaje de sin conexión con Reintentar (RN-AUTH-002). |
| Todos los métodos caídos | Pantalla de estado del servicio con Reintentar y alertas a Infraestructura (RN-AUTH-048). |

Completada la autenticación por cualquier método, el flujo continúa en FL-AUTH-006. Este flujo también es el destino de "Iniciar con otra cuenta".

### 10.3 Autenticación por teléfono

| Campo | Valor |
| --- | --- |
| ID | FL-AUTH-002 |
| Tipo | Principal |
| Mercados | Todos |
| Frame en Figma | \[Por enlazar\] |
| Reglas que aplica | RN-AUTH-004, 005, 010-B, 011 a 015, 022, 049 |

#### Precondiciones

- El usuario está en la pantalla de selección de método.
- El dispositivo tiene red móvil (SMS) o una cuenta de WhatsApp activa.

#### Paso 1 · Ingreso del número

El usuario elige el indicador de país en una lista con todos los códigos, cargada desde el CMS, e ingresa su número en un campo numérico. Luego elige el canal del OTP: SMS o WhatsApp. El número y el canal se pueden editar antes de pedir el OTP; una vez pedido, para cambiar de canal vuelve a esta pantalla (RN-AUTH-004 y 005).

#### Paso 2 · Envío y validación del OTP

El OTP es de 6 dígitos y la app muestra un contador regresivo.

| Variante | Comportamiento |
| --- | --- |
| SMS | Se envía el OTP por SMS; se autocompleta o se ingresa a mano. Vigencia: 5 minutos (parametrizable). |
| WhatsApp | Se envía el OTP por WhatsApp; se autocompleta o se ingresa a mano. Vigencia: 5 minutos (parametrizable). |
| OTP correcto | Continúa en FL-AUTH-006. |
| OTP incorrecto, con intentos restantes (1 o 2 fallos) | Se informan los intentos restantes y el usuario reintenta con el mismo OTP. |
| OTP incorrecto en el 3.er intento | El OTP expira y debe generar uno nuevo. Cuenta como OTP fallido. |
| OTP expirado por tiempo | Mensaje de OTP expirado; debe generar uno nuevo. Cuenta como OTP fallido. |
| El OTP no llega | Puede pedir uno nuevo cuando venza la vigencia del anterior. |
| Cambia de método durante el flujo | Se conserva el contador global de OTP fallidos; al volver, retoma el OTP activo con su cuenta regresiva. |
| 3 OTP fallidos entre teléfono y correo | La cuenta se bloquea 24 horas para todos los métodos (RN-AUTH-022). |

### 10.4 Autenticación por correo electrónico

| Campo | Valor |
| --- | --- |
| ID | FL-AUTH-003 |
| Tipo | Principal |
| Mercados | Todos |
| Frame en Figma | \[Por enlazar\] |
| Reglas que aplica | RN-AUTH-010-B, 016 a 018, 022, 049 |

#### Precondiciones

- El usuario está en la pantalla de selección de método.
- El dispositivo tiene conexión activa y el usuario accede a la bandeja del correo ingresado.

#### Paso 1 · Ingreso del correo

El usuario ingresa su correo y el sistema envía el OTP a esa dirección.

#### Paso 2 · Validación del OTP

El OTP es de 6 dígitos y la app muestra un contador regresivo.

| Variante | Comportamiento |
| --- | --- |
| OTP correcto | Continúa en FL-AUTH-006. |
| OTP incorrecto, con intentos restantes (1 o 2 fallos) | Se informan los intentos restantes y el usuario reintenta con el mismo OTP. |
| OTP incorrecto en el 3.er intento | El OTP expira y debe generar uno nuevo. Cuenta como OTP fallido. |
| OTP expirado por tiempo | Mensaje de OTP expirado; debe generar uno nuevo. Cuenta como OTP fallido. |
| El OTP no llega | Puede pedir uno nuevo cuando venza la vigencia del anterior. |
| Cambia de método durante el flujo | Se conserva el contador global; al volver, retoma el OTP activo. |
| 3 OTP fallidos entre correo y teléfono | La cuenta se bloquea 24 horas para todos los métodos (RN-AUTH-022). |

### 10.5 Autenticación con Google

| Campo | Valor |
| --- | --- |
| ID | FL-AUTH-004 |
| Tipo | Principal |
| Mercados | Todos |
| Frame en Figma | \[Por enlazar\] |
| Reglas que aplica | RN-AUTH-022, 023, 024, 051 |

#### Precondiciones

- El usuario está en la pantalla de selección de método.
- El dispositivo tiene conexión activa y una cuenta Google activa o accesible.

#### Paso 1 · Autenticación OAuth con Keycloak

| Variante | Comportamiento |
| --- | --- |
| Autenticación exitosa | Continúa en FL-AUTH-006. |
| El correo de Google ya pertenece a una cuenta existente | Inicia sesión en esa cuenta, sin error de usuario existente (RN-AUTH-051). Continúa en FL-AUTH-006. |
| Cuenta de Google no disponible o fallo | Mensaje de error específico y regreso a la selección de método. El control de intentos es del proveedor (R-SEC-06). |
| Cuenta bloqueada por OTP fallidos | No puede autenticarse hasta cumplir las 24 horas (RN-AUTH-022). |

### 10.6 Autenticación con Apple ID

| Campo | Valor |
| --- | --- |
| ID | FL-AUTH-005 |
| Tipo | Principal |
| Mercados | Todos |
| Frame en Figma | \[Por enlazar\] |
| Reglas que aplica | RN-AUTH-003, 022, 023, 024 |

#### Precondiciones

- El usuario está en la selección de método en un dispositivo iOS.
- El dispositivo tiene Face ID configurado o código de seguridad activo, y conexión a internet.

#### Paso 1 · Autenticación OAuth con Keycloak con Face ID o código de seguridad

Apple pide verificación con Face ID o, si no está configurado o falla, con el código de seguridad del dispositivo.

| Variante | Comportamiento |
| --- | --- |
| Éxito con Face ID | Continúa en FL-AUTH-006. |
| Éxito con código de seguridad | Continúa en FL-AUTH-006. |
| Fallo | Mensaje de error específico y regreso a la selección de método. El control de intentos es del proveedor (R-SEC-06). |
| Cuenta bloqueada por OTP fallidos | No puede autenticarse hasta cumplir las 24 horas (RN-AUTH-022). |

Apple ID no está disponible en Android; este flujo solo se ejecuta en iOS.

### 10.7 Subflujo 1.2: estado del usuario y términos legales

| Campo | Valor |
| --- | --- |
| ID | FL-AUTH-006 |
| Tipo | Principal (subflujo común después de la autenticación) |
| Mercados | Todos |
| Frame en Figma | \[Por enlazar\] |
| Reglas que aplica | RN-AUTH-006 a 008, 026, 027, 032 a 041, 050; reglas de 9.2 |

#### Precondiciones

- El usuario completó la autenticación por cualquier método (OTP válido o Keycloak exitoso).

#### Paso 1 · Evaluación del estado del usuario

El sistema evalúa si el usuario está activo: al menos un método vinculado y el formulario de datos personales completo.

| Variante | Comportamiento |
| --- | --- |
| Activo sin T&C pendientes | Va directo al Home. El subflujo termina. |
| Activo con T&C pendientes | Continúa en el Paso 4. |
| No activo (lead, sin datos personales o sin método vinculado) | Continúa en el Paso 2. |
| Cuenta deshabilitada | Se aplican los escenarios de reactivación de Deshabilitación de cuenta (RN-AUTH-050). |

#### Paso 2 · Evaluación de existencia del usuario

| Variante | Comportamiento |
| --- | --- |
| El usuario no existe en la base de datos | Se crea como lead (Colombia por defecto si no se obtiene el país; nombres y apellidos si el método es Google). Continúa en el Paso 4. |
| El usuario ya existe como lead | Continúa en el Paso 4. |

#### Paso 4 · Evaluación de T&C pendientes

| Variante | Comportamiento |
| --- | --- |
| Sin T&C pendientes | Va directo al Home. |
| Con T&C pendientes | Se presentan los documentos. Continúa en el Paso 5. |

#### Paso 5 · Aceptación de T&C y política de datos

La pantalla no tiene botón atrás.

| Variante | Comportamiento |
| --- | --- |
| Acepta ambos | Se registra la aceptación (fecha, hora, versión del documento y método de autenticación). Continúa en el Paso 6. |
| No acepta uno o ambos | El flujo se detiene y el usuario no puede continuar. |

#### Paso 6 · Validación del onboarding de permisos previo

| Variante | Comportamiento |
| --- | --- |
| Ya lo completó | Va directo al Home. El subflujo termina. |
| No lo ha completado | Continúa en el Paso 7. |

#### Paso 7 · Notificaciones push

| Variante | Comportamiento |
| --- | --- |
| Acepta | Continúa en el Paso 8. |
| Rechaza | Continúa en el Paso 8 sin pantalla de error. |

#### Paso 8 · Permiso de llamadas

| Variante | Comportamiento |
| --- | --- |
| Acepta | Continúa en el Paso 9. |
| Rechaza | Continúa en el Paso 9 sin advertencia. |

#### Paso 9 · Permiso de ubicación

| Variante | Comportamiento |
| --- | --- |
| Acepta | Va a la pantalla de bienvenida. |
| Rechaza | Va a la pantalla de bienvenida. |

#### Paso 10 · Pantalla de bienvenida

El usuario ve la pantalla de bienvenida y va al Home. Queda como lead si no tenía datos personales completos.

El Paso 3 no se usa.

## 11. Casos de uso

| # | Descripción |
| --- | --- |
| CU-01 | Usuario nuevo elige teléfono, recibe el OTP por WhatsApp, no tiene registro previo, acepta T&C, notificaciones, llamadas y ubicación, y llega a la bienvenida como lead. |
| CU-02 | Usuario nuevo elige correo, recibe el OTP, acepta T&C y permisos y llega a la bienvenida como lead. |
| CU-03 | Usuario nuevo elige Google, completa el OAuth con Keycloak, acepta T&C y permisos y llega a la bienvenida. |
| CU-04 | Usuario nuevo elige Apple ID, se autentica con Face ID mediante Keycloak, acepta T&C y permisos y llega a la bienvenida. |
| CU-07 | Usuario existente (lead o completo) vuelve a la app, se autentica, no tiene T&C pendientes y va directo al Home. |
| CU-08 | Usuario existente vuelve tras una actualización de T&C, acepta los nuevos, el sistema detecta que ya completó el onboarding de permisos y lo lleva directo al Home. |
| CU-09 | Usuario pide el OTP por teléfono, falla 3 veces al digitarlo (el OTP expira), pide un segundo OTP y lo valida dentro de los 5 minutos. |
| CU-10B | Usuario acumula 3 OTP fallidos entre teléfono y correo, en cualquier orden, y la cuenta se bloquea 24 horas para todos los métodos. |
| CU-11 | Usuario inicia con teléfono, genera 2 OTP sin éxito y cambia a correo; el contador global se conserva y, al tercer OTP fallido, la cuenta se bloquea 24 horas. |
| CU-11B | Usuario intenta autenticarse con Google; si falla, el proveedor gestiona los reintentos y Maas muestra un mensaje de error y lo regresa a la selección de método. |
| CU-11C | Usuario intenta autenticarse con Apple ID; si falla, el proveedor gestiona los reintentos y Maas muestra un mensaje de error y lo regresa a la selección de método. |
| CU-12 | Usuario cierra la app en el ingreso del OTP, la reabre y el flujo retoma en esa pantalla. |
| CU-13 | Usuario lead intenta entrar a Carros y ve el modal de completitud de perfil con acceso al formulario. |
| CU-14 | Usuario rechaza las notificaciones push y continúa al permiso de llamadas sin advertencia. |
| CU-15 | Usuario rechaza el permiso de ubicación y va a la bienvenida sin advertencia. |
| CU-16 | Usuario se autentica por teléfono con un número ya asociado a una cuenta Google existente; el sistema lo reconoce como existente y lo lleva al Home sin pedir T&C de nuevo. |
| CU-17 | Usuario retornante abre la app en el mismo dispositivo, ve la pantalla personalizada con su método previo (por ejemplo Google), toca el botón principal y se autentica directamente. |
| CU-18 | Usuario retornante ve la pantalla personalizada, toca "Iniciar con otra cuenta" y elige otro método en la pantalla unificada. |
| CU-19 | Usuario que reinstala la app o usa un dispositivo nuevo ve la pantalla unificada, aunque ya tuviera cuenta. |
| CU-20 | Usuario abre la app en un dispositivo rooteado y ve un mensaje de error que bloquea el registro y el inicio de sesión. |
| CU-21 | Usuario abre la app con el modo desarrollador activo y ve el mismo bloqueo con mensaje de error. |
| CU-22 | Todos los métodos están caídos: el usuario ve la pantalla de estado del servicio y usa Reintentar. |
| CU-23 | Usuario se registra con Google con un correo que ya pertenece a una cuenta existente e inicia sesión en esa cuenta. |
| CU-24 | Usuario retornante con el token expirado abre la app, ve la pantalla personalizada y se autentica de nuevo con su método previo. |

## 12. Experiencia de usuario

> Diseño completo: [Pantallas](https://www.figma.com/design/2EJXs8Tq5nAga11PiXNv0C/Maas---App-Screens?node-id=1-5)

El rediseño prioriza reducir las pantallas intermedias antes del Home. El subflujo 1.2 es el núcleo de la etapa posterior a la autenticación y debe cuidar especialmente el onboarding de permisos, que ocurre en tres pasos y debe comunicar el valor de cada permiso para aumentar su aceptación. La pantalla de selección de método tiene cuatro opciones y el flujo de teléfono incluye un selector con todos los códigos de país, cargados desde el CMS.

## 13. Etiquetado para analítica

> El plan de marcación de eventos está pendiente de enlazar.

| Evento | Disparador | Propiedades | Herramienta |
| --- | --- | --- | --- |
| Apertura del flujo de autenticación | El usuario entra al flujo | mercado, ciudad, sistema operativo | CleverTap / GA4 |
| Selección de método | El usuario elige teléfono, correo, Google o Apple | mercado, ciudad, método | CleverTap / GA4 |
| Selección de canal OTP | El usuario elige SMS o WhatsApp | mercado, ciudad, canal | CleverTap / GA4 |
| OTP solicitado | Se genera un OTP | mercado, ciudad, canal | CleverTap / GA4 |
| OTP validado | El usuario valida el OTP con éxito | mercado, ciudad, canal | CleverTap / GA4 |
| OTP fallido | El OTP falla o expira | mercado, ciudad, canal, número de intento | CleverTap / GA4 |
| Cuenta bloqueada | Se bloquea la cuenta por OTP fallidos | mercado, ciudad | CleverTap / GA4 |
| Evaluación del estado del usuario | Inicia FL-AUTH-006 | mercado, ciudad | CleverTap / GA4 |
| T&C detectados, presentados y resultado | Se detectan, se muestran y se aceptan o rechazan | mercado, ciudad, resultado | CleverTap / GA4 |
| Permisos | Se acepta o rechaza push, llamadas o ubicación | mercado, ciudad, permiso, resultado | CleverTap / GA4 |
| Pantalla de bienvenida | Se muestra la bienvenida | mercado, ciudad | CleverTap / GA4 |
| Llegada al Home | El usuario llega al Home | mercado, ciudad, tipo (nuevo, lead retornante, completo retornante) | CleverTap / GA4 |
| Modal de completitud de perfil | Se muestra el modal o se toca su acceso | mercado, ciudad, acción | CleverTap / GA4 |

## Índice de pendientes activos

| # | Sección | Pendiente | Prioridad | Responsable |
| --- | --- | --- | --- | --- |
| P-04 | 2 y 8 | Definir el tratamiento de los menores de edad (desde 14 años) bajo la Ley 1581: restricción de edad o consentimiento del tutor. | Alta | Legal |
| P-11 | 7 | Definir la tarifa de Keycloak por autenticación. | Media | Producto e Infraestructura |
| P-19 | 2 y 9.1 | Definir qué componente genera y valida el OTP del teléfono: Keycloak o el backend de Maas. | Media | Backend |
| P-20 | 9.1 | Documentar el flujo de vinculación de cuentas (link challenge y reject-link) identificado en MAAS2-1051. | Media | Producto + Backend |
| P-21 | 9.1 | Definir el comportamiento del permiso de llamadas en iOS, que no tiene un permiso nativo equivalente al de Android. | Media | Producto + Mobile |
| P-22 | 10 | Enlazar los frames de Figma de cada flujo. | Baja | Diseño |

