# Organigrama Studio

Herramienta de **organigramas** en un solo archivo HTML. Se abre con doble clic en cualquier
navegador: sin instalación, sin servidor y sin internet.

Nace para reemplazar el dibujo a mano en herramientas online (Lira, Canva y similares), donde la
exportación sale en imágenes de baja resolución. Aquí el organigrama se **traza solo** a partir de
la estructura que declaras, aplica las reglas de graficación de la doctrina administrativa y exporta
en **PNG hasta 8x, SVG vectorial y PDF**.

## Cómo se usa

1. Abre `organigrama.html` (doble clic). Arranca con un organigrama de ejemplo; **Nuevo** parte en
   blanco y **Ejemplo** recarga la demo.
2. Selecciona una caja y agrega unidades desde la paleta izquierda, o con el teclado:
   `Tab` = unidad subordinada, `Enter` = unidad hermana, `Supr` = eliminar. Con el foco en el
   lienzo, las flechas recorren las cajas: ↑ jefe, ↓ primera subordinada, ← → hermanas del año.
3. Escribe el nombre en el panel derecho, pestaña **Unidad** (o doble clic sobre la caja). Los campos
   poco usados (banda, escalonado, colores, funciones) están bajo **Avanzado**.
   El panel tiene cuatro pestañas: *Unidad*, *Organigrama* (cajetín, presentación y colores),
   *Plantilla y años* y *Normativa*.
   El trazado se reacomoda solo: nunca hay que mover cajas ni alinear líneas.
   Si vas a levantar la plantilla, llena también **N.º de personas** y, si quieres el resumen
   agrupado, **Categoría de cargo** (Directivo, Administrativo, Operativo, Técnico, Médico… la que uses).
4. Para cambiar de jefe: **arrastra una caja sobre otra**, o usa "Depende de" en el panel.
5. Llena el **cajetín** (título, unidad responsable, fecha de actualización). Es lo que exige el
   criterio de vigencia y lo primero que revisa quien aprueba el documento.
6. Revisa la pestaña **Normativa** (o el botón **Normativa** de la barra, que lleva el contador):
   marca en vivo lo que incumple y lo que ya cumple.
7. Guarda con **Guardar** (`.org.json`) o exporta a **PNG / SVG / PDF**.

Atajos: rueda = zoom · arrastrar el fondo = mover · `Ctrl+Z` / `Ctrl+Y` = deshacer/rehacer ·
`Ctrl+S` = guardar · `Ctrl+F` = buscar un cargo · `-` / `+` (con el lienzo activo) = plegar o
desplegar la rama de la caja elegida. El organigrama se autoguarda en el navegador (localStorage) en cada cambio.
Cada `Ctrl+Z` deshace una edición entera de un campo del panel (el nombre, las personas, un color),
no tecla por tecla; dentro de un campo de texto, `Ctrl+Z` es el deshacer del propio texto. **Nuevo**,
**Ejemplo** y restaurar un respaldo también se deshacen. Seleccionar, desplazar y hacer zoom no
redibujan el organigrama, así que siguen siendo inmediatos con cientos de cajas.

## Plantilla: personas por caja y resumen

Pestaña **Plantilla y años** (derecha). Es la clasificación normativa *de puestos y plazas*: el organigrama
consigna el número de plazas de cada unidad.

- **Sello `n`** arriba a la derecha de la caja: personas en esa unidad.
- **Sello `Σn`** abajo a la derecha: total del área, sumando todas sus dependencias.
  El título se centra en el espacio libre, así que nunca se cruza con los sellos.
- **Cuadro resumen** dentro del gráfico (sale en el PNG, el SVG y el PDF): totales **por área**
  al nivel jerárquico que elijas y **por categoría de cargo**, con porcentajes.
- Las sumas **siempre cierran**: lo que no cae en el nivel de agregación elegido aparece explícito
  como "Fuera de ese nivel", y la última fila es el total de personas.
- **Padrón en CSV** (botón CSV de la barra o del panel): nivel, unidad, tipo, de quién depende,
  categoría, personas, total del área y titular. Con BOM y separador `;`, abre directo en Excel.
- **Excel (.xlsx)** (botón de la barra o del panel): libro con la plantilla por año, un resumen con
  fórmulas, las plazas por cargo y los cambios entre años. Ver *Excel (.xlsx)* más abajo.
- El auditor avisa si hay unidades sin el dato y si el cajetín todavía declara contenido "integral"
  cuando ya estás consignando plazas.

Los tres interruptores (sellos, acumulado, cuadro resumen) se apagan si el organigrama es solo
estructural.

## Años del plan: crecimiento en un solo archivo

