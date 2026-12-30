# ZeldGlyph · Gobernanza de la línea independiente

**TR-02.8 · Transición documental, sin efectos sobre la configuración de GitHub**

Zeldslayer mantiene la línea de producto. Las decisiones sobre alcance, nombre, derechos y publicación deben distinguirse de las revisiones técnicas. La atribución histórica reconoce la procedencia sin atribuir a los autores anteriores responsabilidad por el producto nuevo.

## Ramas y responsabilidades

| Referencia | Finalidad | Límite |
|---|---|---|
| main | Integración del desarrollo independiente | La aceptación de un diseño no implica permiso para fusionarlo |
| master | Referencia de TypeRip en 4208b4b | Preservar su contenido. La regla TR-Historical-Master se verificó en TR-02.4 |
| docs/tr-02-1 | Cinco documentos del PR #1 | Mantener el alcance revisado. La identidad nueva se entrega aparte |
| docs/tr-02-7 | Documentación de ZeldGlyph y símbolo H1-1-M | Revisar por separado del PR #1 |
| legacy-4208b4b | Etiqueta anotada histórica prevista | No citarla como publicada mientras RG01 esté abierta |

La dirección [zeldslayer/typerip](https://github.com/zeldslayer/typerip) y la relación de fork se conservan durante esta ejecución. TR-D22 aprueba el destino futuro `zeldslayer/ZeldGlyph`. El cambio de dirección requiere una operación posterior. Los documentos previos mantienen sus nombres originales para que las referencias sigan siendo verificables.

## Revisión de cambios propuesta

1. Identificar qué decisión se ejecuta y qué archivos afecta. Mantener separados cambios de identidad, cambios de comportamiento y cambios de derechos.
2. Antes de incorporar una pieza ajena, comprobar autoría, versión y alcance del permiso. Registrar exclusiones y obligaciones de aviso. Una procedencia dudosa requiere revisión antes de su reutilización.
3. Revisar la diferencia contra la base declarada. Para una modificación exclusivamente documental, comprobar enlaces, terminología, alcance de licencias y ausencia de datos personales o secretos.
4. Registrar el resultado y las reservas. La fusión, la publicación de versiones y el cambio de nombre del repositorio son acciones separadas.

## Transición propuesta

La identidad aprobada se presenta en esta carpeta. En el historial, TypeRip conserva su grafía. No se harán reemplazos automáticos en documentos previos. Un eventual cambio de dirección deberá examinar enlaces, remotos, integraciones y documentación de terceros. TR-D23 establece versionado independiente. TR-02.7 identifica una fase documental.

## Versionado · TR-D23

Se adopta [SemVer 2.0.0](https://semver.org/) para el producto, con 0.1.0 como primera versión prevista. No se ha emitido una versión. Antes de publicar, identificar el contrato público y documentar cambios incompatibles durante 0.x.

| Término | Qué identifica | Ejemplo de cambio |
|---|---|---|
| Producto | Entrega de escritorio | Una corrección visual puede cambiar solo el producto |
| Esquema | Estructura y significado del informe JSON | Eliminar un campo obligatorio rompe la lectura previa |
| Motor | Componente de análisis y reglas de diagnóstico | Corregir una validación puede cambiar el dictamen con el mismo esquema |

Registrar por separado las versiones de esquema y motor de cada entrega. Sus números iniciales quedan por especificar. La fase TR-02.7 y el commit histórico no son versiones del producto.

## Reservas

RG01 queda abierta según el último control documental de TR-02.5. RG02 sigue cerrada según TR-02.4. R01–R10 y T01–T14 se conservan en el anexo interno. RF08, RN01 y RN05 continúan condicionados. No se declara compatibilidad, estabilidad, titularidad ni distribución por aprobar una identidad.
