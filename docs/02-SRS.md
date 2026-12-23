[Índice](../README.md) / 02

# SRS · Especificación de requisitos de software

El alcance corresponde a la versión 1.0 propuesta. Los acuerdos del [índice](../README.md) tienen prioridad sobre las maquetas. Cada identificador enlaza conceptualmente con los casos de la [estrategia de pruebas](09-Testing-Strategy.md).

## Requisitos funcionales

| ID | Comportamiento verificable |
|---|---|
| RF01 | Crear perfil local sin red. Elegir hipertrofia, fuerza o combinación, días de 1 a 7 y preferencia kg o lb. Permitir cambios en Ajustes. |
| RF02 | Crear días con varios grupos, ejercicios de biblioteca o propios y orden editable. Al guardar cambios en una rutina usada, crear una versión para próximas sesiones. |
| RF03 | Iniciar un día con al menos un ejercicio. Precargar la última serie efectiva comparable en su unidad original visible. Sin historial, pedir carga y repeticiones. Permitir saltar, añadir, sustituir y reordenar solo en la sesión. |
| RF04 | Admitir entrada directa y botones de ajuste. Registrar tipo, peso, unidad, repeticiones y notas opcionales. Aceptar coma o punto decimal sin miles. Rechazar negativos, valores ambiguos y repeticiones que no sean enteros positivos. |
| RF05 | Elegir kg o lb en cada serie y bajada. Una entrada nueva sin referencia empieza en la preferida. Cambiar la etiqueta de una carga en edición conserva el número y muestra la equivalencia antes de guardar. Cambiar la preferencia global conserva la entrada original y recalcula las vistas. |
| RF06 | Diferenciar calentamiento y efectiva. Vincular cada bajada en orden a una efectiva previa del mismo ejercicio. Al borrar la serie madre, advertir cuántas bajadas se eliminarán y pedir confirmación. |
| RF07 | Guardar cada serie antes de mostrar éxito. Permitir editar, eliminar, pausar y reanudar. Si existe una sesión abierta, ofrecer retomarla antes de crear otra. Finalizar parcialmente con al menos una serie o descartar con confirmación. |
| RF08 | Tras una efectiva, iniciar descanso configurable si está activo. Permitir ±15 segundos, omitir y mostrar el siguiente objetivo. Al añadir una bajada, suspender el descanso y reiniciarlo al cerrar el bloque. |
| RF09 | Al finalizar, mostrar tiempo activo incluyendo descansos y excluyendo pausas, volumen, ejercicios realizados, series efectivas y nuevos récords. Una sesión con solo calentamientos muestra cero efectivas. |
| RF10 | Consultar sesiones finalizadas por ejercicio, rutina y semana, mes o año. Indicar unidad preferida en gráficas y preservar unidades originales en el detalle. Mostrar repeticiones y fecha al seleccionar un punto. |
| RF11 | Mostrar mapa anterior y posterior por periodo, con leyenda y lista numérica. Al seleccionar un grupo, abrir ejercicios y series que explican su total. |
| RF12 | Exportar TXT legible o CSV por intervalo, rutina y ejercicio. Vista previa con recuento, filtros y opciones de calentamientos, bajadas y notas. Compartir únicamente tras acción explícita. |
| RF13 | Crear respaldo JSON versionado y restaurarlo localmente. Validar antes de modificar, presentar recuentos y solicitar confirmación para reemplazar. Conservar los datos previos si se cancela o falla. |
| RF14 | Corregir una sesión finalizada desde Historial y recalcular métricas y récords posteriores del ejercicio afectado. Impedir que editar la plantilla cambie una sesión pasada. |

## Reglas de cálculo propuestas

- Usar el [modelo de datos](05-Data-Model.md) para equivalencias, volumen y récords. Los calentamientos quedan separados del volumen principal, los récords y el mapa.
- Graficar por sesión la mayor carga efectiva comparable. En empate mostrar la de más repeticiones. Ofrecer también repeticiones a carga fija. No interpolar sesiones ausentes como ceros.
- Agrupar según fecha local de inicio registrada. Semana de lunes a domingo, mes y año de calendario. Incluir ambos días del filtro.
- Sin datos, mostrar «Todavía no hay series efectivas en este periodo» y permitir cambiar el filtro. No declarar un récord por falta de referencia.

## Requisitos de calidad

| ID | Umbral propuesto de aceptación |
|---|---|
| RN01 | Completar el recorrido de perfil a archivo local en modo avión, sin pedir permisos de Salud. |
| RN02 | Mostrar confirmación de guardado en menos de 500 ms en el percentil 95 de 100 registros con 10 000 series precargadas en el iPhone de referencia. |
| RN03 | Mantener las acciones principales accesibles con VoiceOver y texto ampliado en modo oscuro. |
| RN04 | Evitar datos personales en registros técnicos. Ocultar notas por defecto en informes y eliminar temporales de la app al finalizar o cancelar la acción de compartir. |
| RN05 | Si falla el guardado, mantener los valores visibles, ofrecer reintento y evitar duplicados. Tras reiniciar, recuperar el último estado confirmado. |
