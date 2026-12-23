[Índice](../README.md) / 08

# Estrategia Git · Portafolio personal

**Destino acordado.** Repositorio público en la cuenta personal de GitHub. **Propuesta.** Nombre PRStack, rama principal main y revisión mediante pull requests breves. Este documento describe el proceso futuro.

## Primer envío

1. Revisar los archivos y las capturas. Reemplazar datos reales por ejemplos ficticios y confirmar derechos de publicación de los recursos. Elegir una licencia antes de conceder permisos de reutilización.
2. Preparar exclusiones para archivos de usuario de Xcode, DerivedData, datos SwiftData y auxiliares, carpetas de exportación local, archivos de firma, secretos y configuración privada. Mantener los ejemplos sintéticos en una carpeta explícita.
3. Revisar los archivos preparados, el historial completo y la identidad pública del autor. Confirmar cuenta y destino antes del primer envío. Una exclusión posterior no borra el historial.
4. Publicar la documentación revisada, indicar el estado del producto y añadir instrucciones de compilación cuando exista un proyecto ejecutable.

## Flujo habitual

- Abrir una incidencia con el requisito y el resultado esperado. Ejemplo «RF05 · Cambiar kg por lb en una serie».
- Crear una rama corta desde main, por ejemplo `codex/unidad-por-serie`. Evitar mantener una rama de desarrollo permanente mientras haya un solo responsable.
- Agrupar cambios por propósito. Ejemplos de commits: `feat(entreno): permitir lb por serie`, `test(metricas): verificar volumen mixto`, `docs(adr): registrar regla de redondeo`.
- Abrir un pull request en borrador con alcance, capturas sintéticas, pruebas, impacto en esquemas y plan de reversión. Revisar el diff aunque el autor sea el único colaborador.
- Integrar con squash tras superar las comprobaciones. Eliminar la rama ya integrada. Para corregir una entrega publicada, revertir el cambio mediante otra revisión sin reescribir main.

## Integración continua y releases

Durante la fase documental, validar enlaces y archivos incluidos. Cuando exista Xcode, proponer GitHub Actions en macOS con versión de Xcode y simulador declarados, compilación sin firma de distribución y pruebas de dominio, persistencia e interfaz. Usar permisos mínimos de lectura y únicamente datos de prueba. No publicar respaldos ni registros personales como artefactos.

Etiquetar hitos estables como `v0.3.0`. Incrementar parche para correcciones, versión menor para capacidades compatibles y mayor para cambios incompatibles del contrato público. Versionar el respaldo independientemente. Cada entrega incluye cambios, pasos de prueba, limitaciones y plan de migración. Verificar compatibilidad del almacén antes de volver a una compilación anterior.
