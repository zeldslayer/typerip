# Arquitectura consolidada de TypeRip · TR-02.1

## Alcance y decisiones

Aplicación local modular para escritorio Windows. Una sesión abre archivos seleccionados explícitamente, analiza su contenido en solo lectura, permite comparar dos caras y exporta voluntariamente un informe JSON. La sesión funciona sin conexión desde el primer arranque. Se excluyen directorios vigilados, instalación de fuentes, biblioteca persistente, cuentas, servidor, proveedores remotos, edición, conversión, ZIP de fuentes y PDF. No se eligen todavía tecnologías, empaquetado ni versiones de Windows.

Se admiten TTF y OTF estáticos de una sola cara con contornos TrueType o CFF. Las variables se identifican sin evaluar instancias. WOFF, WOFF2, TTC, OTC y CFF2 quedan fuera del soporte completo. La detección se limita a lo que pueda identificarse con seguridad. La ausencia de una tabla obligatoria en un formato admitido es un fallo estructural. No se declara daño por el mero hecho de encontrar un formato excluido.

## Contratos de los cuatro módulos

| Módulo | Entrada | Salida y responsabilidad | Límite |
|---|---|---|---|
| Presentación | Acciones del usuario y vistas de sesión | Elegir archivos y destino, mostrar progreso, resultados y diferencias, cancelar y recuperar el foco | No interpreta bytes ni deriva permisos |
| Sesión | Selección, perfil, órdenes y resultados identificados | Coordina lote, asigna identidades, mantiene dos vistas, prepara informe y ordena guardado | No analiza tablas, conserva biblioteca ni permite una segunda terminación |
| Entrada y salida local | Selección explícita o destino elegido y documento ya filtrado | Entrega bytes acotados e identidad opaca. Guarda únicamente JSON y protege originales y destinos anteriores | Único acceso a archivos de usuario. Lectura de fuentes sin escritura. Sin red |
| Motor tipográfico | Contenido limitado, perfil, identificador y límites | Identifica, valida, compone y devuelve métricas, vista segura y diagnósticos | Interrumpible y aislado, sin red ni acceso general al disco. El archivo sin validar no se entrega al renderizador de la interfaz |

La ampliación del nombre de Entrada a Entrada y salida local explicita dónde se realiza el guardado. Sesión sigue siendo responsable de RF16. Distribución es un control previo a entrega del producto, no un quinto módulo. El mecanismo de aislamiento queda abierto. Una tarea en segundo plano no prueba por sí sola que el motor esté aislado.

## Recorrido y fallos

1. La presentación solicita un lote. Una selección vacía no lo crea. Sesión asigna un ordinal por entrada. El acceso local lee contenido limitado y evita pasar rutas al motor. El análisis y la huella corresponden a la misma lectura completa. Ante lectura incompleta no se atribuye identidad válida.
2. El motor distingue tipo, estructura y soporte. Solo un archivo de tipo admitido y estructura apta pasa a composición. Los diagnósticos se refieren a la entrada correcta. Un fallo no invalida otras entradas.
3. Cada entrada pasa de pendiente a en análisis y termina una vez en completada, no admitida, fallida o cancelada. También puede cancelarse antes de comenzar. Una estructura inválida implica fallida. Una fuente válida con caracteres ausentes puede quedar completada con hallazgos.
4. La suma de los cuatro recuentos terminales coincide con las entradas. Todas completadas dan lote completo. Todas canceladas dan lote cancelado. Si hay completadas y otras categorías, el lote es parcial. Si no hay completadas y no todas son canceladas, queda sin resultados útiles.
5. La cancelación conserva resultados terminales. Ante caída o límite excedido, Sesión registra el fallo de la entrada afectada y permite continuar. Los resultados se asocian a sesión, operación, entrada y revisión del perfil. Se descartan respuestas antiguas incluso al sustituir una cara.
6. La comparación usa dos vistas como máximo, sin restringir el lote a dos entradas. Ambas utilizan el mismo texto, tamaño, idioma, escritura, dirección y funciones. Si una función no está disponible se declara la diferencia. Cambiar perfil invalida la composición previa. No se aceptan sustituciones silenciosas.
7. Cerrar la sesión libera recursos y descarta muestras y resultados sin restauración automática. La aplicación no conserva una biblioteca ni inicia tráfico remoto. Este criterio se refiere a su propio almacenamiento, sin afirmar borrado forense del sistema operativo.

## Identidad, validación y privacidad

La identidad de archivo utiliza SHA-256 de los bytes completos. La identidad de cara añade el índice interno. Una entrada identifica una selección concreta, incluso si otra comparte bytes. Una coincidencia permite compartir cálculos, nunca autorizaciones o procedencias. Los nombres no determinan identidad.

| Dimensión | Estados | Regla |
|---|---|---|
| Estructura | Conforme, inválida, no evaluable | Sin conformidad no hay validación funcional |
| Función | Conforme al perfil, con diferencias, no evaluable | Sin referencia independiente mostrar observación sin certificar fidelidad |
| Evidencia de uso | Desconocida, declarada, acreditada para una operación, restringida | Los metadatos internos no conceden permisos por sí mismos |

El informe JSON incluye las versiones del esquema y del motor, el perfil, el identificador de entrada, la huella si procede, el índice, los estados, los códigos de diagnóstico y los totales.

RF16 y RN05 distinguen dos datos independientes. Para el perfil se registra su identificador público o, si es privado, solo la indicación «perfil privado». Por separado se indica si se omitió una muestra privada. Para un perfil público con texto privado se conserva el identificador público y se marca la omisión. Del texto privado solo se exportan métricas agregadas y una marca de reproducción limitada. La omisión del texto nunca sustituye al dato de perfil.

No exportar rutas, nombres de archivo, binarios, texto personal, secuencias que lo reconstruyan, metadatos libres, documentos de licencia, enlaces privados ni excepciones sin filtrar. La huella permite correlación entre informes. Advertirlo antes de guardar.

Guardar es una acción explícita. Se rechaza un destino que coincida con cualquier original incluso por alias. Si el destino ya existe se exige consentimiento para reemplazarlo. Si no puede garantizarse su protección, se cancela el guardado. Ante error se conserva el resultado en sesión y el archivo anterior intacto.

## Verificación pendiente

RF08 requiere muestras autorizadas con resultados de composición independientes. RN05 añade perfil, entorno y tolerancias. RN01 requiere equipo Windows de referencia, límites y regla de frontera. Las pruebas incluirán la pérdida del motor durante un lote, respuestas tardías, originales protegidos, informe parcial, marcadores privados y funcionamiento sin red. Estos casos están definidos documentalmente. Su ejecución queda pendiente.
