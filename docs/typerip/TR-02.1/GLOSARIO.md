# Términos de TypeRip

- **Archivo**. Secuencia original de bytes de una entrada. El nombre, la ruta y la extensión no identifican su contenido.
- **Cara**. Diseño identificable dentro del archivo. Su clave combina la huella del archivo y el índice interno. Una familia agrupa caras para mostrarlas y nunca determina identidad.
- **Instancia**. Una cara con coordenadas concretas de variación. Una instancia distinta no implica otro archivo.
- **Cobertura declarada**. Correspondencia entre un punto de código y un glifo útil según el mapa de caracteres. No demuestra la composición de una secuencia.
- **Composición**. Selección y colocación de glifos para texto, dirección, escritura, idioma, funciones y coordenadas determinados. Una fuente de sustitución no cuenta como resultado de la cara analizada.
- **Validación estructural**. Comprueba si se puede interpretar el contenido dentro de los límites admitidos. No habilita por sí sola su uso.
- **Validación funcional**. Contrasta la composición para una muestra concreta. Un resultado favorable se limita al perfil, texto, versión de motor y condiciones declarados.
- **Procedencia**. Origen conocido o declarado del archivo. **Permiso** expresa qué operación se ha documentado sobre qué versión. Un aviso interno de licencia se registra como indicio.
- **Lote**. Conjunto de entradas solicitadas en una operación. Dos entradas idénticas se contabilizan dos veces aunque compartan análisis.
- **Hallazgo**. Resultado observado con alcance, causa y evidencia. Una reserva heredada permanece abierta hasta una revisión posterior explícita.
- **Entrada**. Selección individual, distinguida por lote y ordinal aun cuando comparta bytes con otra.
- **Perfil**. Condiciones de composición y comparación junto con la referencia aplicable. En esta versión no se seleccionan instancias variables.
- **No admitida**. Entrada fuera del soporte de la versión. No implica corrupción.
- **No evaluable**. Dictamen sin evidencia suficiente para una dimensión. No constituye conformidad.
