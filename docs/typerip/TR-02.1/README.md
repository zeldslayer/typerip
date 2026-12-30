# TypeRip · TR-02.1

Especificación documental del producto de escritorio Windows. La aplicación prevista permite inspeccionar, validar y comparar fuentes locales sin conexión. El único archivo de salida previsto es un informe JSON solicitado por el usuario. El código histórico en [4208b4b](https://github.com/zeldslayer/typerip/commit/4208b4bbc0d797a814557770c123711d15626222) se conserva como referencia. Estas funciones describen el producto previsto y no certifican el comportamiento de ese código.

El corte de TR-D01 tiene como árbol raíz `936aad55e97c7e7f905b8637317ad50fd2d627a3`. El [README histórico](../../../README.md) describe TypeRip. ZeldGlyph es la línea independiente a la que se aplica esta especificación.

- [Identidad y gobernanza de ZeldGlyph](https://github.com/zeldslayer/typerip/blob/6bec6ef1770f1aa4e37dabeea7d461e1a41ac2fa/docs/zeldglyph/README.md) · Corte de TR-02.8. Ver las revisiones en el [PR #2](https://github.com/zeldslayer/typerip/pull/2).
- [Decisiones](DECISIONES.tsv) recoge TR-D01–TR-D19 y distingue su registro original.
- [Arquitectura](ARQUITECTURA.md) delimita los cuatro módulos y sus responsabilidades.
- [Requisitos](REQUISITOS.tsv) conserva los 16 requisitos funcionales y seis no funcionales. Leer conjuntamente el criterio de origen y la precisión de TR-02.1. En caso de ambigüedad prevalece la precisión de esta revisión.
- [Glosario](GLOSARIO.md) define las identidades, los resultados y las evidencias.

Hay tres criterios aún condicionados. RF08 y RN05 requieren referencias y condiciones de comparación. RN01 depende del entorno y los límites de recursos. La especificación no acredita que se hayan superado pruebas, subsanado alertas o autorizado la redistribución del código histórico.