Un mismo archivo guarda la estructura de todos los años. El selector **Año** de la barra cambia lo
que se ve y lo que se edita; con el botón **+** se agrega el año siguiente. Sobre el lienzo, una
**franja de color** dice siempre qué año editas y qué pasa con lo que cambies: gris en un año
*histórico* («lo que cambies se queda en 2025»), verde en el *vigente* y naranja en una *propuesta*
(«los cambios rigen desde 2027 en adelante»). Sus flechas pasan al año anterior o siguiente, y su
menú **Año ▾** reúne todo lo de años: agregar el siguiente o uno anterior, elegir el vigente,
quitar un año y partir de uno.
- **Depende de** es un árbol con buscador: muestra solo las unidades del año que ves, con sangría por
  nivel, y al escribir filtra por nombre (sin importar tildes) dejando a la vista a sus jefes. Se usa
  con el ratón o con ↑ ↓ Enter Esc.

- **Años anteriores y posteriores.** El menú **Año ▾** de la franja (o los botones de la pestaña
  Plantilla y años) agrega el siguiente o uno anterior. Un año anterior **arranca como copia del primero**: solo
  marcas ahí lo que era distinto (menos gente, o cargos que aún no existían, con *Existe desde*).
  Al agregarlo, los valores del año que dejaba de ser el primero quedan anclados, así que editar el
  año nuevo no mueve los que ya tenías.
- **Año vigente**: cuál de todos es la estructura aprobada. Los anteriores se rotulan como
  *históricos* y los posteriores como *propuesta*, en el selector de la barra y en el cajetín. Antes
  esto era el primer año de la lista; dejó de serlo en cuanto se pudo agregar historia.
- **El nombre del cargo es por año**, como las plazas: si lo cambias en 2027 aplica desde 2027 en
  adelante y 2026 conserva el anterior. Bajo el campo se ve *"En 2026 se llamaba …"*. Si vuelves a
  escribir el nombre del año anterior, el cambio desaparece. En el dibujo, el cargo renombrado lleva el borde
  naranja **punteado** (el continuo es *cargo nuevo*).
- **Al pasar el cursor** sobre una caja marcada aparece el motivo frente al año anterior: cargo
  nuevo, personas que se suman o se quitan, cambio de jefe o cambio de nombre.
- **Un año histórico es una foto**: lo que cambias ahí se queda ahí. Las plazas, los nombres y las
  reasignaciones anclan el valor del año siguiente antes de cambiar, y un cargo creado en un año
  histórico nace con *Existe hasta* ese mismo año. El titular y los colores sí son de la unidad en
  todos los años.
- **Quitar un cargo mira el año**: si existe en otros años, *Supr* ofrece quitarlo solo del que
  estás viendo (en el primero: nace después; en el último: se da de baja; en uno del medio: baja
  desde ahí) o, aparte, eliminarlo de todos los años. *Eliminar de todos los años* borra el cargo y
  lo que depende de él en todos sus años; lo que dependía de él solo algunos años se conserva y, en
  esos años, sube al jefe que tenía el cargo. El aviso dice cuántas unidades se borran y cuántas suben.
- **Volver al jefe del año anterior** deshace la reasignación: la caja deja de marcarse como
  *cambia de jefe*.
- **Quitar un año**: el botón quita el que estás viendo, y solo si es el primero o el último — sacar
  uno del medio dejaría huecos en los arrastres y en las reasignaciones. Si quitas el primero, el
  siguiente vuelve a ser el base con sus propios valores. Los cargos que solo existían en el año
  quitado se eliminan (antes pasaban a existir en todos los años).
- **Partir de un año**: arma un organigrama nuevo solo con el año que estás viendo — sus cargos,
  con el jefe y las personas de ese año. El archivo vinculado no se toca: se desvincula antes de
  cambiar nada y luego se ofrece guardar con otro nombre. Sin archivo vinculado, primero se
  descarga una copia del plan completo.
- **Existe desde / Existe hasta** por unidad: las que todavía no existen no se dibujan en los años
  anteriores, y las dadas de baja desaparecen del año siguiente al que declares.
- **N.º de personas es por año**, con arrastre: declaras 2 en 2026 y 4 en 2027, y los años sin dato
  heredan el último valor declarado. El panel muestra la serie completa de la unidad seleccionada.
- Al agregar una unidad mientras ves 2027, nace con **desde 2027** sola.
- El **cajetín** rotula el año y marca `PROPUESTA` en los años posteriores al base, porque un
  organigrama futuro no es estructura aprobada: la doctrina distingue el organigrama real del
  propuesto. El auditor te avisa si el título no lo dice.
- Los archivos exportados llevan el año en el nombre (`...-2027.png`).

### Reorganizaciones: cambiar de jefe solo en un año

El organigrama grafica **cargos, no personas**. Que quien hoy es jefe pase a un puesto menor no es
"un cargo que baja": es un cargo que termina y otro que nace. Con eso, una reorganización son
cuatro movimientos, y los cuatro se declaran en el mismo archivo:

