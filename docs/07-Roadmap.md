[Índice](../README.md) / 07

# Hoja de ruta · Entregas propuestas

Las versiones indican orden de trabajo. El calendario dependerá de la disponibilidad para probar en gimnasio y en dispositivo. Estado actual: revisión documental previa al desarrollo.

| Hito | Resultado demostrable | Criterio para avanzar |
|---|---|---|
| 0.0 · Diseño | Requisitos, maquetas y decisiones | Revisar cálculos y alcance, confirmar versión de iOS y entorno de desarrollo |
| 0.1 · Base local | Perfil en español, modo oscuro, unidad y SwiftData | Reabrir sin conexión y recuperar preferencias. Primera prueba automatizada |
| 0.2 · Rutinas | Biblioteca, selector V2, ejercicios propios y días ordenados | Guardar un split de cinco días y abrir Empuje en el orden configurado |
| 0.3 · Entreno | Calentamientos, efectivas, bajadas, descanso y recuperación | Completar una sesión mixta kg/lb, corregir y recuperar tras cierre |
| 0.4 · Historial y respaldo | Versiones, edición histórica y restauración JSON | Recuperar una copia en un almacén vacío y comparar entradas antes de usar datos reales |
| 0.5 · Progreso | Resumen, récords, gráfica, filtros y mapa | Reproducir el ejemplo numérico y verificar que cambiar de unidad conserva récords |
| 0.6 · Informes | TXT y CSV con vista previa | Compartir cuatro semanas de datos ficticios y comprobar exclusión de notas |
| 0.9 · Piloto | Pruebas en iPhone 16 Pro Max y gimnasio | Completar un ciclo de cinco días, registrar fricciones, revisar accesibilidad y tiempos |
| 1.0 · Primera versión estable | Paquete probado y documentación actualizada | Superar los criterios de [pruebas](09-Testing-Strategy.md) y revisar el contenido público |

## Prioridades posteriores

1. **Flujos de entrenamiento.** Superseries, trabajo unilateral por lado, carga corporal y asistencia, RIR, ajustes de máquinas y análisis de estancamiento con sesiones comparables.
2. **Informes y seguimiento.** PDF, medidas corporales y fotos privadas opcionales. Revisar almacenamiento y privacidad antes de incorporar imágenes personales.
3. **Integraciones.** Evaluar HealthKit para sesiones, frecuencia cardíaca y cardio. Después, app de watchOS, descanso en pantalla bloqueada, widgets y Live Activities. Mantener uso independiente del reloj.
4. **Expansión.** Modo claro, inglés y una posible API con sincronización. Diseñar identidad, conflictos, recuperación y costes antes de elegir infraestructura.

## Señales para cambiar el orden

Si se pierden series o falla la restauración, detener nuevas funciones y corregir la persistencia. Si la sesión requiere demasiados toques, simplificar el registro antes de añadir métricas. Cada nueva integración debe conservar el flujo local.
