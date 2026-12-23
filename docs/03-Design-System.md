[Índice](../README.md) / 03

# Sistema de diseño · PRStack

**Cada repetición cuenta. Cada récord importa.** La interfaz inicial usa español y modo oscuro fijo. El iPhone 16 Pro Max es la referencia para revisar alcance del pulgar, teclado y lectura durante el entrenamiento.

![Logotipo, icono, paleta y tipografía](../Diseno/PRStack-v1/Identidad.png)

## Identidad y componentes básicos

Usar PR en blanco y Stack en azul. El símbolo de tres discos apilados puede aparecer solo en el icono. Mantener la proporción de la marca original y evitar recargar la pantalla de registro con elementos decorativos.

| Uso | Valor de referencia | Aplicación |
|---|---|---|
| Fondo | #09090B | Lienzo general |
| Superficie | #18181B | Tarjetas y bloques de series |
| Acción | #0A84FF | Selección, trazos y controles |
| Texto | #FFFFFF y #A1A1AA | Datos principales y contexto |
| Éxito | #30D158 | Marca de serie guardada acompañada de texto accesible |
| Tipografía | SF Pro, estilos dinámicos | Título 34 pt, sección 22, cuerpo 17, apoyo 15, reloj 64 con cifras monoespaciadas |
| Geometría | Base de 4 pt | Márgenes de 16, separación de 8 a 16, radios de 16, acciones principales de 56 pt |

Objetivos propuestos de contraste de 4,5 a 1 en texto normal y 3 a 1 en texto grande. Para etiquetas pequeñas sobre azul brillante usar texto oscuro o un fondo azul más oscuro. Verificar el contraste de los componentes finales. Área táctil mínima propuesta de 44 × 44 pt.

## Navegación

**Inicio** abre el día sugerido y permite cambiarlo. **Rutinas** contiene el editor y el selector muscular. **Progreso** reúne historial, gráficas, mapa y exportación. **Perfil** permite cambiar preferencias y gestionar respaldos. En una sesión activa se ocultan las pestañas y se ofrece pausar. Al salir, Inicio muestra «Retomar entreno».

![Inicio, entrenamiento y gráfica conceptual](../Diseno/PRStack-v1/Pantallas.png)

## Componentes de sesión

![Referencia principal para anatomía, registro y exportación](../Diseno/PRStack-v2/Pantallas.png)

| Componente | Interacción y estados |
|---|---|
| Selector de tipo | Calentamiento o Efectiva. Mostrar recuentos separados. Al pasar a efectiva, conservar el calentamiento plegado. |
| Control de carga | Botones − y +, número editable y selector kg/lb junto al valor. Ejemplo «65 lb ≈ 29,48 kg». Mostrar «por mano» cuando corresponda. |
| Completar serie | Inactivo si faltan datos, bloqueado durante el guardado, marca y vibración opcional tras confirmación. En error, «No se guardó · Reintentar». |
| Añadir drop set | Indentar cada bajada debajo de la serie madre. Mostrar unidad propia y acción «Terminar drop set». |
| Exportar | Mostrar periodo, rutina, formatos y alcance antes de compartir. Notas desactivadas inicialmente aunque la ilustración las muestre activas. |

![Distribución de selector y mapa](../Diseno/PRStack-v3/Selector-y-mapa.png)

**Corrección aprobada.** Conservar la distribución de V3 y sustituir sus trajes por ilustraciones anatómicas V2. Usar vista posterior para tríceps y anterior para bíceps. En el selector marcar Rutinas como pestaña activa. Evitar sumar una categoría general de piernas junto con sus subgrupos. Selección con borde y marca. En el mapa usar intervalos 0, 1–4, 5–8 y 9+ con totales escritos. Indican series, sin interpretar recuperación.

![Descanso y resumen con récords](../Diseno/PRStack-v3/Descanso-y-records.png)

El reloj conserva el tiempo numérico además del anillo. VoiceOver anuncia el final y permite consultar el tiempo sin leer cada segundo. El resumen muestra el cambio respecto a la marca previa. Sin récords, destacar el trabajo realizado y ocultar el trofeo. Respetar movimiento reducido, permitir desplazamiento con texto grande y evitar que el teclado tape «Completar serie».

Las imágenes son referencias de diseño. La implementación requerirá componentes nativos y recursos anatómicos individuales revisados.