| Movimiento | Cómo |
|---|---|
| El cargo de jefe desaparece | *Existe hasta* el año anterior |
| Entra un jefe nuevo | Cargo nuevo con *Existe desde* ese año |
| Aparece el puesto menor | Cargo nuevo bajo el jefe nuevo |
| Los subordinados pasan al jefe nuevo | **Reasignación por año** |

La reasignación se hace con el año activo puesto en el año del cambio: eliges el nuevo jefe en
**Depende de**, o arrastras la caja sobre él. Se guarda solo para ese año en adelante — el año base
queda intacto. En el año base, el mismo control cambia la dependencia de todos los años.

El panel lista las reasignaciones de la unidad (`2027 → Jefe de Rendimiento`) y permite anularlas.
En el dibujo, **la línea de mando sale del color del resalte** cuando el cargo cambia de dependencia
ese año, y el cuadro de crecimiento cuenta los cargos reasignados aparte de las altas y las bajas.

Así la reorganización no infla el conteo: un jefe nuevo más un médico nuevo son **2 cargos nuevos**,
no ocho, porque los subordinados no se duplican. Y el aviso de arrastre de bajas desaparece solo en
cuanto reasignas los cargos que se mantienen.

### Cómo se resalta el crecimiento

Respecto del año anterior, en el año que estás viendo:

- **Borde grueso de color** = el cargo es nuevo ese año.
- **Sello `+n`** del mismo color, arriba a la izquierda = personas que se suman. En un cargo nuevo
  son todas; en uno existente, solo el aumento.
- **Sello `-n`** atenuado = plazas que se reducen.
- **Cuadro de crecimiento** dentro del gráfico: cargos nuevos y sus plazas, ampliación de cargos
  existentes, reducciones, bajas, cargos reasignados y el total del año.
- El color del resalte se cambia en la pestaña Plantilla y años; todo el resalte se apaga con un interruptor.
- El **CSV trae una columna de personas por año**, más *Existe desde* y *Baja en*: ese es el archivo
  para presupuestar el crecimiento en Excel.

Un archivo de un solo año se comporta como antes y no muestra nada de esto. Los `.org.json` que ya
tengas se abren sin cambios: se leen como "todo existe desde el año base".

> Cuidado con una trampa: al dar de baja un jefe, sus dependencias también dejan de aparecer. Si
> esos cargos se mantienen, reasígnalos a otro jefe; el panel de la unidad y el auditor te lo avisan.

### Informe de cambios entre años

Botón **Informe de cambios** en la pestaña *Plantilla y años* y en el menú **Año ▾**. Compara dos
años seguidos (por omisión, el anterior contra el que estás viendo; se elige el par arriba). Con un
solo año el botón está apagado y dice que hace falta otro.

- **Una fila por cargo**, con todo lo que le cambia: *Alta* (cargo nuevo), *Baja*, *Más personas*,
  *Menos personas*, *Cambio de jefe* (antes → ahora), *Cambio de nombre* (antes → ahora) y *Dato de
  personas* (el cargo pasa a tener el dato o lo pierde). Si un cargo cambia de jefe y además suma
  gente, se lee en una sola línea y lleva una sola justificación: es lo que pregunta el directorio.
- Columnas: cargo, área, tipo de cambio, antes, después, Δ personas y **Justificación**. El área es
  el área de color que contiene al cargo; si no hay color, la unidad de primer nivel de la que depende.
  En una baja se usan el nombre y el área del año anterior.
- **Justificación**: se escribe ahí mismo, se autoguarda y queda en el archivo junto al cargo y su año
  (el año al que se llega). Cada justificación es una edición para `Ctrl+Z`, como un campo del panel.
  Sale en el CSV, en la impresión y al pasar el cursor sobre la caja, al final del motivo.
- **Conciliación de personas**, que siempre cierra: total del año anterior + altas − bajas +
  ampliaciones − reducciones ± cargos que ganan o pierden el dato = total del año. Usa las mismas
  reglas que el dibujo, así que el total coincide con el del cuadro resumen. Los cargos sin dato se
  dicen aparte (altas o bajas sin dato, y cargos sin dato en los dos años) para que nada se pierda.
- Filtros por área y por tipo, interruptor *Solo cambios con personas* y orden por área, tipo,
  Δ personas o cargo.
- Salidas: **Excel (.xlsx)**, el libro completo abierto en la hoja de cambios de ese par de años (ver
  *Excel (.xlsx)*); **Excel (CSV)** con BOM y `;`, la conciliación y la justificación; **Imprimir / PDF** en A4
  apaisado con título, par de años rotulados VIGENTE / PROPUESTA, fecha y unidad responsable; y
  **Copiar tabla** para pegar en Word. CSV, impresión y copia respetan los filtros que estén puestos (y lo dicen); el .xlsx sale completo y trae su propio autofiltro.

