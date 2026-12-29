# metodos-evidencia
Plataforma de divulgación científica, estadística, ciencia de datos y métodos de investigación.

## Control de cambios editoriales

Política aprobada el 25 de noviembre de 2026.

Los nombres oficiales de navegación, en el orden establecido y para todos los tamaños de pantalla, son:

1. Inicio
2. Radar científico
3. Datos bajo análisis
4. Estadística sin mitos
5. Experimenta
6. Contacto

Los nombres, el título y subtítulo del portal, la identidad gráfica y la estructura de navegación requieren aprobación expresa del responsable editorial antes de modificarse. La adaptación a dispositivos debe ajustar el diseño al texto, sin abreviar, sustituir ni ocultar nombres de secciones.

Las actualizaciones ordinarias de contenidos respetarán el protocolo editorial y su periodicidad vigente, preservarán las publicaciones anteriores en sus colecciones y no modificarán los elementos estructurales aprobados. No se cambia la periodicidad ni el flujo de aprobación mediante esta política.

Antes de publicar un cambio, comprobar los seis nombres y su orden en navegación móvil y de escritorio, revisar que las secciones y publicaciones previas se conservan, y verificar que el diff no incluye cambios estructurales no autorizados. Los cambios estructurales aprobados se registrarán en un commit separado con su justificación.

### Ajuste editorial autorizado · 25 de noviembre de 2026

- Inicio: se retira el bloque introductorio azul y se incorpora «Destacados de la semana», con título de cada publicación, sección de origen y enlace directo.
- Estadística sin mitos: queda temporalmente oculta del menú, portada y navegación pública; se conserva su nombre y contenido para una futura reactivación autorizada.
- Las cuatro tarjetas activas de Inicio conservan los nombres oficiales y usan iconos temáticos y tonalidades suaves diferenciadas. Recursos se presenta en una sola tarjeta.
- La portada puede actualizar sus destacados conforme al protocolo editorial vigente, sin sustituir los contenidos de las colecciones ni alterar nombres o estructura sin aprobación.

### Ajuste editorial autorizado · 26 de noviembre de 2026

- Título de la pestaña en Inicio: muestra el título completo del portal, «Métodos & Evidencia · Estadística, ciencia de datos y métodos de investigación», en lugar de «Inicio · Métodos & Evidencia». Así coincide con el título del HTML y con el que muestran los buscadores. Las demás secciones conservan el formato «Sección · Métodos & Evidencia».
- Recursos: se incorpora después de «Sobre el autor y editor» un recuadro de servicios de análisis de datos para que instituciones, empresas e investigadores soliciten una propuesta por correo (andresmgrisales@gmail.com). Incluye el botón «Copiar correo», que funciona aunque el dispositivo no tenga una aplicación de correo configurada. El recuadro se publicó primero en Inicio y el mismo día se trasladó a Recursos, junto al perfil y los canales de contacto del autor; Inicio vuelve a su versión anterior. No cambia los nombres, el orden ni la estructura de la navegación.
- Recursos pasa a llamarse **Contacto** en el menú (escritorio y móvil), en su tarjeta de Inicio y en su encabezado. Su ícono pasa a ser un sobre (✉) en el menú y en la tarjeta. Conserva su posición en el menú y su identificador interno (`?seccion=recursos`), para que los enlaces existentes sigan funcionando. La sección queda con «Sobre el autor y editor», el recuadro de servicios y «Sobre Métodos & Evidencia». Se retiran las tarjetas «Series oficiales del IPC», «Bibliografía y DOI», «Experimentos didácticos» y «Lecturas de inferencia estadística», porque esas fuentes ya se citan en cada artículo y en cada publicación.
- Experimenta: los experimentos se presentan como tarjetas cliqueables, con el mismo formato de «Datos bajo análisis». Cada tarjeta abre una vista propia (`?seccion=laboratorio&experimento=muestra`, `ipc` o `significancia`) con un botón para volver, una presentación de 100 a 150 palabras que desarrolla el tema y explica lo que se observa en el simulador, y el simulador correspondiente. Los simuladores, sus cálculos y sus notas metodológicas no cambian.
- Radar científico: las lecturas publicadas se presentan como tarjetas cliqueables, con el mismo formato de «Datos bajo análisis», bajo el rótulo «Lecturas publicadas». Cada tarjeta abre la página propia del artículo en `articulos/`. La lectura sobre agentes de IA incorpora el enlace «← Volver al Radar científico», como ya lo tenía la lectura del valor p. Se conservan las tres áreas editoriales y la nota sobre cómo se interpretan las lecturas.

