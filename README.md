# Escucha dicótica · Clínica Barajas · V1.17

Plantilla web del Test de Dígitos Dicóticos (TDD). Introduce las respuestas de cualquiera de las tres listas y descarga informes PDF A4 verticales. Permite generar cada informe con identidad de Clínica Barajas o en formato neutro, sin logo ni mención institucional.

[Abrir la aplicación](https://clinicabarajas.github.io/escucha-dicotica/)

## Uso

1. Introduce los datos de la evaluación; la identificación es opcional.
2. Selecciona una lista y su modalidad. Marca los dígitos reconocidos siguiendo las columnas verticales del cuadernillo: de arriba abajo y después en la columna siguiente. En atención focalizada, las marcas del oído no atendido son intrusiones.
3. Pulsa **Calcular informe** y confirma que has revisado los 27 ítems. Los dígitos sin marcar cuentan como 0.
4. Abre o descarga el PDF. Cada lista produce su propio informe; no es necesario realizar las tres.
5. Al completar las tres modalidades previstas se activa el **Informe 04**, que integra línea base, facilitación, supresión de intrusiones, asimetría y efecto de carga.
6. Pulsa **Nueva evaluación** para eliminar los datos de la sesión. Recargar o cerrar también los elimina.

El botón **Cargar ejemplo** introduce un caso clínico anonimizado con las respuestas de las tres listas, edad en el TDD, lateralidad e intensidades. En la pantalla principal y en los informes se identifica exclusivamente como **CASO DE EJEMPLO · ANÓNIMO**. Las fechas son sintéticas y solo sirven para calcular la edad. No añade nombre real, identificador, fechas reales, examinador ni observaciones, y no calcula los informes automáticamente.

La herramienta puntúa las respuestas del TDD. El apartado de materiales ofrece los audios oficiales para que el profesional administre cada lista y las plantillas A4 para el registro opcional en papel; la aplicación no controla el equipo ni las condiciones clínicas de presentación.

## Privacidad

El cálculo y la generación del PDF se ejecutan íntegramente en el navegador. No hay servidor de datos, registro, base de datos, analítica, cookies de la aplicación, localStorage, sessionStorage ni IndexedDB. Los datos solo permanecen en memoria durante la sesión. La política CSP bloquea conexiones salientes y envío de formularios. Los archivos de la aplicación se cargan del mismo alojamiento, sin dependencias de CDN.

El PDF descargado se conserva en el dispositivo del usuario. El alojamiento GitHub Pages registra datos técnicos de visita, como la IP, según su política; la aplicación no transmite las respuestas ni los datos del participante. Véase [GitHub Pages: recopilación de datos](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection).

El repositorio contiene código, audios y plantillas oficiales autorizados por AUDITIO EDICIONES, valores de referencia publicados, el logo y un caso clínico resumido y anonimizado de demostración. No contiene nombres, números de historia, fechas reales, centro de procedencia, profesionales, datos familiares, datos individuales de la muestra normativa ni credenciales.

## Cálculo y referencia

Cada lista contiene 81 dígitos por oído: 18, 27 y 36 en las tres dificultades. Los porcentajes globales y por dificultad, los pares solapados y las posiciones reproducen las fórmulas de la plantilla original. IL = (OD − OI) / (OD + OI) × 100; si ambas puntuaciones son cero, IL = 0. El IL solo se muestra en atención dividida.

El Informe 04 aplica el índice de cambio `100 × (AF − LB) / (AF + LB)` y presenta por separado la facilitación del oído atendido y la supresión del oído competidor. Para que la reducción de intrusiones sea visualmente positiva, el informe invierte el signo del índice original en las medidas de supresión. También ofrece el cambio bruto en puntos porcentuales, omisiones, selectividad y resultados por carga. Es una comparación intraindividual descriptiva y no aporta percentiles ni puntos de corte para atención focalizada.

Referencia: Zenker Castro F, Suárez Suárez M, Marro Cosialls S, Barajas de Prat JJ. **La evaluación del procesamiento auditivo central: el test de dígitos dicóticos.** Revista de Logopedia, Foniatría y Audiología. 2007;27(2):74–85. [doi:10.1016/S0214-4603(07)70076-1](https://doi.org/10.1016/S0214-4603(07)70076-1).

Referencia de aplicación clínica: Zenker Castro F, Fernández Belda R, Barajas de Prat JJ. **Test de dígitos dicóticos. Estudio de un caso.** Acta Otorrinolaringológica Española. 2008;59(10):503–505. [doi:10.1016/S0001-6519(08)75521-3](https://doi.org/10.1016/S0001-6519(08)75521-3).

Estudio original de modulación atencional: Gadea M, Espert R. **A comparison of the effects for sustained versus shifted attention on dichotic listening performance.** Laterality. 2009;14(3):315–328. [doi:10.1080/13576500802440707](https://doi.org/10.1080/13576500802440707).

Estudio original del ASI: Asbjørnsen AE, Bryden MP. **Auditory attentional shifts in reading-disabled students: quantification of attentional effectiveness by the Attentional Shift Index.** Neuropsychologia. 1998;36(2):143–148. [doi:10.1016/S0028-3932(97)00090-0](https://doi.org/10.1016/S0028-3932(97)00090-0). El Informe 04 no calcula el ASI ni utiliza sus puntos de corte.

Se utilizan las medias y DT de la tabla 1 para atención dividida, por edad, oído y dificultad. z = (resultado − media) / DT. El percentil estimado es 100 × Φ(z), bajo aproximación normal, redondeado al entero, con extremos <1 y >99. **No son percentiles empíricos, no han sido validados como baremo independiente y no equivalen a un diagnóstico.** La banda representa media ±1 DT, no un punto de corte.

La muestra publicada era diestra y se evaluó a 65 dB nHL. No se aplica esta referencia a atención focalizada ni automáticamente a personas siniestras o ambidiestras. Grupos de la tabla: 6–12, 13–17, 18–34, 35–59 y >60 años. No se extrapola fuera de 6–72 años ni se asigna baremo a los 60 años, límite no definido expresamente en la tabla. No hay percentiles de la media bilateral ni del índice IL.

## Publicación y mantenimiento

Aplicación estática sin instalación ni compilación. Publica los archivos de la raíz mediante **Settings → Pages → Deploy from a branch → main / (root)** en GitHub. No se necesitan claves ni secretos.

Para revisar localmente, sirve esta carpeta con un servidor estático (por ejemplo, `python -m http.server 8765`) y abre `http://localhost:8765`. Los módulos no están pensados para abrir `index.html` directamente desde `file://`.

Pruebas sin dependencias: `node --test core.test.js` (Node 20 o posterior). Verifican denominadores, independencia de listas, ceros, pares solapados, edad, límites normativos, percentiles, estructura PDF y ausencia de mecanismos de persistencia/envío.

El logotipo pertenece a Clínica Barajas. La referencia bibliográfica se conserva en la web y en cada informe. Si se activa el formato neutro, el PDF no incorpora el logo ni menciones institucionales.

La ilustración de cerebro y oídos del Informe 04 fue aportada expresamente para este proyecto y se integra en el PDF sin conexiones externas.

## V1.17

- Igualado el nivel de los dígitos de la Lista 2 con las Listas 1 y 3. Con el tono de calibración a 0 VU, la voz de la Lista 2 quedaba unos 1,6 dB por encima de las otras dos (OD −6,3 dB y OI −5,9 dB respecto al tono, frente a −7,8 dB en las Listas 1 y 3). Ahora las tres listas quedan a −7,8 dB en ambos oídos.
- El tono de calibración no cambia.

## V1.16

- Igualado el nivel del ítem 20 de la Lista 2, que sonaba unos 2 dB por encima del resto (OD +2,3 dB, OI +1,5 dB respecto a la mediana de la lista). Ahora todos los ítems de las tres listas quedan dentro de ±1,2 dB.
- El audio se ha generado de nuevo a partir del original, con una sola recompresión, e incluye también la corrección de canales de la V1.15.

## V1.15

- Corregido el audio de la Lista 2 (atención focalizada en OD): en el ítem 20 los canales estaban invertidos y el OD recibía 2–7 en lugar de 1–8. Ahora coincide con la plantilla (OD 1–8, OI 2–7). El resto de ítems y listas no cambia.
- Si se descargó la Lista 2 antes de esta versión, conviene volver a descargarla. Las evaluaciones ya realizadas pueden excluir el ítem 20 o puntuarlo según lo que realmente sonó.

## V1.14

- Rediseñada la entrada de respuestas para reproducir la lectura vertical de los cuadernillos impresos.
- Cada ítem muestra OD y OI en columnas paralelas y los dígitos avanzan de arriba abajo.
- Se mantienen los cortes de columna propios de cada plantilla: Lista 1 (1–10, 11–20, 21–27), Lista 2 (1–10, 11–21, 22–27) y Lista 3 (1–11, 12–21, 22–27).
- El orden interno de los 81 estímulos por oído y todos los cálculos permanecen sin cambios.

## V1.13

- Añadido un apartado de materiales oficiales de administración, autorizado por AUDITIO EDICIONES.
- Descarga independiente de los audios MP3 y las plantillas PDF A4 de las Listas 1, 2 y 3.
- Las plantillas se presentan como alternativa opcional al registro directo de respuestas en pantalla.
- Acceso rápido a los materiales desde la cabecera de la evaluación.
- Sustituida la tesis como referencia del Informe 04 por los artículos originales de Gadea y Espert (2009) y Asbjørnsen y Bryden (1998).
- Aclarado que el índice simétrico del informe es descriptivo y no equivale al ASI ni utiliza sus puntos de corte.

## V1.12

- Al cargar el ejemplo, el campo «Nombre o código del participante» muestra **CASO DE EJEMPLO · ANÓNIMO**.
- La misma etiqueta se conserva en la vista previa y en todos los PDF del ejemplo.
- El texto de privacidad aclara que la etiqueta es genérica y no contiene un nombre real.
- El manual pasa a ser un bloque desplegable al mismo nivel que las referencias científicas y la privacidad.
- Ampliada la interpretación del Informe 04 con fórmulas, patrones orientativos, efectos techo/suelo y una secuencia de integración clínica.

## V1.11

- Incorporada la ilustración original de cerebro y oídos aportada por el autor, tanto en la vista previa como en el PDF del Informe 04.
- Añadido al final de la aplicación un manual consultable para interpretar los cuatro informes.
- Los informes 02 y 03 de atención focalizada se explican en un único bloque, intercambiando oído atendido y competidor.
- Añadidas secuencias de lectura, ejemplos y límites interpretativos para los cuatro informes.

## V1.10

- Sustitución del esquema artesanal por iconos vectoriales profesionales de cerebro y oído de Lucide.
- Oídos diferenciados según la convención audiológica: OD en rojo y OI en azul, con trayectorias diagonales más claras.
- Eliminada la frase redundante «Informe sin identidad institucional» del formato neutro.

## V1.9

- Ejemplo anónimo actualizado a 65 dB nHL en ambos oídos y en las tres listas.
- Opción para generar todos los PDF sin logo ni referencias institucionales de Clínica Barajas.
- Nuevo Informe 04 de dos páginas, disponible al completar las tres listas con modalidades e intensidades compatibles.
- Cálculos separados de facilitación, supresión de intrusiones, selectividad, omisiones y efecto de carga.
- Esquema cerebral vectorial con flechas funcionales y advertencia explícita de que no representa localización anatómica.
- Registro opcional de respuestas ajenas a los estímulos presentados.

## V1.8

- Añadido un panel de contexto clínico visible al cargar el ejemplo, con edad en la fecha del TDD, lateralidad e intensidades de presentación.
- La edad se calcula con fechas sintéticas; se omiten todos los identificadores y detalles clínicos innecesarios.

## V1.7

- Añadido **Cargar ejemplo** para rellenar las tres listas con respuestas anónimas de demostración.
- El ejemplo no incorpora datos identificativos, no se calcula automáticamente y puede eliminarse con **Nueva evaluación**.

## V1.6

- Identificador visible en la web y en cada PDF.
- OD en rojo (#c62828) y OI en azul (#1565c0), en respuestas, puntuaciones y gráficos. Los elementos de marca conservan el color de la clínica.
- Incorporada la referencia clínica de 2008. La referencia normativa continúa siendo la tabla 1 de 2007.
