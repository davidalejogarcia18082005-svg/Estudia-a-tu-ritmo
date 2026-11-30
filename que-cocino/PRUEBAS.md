# Pruebas de ¿Qué cocino?

## Pruebas guardadas

| Ingredientes | Resultado esperado y observado |
|---|---|
| Arroz, huevo | Arroz con huevo |
| Arroz, huevo, tomate | Arroz con huevo y Tortilla de tomate |
| Selección vacía | Aviso para marcar al menos un ingrediente y lista vacía |

## Diez despensas nuevas

Se anotó el resultado esperado antes de ejecutar las pruebas. Se cuenta un error cuando el conjunto de recetas difiere del esperado. La línea base siempre devuelve solamente Arroz con huevo.

| Ingredientes | Recetas esperadas | Recetas obtenidas | ¿Acertó la línea base? |
|---|---|---|---|
| arroz, huevo, mango | Arroz con huevo | Arroz con huevo | Sí |
| arroz, huevo, tomate, pimiento | Arroz con huevo y Tortilla de tomate | Arroz con huevo y Tortilla de tomate | No |
| pepino, pan, cacao | Ninguna | Ninguna | No |
| banano, cacao, limón | Helado rápido de banano | Helado rápido de banano | No |
| yogur, menta, pepino, limón, arroz | Ensalada de pepino al yogur | Ensalada de pepino al yogur | No |
| plátano maduro, queso fresco, mango | Maduro asado con queso | Maduro asado con queso | No |
| manzana, sandía, ajo | Ninguna | Ninguna | No |
| arroz, atún, tomate, pepino | Ensalada de arroz con atún | Ensalada de arroz con atún | No |
| harina de maíz, banano, huevo, avena | Pancakes de banano | Pancakes de banano | No |
| leche, banano, mora, sandía | Batido de mora | Batido de mora | No |

Errores de la aplicación: 0 de 10. Errores de la línea base: 9 de 10.