### Auditoría de uniformidad y navegación · 26 de noviembre de 2026

Criterios adoptados para todo el sitio:

- **Rótulos:** cada publicación indica su colección, su número y su tema: «Datos bajo análisis · Análisis 01 · IPC», «Radar científico · Lectura 02 · Estadística y sus usos», «Experimenta · Experimento #001 · Muestreo». Los análisis se numeran 01 (IPC), 02 (Inferencia) y 03 (GEIH), y las lecturas del Radar 01 y 02.
- **Navegación de las publicaciones:** arriba, el nombre del portal y «← Volver a [colección]»; las páginas independientes repiten el regreso al final. Inflación y Significancia conservan además el menú del sitio.
- **Flechas:** → para páginas del sitio y ↗ solo para sitios externos.
- **Cierre de los análisis:** una caja «Para seguir explorando» con enlaces a contenidos relacionados que existen y están visibles.

Cambios aplicados:

- Se retiran los botones que llevaban a «Estadística sin mitos», que está oculta, y los sustituyen enlaces al experimento correspondiente y a la lectura del valor p.
- Se retiran el aviso «Nueva publicación» y los enlaces «Inflación · Significancia · Desempleo» de las páginas de análisis, y en la lectura de agentes de IA los enlaces «Inicio», «Lectura completa», «Explorar la lectura y la infografía» y «Conocer el observatorio», que repetían destinos o confundían.
- «Datos bajo análisis» usa el nombre de la sección como título, igual que las demás, y sus tarjetas describen cada análisis para el lector, en lugar de notas internas como «Contenido existente».
- La lectura de agentes de IA deja «Lectura inaugural» y «Laboratorio Académico de IA» y se alinea con los rótulos del Radar. El análisis de desempleo agrega el nombre del portal arriba y el regreso al final.
- El mapa del sitio actualiza sus fechas.

### Plantilla común de las publicaciones · 26 de noviembre de 2026

Todas las publicaciones de `analisis/` y `articulos/` comparten el mismo marco: el menú lateral de la página principal (arriba en el celular, con las cinco secciones completas y la sección activa resaltada), «← Volver a [colección]» arriba y al final, y el pie con perfiles y contador de visitas. El marco está en `css/marco.css` y sus clases llevan el prefijo `mx-`, para no chocar con los estilos propios de cada publicación.

- Inflación y Significancia dejan de ser copias completas de la página principal: pasan de unos 120 KB a 15 y 21 KB. Conservan su contenido, su encabezado (metadatos y vista previa al compartir) y solo el JavaScript de su gráfico o simulador, copiado literalmente de la versión anterior. Sus estilos de contenido están en `css/analisis.css`. Se verificó que se ven igual, píxel a píxel, y que el gráfico y el simulador producen exactamente los mismos resultados.
- Desempleo y las dos lecturas del Radar conservan su contenido, sus estilos y sus scripts; solo se sustituyen su navegación y su pie por el marco común.
- `herramientas/prerender.py` procesa ahora solo `index.html`, porque las publicaciones ya traen su contenido escrito en el HTML.

## Plantilla de las publicaciones

Para crear un análisis o una lectura nueva:

1. Copiar `herramientas/plantilla-publicacion.html` en `analisis/` (Datos bajo análisis) o `articulos/` (Radar científico), con un nombre descriptivo en minúsculas y con guiones.
2. Completar los metadatos (título, descripción, dirección canónica y Open Graph) y quitar la línea `noindex`.
3. En el menú lateral, marcar como activa la sección correspondiente y ajustar los dos enlaces «← Volver a …».
4. Escribir el contenido con la estructura de las demás publicaciones: rótulo (colección · número · tema), pregunta como título, entradilla, línea de datos, secciones, alcances y límites, fuentes y cierre «Para seguir explorando».
5. Agregar la tarjeta en su colección dentro de `index.html` (y en «Destacados de la semana», si corresponde), añadir la dirección a `sitemap.xml` y ejecutar `herramientas/prerender.py`.

Si cambian los nombres o el orden del menú, el cambio se hace en `navItems` de `index.html` y en la barra lateral de cada publicación y de la plantilla, que tienen los mismos cinco enlaces.

### Radar científico · Lectura 03 · 1 de diciembre de 2026

