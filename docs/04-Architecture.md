[Índice](../README.md) / 04

# Arquitectura · Aplicación local para iOS

**Decisión base.** Swift, SwiftUI y SwiftData en el dispositivo. **Propuesta.** Una aplicación con módulos lógicos por función, MVVM en presentación y casos de uso para las reglas compartidas. Empezar con un solo destino de aplicación y extraer paquetes cuando aporten aislamiento comprobable.

```mermaid
flowchart TD
    App[Composición de la app] --> UI[SwiftUI y modelos de vista]
    App --> Data[Adaptadores SwiftData y archivos]
    UI --> UC[Casos de uso]
    UC --> Domain[Dominio y protocolos]
    Data --> Domain
    Data --> Store[(Almacén local)]
    Data --> Files[TXT CSV JSON]
```

## Responsabilidades

| Área | Responsabilidad | Límite |
|---|---|---|
| App | Construir dependencias e inyectar reloj y repositorios | Sin cálculos deportivos |
| Features | Inicio, Rutinas, Entreno, Progreso y Perfil. Estado de pantalla y navegación | Sin consultas directas al almacén |
| Domain | Carga, serie, sesión, reglas de conversión, volumen y récords | Swift independiente de vistas y persistencia |
| UseCases | Iniciar sesión, registrar serie, finalizar, consultar progreso y restaurar | Depender de protocolos del dominio |
| Data | Traducir modelos persistentes, consultar, guardar, migrar y producir archivos | Sin decisiones de interfaz |
| DesignSystem | Colores, tipos, botones y componentes accesibles | Sin conocimiento del historial |

Usar estructuras para valores como carga y unidad. Reservar clases para objetos con identidad y ciclo de vida, como los modelos de vista y entidades persistentes. Los protocolos se justifican en límites que deban sustituirse en pruebas, por ejemplo el reloj y el repositorio de sesiones.

## Recorrido de una escritura

1. La vista captura texto y unidad. El modelo de vista conserva el borrador y asigna un identificador estable al intento.
2. RegistrarSerie valida y construye la serie vinculada a la sesión. Un único responsable serializa las escrituras del entrenamiento.
3. El adaptador guarda serie, posición y estado de descanso en una operación lógica. Un reintento con el mismo identificador devuelve el resultado ya guardado.
4. Solo después de confirmar, la pantalla actualiza totales y ofrece descanso. Si hay un fallo, revierte cambios pendientes del contexto y conserva el borrador.
5. Al volver a abrir, consultar la sesión activa y reconstruir el reloj desde su vencimiento. En pausa se conserva el tiempo restante. Si ya venció, pasar a la siguiente serie.

## Lecturas, fallos y evolución

- Calcular métricas desde las series originales. Cambiar la preferencia invalida las vistas formateadas. Editar una serie obliga a recalcular la historia del ejercicio desde la fecha afectada.
- Aislar la interfaz en el actor principal. Pasar identificadores y valores entre tareas. Generar informes extensos fuera del hilo de interfaz desde una lectura coherente.
- Para restaurar, validar versión, claves, referencias y cantidades en un almacén provisional. Conservar el anterior hasta validar la reapertura del nuevo. Ante una migración fallida ofrecer recuperación sin reiniciar los datos.
- Mantener una única fuente local de datos. Un futuro servicio remoto necesitará políticas de identidad, sincronización, conflictos y privacidad antes de activarse.
- Inyectar repositorios en memoria, reloj controlable y destino temporal de archivos en pruebas. Registrar solo operación, duración y código de fallo.

Ver [modelo de datos](05-Data-Model.md) y [decisiones](06-ADRs.md).
