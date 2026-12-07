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