- Se publica `articulos/exposicion-persuasion-digital.html`, «¿Qué pesa más en la persuasión digital: qué tan convincente es un mensaje o cuántas personas lo ven?», sobre Tappin (2026), *Nature Human Behaviour*, DOI 10.1038/s41562-026-02644-9. Es la primera lectura del área «Ciencia y sociedad».
- Aprobación editorial del 1 de diciembre de 2026, registrada en la agenda privada (lista del 1 de diciembre, candidato 3).
- La tarjeta aparece primera en el Radar con el rótulo «Nuevo», y la Lectura 02 deja de llevarlo. «Destacados de la semana» muestra la nueva lectura en el lugar del Radar. La página usa la plantilla común y se agregó al `sitemap.xml`.

### Experimenta · Experimento #004 · 2 de diciembre de 2026

- Nuevo experimento «¿Cuántos datos necesito para mi estudio?», en `?seccion=laboratorio&experimento=tamano`. Aparece con el rótulo «Nuevo» y tiene una presentación de 135 palabras.
- El simulador empieza preguntando el objetivo del estudio:
  - **Estimar un porcentaje:** calcula el tamaño por precisión (margen de error y nivel de confianza), con corrección opcional por población finita y ajuste por no respuesta.
  - **Comparar dos medias:** calcula el tamaño por potencia (diferencia mínima relevante d, α bilateral, potencia y abandono), con curva de potencia. Si el número de personas ya está limitado («¿Ya sabe cuántas personas puede incluir?»), calcula, antes de recoger los datos, la potencia con ese tamaño y la diferencia mínima detectable. Usa una aproximación normal con corrección de Guenther, cuyos resultados son muy cercanos a los de G*Power.
  - Incluye una advertencia contra la «potencia observada».
- Valores de referencia verificados: ±5 puntos al 95 % → 385 (población de 2.000 → 323; con 20 % de no respuesta → 404 contactos); d = 0,5 → 64 por grupo; d = 0,2 → 394; d = 0,8 → 26; potencia del 90 % con d = 0,5 → 86; con 30 por grupo, d mínima ≈ 0,74; con 40 por grupo y d = 0,5, potencia del 60 %.
- Los experimentos #001 y #003 enlazan al #004.

### Datos bajo análisis · Análisis 01 (IPC) · actualización a noviembre de 2026 · 10 de diciembre de 2026

- `analisis/inflacion-y-nivel-de-precios.html` pasa del corte de septiembre al de noviembre de 2026, con el boletín del DANE publicado el 7 de diciembre de 2026: inflación anual 6,62 %, mensual 0,37 % y año corrido 6,33 %.
- El último punto del índice reconstruido pasa de «Sep. 2026: 144,52» a «Nov. 2026: 145,33» (136,68 × 1,0633). El aumento acumulado desde diciembre de 2021 es de aproximadamente 45,33 %.
- Nueva sección «3. Lo que cambió en 2026»: en 2026 la inflación anual volvió a subir (del 5,10 % en diciembre de 2025 al 6,62 % en noviembre de 2026). Se conserva el título. Las secciones siguientes pasan a ser 4 y 5, y en las fuentes se agrega el boletín técnico de noviembre de 2026.
- Las mismas cifras se actualizan en `index.html`: la tarjeta de Datos bajo análisis, la vista interna del análisis y el experimento del IPC de Experimenta, cuyo último periodo pasa a «Nov. 2026».
- Propuesta aceptada por el editor el 10 de diciembre de 2026 (encargo de la agenda privada del 6 de diciembre). Se publica cuando él apruebe el cambio.

### Datos bajo análisis · Análisis 04 (IPC) · «¿Qué está empujando la inflación en 2026?» · 10 de diciembre de 2026