## Excel (.xlsx): plantilla por año con fórmulas

Botón **Excel (.xlsx)** en la barra (junto a CSV), en la pestaña *Plantilla y años* y en el informe de
cambios. Es un `.xlsx` de verdad armado dentro del mismo HTML: sin internet ni bibliotecas. Se llama
`titulo-año-AAAA-MM-DD.xlsx`; desde el informe, `titulo-cambios-2026-2027.xlsx`, y abre en esa hoja.
Cada hoja lleva arriba el título, el subtítulo, la unidad responsable y las fechas, y debajo qué
contiene; el encabezado de la tabla (fila 4) queda fijo al desplazarse y tiene autofiltro.

| Hoja | Qué trae |
|---|---|
| **Plantilla** | una fila por unidad que existe en algún año del plan, en el orden del árbol: nivel, área, unidad, tipo, de quién depende, categoría, existe desde / hasta, **una columna de personas por año**, titular y la nota del año que ves. Nombre y jefe son los del año que ves; la unidad que no existe ese año lleva el nombre de su último año. Personas en blanco (no 0) cuando la unidad no existe ese año o no tiene el dato. Total con `SUBTOTALES(109; …)`: suma solo lo que deja ver el filtro, y sin filtro es el total del organigrama de cada año. |
| **Resumen** | personas por área y por categoría de cargo en cada año, con `SUMAR.SI.CONJUNTO` sobre la Plantilla: si corriges un número allí, el resumen se actualiza. Abajo, una fila de control con el total de la Plantilla sin filtros. |
| **Por cargo** | personas y unidades por nombre de cargo y año (el mismo nombre sin importar tildes ni mayúsculas), ordenado por área y cargo. Son valores, no fórmulas: un cargo renombrado cuenta con el nombre que tiene en cada año, y la Plantilla guarda uno solo. |
| **Cambios 2026→2027** | una por cada par de años seguidos: las filas del informe de cambios, más *Movimiento en la conciliación* y *Aporte al total*, y la conciliación en fórmulas: total del año anterior (de la Plantilla) + altas − bajas + ampliación − reducción ± dato = total calculado (`CONTAR.SI.CONJUNTO` y `SUMAR.SI.CONJUNTO` sobre la tabla), contra el total de la Plantilla, con una celda **¿Cuadra?** que da VERDADERO. |

- El área es la del informe de cambios: el área de color que contiene a la unidad o, sin color, la
  unidad de primer nivel de la que depende.
- Cada fórmula viene con su valor ya calculado, así que se ve bien aun en un visor que no calcula; Excel
  recalcula todo al abrir. En Excel en inglés las fórmulas se leen `SUBTOTAL`, `SUMIFS` y `COUNTIFS`.
- Si editas la Plantilla, el Resumen se actualiza solo; la hoja de cambios no (es la foto del informe) y
  su **¿Cuadra?** pasa a FALSO para avisar que la plantilla ya no es la del organigrama.
- Sale siempre completo: no depende de las ramas plegadas ni de los filtros del informe.

## Notas: aclaraciones en un globo

Para aclarar algo de un cargo sin cambiar el organigrama ("plaza compartida con Formativas",
"se fusiona con Logística en 2028"): una nota corta que se dibuja como **globo de historieta**
junto a la caja, con una colita que apunta a ella. Sale en pantalla y en todo lo exportado.

- **Cómo se pone**: pestaña *Unidad*, campo **Nota (aclaración)** (hasta 280 caracteres; `Enter`
  hace otra línea). Doble clic sobre un globo lleva a ese campo; un clic elige su unidad. Al pasar
  el cursor sobre la caja, la nota también aparece en el recuadro de ayuda.
- **Es por año, con arrastre**, como el nombre del cargo: la que escribes en 2026 se ve desde 2026 en
  adelante. Bajo el campo se lee *Viene de 2026* cuando la nota se arrastra, y en qué años se ve. Si
  la cambias en 2027, rige desde 2027 y 2026 conserva la suya; si la borras en 2027, deja de verse
  desde 2027.
- **Solo en 2027**: la nota no pasa al año siguiente (en uno heredado dice *Termina en 2027*). En un
  año histórico la nota se queda en ese año, igual que todo lo que cambias ahí.
- **Posición del globo**: *Automática* prueba alrededor de la caja (arriba a la derecha, derecha,
  arriba, abajo a la derecha, izquierda…) y se queda con el primer lugar que no tapa otra caja, otro
  globo, el cajetín, la simbología ni el cuadro resumen; si no hay ninguno libre, el que menos tapa.
  También se puede fijar una de las ocho direcciones. El globo **nunca mueve las cajas**: el área del
  dibujo crece para que nada se corte en el PNG, el SVG, el PDF, el área exportada o la diapositiva 16:9.
