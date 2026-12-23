[Índice](../README.md) / 01

# PRD · Requisitos del producto

**Borrador para revisión · Producto inicial para iPhone**

## Problema y público

Quien entrena cinco días por semana ya conoce su rutina. En medio de una sesión necesita recordar la carga anterior y guardar lo que acaba de hacer sin perder la concentración. Al revisar el mes, quiere saber si progresó aunque siga usando el mismo peso.

El primer caso de uso es la hipertrofia. El perfil también admite fuerza y un enfoque combinado. En hipertrofia interesa ver repeticiones con la misma carga y series por músculo. En fuerza interesa comparar las mejores cargas del mismo ejercicio. El enfoque cambia la prioridad visual de las métricas y conserva el historial.

## Un recorrido completo

1. La persona usa la interfaz en español y elige un objetivo, kg o lb y cinco días. Configura el primero como Empuje, con pecho, hombros y tríceps. Puede terminar los demás días después.
2. En Inicio elige Empuje. La primera ficha muestra aperturas y su última serie comparable. Puede saltar a press inclinado si la máquina está ocupada.
3. Registra dos calentamientos opcionales. Completa una serie de 30 kg por mancuerna. En la siguiente usa 65 lb sin cambiar la preferencia de la app. Añade una bajada y descansa.
4. Al terminar ve volumen, series efectivas y récords. En Progreso descubre que pasó de 8 a 10 repeticiones con el mismo peso.
5. Selecciona cuatro semanas y comparte un TXT con otro chat para pedir una segunda opinión. Decide qué notas incluir. La aplicación funciona sin cuenta y sin enviar el historial automáticamente.

## Objetivos medibles propuestos

| Necesidad | Señal de éxito en una prueba de uso |
|---|---|
| Reducir la interacción | Completar en un toque una serie efectiva con los valores precargados correctos |
| Confiar en las cifras | Alternar kg y lb en una sesión y poder reconstruir cada entrada desde el informe |
| Detectar progreso | Identificar en menos de 30 segundos la mejor serie del mes y su fecha |
| Evitar pérdidas | Recuperar todas las series confirmadas tras cerrar la aplicación |
| Compartir con control | Generar un informe sin nombre, correo ni notas por defecto |

Se evaluarán con sesiones de prueba locales y una lista de comprobación. No se requiere telemetría.

## Alcance propuesto para 1.0

- **Preparar.** Perfil local, rutinas con versiones, biblioteca y ejercicios personalizados, selector anatómico y orden editable.
- **Entrenar.** Calentamientos, series efectivas, drop sets, cambios de unidad, descanso, edición, sustituciones, pausa y recuperación.
- **Revisar.** Historial, resumen, récords, gráfica por ejercicio y mapa muscular. Mostrar fecha, carga y repeticiones detrás de cada punto.
- **Conservar.** TXT y CSV para compartir, respaldo y restauración JSON. El formato de análisis y el de recuperación tienen propósitos distintos.

## Límites

La primera entrega funciona en el iPhone sin reloj, inicio de sesión, anuncios ni servicios remotos. El análisis externo lo inicia la persona al compartir el archivo. No se diagnostican estancamientos ni se prescriben cargas. Quedan para evaluación posterior las integraciones y funciones de la [hoja de ruta](07-Roadmap.md).

## Riesgos de producto

Una carga más alta puede ocultar menos repeticiones. Mostrar ambas. Dos máquinas pueden ser incomparables. Permitir variantes con identificadores propios. Un mapa con tonos intensos puede interpretarse como evaluación de recuperación. Rotularlo siempre como recuento de series y mostrar el periodo.