- Nueva página `analisis/que-empuja-la-inflacion-2026.html`, montada sobre el marco común. Usa los cuadros 1, 5, 6 y 7 del boletín técnico del DANE de noviembre de 2026 (publicado el 7 de diciembre de 2026) y, para la serie mes a mes, los boletines y comunicados mensuales de 2026.
- Contenido: barras interactivas con tres vistas por rubro (aporte en puntos, variación anual y peso en la canasta), la fórmula aproximada del aporte, las subclases que más aportan, una tabla que compara los aportes de noviembre de 2025 y noviembre de 2026, y la inflación anual mes a mes de diciembre de 2025 a noviembre de 2026.
- Nombre abreviado: «Vivienda y servicios públicos» corresponde a la división del DANE «Alojamiento, agua, electricidad, gas y otros combustibles». El nombre completo de cada rubro aparece al pasar el cursor sobre su barra.
- En `index.html`: tarjeta nueva en *Datos bajo análisis* con la marca «NUEVO» (la brecha de desempleo deja de llevarla). En «Destacados de la semana» de Inicio queda solo esta publicación, a todo el ancho; salen la brecha de desempleo y la Lectura 03, por decisión del editor.
- En el Análisis 01 se retira la sección «Lo que cambió en 2026», a pedido del editor; ese tema queda en el Análisis 04. Se conservan las cifras de noviembre de 2026 y las secciones vuelven a numerarse del 1 al 4.
- Propuesta solicitada por el editor el 10 de diciembre de 2026. Se publica cuando él apruebe el cambio.
- Ajuste del 10 de diciembre de 2026, aprobado por el editor para publicar de inmediato: en la vista «Aporte» se aclara que el 69 % es la suma de los tres rubros sobre el total (6,62 puntos), con el porcentaje de cada uno (29,3 %, 23,4 % y 16,3 %).
- Nueva sección «5. ¿Qué significa esto en el día a día?» (10 de diciembre de 2026, a pedido del editor), con cuatro partes: equivalencias en pesos de $100.000 por rubro; dos hogares hipotéticos con inflaciones de ≈ 7,2 % y ≈ 6,0 % (cálculo simplificado: parte del gasto × variación) junto al dato del DANE por nivel de ingresos; poder de compra de ingresos y ahorros; y el tope legal del reajuste del arriendo de vivienda urbana (Ley 820 de 2003, artículo 20: hasta el 100 % del IPC del año calendario anterior). Hallazgos y Fuentes pasan a ser las secciones 6 y 7. En las fuentes se agrega la Ley 820 de 2003 (SUIN-Juriscol).

### Radar científico · Lectura 04 (Del autor) · «¿La inteligencia artificial generativa disparó el ciberdelito en Colombia?» · 12 de diciembre de 2026

- Nueva página `articulos/ciberdelito-colombia-ia-generativa.html`, montada sobre el marco común. Resume un artículo del que el editor es coautor: Leyton-Castaño, Mejía-Lobo, Grisales-Aguirre y Hurtado-Gil (2026), *Revista de Ciencias Sociales*, XXXII(4), 148–174, DOI 10.31876/rcs.v32i4.46572, en acceso abierto con licencia CC BY 4.0 y publicado el 11 de diciembre de 2026. Incluye una nota de transparencia sobre la coautoría.
- Contenido: pregunta del estudio, cifras principales, gráfico de denuncias 2017–2025 (tabla 1 del artículo, con la pandemia y noviembre de 2022 marcados), cambio estructural de 2020, prueba de aceleración diferencial por IA, composición y concentración territorial, proyección 2026–2028, lectura editorial sobre resultados no significativos y alcances del estudio.
- En `index.html`: tarjeta «NUEVO · LECTURA 04 · DEL AUTOR» en Radar científico (la Lectura 03 deja de llevar «NUEVO»). El destacado único de Inicio pasa a esta lectura. En Contacto se crea el bloque «Publicaciones recientes del autor» (`authorPubs035`); cada artículo nuevo se agrega al inicio de esa lista.
- La lectura sobre referencias inventadas (PNAS), prevista en la agenda, pasa a ser la Lectura 05.
- Propuesta solicitada por el editor el 12 de diciembre de 2026. Se publica cuando él apruebe el cambio.
- Ajuste del 12 de diciembre de 2026, a pedido del editor: «Destacados de la semana» muestra dos publicaciones, la Lectura 04 (Del autor) y el Análisis 04 sobre la inflación.

### Experimenta · Experimento #005 «¿Le alcanza más el salario mínimo?» · 16 de diciembre de 2026

