# ZeldGlyph · Alcance de licencias

**Política ratificada en TR-D24. No concede una licencia nueva sobre el repositorio.**

TR-D02 limita la reutilización a material con derechos acreditados. TR-D03 establece MIT para desarrollo propio con procedencia verificada. TR-D24 delimita los términos por pieza.

| Material | Tratamiento actual | Antes de distribuir |
|---|---|---|
| Código nuevo propio | MIT condicionada | Verificar autoría, titular, año y alcance. Adjuntar el texto MIT completo y su aviso a las piezas cubiertas |
| src/scripts/typerip.js | El README del corte cita WTFPL para typerip.js | Verificar correspondencia de la pieza reutilizada y preservar el aviso literal. La versión de la licencia no se especifica en esa línea |
| Vue, estilos, configuración y documentación heredada | Cobertura general sin acreditar | Cotejar permisos por pieza o excluir de la nueva distribución |
| Logotipos y favicon originales | Sin permiso independiente acreditado | No incorporarlos al símbolo nuevo |
| Dependencias y recursos externos | Condiciones particulares | Revisar las versiones efectivamente distribuidas, incluidos componentes incorporados indirectamente y avisos exigidos |
| Fuentes y muestras | Derechos propios de cada recurso | Documentar operaciones permitidas, modificación, inclusión y redistribución por separado |
| Documentación original nueva | CC BY 4.0 aprobada como política, pendiente de aplicación por archivo | Delimitar documentos y exclusiones, autoría, enlace de licencia e indicación de cambios |
| Nombre y símbolo nuevos | Marca reservada, sin declaración de registro | Revisar disponibilidad por territorio y uso. El nombre del mantenedor no acredita por sí solo titularidad o registro |

## Aplicación por archivo

Mantener una relación de rutas cubiertas y excluidas, con un texto íntegro de licencia por cada licencia aplicable y avisos específicos. No publicar un LICENSE global que sugiera MIT para todo el árbol mixto. El documento de atribución histórica se conserva aunque no se reutilice el código previo.

TR-D24 aprueba la política. Este texto no otorga por sí mismo una licencia CC BY 4.0. Son candidatos los aportes propios de los cinco documentos Markdown de esta carpeta. Los documentos de `docs/typerip/TR-02.1/` del PR #1 quedan fuera de esta aplicación inicial. Su eventual incorporación requiere revisar cada archivo y delimitar expresamente los aportes cubiertos. Antes de concederla, confirmar titularidad, identificar el crédito, delimitar exclusiones y añadir un aviso explícito con enlace a la licencia. En adaptaciones indicar los cambios y conservar la atribución. Los derechos de marca quedan separados. Los símbolos y recursos gráficos están excluidos de la licencia documental. En esta fase no se distribuye software ni se activa una licencia general.

Los dos SVG de [identidad](IDENTIDAD.md) representan la misma marca. Para RN03 se distingue el estudio del recurso final. El estudio H1-1 utilizó directamente el contorno de la Z de Playfair Display Regular Italic, versión 1.203, de The Playfair Display Project Authors ([proyecto de origen](https://github.com/clauseggers/Playfair-Display), SIL OFL 1.1). El maestro `ZG-H1-1-M.svg` se redibujó con curvas propias a partir del estudio, sin la barra transversal. Su destino en este corte es la documentación de identidad. La lámina reproduce ese maestro a cuatro escalas. Ambos contienen trazados vectoriales sin archivos de fuente ni recursos externos. Se excluyen de MIT y de CC BY 4.0 conforme a TR-D24.

## Referencias

- [README histórico de TypeRip, líneas 47–48](https://github.com/zeldslayer/typerip/blob/4208b4bbc0d797a814557770c123711d15626222/README.md#L47-L48)
- [Open Source Initiative · MIT](https://opensource.org/license/mit)
- [Creative Commons · CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode.es)