- **Mostrar notas** (pestaña *Organigrama*, Presentación) apaga todos los globos, en pantalla y en
  lo exportado. Los archivos de antes se abren con las notas a la vista.
- El botón **Notas** de la barra superior (junto al zoom) hace lo mismo con un clic: muestra u oculta
  los globos en pantalla y en lo exportado (PDF, PNG, SVG y 16:9), por ejemplo para imprimir una
  versión sin notas. No borra nada: las notas siguen guardadas y el Excel conserva la columna de notas.
  Indica cuántas notas hay en el año que se ve y se puede deshacer.
- En una **rama plegada** los globos de las cajas ocultas no se ven en pantalla; lo exportado sale
  completo, con todos.
- En **Excel (.xlsx)** la hoja Plantilla trae al final la columna *Nota (año)* con la nota que rige
  en el año que ves. El padrón en CSV no cambia.
- *Duplicar* no copia la nota (aclara ese cargo, no la copia); *Partir de un año* conserva la nota
  que rige ese año; quitar el primer año deja la nota que regía en el siguiente; un año anterior que
  se agrega arranca sin notas.

## Buscar un cargo y plegar ramas

- **Buscar**: el campo *Buscar cargo…* de la barra (o `Ctrl+F` fuera de un campo de texto) busca por
  nombre del cargo en el año que ves, categoría o titular, sin importar tildes ni mayúsculas. Dice
  "n de N"; `Enter` y `Mayús+Enter` recorren los resultados, cada uno queda elegido y a la vista, y si
  estaba dentro de una rama plegada, esa rama se despliega. `Esc` cierra la búsqueda.
- **Plegar una rama**: al pasar el cursor (o con la caja elegida) aparece un botón `−` al pie de las
  cajas que tienen dependencias; también está **Plegar rama** en la pestaña Unidad y las teclas `-` y
  `+`. La rama se oculta y la caja muestra una píldora `+12` con las unidades ocultas; **Desplegar
  todo** aparece en la barra mientras haya algo plegado.
- **Plegar es solo de la pantalla**: no va al archivo ni al deshacer. Los Σ, el cuadro resumen y la
  normativa siguen contando lo oculto, y **todas las exportaciones salen completas** (PNG, SVG, PDF,
  CSV, área y 16:9).

## Exportar un área y diapositiva 16:9

- **Exportar esta área…** (pestaña Unidad, en cajas con dependencias): PNG, SVG, PDF o diapositiva de
  esa unidad y todo lo que depende de ella en el año que ves, dibujada como si fuera el organigrama
  entero: sus adosadas incluidas, con su propia simbología, cuadro resumen y cajetín
  (*Organigrama: Área: Gerencia Deportiva*, ámbito *Específico*, año y VIGENTE/PROPUESTA). Se dibuja
  desde una copia: el organigrama no se toca. El cuadro de crecimiento del área cuenta como bajas los
  cargos del área que se van, y un cargo que llega de otra área figura como reasignado, no como nuevo.
- **16:9…** (barra de exportación): diapositiva para presentaciones en **PNG 1920×1080 o 3840×2160**,
  o en SVG, con una banda de título (título · año · VIGENTE / PROPUESTA, más subtítulo, unidad
  responsable y fecha) y el organigrama encajado con márgenes sin deformarlo. Opción *Sin cajetín ni
  cuadro resumen* para ganar espacio. Sirve para el organigrama entero o para un área (en el mismo
  diálogo se elige qué exportar).

## Escalonado: bajar una caja respecto de sus pares

Campo **Escalonado** en el panel de la unidad (0 a 4 pasos; el paso se ajusta en Presentación,
24 px por omisión). Baja la caja **sin cambiarle el nivel jerárquico**: sigue colgada de la misma
línea de su jefe, y el CSV, el cuadro resumen y el conteo de niveles la cuentan donde le corresponde.
Sirve para el caso típico de analista y asistente que reportan al mismo jefe pero no son pares.

Conviene saber qué comunica: en el organigrama **la altura significa nivel jerárquico**, así que
bajar una caja se lee como "está un nivel abajo" aunque cuelgue de la misma línea. Es práctica
extendida en empresa privada, pero no es la forma normativa. Las tres salidas correctas:

1. Si el asistente **depende del analista**, cuélgalo del analista: el desnivel es real.
2. Si **asiste al jefe** (asistencia de dirección, apoyo secretarial, recepción), es una
   **unidad de apoyo**: tipo *Asesoría interna*, adosada perpendicular a la línea de mando.
3. Si **son pares de distinto grado**, misma altura y la diferencia va dentro de la caja
   (cargo o categoría), no en la geometría.

