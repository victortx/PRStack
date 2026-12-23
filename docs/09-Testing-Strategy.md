[Índice](../README.md) / 09

# Estrategia de pruebas · Criterios de aceptación

**Estado inicial.** Plan de validación con datos sintéticos. Ningún resultado de esta tabla supone que exista una compilación de iOS.

## Niveles

- **Dominio.** Swift Testing con entradas tabuladas para unidades, volumen, calendario, récords y tiempo. Usar reloj controlado.
- **Integración.** SwiftData en memoria para relaciones y almacenes temporales en disco para cierres, migraciones y restauración. Comparar archivos contra ejemplos conocidos.
- **Interfaz.** XCUITest en simulador para los recorridos principales. En iPhone 16 Pro Max validar teclado, alcance, vibración, interrupciones, VoiceOver y rendimiento.
- **Piloto.** Completar cinco días de rutina y comparar con un registro manual. No guardar respaldos personales en Git.

## Matriz de aceptación

| Caso | Requisitos | Acción | Resultado esperado |
|---|---|---|---|
| T01 | RF01, RN01 | Crear perfil en modo avión, cerrar y abrir | Idioma español, modo oscuro, cinco días y unidad elegida persisten |
| T02 | RF02, RF03 | Crear Empuje, sustituir aperturas en una sesión y luego editar el split | La sesión conserva el reemplazo y la siguiente usa la nueva versión |
| T03 | RF03, RF04 | Repetir la última efectiva y probar 12,5, 12.5, −1 y cero repeticiones | Un toque con valores válidos. Ambos decimales equivalen. Entradas inválidas muestran corrección |
| T04 | RF05, RF10 | Registrar 30 kg y 65 lb. Cambiar preferencia kg → lb → kg diez veces | Gráfica máxima 30 kg o 66,14 lb. Originales intactos y ningún récord por conversión |
| T05 | RF06, RF09, RF11 | Usar el ejemplo de dos mancuernas del modelo con calentamiento y bajada | 1 289,46 kg, dos efectivas, una bajada. El mapa suma dos al grupo principal |
| T06 | RF06, RF07 | Intentar borrar la serie madre y cancelar. Después confirmar | Cancelar conserva todo. Confirmar elimina solo la serie y sus bajadas |
| T07 | RF07, RN05 | Simular fallo de escritura, reintentar y cerrar la app tras confirmar | Borrador recuperable, una única serie persistida y sesión reanudable |
| T08 | RF08, RF09 | Iniciar 120 s, dejar pasar 30 s en segundo plano, añadir 15 y omitir | Quedan 90 s, luego 105 s y al omitir se vuelve al ejercicio. El descanso sí suma a duración |
| T09 | RF09, RF14 | Pasar de 30 kg × 8 a 30 kg × 10. Corregir la primera a 11 | Inicialmente +2 reps. Tras corregir desaparece el récord posterior |
| T10 | RF10, RF11 | Consultar semana entre dos meses y periodo vacío | Fechas de inicio locales correctas, sin duplicados. Sin datos se muestra explicación |
| T11 | RF12, RN04 | Exportar TXT y CSV filtrados con notas privadas desactivadas y nombre de ejercicio con coma | Solo registros elegidos, unidades y vínculos conservados, texto CSV legible, notas ausentes y temporales eliminados |
| T12 | RF13 | Restaurar copia válida y después intentar JSON truncado, versión futura y referencia huérfana | Copia válida idéntica en IDs, cantidades y versiones. Los tres fallos preservan el almacén |
| T13 | RN02 | Cronometrar 100 confirmaciones con 10 000 series en dispositivo | El valor 95 de los tiempos ordenados de menor a mayor es inferior a 500 ms |
| T14 | RN03 | Usar VoiceOver, texto ampliado y movimiento reducido | Se identifican unidad, selección, grupo, cantidad y final del descanso sin depender del color |
| T15 | RF07, RF08 | Pausar un minuto, reanudar y finalizar parcialmente | La duración excluye el minuto pausado. Se conserva el trabajo realizado |
| T16 | RF05, RF12 | Cambiar una entrada de 65 kg a 65 lb antes de guardar, con kg por defecto | Guarda 65 lb, muestra 29,48 kg y conserva la preferencia en kg |

## Salida de versión

Ejecutar cálculos y persistencia en cada cambio relevante. Antes de una entrega repetir la matriz completa y migrar una copia sintética del esquema anterior si existe. Registrar versión, dispositivo, sistema, resultado y evidencia por caso. Bloquear la entrega ante pérdida de datos, duplicados, exposición de información, cálculos erróneos o fallos del flujo principal. Documentar y priorizar incidencias menores.

[Datos de referencia](05-Data-Model.md) · [Requisitos](02-SRS.md)
