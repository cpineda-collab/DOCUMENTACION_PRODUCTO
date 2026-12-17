# Documentación de producto · Maas

Repositorio de la documentación de producto del rediseño de Maas. Replica la arquitectura de la información definida en Confluence (espacio PMA, carpeta "Maas APP | Documentación Producto").

## Estructura

```
guia/                          Guía de la arquitectura, plantillas y convenciones
mercados/                      Configuración de país y ciudad, Matriz de cobertura
modulos/
├── producto/

│   ├── autenticacion/         [AUT]
│   ├── cuenta-y-autogestion/  [CTA]
│   ├── movilidad-y-transporte/
│   │   ├── planeacion/                       [MOV]
│   │   ├── transporte-publico-ticketing/     [MOV]
│   │   └── bajo-demanda/                     [MOV]
│   ├── pagos-y-recaudo/       [PAG]
│   ├── experiencia-y-engagement/  [EXP]
│   └── inventario-de-reglas-compartidas.md
└── operaciones/
    └── operacion-y-backoffice/
ecosistema/
├── estandares-de-integracion/
└── fichas-de-prestadores/
iniciativas/
```

Cada módulo es una carpeta con dos archivos:

- `PRD.md`: el PRD vigente.
- `CHANGELOG.md`: la ficha de control de cambios (historial de versiones).

Las versiones anteriores de cada PRD están en el historial de Git.

## Qué vive fuera del repositorio

- Historias de usuario: Jira (proyecto MAAS2).
- Diagramas de flujo y pantallas: Figma (se enlazan desde cada PRD).

## Cómo se hace un control de cambios

1. Crear una rama desde `main` (por ejemplo `cdc/auth-v4`).
2. Actualizar `PRD.md` (versión y fecha en el encabezado) y agregar la entrada en `CHANGELOG.md`.
3. Abrir un Pull Request con la plantilla.
4. Merge a `main` tras la aprobación del PO.

## Estado de la migración

Piloto: `[AUT] Validación de identidad`. El resto de módulos se migra por lotes desde Confluence.