La pestaña Normativa reporta el escalonado como desviación, y lo marca como incumplimiento si el
desplazamiento es tan grande que se lee como otro nivel. El botón **Reglas de graficación** de esa
pestaña trae esta misma explicación para citarla.

## Bandas de nivel: alinear por rango del puesto

Un coordinador que reporta al gerente general no es una gerencia, y conviene que se vea. Para eso
están las **bandas**: filas horizontales que corresponden al **rango del puesto** (Gerencia,
Jefatura, Coordinación, Analista, Asistente), no a la profundidad de dependencia.

- Campo **Altura (banda)** en el panel de la unidad: la alinea a la banda que elijas. Su subárbol
  la sigue, así que los subordinados de ese coordinador caen a la altura de los analistas.
- Nunca puede quedar por encima de su jefe: la herramienta fuerza al menos una banda debajo.
- **El nivel jerárquico real no cambia.** El CSV, el cuadro resumen y el conteo de niveles siguen
  contando la unidad donde le corresponde por dependencia; solo cambia el dibujo. El CSV trae las
  dos cosas: columna *Nivel* (dependencia) y columna *Banda visual* (rango).
- **Rotula las bandas** en Presentación → *Rotular las bandas de nivel*. Los rótulos salen al margen
  izquierdo con una guía punteada. Esto es lo que hace legítima la lectura: la doctrina llama
  "niveles jerárquicos" a las bandas de rango (directivo, medio, operativo), y el organigrama es
  correcto siempre que el lector sepa qué convención se está usando.
- Sin rótulos, el panel Normativa lo reporta como desviación: la altura se leería como dependencia.

Para ajustes de pocos píxeles entre pares (analista y asistente del mismo jefe) usa **Escalonado**,
que es independiente y se suma a la banda.

## Áreas por color

Campo **Color del área** en el panel de la unidad: pinta esa unidad **y todo lo que depende de
ella**. El color se hereda, no se copia, así que si mueves una unidad a otra área toma el color
nuevo sola. `Color de esta caja` sigue existiendo y manda sobre el área.

Las áreas declaradas aparecen en la **simbología** con su color y su nombre. Si hay áreas y la
simbología está oculta, el auditor avisa: sin declarar, el color es decoración que el lector tiene
que adivinar.

Indispensable en organigramas grandes: en el del club, pintar la gerencia deportiva de un color
permite ubicarla de un golpe de vista entre 50 cajas.

## Tipos de unidad y su trazo

| Tipo | Trazo | Regla que aplica |
|---|---|---|
| Unidad de línea | continuo grueso | autoridad por una sola línea, sin flechas |
| Unidad desconcentrada | grueso, discontinuo largo con punto intermedio | distribución de autoridad |
| Unidad descentralizada | grueso, discontinuo largo con puntos | distribución de servicios |
| Asesoría interna | continuo fino perpendicular | staff que forma parte de la estructura |
| Asesoría externa | discontinuo perpendicular | staff que actúa de modo independiente |
| Consejo | discontinuo corto | adscrito al órgano de dirección |
| Comisión interna | discontinuo corto | permanente, adscrita a la dirección |
| Comisión intersectorial | discontinuo largo | representantes de otras instituciones |
| Coordinación | grueso discontinuo | integración de actividades entre unidades |

Consejos y comisiones se **reasignan solos al órgano de dirección** cuando se intenta colgarlos de
una unidad operativa, y el auditor avisa si quedan mal adscritos.

## Lo que audita el panel Normativa

Criterios de **precisión, presentación, sencillez, uniformidad y vigencia**:

- falta la unidad responsable o la fecha de actualización en el cajetín;
- fecha de actualización con más de 12 meses;
- unidades sin nombre o con nombres repetidos;
- tramo de control mayor a 7 subordinados directos;
- más de 5 niveles jerárquicos;
- consejos o comisiones no adscritos al órgano de dirección;
- unidades de asesoría con unidades de línea subordinadas;
- texto desbordado de la caja (recordando que **todas las cajas deben medir igual**);
- línea de mando demasiado fina;
- contraste texto/fondo menor a 4.5:1;
- cajas con color propio cuando está activo el candado de uniformidad;
- unidades escalonadas respecto de sus pares, y escalonado tan grande que se lee como otro nivel;
- unidades sin n.º de personas y contenido del cajetín que no corresponde a las plazas consignadas;
- unidades alineadas a otra banda sin que las bandas estén rotuladas;
- áreas coloreadas con la simbología oculta;
- año proyectado sin que el título diga que es una propuesta;
- baja de un jefe que arrastra dependencias que no declararon su propio término;
- unidades previstas para el año cuyo jefe todavía no existe;
- unidades con el mismo nombre **bajo el mismo jefe** (que "Preparador Físico" se repita en varios
  equipos es correcto y no se reporta).

