[Índice](../README.md) / 06

# ADR · Registro de decisiones

Cada entrada conserva el contexto, la elección, la alternativa y su coste. «Confirmada» identifica una decisión del propietario. «Propuesta» indica que aún puede cambiar. Para sustituir una decisión aceptada, añadir otra entrada y enlazar ambas.

## ADR-001 · Aplicación nativa — Confirmada

El uso principal ocurre durante el entrenamiento en iPhone. Adoptar Swift y SwiftUI, español y modo oscuro inicial. Frente a una aplicación multiplataforma se prioriza la integración con iOS. El iPhone 16 Pro Max será la referencia de pruebas. La versión mínima del sistema queda pendiente de validar con el entorno disponible.

## ADR-002 · Persistencia local — Confirmada

El historial debe funcionar sin conexión y conservar relaciones entre rutinas y series. Usar SwiftData sin backend en las primeras versiones. CSV queda para intercambio y se propone JSON para recuperación. La pérdida del dispositivo requiere un respaldo previo guardado fuera de él. Se necesitan migraciones y pruebas de restauración.

## ADR-003 · Unidades por serie — Confirmada

En una misma sesión se usan equipos en kg y lb. Permitir unidad por serie y preferencia global editable. Mostrar gráficas en la preferida. Una unidad única por rutina obligaría al usuario a hacer conversiones en el gimnasio. La consecuencia es que todo registro debe mostrar su unidad.

## ADR-004 · Conservar el original — Propuesta

Persistir valor decimal y unidad por registro, incluida cada bajada. Normalizar al comparar y redondear solo en pantalla. Guardar solo cifras convertidas y redondeadas perdería precisión e impediría reproducir la entrada. Ver [ejemplo](05-Data-Model.md).

## ADR-005 · Historial estable — Propuesta

Crear versiones de rutinas usadas y copiar en la sesión el contexto del ejercicio. Consultar siempre la plantilla vigente reduciría duplicación, pero cambiaría el significado de sesiones pasadas. Se acepta almacenamiento adicional y se conserva el identificador estable del ejercicio.

## ADR-006 · Métricas separadas — Propuesta

Excluir calentamientos de métricas principales. Sumar bajadas al volumen, identificarlas aparte y excluirlas de récords y recuento de series efectivas. Atribuir cada efectiva al grupo principal para evitar sumar el mismo press varias veces. Esto subrepresenta el trabajo indirecto, por lo que se mostrarán músculos secundarios como contexto.

## ADR-007 · Separación por responsabilidades — Propuesta

Usar vistas SwiftUI, modelos de vista y casos de uso con adaptadores locales. Frente a calcular en cada pantalla, permite compartir reglas entre gráfica, resumen e informe. Implica mantener traducciones entre dominio y persistencia. Añadir abstracciones solo para límites compartidos o sustituibles.

## ADR-008 · Portafolio público — Confirmada

Publicar el proyecto en el GitHub personal cuando se revise su contenido. Mantener solo ejemplos sintéticos y separar respaldos, firmas y datos reales de entrenamiento. La visibilidad pública exige revisar también historial, capturas y licencias de recursos. El nombre del repositorio y la licencia quedan pendientes.
