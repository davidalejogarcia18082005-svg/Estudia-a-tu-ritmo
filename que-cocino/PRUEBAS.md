# Pruebas de ¿Qué cocino?

## Tres pruebas guardadas

Repetí los tres casos después de modificar las sugerencias. Las respuestas coincidieron con lo esperado.

| Despensa | Platos completos | Opciones a un ingrediente |
| --- | --- | --- |
| Arroz y huevo | Arroz con huevo | Tortilla de tomate (falta tomate) y Arroz al coco (falta leche de coco) |
| Arroz, huevo y tomate | Arroz con huevo y Tortilla de tomate | Ensalada de arroz con atún (falta atún) y Arroz al coco (falta leche de coco) |
| Vacía | Aviso para marcar al menos un ingrediente | Ninguna |

El único cambio entre las dos primeras pruebas fue marcar tomate. La tortilla pasó a la lista de recetas completas. Después del aviso, repetí las dos pruebas válidas y obtuve los mismos resultados.

## Diez casos nuevos

Anoté los resultados esperados antes de probar la aplicación en Chromium. Comparé el conjunto de platos completos con una línea base que siempre responde «Arroz con huevo». Un plato de más o de menos cuenta como un error en ese caso, sin importar el orden. Las alternativas se verifican aparte porque requieren conseguir un ingrediente.

| Despensa | Platos completos esperados | Platos completos obtenidos | ¿Acertó la línea base? |
| --- | --- | --- | --- |
| arroz, huevo, piña | Arroz con huevo | Arroz con huevo | Sí |
| arroz, leche de coco, zanahoria | Arroz al coco | Arroz al coco | No |
| arroz, huevo, leche de coco | Arroz al coco y Arroz con huevo | Arroz al coco y Arroz con huevo | No |
| coco rallado, azúcar | Ninguno | Ninguno | No |
| banano, miel | Ninguno | Ninguno | No |
| yuca, cebollín | Ninguno | Ninguno | No |
| pera, canela | Ninguno | Ninguno | No |
| piña, canela, miel | Piña a la plancha | Piña a la plancha | No |
| espagueti, perejil, ajo | Espaguetis al ajo | Espaguetis al ajo | No |
| tahini, apio | Ninguno | Ninguno | No |

**Errores en platos completos** · Aplicación 0 de 10. Línea base 9 de 10.

## Comprobación del ingrediente faltante

| Despensa | Alternativas previstas y obtenidas | ¿Coincidieron? |
| --- | --- | --- |
| arroz, huevo, piña | Arroz al coco (falta leche de coco) y Tortilla de tomate (falta tomate) | Sí |
| arroz, leche de coco, zanahoria | Arroz con huevo (falta huevo) | Sí |
| arroz, huevo, leche de coco | Tortilla de tomate (falta tomate) | Sí |
| coco rallado, azúcar | Cocadas al horno (falta huevo) | Sí |
| banano, miel | Helado rápido de banano (falta cacao) | Sí |
| yuca, cebollín | Tortitas de yuca y cebollín (falta huevo) | Sí |
| pera, canela | Compota de pera (falta limón) | Sí |
| piña, canela, miel | Ninguna | Sí |
| espagueti, perejil, ajo | Ninguna | Sí |
| tahini, apio | Ninguna | Sí |

Las alternativas coincidieron en los diez casos. Los resultados se limitan a estas despensas y a los ingredientes del catálogo. La aplicación supone que hay agua, sal y aceite y desconoce las cantidades que tiene cada persona.

## Pruebas de las funciones adicionales

| Acción | Resultado observado |
| --- | --- |
| Probar arroz y tomate | Se recomienda conseguir huevo. Completa Arroz con huevo y Tortilla de tomate. |
| Excluir huevo con esa misma despensa | Desaparecen los dos platos con huevo. Quedan dos alternativas, una con atún y otra con leche de coco. |
| Excluir también atún | Queda Arroz al coco. Se recomienda leche de coco. |
| Probar arroz y huevo | Empatan tomate y leche de coco. Cada uno completaría un plato distinto. |
| Guardar Arroz con huevo y recargar | La receta se conserva en «Recetario y favoritas» al pulsar «Solo favoritas» en el mismo navegador. |
| Filtrar las favoritas por Ensaladas | La receta queda fuera de la categoría. Al volver a todas las categorías se puede retirar de favoritas. |

La sugerencia de compra cuenta cuántos platos adicionales completa cada ingrediente. Los platos con productos excluidos se omiten antes de contar. La regla considera el número de recetas, sin comparar precios ni cantidades. La persona decide qué conseguir.

## Comparación antes de cambiar la despensa

Con arroz y tomate, abrí «Comparar ingredientes». Probé las opciones sin marcar productos nuevos y anoté los platos adicionales.

| Opción | Resultado esperado y observado |
| --- | --- |
| Huevo | Arroz con huevo y Tortilla de tomate |
| Atún | Ensalada de arroz con atún |
| Añadir huevo | La despensa pasa de dos a tres ingredientes. Aparecen dos platos completos. |
| Deshacer | La despensa vuelve a arroz y tomate, con cero platos completos y cuatro alternativas a un ingrediente. |
| Excluir huevo | El comparador deja de ofrecerlo. |

En una pantalla de 360 píxeles de ancho repetí la comparación con arroz y huevo. Al añadir tomate apareció la tortilla. Deshacer devolvió el resultado original.

## Casos de búsqueda

- Con solo tahini, la app muestra Pan pita con hummus como una receta cercana. Aclara que faltan pan pita, garbanzos y limón. Esta sugerencia queda fuera del conteo de recetas completas.
- Al escribir «BOLON» en el recetario aparece Bolón de verde con queso.
- Repetí las diez pruebas de la tabla y las tres guardadas. Se mantuvieron los resultados de platos completos y de opciones a un ingrediente.

La comparación de errores mide si la lista de platos completos coincide con lo previsto. No mide si a la persona le gusta la sugerencia ni si le conviene comprar algo.