Por construcción la herramienta ya garantiza: cajas de dimensión uniforme, un solo tipo de figura,
textos horizontales, grosor de línea constante en todos los niveles, sin flechas descendentes,
una sola línea por superior y niveles alineados.

**Fuente normativa:** no existe norma ISO para organigramas. Se aplica la doctrina de
Enrique B. Franklin Fincowsky, *Organización de Empresas* (McGraw-Hill), recogida en las guías
técnicas oficiales para la elaboración de organigramas (USAC 2024, Gobierno de Jalisco, IPN y
municipios de México). El botón **Reglas de graficación** de la pestaña Normativa tiene el detalle citable.

## Exportación

| Formato | Uso | Detalle |
|---|---|---|
| PNG | pegar en Word, presentaciones, WhatsApp | escala 2x a 8x; el ejemplo a 3x sale en 5934×2541 px. En organigramas muy anchos la escala se baja sola: los navegadores no dibujan más de ~16.000 px por lado |
| SVG | imprenta, seguir editando en Illustrator/Inkscape | vectorial, texto real |
| PDF | anexo de un estatuto o manual | vía diálogo de impresión, vectorial; A4/A3/Carta, vertical o apaisado |
| Excel (.xlsx) | plantilla y presupuesto en Excel | Plantilla con una columna de personas por año, Resumen con fórmulas, Por cargo y Cambios por par de años |
| CSV | padrón de plazas en Excel | nivel, banda, área, unidad, jefe, categoría, vigencia y **una columna de personas por año** |
| Diapositiva 16:9 | presentaciones al directorio | PNG 1920×1080 o 3840×2160, o SVG; banda de título; total o un área |
| Área | organigrama específico | PNG, SVG, PDF o 16:9 de una unidad y sus dependencias, con su propio cajetín |
| Informe de cambios | justificar el crecimiento | Excel (.xlsx), CSV, impresión A4 apaisada o copia para Word |
| .org.json | archivo de trabajo | estructura completa, se vuelve a abrir y editar |

Para el PDF: botón **PDF** y en el diálogo del navegador elegir "Guardar como PDF".

## Estructura del archivo `.org.json`

```
{ v, root, meta{titulo,subtitulo,unidad,fecha,aprobado,ambito,contenido},
  cfg{modo,w,h,gapH,gapN,gapS,g,fs,colores...},
  cfg{... verBandas, bandas[], pasoDesnivel, anios[], anio, verCrecimiento, colNuevoBorde},
  nodes{ id:{id,parent,tipo,titulo,titular,funciones[],lado,ord,color,areaColor,
             personas,categoria,desnivel,nivelVisual,desde,hasta,plazasAnio{},parentAnio{},
             tituloAnio{}, justifAnio{}, notaAnio{}, notaPos} },
  rel[{a,b,tipo}], view{x,y,z} }
```

`justifAnio` es opcional y solo aparece en los cargos que tienen una justificación escrita en el
informe de cambios: `{ "2027": "texto" }`, con el año al que se llega. Al abrir un archivo se aceptan
solo textos no vacíos con clave de año, hasta 2.000 caracteres. Quitar un año borra sus
justificaciones (si se quita el primero, también las del nuevo año base, que ya no tiene con qué
compararse) y *Partir de un año* arranca sin ellas. Las ramas plegadas no se guardan.

`notaAnio` y `notaPos` también son opcionales y solo aparecen en las unidades con nota.
`notaAnio` es `{ "2026": "texto", "2028": "" }`: cada clave es el año desde el que rige ese texto, y
un texto vacío termina la nota del año anterior. Al abrir un archivo se aceptan solo textos con clave
de año, hasta 280 caracteres. `notaPos` es la posición del globo (`n`, `ne`, `e`, `se`, `s`, `so`,
`o`, `no`); sin ella, automática. En `cfg`, `verNotas:false` oculta los globos; sin la clave se ven.

## Dónde se guarda tu trabajo

