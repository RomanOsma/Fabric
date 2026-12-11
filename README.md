# Lakehouse · Microsoft Fabric

Arquitectura **medallion** (Bronze → Silver → Gold) implementada en **Microsoft Fabric**, con un lakehouse por capa.

Exportación de las definiciones del workspace para versionarlas en Git y poder revisar/transportar la estructura entre entornos.

## Estructura

| Carpeta | Capa | Papel |
|---|---|---|
| `lakehousebronze.Lakehouse/` | 🥉 Bronze | Datos tal y como llegan, sin transformar (zona cruda) |
| `lakehousesilver.Lakehouse/` | 🥈 Silver | Datos limpios y conformados, listos para consumir |
| `lakehousegold.Lakehouse/` | 🥇 Gold | Datos agregados para reporting/BI |

Cada carpeta contiene la definición del lakehouse exportada por Fabric (`.platform`, `alm.settings.json`, metadatos y accesos directos).

## Cómo trabajar con ello

Estos archivos son la definición (formato de Git integration de Fabric), no un ejecutable: se importan desde un workspace de Microsoft Fabric.

1. Abre tu workspace de **Microsoft Fabric** (app.fabric.microsoft.com).
2. Activa la **integración con Git** apuntando a este repositorio (rama `main`) si quieres mantener Fabric sincronizado con Git.
3. Crea/importa los tres lakehouses desde las definiciones versionadas.
4. Las canalizaciones (pipelines) y cuadernos (notebooks) que alimentan cada capa viven en el workspace de Fabric; las definiciones exportadas aquí son la estructura base para versionar y desplegar.

## Notas

- Repo de definiciones de infraestructura de datos: sirve para revisar la arquitectura y transportarla, no para ejecutar código suelto.
- Relacionado con mi formación en datos (analítica, Power BI) aplicada a Fabric.

## Autor

**Angel Roman Osma** — [Web](https://romanosma.github.io/) · [LinkedIn](https://www.linkedin.com/in/angel-roman-osma-861583139/)
