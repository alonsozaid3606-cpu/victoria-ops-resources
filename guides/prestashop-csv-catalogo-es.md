# Revisar un CSV de catálogo antes de importarlo a PrestaShop

Una prueba para tiendas que ya usan PrestaShop y reciben inventario en hojas de cálculo. No hace falta sustituir la tienda ni dar acceso a producción.

1. Descarga el ejemplo del tipo de entidad desde el importador de tu versión. Confirma el separador, la correspondencia de columnas y qué campo identificará cada producto.
2. Si el catálogo usa **una referencia única por fila**, revisa referencias ausentes o repetidas antes de importar. Para combinaciones o variantes acuerda primero la clave; repetir una referencia de familia puede ser válido.
3. Distingue una cantidad vacía de un cero explícito. No elimines duplicados, completes cantidades ni actives la opción de borrar productos sin confirmar la regla y el efecto.
4. Si necesitas demostrar la importación, prueba en una tienda de ensayo y guarda el informe de resultados. La verificación previa de un archivo no garantiza que PrestaShop lo acepte.

[Documentación oficial de importación de PrestaShop](https://help-center.prestashop.com/hc/en-us/articles/360013254319--Import-products-from-a-file).

## Ejemplo ficticio y resultado comprobado

La muestra es ilustrativa: estos nombres de columna requieren mapeo y el ejemplo no se ha importado en PrestaShop.

```csv
referencia;nombre;cantidad
DEMO-01;Taza azul;4
DEMO-01;Taza azul;4
;Taza verde;2
DEMO-03;Taza gris;
DEMO-04;Taza blanca;0
```

| Fila | Incidencia que se devuelve |
|---:|---|
| 2 | Referencia duplicada |
| 3 | Referencia duplicada |
| 4 | Referencia vacía |
| 5 | Cantidad vacía |

Se preservan las cinco filas. La última cantidad es `0`; con la regla de este ejemplo no se marca como ausente.

**Piloto remoto:** un formato de proveedor, una clave acordada y un informe de incidencias. Empieza con datos ficticios y sin publicar ni modificar el catálogo. [Describir el proceso](../services/improve-one-step.md) o [ver el kit de auditoría CSV](https://alejandro1761.gumroad.com/l/bkxrz).
