# Ranking de Colocación — guía para Claude

- App: `index.html` (un solo archivo). Se publica en dos lugares:
  - Artifact de claude.ai (conectado a Claude): https://claude.ai/artifact/TuwdvT2bVvbXCwfC6fDHjX
    Capacidades: `db` (regla: `config` solo editable por admin), `user`, `sample`, `downloads`.
  - GitHub Pages (sin funciones de Claude).
- Después de cambiar `index.html`: publicar el Artifact con `url` = la de arriba (leerlo antes) y hacer commit + push.

## Flujo de reportes ("revisá los reportes del ranking")
1. `ArtifactData list` de la colección `reportes` del Artifact. Cada doc: `texto`, `validacion`, `contexto` (JSON de la vista: sponsor, año, mes, sinOficina, catalogoOficinas, oficinas con vendedores), `estado`.
2. Corregir:
   - Vendedor sin oficina / mal asignado → `update` en `config/asignaciones`:
     `{"sponsors": {"bncr": {"NOMBRE EN MAYÚSCULAS": "12 CIUDAD QUESADA"}}}` (clave de sponsor: bncr, bcr, coopenae, coopeande, bp, purdy;
     la oficina debe escribirse igual que en el catálogo). Se aplica en vivo, sin republicar.
   - Reglas de comisión, alias de oficinas (`ALIASES`) u otro código → editar `index.html`, republicar y hacer push.
3. Marcar el reporte: `update` con `estado: "resuelto"` y `respuesta` (texto breve de lo hecho).

Los datos de ventas viven en el navegador de cada usuario (localStorage); Claude solo ve lo que viaja en `contexto`.

## Oficinas BNCR
La oficina de BNCR se lee de la columna `Canal` (dos sistemas: `12-SUCURSAL CIUDAD QUESADA` y `12 CIUDAD QUESADA`)
y se agrupa por el número inicial (`rawSuc` / `officeId`). Si `Canal` no trae número se usa `SUCURSAL HOMOLOGADA`.
La agrupación por número aplica solo a BNCR. Si cambia la forma de los datos procesados, subir `SCHEMA` (obliga a reimportar).
Publicar siempre en ambas ramas: `claude/inspiring-tesla-io4p4j` y `main`.
