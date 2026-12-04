# Cómo revisar un JSONL antes de importarlo

JSONL guarda un registro JSON por línea. Si el destino espera objetos con un identificador por registro, que el archivo se lea no basta: también hay que revisar las reglas del destino.

## Ejemplo ficticio

```jsonl
{"id":"DEMO-01","state":"ready"}
{"id":"DEMO-01","state":"pending"}
{"state":"ready"}
```

Las tres líneas son JSON válido. Aun así, hay dos incidencias si la clave debe ser única y obligatoria: la segunda línea repite el ID de la primera y la tercera no tiene ID. No borres una de las dos primeras sin consultar la fuente: sus estados son distintos.

**Antes de importar:** revisa codificación y estructura; confirma los campos obligatorios; busca claves vacías o repetidas; si comparas dos versiones, verifica cada una por separado. Haz la primera prueba con datos inventados. No pegues datos de clientes en formularios de prueba.

Nuestro kit JSONL está en preparación. Para otro tipo de archivos, [Victoria Ops Tools](https://vat-csv-import-guide.frozengem1.chatgpt.site) tiene herramientas de CSV y una vía para describir automatizaciones sin compartir archivos reales.
