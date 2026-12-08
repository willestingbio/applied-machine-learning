# Airbyte + PokéAPI → PostgreSQL

**Práctica de ingeniería de datos: pipeline ETL de punta a punta con Airbyte self-hosted**

![Airbyte](https://img.shields.io/badge/Airbyte-self--hosted-6C3EF4)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![PokéAPI](https://img.shields.io/badge/Pok%C3%A9API-REST-EF5350)
![Telegram](https://img.shields.io/badge/Telegram-Bot_API-26A5E4?logo=telegram&logoColor=white)

[← Portafolio](../../README.md) · [Informe técnico completo](report/informe_airbyte_etl_pokeapi.pdf)

---

> [!IMPORTANT]
> No es solo “instalar Airbyte”: se construye un **conector de origen desde cero** con Connector Builder, se despliega un **destino PostgreSQL en Docker**, se ejecuta el ETL completo y se documentan **10 incidencias reales** de infraestructura con su causa raíz y solución.

| Modos de sync analizados | Incidencias resueltas | Sistemas conectados |
|:--:|:--:|:--:|
| **5** | **10** | **4** |

## Qué se construyó

- **Airbyte self-hosted** con `abctl`: despliegue sobre un clúster ligero de Kubernetes (`kind`) gestionado por Helm, en lugar del clásico `docker-compose`.
- **Conector de origen personalizado** para [PokéAPI](https://pokeapi.co/) (REST pública, sin autenticación) usando Connector Builder: stream `pokeEU22` con `id` como clave primaria.
- **Destino PostgreSQL** en Docker (`pg-airbyte`), conectado a la red interna del clúster `kind` y validado con *Check connection*.
- **Conexión y sincronización manual** con modo `Full Refresh | Overwrite`, verificada en los logs de ejecución.
- **Inspección en pgAdmin**: tabla `"pokeEU22"` con los metadatos de auditoría de Airbyte (`_airbyte_raw_id`, `_airbyte_extracted_at`, `_airbyte_meta`).
- **Observabilidad**: webhook HTTP de Airbyte hacia un bot de Telegram en los eventos `Sync Succeeded` y `Sync Failed`.
- **Análisis técnico**: comparativa de sync modes, destino alternativo, recursos de cómputo en Docker/WSL 2 y registro de incidencias.

## Arquitectura

```mermaid
flowchart LR
    P["PokéAPI<br/>REST pública"] -->|Connector Builder| A["Airbyte<br/>abctl · kind · Helm"]
    A -->|"Sync manual · Overwrite"| D[("PostgreSQL<br/>pg-airbyte")]
    D --> G["pgAdmin"]
    A -->|Webhook HTTP| T["Telegram Bot API"]
```

Docker Desktop sobre WSL 2 aloja el clúster `kind` de Airbyte; PostgreSQL corre en un contenedor separado unido a la misma red para comunicarse por IP interna.

## Flujo ETL

1. **Extract:** el conector lee el endpoint de PokéAPI y Airbyte infiere el esquema JSON.
2. **Load:** la sincronización `Full Refresh | Overwrite` reemplaza la tabla destino en cada ejecución.
3. **Verify:** consultas SQL en pgAdmin (`SELECT count(*) FROM "pokeEU22";`) y revisión de logs (43 s, 1 registro cargado, 206,55 kB).
4. **Notify:** Airbyte dispara el webhook a Telegram al terminar el job.

## Modos de sincronización

| Modo | Lectura | Histórico | Sin duplicados | Caso de uso |
|---|---|---|---|---|
| Full Refresh · Overwrite | Total | No | Sí | Catálogos pequeños o APIs sin cursor |
| Full Refresh · Append | Total | Sí | No | Auditoría de instantáneas completas |
| Incremental · Append | Delta | Sí | No | Logs de eventos y trazabilidad |
| Incremental · Append + Deduped | Delta | Sí (en raw) | Sí (en final) | Réplica eficiente en producción |

El informe analiza además `Full Refresh | Overwrite + Deduped`. En la práctica, la interfaz mostró solo **3 modos compatibles** con el stream definido, porque los demás requieren cursores incrementales o estrategias no habilitadas en el esquema.

## Incidencias que enseñan

| Síntoma | Causa raíz | Solución |
|---|---|---|
| `Cannot create directory '/local/...'` en destino CSV | El conector Local CSV no funciona sobre `kind`: `/local` no está montado en los pods | Migrar el destino a PostgreSQL en Docker |
| `HikariPool-1 · request timed out` | El destino PostgreSQL no estaba en la red de Airbyte | Unir `pg-airbyte` a la red `kind` y usar su IP interna |
| Error 928 al publicar el conector | La tabla `declarative_manifest_image_version` solo llegaba a la v4 y el Builder genera v7 | Inserción SQL manual de las versiones 5, 6 y 7 |
| `permission denied` leyendo `pgdata/PG_VERSION` | Directorio persistente con permisos del uid 70 del contenedor | Eliminar el directorio residual y reinstalar |
| HTTP 503 tras reiniciar el equipo | `airbyte-db-0` en `CrashLoopBackOff` por inconsistencia de snapshots en WSL 2 | Reiniciar Docker Desktop / WSL 2 y esperar los pods en `Running` |

El informe documenta las 10 incidencias de forma cronológica, con error, causa y solución.

## Stack

| Capa | Tecnología |
|---|---|
| Integración | Airbyte self-hosted (`abctl`, Helm, Kubernetes `kind`) |
| Origen | PokéAPI REST + Connector Builder |
| Destino | PostgreSQL en Docker (`pg-airbyte`) |
| Cliente SQL | pgAdmin |
| Notificaciones | Telegram Bot API (webhook HTTP) |
| Plataforma | Docker Desktop sobre WSL 2 |

## Lo que demuestra

- Despliegue real de una plataforma de datos self-hosted, no solo un ejercicio teórico.
- Construcción de un conector sin escribir código, entendiendo esquema y clave primaria.
- Diagnóstico de redes Docker, versiones de manifiestos, permisos de volúmenes y límites de recursos.
- Observabilidad básica con notificaciones post-sincronización.
- Documentación técnica reproducible orientada a causa raíz.

## Contenido

```text
airbyte-etl-pokeapi/
├── README.md
└── report/
    └── informe_airbyte_etl_pokeapi.pdf
```

> [!NOTE]
> Esta práctica se publica únicamente como informe técnico (PDF): no hay código fuente versionado. El documento completo está en [`report/informe_airbyte_etl_pokeapi.pdf`](report/informe_airbyte_etl_pokeapi.pdf).

## Contexto académico

**Asignatura:** Introducción al Data Science y a la Inteligencia Artificial · Unidad de Aprendizaje 2  
**Autor:** William Francisco Ospino López · Universidad Europea  
**Fecha:** Noviembre de 2026 · Entrega individual
