[Índice](../README.md) / 05

# Modelo de datos · Esquema lógico propuesto

Cada entidad tiene UUID estable. Las fechas de sesión conservan instante y zona de inicio. Los nombres y unidades de ejemplo pertenecen a datos ficticios.

```mermaid
erDiagram
    Perfil ||--o{ Rutina : organiza
    Rutina ||--|{ VersionRutina : conserva
    VersionRutina ||--|{ Dia : contiene
    Dia ||--o{ EjercicioPlan : ordena
    Ejercicio ||--o{ EjercicioPlan : identifica
    Dia ||--o{ Sesion : origina
    Sesion ||--o{ EjercicioRealizado : registra
    Ejercicio ||--o{ EjercicioRealizado : identifica
    EjercicioRealizado ||--o{ Serie : contiene
    Serie ||--o{ Bajada : agrupa
```

## Diccionario mínimo

| Entidad | Campos principales | Regla |
|---|---|---|
| Perfil | alias opcional, enfoque, unidadPreferida, días, descansoPorDefecto | Una persona local en 1.0 |
| Rutina y VersionRutina | nombre, archivada, número, creadaEn, vigenteDesde | Número único por rutina. Mantener versiones usadas |
| Dia | posición, nombre, grupos elegidos | Orden único por versión |
| Ejercicio | nombre, variante, equipo, grupoPrincipal, secundarios, modalidadCarga, archivado | Distinguir máquinas y variantes |
| EjercicioPlan | orden, ejercicioID, seriesObjetivo, repsObjetivo, descansoSegundos | Plantilla editable antes de usar |
| Sesion | diaID, inicio, zona, fin, estado, pausaDesde, pausaAcumulada, vencimientoDescanso, descansoRestante, notas | Solo una activa o pausada. Las finalizadas guardan fin |
| EjercicioRealizado | ejercicioID, ordenReal, nombre, equipo, modalidad, grupo y secundarios copiados, pesoCorporal opcional con unidad | Congelar contexto aunque cambie el catálogo |
| Serie | posición, tipo, valorOriginal, unidadOriginal, reps, fecha, RIR opcional, notas | Tipo calentamiento o efectiva |
| Bajada | serieID, orden, valorOriginal, unidadOriginal, reps | Solo bajo una efectiva del mismo ejercicio |

Archivar elementos referenciados. Eliminar una sesión elimina únicamente sus ejercicios realizados, series y bajadas. Cambiar de rutina conserva el historial. Las métricas son derivadas y se pueden reconstruir.

## Contrato de unidades

Guardar decimal original y unidad en cada registro. Usar aritmética decimal. Para comparar, convertir a kg con el factor exacto **1 lb = 0,45359237 kg**. Para mostrar en lb dividir los kg entre el mismo factor. Sumar antes de redondear. Mostrar hasta dos decimales en gráficas y conservar el valor introducido en el detalle. No reescribir el histórico al cambiar la preferencia.

| Registro por mancuerna | Carga comparable en kg por mano | Volumen con dos mancuernas |
|---|---:|---:|
| 30 kg × 10 | 30 | 600 kg |
| 65 lb × 8 | 29,48350405 | 471,7360648 kg |
| Bajada de 40 lb × 6 | 18,1436948 | 217,7243376 kg |

El ejemplo produce **2 series efectivas, 1 bajada y 1 289,46 kg** de volumen. Un calentamiento adicional de 10 kg × 12 figuraría aparte. La gráfica de carga máxima muestra 30 kg por mano o 66,14 lb según preferencia.

## Modalidad y métricas

| Modalidad | Carga para volumen por repetición |
|---|---|
| Barra | Total registrado incluyendo la barra |
| Dos mancuernas simultáneas | Peso por mano multiplicado por dos |
| Máquina | Carga indicada. Comparar solo la misma variante |
| Unilateral | Peso por lado multiplicado por sus repeticiones al calcular volumen. Registrar cada lado por separado si se habilita |
| Peso corporal o asistencia | Propuesta futura de masa corporal de la sesión más lastre o menos asistencia. Si falta la masa, omitir volumen e indicar dato incompleto |

- Volumen principal propuesto = suma de carga total por repetición × repeticiones de efectivas y bajadas. Mantener subtotales. El mapa suma una vez cada efectiva al grupo principal.
- Un récord de carga supera la mejor carga previa del mismo ejercicio, variante y modalidad. El récord de repeticiones exige misma carga y más repeticiones. Comparar valores normalizados sin redondeo de pantalla. La primera marca es referencia. Excluir calentamientos y bajadas.
- Un cambio de unidad visual nunca produce un récord. Si una sesión supera varias veces la misma marca, destacar solo su mejor resultado por categoría.

## Intercambio y recuperación

TXT ordenado por fecha y ejercicio, con contexto de carga, series y bajadas anidadas. [Ejemplo ficticio](../Diseno/PRStack-v2/Ejemplo.txt).

CSV UTF-8 con punto decimal, campos de texto entrecomillados cuando proceda y una fila por serie o bajada. Proteger texto libre que pueda interpretarse como fórmula al abrirlo en una hoja de cálculo. Encabezado base propuesto:

```text
sesion_id,fecha_local,rutina,version,dia,orden,ejercicio_id,ejercicio,modalidad,registro_id,serie_madre_id,tipo,peso_original,unidad_original,reps,peso_preferido,unidad_preferida
```

Añadir notas solo si se solicitan. JSON de respaldo completo con versión de esquema, fecha, perfil, catálogo, rutinas y sesiones, incluidos identificadores y relaciones. Advertir que contiene datos privados. Rechazar versiones desconocidas y referencias rotas antes de reemplazar el almacén.
