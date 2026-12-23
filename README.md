# PRStack

**Cada repetición cuenta. Cada récord importa.**

Aplicación de fuerza e hipertrofia para iPhone en desarrollo. El objetivo es registrar una serie en segundos y entender el progreso incluso cuando el gimnasio mezcla mancuernas en kg y lb.

![Vista de la rutina, registro de series y exportación](Diseno/PRStack-v2/Pantallas.png)

## Ejecutar la versión inicial

La plantilla SwiftUI muestra «Hello, world!». Se comprobó su ejecución en un iPhone 16 Pro Max con Xcode 27.3. Las imágenes muestran el diseño previsto para futuras entregas.

1. Abre [PRStack.xcodeproj](PRStack/PRStack.xcodeproj) en Xcode 27.3 o compatible.
2. En el destino PRStack, abre **Signing & Capabilities** y elige tu propio equipo de desarrollo. Usa un identificador de aplicación único para tu equipo.
3. Selecciona un iPhone con iOS 18 o posterior, emparejado y con modo de desarrollador activo. Pulsa **⌘R**.

## Documentación · versión 0.1

Empieza con el producto y la interfaz. Después revisa las reglas de cálculo y los ejemplos de prueba. Los documentos describen el comportamiento previsto.

| Documento | Pregunta que resuelve |
|---|---|
| [01 · PRD](docs/01-PRD.md) | ¿Qué problema resolvemos y qué entra en la primera versión? |
| [02 · SRS](docs/02-SRS.md) | ¿Qué debe ocurrir al registrar, convertir, editar o exportar? |
| [03 · Sistema de diseño](docs/03-Design-System.md) | ¿Qué conservamos de las maquetas y qué falta ajustar? |
| [04 · Arquitectura](docs/04-Architecture.md) | ¿Dónde viven las reglas y cómo se guarda una sesión? |
| [05 · Modelo de datos](docs/05-Data-Model.md) | ¿Qué queda guardado cuando cambian las unidades o la rutina? |
| [06 · Decisiones técnicas](docs/06-ADRs.md) | ¿Qué está confirmado y qué se propone? |
| [07 · Hoja de ruta](docs/07-Roadmap.md) | ¿En qué orden entregar y validar el producto? |
| [08 · Estrategia Git](docs/08-Git-Strategy.md) | ¿Cómo colaborar y publicar sin exponer datos personales? |
| [09 · Estrategia de pruebas](docs/09-Testing-Strategy.md) | ¿Cómo comprobar cada requisito? |

## Acuerdos

Español, modo oscuro negro y azul, ilustraciones anatómicas V2, iPhone 16 Pro Max como dispositivo de referencia, Swift y SwiftUI con SwiftData local sin backend inicial. La unidad preferida es editable y cada serie admite su propia unidad. Las gráficas se expresan en la preferida.

## Decisiones para revisar

- [ ] Confirmar si el volumen principal incluye las bajadas de los drop sets. Se propone incluirlas y desglosarlas.
- [ ] Confirmar si el mapa cuenta solo el grupo principal de cada ejercicio. Se propone mostrar los secundarios como contexto.
- [ ] Validar el registro por mancuerna y la comparación de récords del [modelo de datos](docs/05-Data-Model.md).
- [ ] Revisar la prioridad de PDF, Apple Watch y otras funciones posteriores en la [hoja de ruta](docs/07-Roadmap.md).

El resto de los detalles de implementación, métricas y plazos de entrega son propuestas de diseño. Los ejemplos son ficticios. Las pruebas descritas aún no se han ejecutado en iOS.