La herramienta aplica el patrón de **[persistencia segura](https://github.com/marcespal/persistencia-segura-html)**:
el módulo va incrustado en el archivo, así que sigue siendo un solo HTML.

- **Siempre a la vista a dónde van los cambios**: el botón dice `Archivo: nombre.org.json` cuando
  hay uno vinculado (y se resalta), el pie del panel derecho lo repite completo, y el nombre va
  también en el título de la ventana. Sin archivo, dice que estás guardando solo en el navegador.
  Si una guarda desvincula el archivo para protegerlo, el botón vuelve solo a `Archivo…`.
- **Guardar ≠ Descargar copia.** `Guardar` (Ctrl+S) es *en tu archivo*: si hay uno vinculado
  escribe en el acto; si quedó en espera tras recargar, se llama `Reconectar` y con un clic vuelve
  a guardarse solo; si nunca vinculaste uno, pregunta dónde crear el `.org.json`. Sin archivo, el
  botón se resalta en naranja. `Descargar copia` baja la versión de ese momento con fecha y hora en
  el nombre, sin cambiar dónde se guarda el trabajo.
- **Autoguardado en el navegador** en cada cambio. La píldora de la barra dice en qué estado está:
  *Cambios sin guardar…* → *Guardado en archivo.org.json*, o *Solo en el navegador* (en naranja)
  mientras no haya archivo.
- **Archivo vinculado** (en Chrome o Edge): eliges tu `.org.json` y a partir de ahí cada cambio se
  escribe también en el disco. Al recargar la página el navegador pide permiso otra vez: por eso
  el botón pasa a `Reconectar`. Si el archivo coincide con la pantalla, reconecta sin preguntar.
  Si no coincide, pregunta con tres botones: *Cargar el archivo*, *Sobrescribirlo con lo de
  pantalla* o *No vincular* (cerrar el aviso equivale a no vincular). `Abrir`, `Nuevo` y `Ejemplo`
  desvinculan primero el archivo, que queda intacto. Si lo de pantalla no está en ningún archivo,
  `Nuevo` y `Ejemplo` ofrecen antes *Descargar copia*, *Continuar* o *Cancelar*. Es lo que sobrevive a que se borren los datos del
  navegador o a que muevas la herramienta de carpeta — el caso en el que `localStorage` desaparece
  sin que nada falle visiblemente.
- **Respaldos**: las 3 versiones anteriores a cada escritura, en IndexedDB, restaurables desde el
  mismo botón `Archivo…`. Cambiar solo el zoom o el desplazamiento no gasta una ranura.

Las tres guardas, aplicadas:

1. **Una lectura fallida nunca termina en escritura.** Ni al arrancar, ni al vincular, ni al
   reconectar el archivo recordado. Si lo guardado en el navegador no se puede leer, el autoguardado
   **queda en pausa** y se ofrece descargar ese contenido tal cual antes de descartarlo.
2. **Nunca se escribe vacío sobre contenido.** Si la pantalla está en blanco (o con el ejemplo sin
   tocar) y el archivo vinculado tiene un organigrama, no se escribe: se desvincula y se avisa. Lo
   mismo en el navegador: si la pantalla está sin trabajo y localStorage tiene un organigrama, se
   conserva lo guardado (antes, *Ejemplo* y cerrar la pestaña lo reemplazaba).
3. **Una sola pestaña a la vez.** Dos pestañas comparten el guardado y se pisan. La segunda queda
   bloqueada, siempre con salida (*reintentar* y *abrir de todos modos*), para que un falso positivo
   no te deje fuera de tu herramienta.

Los avisos salen en la capa propia de la herramienta, nunca en un `alert()` que se cierra con Enter
sin leerse; en las confirmaciones el foco empieza en *Cancelar*, y cerrar el aviso equivale a no.
Los mensajes importantes (un cambio de jefe rechazado, un consejo readscrito solo) quedan 8 s abajo a
la derecha y se cierran con ✕. Y al cerrar con cambios pendientes, el navegador pregunta.

> Al aplicar el patrón aquí apareció un hueco en el módulo original: `guardarLocal()` escribía el
> estado en memoria sin comprobar nada, y `beforeunload` la llama siempre. Si la restauración
> fallaba, lo que había en pantalla era el ejemplo — y al cerrar, el ejemplo reemplazaba lo que no se
> pudo leer. Es la guarda 1, un piso más abajo. Está corregido en la copia incrustada; falta
> llevarlo al repo del patrón.

## Entrega a clientes

Al inicio del `<script>` está el bloque de compilación:

```js
const BUILD = { activo:false, caduca:"2026-12-31", ref:"SVG_LAYOUT_0x800706BE" };
```

- `activo:false` — copia maestra, sin caducidad (esta es la tuya, no la entregues así).
- `activo:true` + `caduca` — copia para el cliente. Guarda un sello de la fecha máxima vista, así
  que atrasar el reloj del equipo no revierte la caducidad.
- Los datos del cliente nunca se borran: al entregar un archivo nuevo con otra fecha, su
  organigrama reaparece intacto desde el navegador.

Antes de entregar: poner `activo:true`, fijar `caduca`, y renombrar el archivo si corresponde.

## Pendiente para una v2

- Presentación **mixta** y **de bloque** (varias unidades de la base en poco espacio).
- Plantillas de estructura (organización deportiva, pyme, institución pública).
- Foto o iniciales del titular en la caja.
- Plazas ocupadas frente a vacantes (hoy es un solo número por unidad).
- Generar **todos** los organigramas específicos por área de una vez (hoy se exporta un área a la vez).
- Vista comparativa de dos años lado a lado en la misma hoja.

---

**LOGIK** · marcespal91@gmail.com