- Nueva vista `?seccion=laboratorio&experimento=salario`, con una presentación de 138 palabras, marcada «NUEVO» (el experimento #004 deja de llevar la marca).
- Simulador de poder de compra: salario, aumento e inflación de referencia, con tres casos («Así fue 2026», «Así será 2027», «Aumento igual a la inflación»). Cambio real = (1 + aumento) ÷ (1 + inflación) − 1.
- Tablero: (1) aumento del mínimo frente a la inflación del año anterior, 2016–2027, con tabla de datos; (2) «diente de sierra» del poder de compra, con un índice de base enero de 2016 = 100 que se deflacta con la inflación de diciembre a diciembre; (3) mercado laboral de octubre de 2025 frente a octubre de 2026 (DANE, GEIH); (4) a quién más afecta el aumento; (5) qué se puede concluir y qué no.
- Fuentes: los decretos del salario mínimo (serie del Banco de la República), los decretos 1469 de 2025 y 0159 de 2026, el acuerdo de concertación del 15 de diciembre de 2026 (pendiente de decreto), el IPC del DANE y la GEIH del DANE.
- Cifras provisionales: la inflación de 2026 es la anual a noviembre (6,62 %) y el aumento de 2027 es el acuerdo (10,1 %). Deben actualizarse en enero de 2027 con el IPC de diciembre y el decreto.
- En celular, los gráficos se deslizan de lado y empiezan mostrando los años más recientes.
- Propuesta solicitada por el editor el 16 de diciembre de 2026. Se publica cuando él apruebe el cambio.

### Analítica · conteo de visitas por sección y por experimento · 16 de diciembre de 2026

- Antes, GoatCounter registraba todo lo que ocurría dentro de `index.html` como una visita a Inicio, porque usa la dirección canónica de la página, y los cambios de sección desde el menú no se contaban.
- Ahora el conteo automático está apagado (`no_onload`) y un script pequeño registra cada vista con su ruta: Inicio (`/metodos-evidencia/`), cada sección (`?seccion=radar`, `?seccion=analisis`, `?seccion=laboratorio`, `?seccion=recursos`) y cada experimento (`?seccion=laboratorio&experimento=salario`, etc.).
- Al cambiar de sección dentro del sitio, el origen de la visita queda como el propio sitio, para que esas vistas no se atribuyan a la red social de llegada. Las etiquetas `utm_campaign` se siguen registrando.
- Las páginas de artículos y análisis no cambian: ya se contaban por separado.
- Ajuste aprobado por el editor el 16 de diciembre de 2026.

### Experimenta · Experimento #005: «¿Hasta qué mes le dura el aumento?» · 22 de diciembre de 2026

- El simulador estima cuándo la inflación consume la ganancia de poder de compra: meses = 12 × ln[(1 + aumento) ÷ (1 + inflación pasada)] ÷ ln(1 + inflación supuesta). El punto de comparación es enero del año anterior, y supone precios que suben a ritmo constante.
- La inflación supuesta para 2027 parte de la de 2026 (6,62 % anual a noviembre) y se puede cambiar. Con el mínimo de 2027 (+10,1 %) el resultado es de unos 6 meses, hasta comienzos de julio; con auxilio de transporte, de casi 8.
- Auxilio de transporte opcional: $200.000 (2025), $249.095 (2026) y $294.254 (2027, acuerdo pendiente de decreto). Solo se suma hasta dos salarios mínimos.
- Botones para compartir por WhatsApp o copiar el texto. El mensaje no incluye el salario y su enlace lleva `utm_campaign=compartido005`.
- En enero de 2027 hay que actualizar también el auxilio y la inflación de partida.
- Propuesta aprobada por el editor el 22 de diciembre de 2026. Se publica cuando él apruebe el cambio.

### Experimenta · Experimento #005: cifras oficiales de 2027 · 29 de diciembre de 2026

- El salario mínimo de 2027 ($1.927.746, +10,1 %) y el auxilio de transporte ($294.254) pasan de «acuerdo, pendiente de decreto» a oficiales: Decreto 1985 de 2026, del 23 de diciembre, y Decreto 1986 de 2026. Ambos rigen desde el 1 de enero de 2027. Los valores no cambian.
- La barra del aumento de 2027 deja el color claro de cifra provisional. El auxilio de 2027 deja el asterisco.
- 2026 y 2027 conservan el asterisco porque la inflación de 2026 sigue siendo la anual a noviembre (6,62 %). Falta actualizarla en enero de 2027 con el IPC de diciembre.
- Fuentes: Decreto 1985 en el SISJUR de la Alcaldía de Bogotá y Decreto 1986 en el texto publicado por Valora Analitik.
- Propuesta preparada el 29 de diciembre de 2026. Se publica cuando el editor apruebe el cambio.

### Radar científico · Bloque «Matemáticas en corto» · 29 de diciembre de 2026

- Bloque nuevo al final de Radar científico para entradas breves de tres tipos: actualidad, historia y curiosidad. El menú no cambia. Las entradas están en la carpeta `en-corto/`.
- Primera entrada (curiosidad): «¿Cuántas personas se necesitan para que dos cumplan años el mismo día?», con simulador. Supone 365 días igual de probables y personas sin relación entre sí. Referencia: Diaconis y Mosteller (1989), DOI 10.1080/01621459.1989.10478847.
- «Destacados de la semana» muestra tres publicaciones: la Lectura 04, el Análisis 04 y esta entrada.
- Plan editorial: las seis primeras entradas rotan entre los tres tipos, una cada dos semanas; después se decide con las visitas. Las de actualidad necesitan una fuente primaria, aunque no haya un artículo publicado.
- Muestra vista por el editor el 29 de diciembre de 2026. Se publica cuando él apruebe el cambio.
