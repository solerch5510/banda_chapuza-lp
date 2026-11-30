# banda_chapuza-lp

**Banda Chapuza** es un RPG ligero de texto en el que diriges una compañía de mercenarios de saldo: contratas misiones absurdas, gestionas quesos (la moneda y la comida a la vez), sueldos y moral, y peleas por turnos. Está escrito íntegramente en **Prolog** como proyecto final de Programación Declarativa: el estado del mundo son hechos, las reglas del juego son cláusulas y un meta-intérprete permite preguntar `explicar` o `por_que_no` para ver, con la voz de un narrador sarcástico, el árbol de derivación detrás de cada acción.

> **Versión 1.0** · SWI-Prolog 5.10.4 · entrega: 11 de diciembre de 2026. El diseño de referencia está en [docs/DISENO.md](docs/DISENO.md).

## Qué incluye

- **Compañía de mercenarios** (Sir Baldomero, Madame Pimentina, Rufino y Tuerca) con rasgos que modifican las reglas: Baldomero teme a los caballos, Rufino cobra por callar...
- **Un mapa con la taberna en el centro:** nueve zonas. A las seis de siempre se suman tres al norte, a 1, 2 y 3 días de la taberna: la Granja de la Cabra Terca, el Pantano del Suero y las Minas de Sal Gorda, cada una con su gente, su suceso y su contrato. Ningún camino de antes se acorta, y el mapa de la web lo dibuja con las posiciones que manda el servidor.
- **Contratos y enemigos:** diez contratos (los cuatro de siempre; tres opcionales o de ampliación: el peaje del ganso, el fantasma charlatán y la paz del moho; y los tres del norte: las cabras tercas, el barro con hambre y el motín de la sal) y nueve enemigos (dos con truco: la seta curandera y el ballestero oxidado). El jefe ya no se abre con tres contratos cualesquiera: pide la escolta de Clotilde y el peaje del Camino Real.
- **Niveles y experiencia:** los combates dan experiencia (se reparte entre los que siguen en pie al ganar: quien cae no aprende) y resolver un evento de contrato se la da a quien lo resuelve, más cuanto antes. Cada nivel, hasta el 5, suma vida y ataque según el rol; en el nivel 2 cada miembro aprende una **habilidad activa** nueva, de una vez por combate (el golpe de escudo, la raclette derramada, la nana de requesón y la puñalada trapera), y en los niveles 3 y 5, una **pasiva**. El bosque, el Camino Real y el pantano son de nivel 2, y las cuevas y las minas de nivel 3: sus encuentros salen con ese nivel y al llegar se avisa si la Banda va por debajo. El nivel 1 son exactamente las cifras de la ficha.
- **Encuentros:** al llegar al bosque, al Camino Real, a las cuevas, al pantano o a las minas se tiran dos dados con la semilla del juego (como el botín) y a veces sale un grupo de enemigos antes de lo que fuerais a hacer. Es azar reproducible y `explicar.` dice por qué salió.
- **Sucesos de zona:** algunos lugares guardan una escena única que se abre sola al llegar (o con `explorar.`): un pozo que cura, un puente de setas, una carreta del Gremio, la bodega del rey, un altar de moho, una valla de cabras, una isla que flota o un lago de salmuera. Algunas opciones —o el suceso entero— solo existen si ya sabéis algo del diario.
- **Objetos:** `usar(pocion, tuerca).` cura a un miembro herido; fuera de combate no cuesta tiempo y en combate gasta el turno. Las pociones salen de contratos y de algunas charlas.
- **Gente con la que hablar:** cada zona tiene personajes (`hablar.`), unos fijos y otros que solo están ciertos días. Cada uno ofrece una escena con opciones que hace un miembro de la Banda (`elegir`) y que da cosas pequeñas o **información**; el `diario.` junta los fragmentos de la historia del Gran Rancio que se van averiguando ([docs/12-npcs.md](docs/12-npcs.md)).
- **Economía del queso:** es la única moneda y también la comida. Madura (fresco, curado, rancio), hay ración diaria, sueldos (`pagar`) y moral; con la moral baja, un miembro se pone en huelga. Quedarse sin queso no acaba la partida en el acto: la Banda aguanta dos días seguidos sin comer. Al ganar un combate, los enemigos sueltan queso con una probabilidad (una tirada con la semilla del juego, reproducible). Lo que paga cada contrato se **deriva** de lo que cuesta hacerlo (días de viaje y enemigos; [docs/11-balance.md](docs/11-balance.md)).
- **Contratos** con recompensa y consecuencias, y **eventos** con opciones.
- **Combate por turnos** con filas (frente y retaguardia), habilidades y enemigos con IA por reglas (con prioridad y corte). Los encuentros traen **de 3 a 5 enemigos**, y dos de ellos obligan a elegir: la **seta curandera** (desde atrás, cura cada turno al aliado más herido) y el **ballestero oxidado** (dispara a distancia: es el único enemigo que llega a Pimentina y a Rufino). Quien solo pulsa `atacar` pierde contra el grupo más duro; quien elige a quién matar primero lo gana.
- **Modo explicar:** `explicar` y `por_que_no` enseñan la prueba lógica (el árbol de derivación) de lo que pasó o de por qué no se pudo, con la voz de un narrador sarcástico, en dos niveles (`resumido` y `detallado`). Es el corazón del proyecto: dos meta-intérpretes de Prolog sobre las propias reglas del juego.
- **Demostración reproducible** (`demo`, escenas y guiones en `examples/`) y un **frontend web** opcional.

## Alcance

| Nivel | Contenido | Estado |
|---|---|---|
| **Mínima** (compromiso de entrega) | 4 contratos, 5 enemigos, unas 70 frases del narrador, 16 comandos y 3 finales; demostraciones centrales (`por_que_no(atacar(baldomero, bandido_montado))`, `por_que_no(aceptar(gallina_noble))` y `explicar` sobre un turno enemigo con corte). | **Hecho** (17 comandos y unas 130 frases; 3 finales: `chapuza`, derrota por combate y derrota por hambre). |
| **Objetivo** (si hay tiempo) | Comandos `nivel` y `demo`, más frases; `arbol`, `usar`, `huir`, `comer`, más contratos y enemigos. | **Parcial**: `nivel` y `demo` (más las unas 130 frases) sí; `arbol` lo cubre `nivel(detallado)`; `usar`, `huir`, `comer` y los contratos y enemigos extra, no. |
| **Extra** (ampliación futura) | Tienda de objetos, `guardar`/`cargar`, reclutas y comandos en palabras. | No incluido. |
| **No previsto** | Frontend web (`web/`) sobre el mismo motor, sin cambiarlo. | **Hecho**, opcional. |

## Requisitos

- [SWI-Prolog](https://www.swi-prolog.org/) **5.10.4** (la versión del curso). El código usa solo predicados disponibles en esa versión.

## Ejecución

En Windows, SWI-Prolog 5.10.4 suele instalarse en `C:\Program Files\pl\bin`, que no está en el `PATH`. Hay dos opciones:

- Llamar al ejecutable con la ruta completa, desde la raíz del repositorio (PowerShell):

  ```
  & "C:\Program Files\pl\bin\swipl.exe" -q -s src/main -g main -t halt
  ```

- O añadir `C:\Program Files\pl\bin` al `PATH` y escribir:

  ```
  swipl -q -s src/main -g main -t halt
  ```

Nota: en la 5.10.4 para Windows, una ruta relativa con extensión como último argumento (`swipl -q -s src/main.pl`) falla con "script_file does not exist". Funcionan `src/main` (sin extensión), la ruta absoluta o poner otra opción después, por ejemplo `-s src/main.pl -g halt`.

## Manual del jugador

> **¿Primera vez?** Empieza por la [guía rápida](docs/guia-rapida.md): una página con el objetivo y los primeros pasos. En el juego, `ayuda.` te da un consejo según dónde estés.

**Objetivo:** llevar a la Banda por los contratos del camino (la escolta de Clotilde y el peaje del Camino Real son obligatorios) hasta derrotar al Gran Roquefort en las Cuevas del Roquefort, sin quedarte sin queso y sin que caigan los cuatro miembros.

**Un día cualquiera:** viajar cuesta un día; cada día los quesos envejecen, cada miembro come una unidad y llegar a la taberna deja sueldos por pagar (`pagar.`). Salir de la taberna sin pagar baja la moral, y con la moral por los suelos alguien se declara en huelga. `descansar.` (solo en la taberna) cura, pero cuesta queso.

**Contratos:** `contratos.` enseña el tablón. Un contrato puede estar `disponible`, `bloqueado` (algo lo impide, por ejemplo un rasgo), `lejos`, `activo`, `por_cobrar` o `cumplido`; se aceptan con `aceptar(Contrato).` y sus premios se cobran en la taberna. Algunos abren un **evento** con opciones (`elegir(Opcion).`) o un combate.

**Preguntar por qué:** `explicar.` cuenta por qué pasó lo último; `por_que_no(Accion).` cuenta por qué una acción **no** se puede (la regla que falla y lo que la impide). `nivel(detallado).` da el árbol entero. Son **comandos del juego** (los ejecuta `juego:ejecutar/2`), no predicados que se llamen desde el intérprete de Prolog; los predicados de los meta-intérpretes son `explicar:solve/2` y `explicar:por_que_no/2`.

Cada comando se escribe como un término de Prolog **terminado en punto**:

| Comando | Qué hace |
|---|---|
| `ayuda.` | Lista los comandos disponibles ahora. |
| `mirar.` | Describe la zona, las salidas, el día y el queso que queda. |
| `ir(aldea).` | Viaja a una zona conectada; cuesta un día (el queso madura y cada miembro come una unidad). Salir de la taberna sin haber pagado los sueldos baja la moral. |
| `descansar.` | Solo en la taberna: cuesta 2 quesos, cura a todos, +1 de moral y pasa un día. |
| `pagar.` | Solo en la taberna: paga los sueldos pendientes (5 quesos) empezando por los más rancios. Llegar a la taberna deja sueldos pendientes. |
| `compania.` | Los miembros: vida, ataque, defensa, moral, fila, sueldo, rasgo y estado (en pie, huelga o caído). |
| `inventario.` | La despensa lote a lote (con la edad y la categoría del queso) y los objetos. |
| `contratos.` | El tablón: los contratos a la vista con su zona, dificultad, premio y estado (`disponible`, `bloqueado`, `lejos`, `activo`, `por_cobrar` o `cumplido`) y, debajo de cada uno, su chiste. |
| `aceptar(Contrato).` | Acepta un contrato (en la taberna o donde lo ofrecen). Hasta 3 a la vez. Si no se puede, el contrato "os mira y decide que no". `explicar(aceptar(Contrato)).` enseña la prueba de por qué se pudo. |
| `elegir(Opcion).` | Elige una opción del evento abierto, por su número o por su nombre (p. ej. `elegir(trepar).` o `elegir(1).`). `mirar.` vuelve a enseñar las opciones. Un evento se abre al aceptar su contrato en su zona o al llegar a ella con el contrato activo. |
| `atacar(Objetivo).` | Solo en combate: golpea con el miembro al que le toca. El objetivo es un tipo (`bandido_torpe`) o una instancia (`e(bandido_torpe, 1)`). |
| `defender.` | Solo en combate: sube la defensa del miembro al que le toca hasta su próximo turno. |
| `habilidad(Objetivo).` / `habilidad.` | Solo en combate: la habilidad del miembro al que le toca. Baldomero: **Carga Heroica** (el golpe + 4). Pimentina: **Fondue Flamígera** (8 de daño que ignora la defensa; gasta 1 queso, el más rancio). Tuerca: **Rebuscar Bolsillos** (1 queso si el enemigo lo lleva; una vez por enemigo). Rufino: **Balada Inspiradora** (+1 de moral a toda la compañía; se escribe `habilidad.`, sin objetivo). |
| `habilidad(Nombre, Objetivo).` / `habilidad(Nombre).` | Solo en combate y desde el nivel 2: las habilidades aprendidas, por su nombre y **una vez por combate**. Baldomero: **Golpe de Escudo** (su golpe, y el enemigo pierde su próximo turno). Pimentina: **Raclette Derramada** (4 de daño a cada enemigo, sin objetivo; gasta 2 quesos). Rufino: **Nana de Requesón** (cura 4 a cada miembro en pie, sin objetivo). Tuerca: **Puñalada Trapera** (su ataque sin restar la defensa, y el doble contra un aturdido: se combina con el escudo). `compania.` dice cuáles sabe cada uno. |
| `explicar.` | La prueba lógica, en árbol, de lo último que se hizo (`ir`, `descansar`, `pagar`, `atacar`, `defender`, `habilidad` o la decisión de un enemigo). Tras el turno de un enemigo cuenta **por qué hizo eso** (la regla de su IA que ganó, con su corte) y **por qué no hizo otra cosa** (por qué no se aplicó ninguna regla de mayor prioridad). |
| `explicar(ir(aldea)).` | La prueba de esa acción: la guardada si es la última; si no, se resuelve ahora. |
| `por_que_no(Accion).` | **Por qué NO se puede** una acción: la regla que falla, lo que sí se cumplía antes y, si falla una negación (`\+`), el hecho que la impide. Ejemplos: `por_que_no(aceptar(gallina_noble)).` (el miedo de Baldomero a los caballos), `por_que_no(atacar(bandido_montado)).` en combate, `por_que_no(ir(castillo)).`, `por_que_no(descansar).` Si la acción sí se puede, lo dice. No cambia nada. |
| `nivel(resumido).` / `nivel(detallado).` | Cuánto detalle tienen `explicar` y `por_que_no`. **Resumido** (el de partida): el árbol plegado a lo esencial (`[+N nodos]`; un ataque cabe en 15 líneas) y solo la cláusula más cercana. **Detallado**: el árbol entero, todas las cláusulas aplicables y, si falla una negación, la prueba de por qué es cierto lo que niega (de dónde sale el miedo de Baldomero), más hasta tres notas del narrador sobre nodos del árbol (`  · …`). |
| `salir.` | Termina la partida. |

**La partida se juega de principio a fin.** Si la despensa se queda vacía y no hay nada por cobrar, la partida termina por hambre; si caen los cuatro miembros en un combate, termina en derrota; y si se derrota al Gran Roquefort, se gana con el final `chapuza`.

**Una ruta posible (unos 7 días):**

```
aceptar(ratas_del_granero).   aceptar(gato_en_el_arbol).
ir(aldea).                    % empieza el combate de las ratas; ganarlo con atacar(rata_quesera). y defender.
elegir(trepar).               % el evento del gato (da la venda de caballos)
ir(taberna).  pagar.          % se cobra solo; los sueldos, con pagar
ir(camino_real).              % ahora se puede aceptar a la gallina
aceptar(gallina_noble).       % empieza la escolta (2 bandidos torpes y el montado)
ir(castillo).  aceptar(despensa_real).
ir(camino_real).  ir(cuevas). % el Gran Roquefort
```

En combate manda cada miembro en su turno (tras cada orden se ve de quién es el siguiente turno y cuánta vida tiene cada enemigo; `mirar.` lo repite); los enemigos actúan solos, al ganar hay botín y moral, y los caídos se levantan con 1 de vida. `explicar.` justifica lo último que pasó, también las decisiones de los enemigos. **La escolta de Lady Clotilde:** al aceptar `gallina_noble` en el Camino Real, en cada ronda del combate el primer enemigo que actúa se ceba con ella (anota un golpe y no ataca a la Banda). Con 2 golpes o menos, éxito (14 quesos y un brie); con 3 o 4, a medias (la mitad); con 5 o más, fracaso (−3 quesos y −2 de moral; se puede reintentar). Cuanto antes acabes el combate, menos plumas pierde.

## Demostración

Para la exposición hay seis **escenas** preparadas de antemano, para no depender de jugar desde cero. Se piden con un meta-comando (no es un comando del juego: es una ayuda para presentarlo):

```
demo.               lista las escenas
demo(economia).     el queso madura (min. 3:00)
demo(combate).      el miedo de Baldomero (min. 5:00)
demo(ia).           la IA enemiga y el corte (min. 9:30)
demo(gallina).      Lady Clotilde y el miedo a los caballos (min. 11:00)
demo(venda).        continuación: Baldomero con la venda de caballos
demo(habilidades).  la Banda en el nivel 2: el escudo y la puñalada se combinan
```

Cada escena parte de una partida nueva (salvo `venda`, que continúa la actual), así que es reproducible, y termina con una lista de comandos sugeridos para probar. En `examples/` están los guiones de comandos y sus **transcripciones guardadas** (ver [examples/README.md](examples/README.md)); para pasar la demostración entera de golpe:

```
& "C:\Program Files\pl\bin\swipl.exe" -q -s src/main -g main -t halt < examples/demo-comandos.txt
```

## Frontend web (extra opcional)

El juego también se puede jugar desde un navegador: `src/servidor.pl` es un servidor HTTP mínimo (solo biblioteca estándar de SWI-Prolog) que no contiene reglas del juego; recibe la orden escrita, la pasa por el mismo `ejecutar/2` de siempre y devuelve JSON (`src/api.pl`).

```
& "C:\Program Files\pl\bin\swipl.exe" -q -s src/servidor -g "servidor(8080)" -t halt
```

| Ruta | Qué hace |
|---|---|
| `GET /api/estado` | Estado completo: banda, despensa, zona, mapa, contratos, combate y **acciones** (cada una habilitada o con el motivo de por qué no). |
| `POST /api/orden` | Cuerpo `{"orden": "ir(aldea)."}`; devuelve `{orden, items, estado}`. También `GET /api/orden?orden=...`. |
| `POST /api/nueva` | Partida nueva. |
| `GET /api/escenas` | Las escenas de la demostración. |
| `GET /...` | Los archivos estáticos de `web/`. |

El árbol de `explicar` y `por_que_no` sale como lista plana de **nodos** con profundidad, estado (`ok`/`no`/`info`), tipo (`hecho`, `calculo`, `negacion`, `regla`, `corte`…) y pliegue, construidos a partir de las mismas líneas que enseña la consola. La consola sigue siendo la versión de referencia (y el plan B de la exposición).

### La web (`web/`)

Con el servidor en marcha, abre `http://localhost:8080/`. Es el diseño de interfaz del proyecto (carpeta de diseño exportada) hecho con HTML, CSS y JavaScript **sin dependencias ni compilación**, y no contiene ninguna regla del juego: todo lo que enseña (qué acciones se pueden hacer, por qué no, el árbol de cada explicación) se lo dice el servidor.

| Archivo | Qué es |
|---|---|
| `web/index.html` | La página. |
| `web/estilos.css` | Los estilos del diseño (tokens y componentes, temas **Pergamino** y **Cueva**). Se regenera desde el CSS del diseño. |
| `web/app.css` | Lo que el diseño no traía por ser una presentación: pantalla completa, móvil real, capas. |
| `web/app.js` | La aplicación: inicio, exploración, combate, panel **Explicar** (árbol en nodos, decisión del enemigo con sus reglas descartadas), contratos, mapa, menú, selectores, eventos, despensa, crónica y estados de red y carga. |

El panel de abajo a la izquierda alterna entre **Despensa** y **Posiciones**: la formación de la Banda (frente y retaguardia) y, en combate, también la de los enemigos, con fichas de iniciales (el anillo marca a quién le toca; pulsar la ficha de un enemigo lo ataca).

Cada miembro de la Banda y cada tipo de enemigo tiene su **retrato** ilustrado (`web/img/`), que se ve en las tarjetas, en la fila de turnos y en la formación; un enemigo aturdido se tambalea. Pulsando la tarjeta de un personaje (o **Menú → Personajes y habilidades**) se abre su **ficha**: su figura ilustrada, cifras comparadas con el resto de la Banda, rasgo, habilidad (efecto, coste y cómo se usa), qué se le da bien y mal, la habilidad que aprende en el nivel 2 (y si ya la sabe), la tabla de moral y la respuesta a «¿suben de nivel?» (**sí**: cómo se gana la experiencia y qué da cada nivel).

Atajos: `↑`/`↓` recuperan órdenes, `/` enfoca la línea de órdenes y en los selectores valen los números, las flechas y `Esc`. En pantallas de hasta 700 px se usa el diseño móvil (la explicación sale como cajón). Los nombres de los enemigos se muestran legibles («Bandido Montado», no `e(bandido_montado, 1)`); el texto original se conserva en el JSON.


## Pruebas

Las pruebas usan `plunit`. **Una sola orden** las corre todas (desde la raíz del repositorio, con el ejecutable por su ruta completa porque no está en el PATH):

```
& "C:\Program Files\pl\bin\swipl.exe" -q -s tests/todas -g "run_tests,halt" -t "halt(1)"
```

Cada suite corre en su propio proceso (así ninguna contagia a otra), se escribe una línea por suite y un resumen, y el **código de salida es 0 si todo pasa y 1 si algo falla** (en ese caso se enseña el final de lo que dijo la suite que falla). Para correr solo algunas: `-g "run_tests([combate, ia]),halt"`. Una suite concreta, sin el agregador:

```
& "C:\Program Files\pl\bin\swipl.exe" -q -s tests/combate -g "run_tests,halt" -t "halt(1)"
```

Suites actuales (41 suites, 2357 pruebas):

| Suite | Qué comprueba |
|---|---|
| `tests/mundo_estado.pl` (67) | Los datos del mundo y el bestiario (`src/mundo.pl`), el mapa centrado en la taberna (**ninguna de las quince distancias de siempre cambia**, nada a más de 3 días, la posición de cada zona en el dibujo) y el estado y los efectos (`src/estado.pl`). |
| `tests/juego.pl` (70) | La compañía, la economía, los comandos (`juego:ejecutar/2`), la interfaz y sesiones completas por la entrada. |
| `tests/pagos.pl` (49) | El informe de la compañía y la huelga, el valor del queso, el inventario, los sueldos y `pagar`, el impago y el comando `explicar`. |
| `tests/explicar_juego.pl` (27) | El meta-intérprete sobre las **reglas reales** del juego (mismas respuestas y orden que la ejecución directa, en 10 estados distintos) y el árbol de texto. |
| `tests/combate.pl` (166) | Los rasgos del héroe (el miedo de Baldomero, `puede_atacar/2`, las reglas de fila, los hechizos de cocina de Pimentina), el estado de combate (niveles de moral, iniciativa, orden de turnos, `iniciar_combate`, rondas y turnos) y el daño (`dano/3` con moral, miedo, venda y defensa; `efectos_golpe/3`); y que el meta-intérprete lo explica igual que se ejecuta. |
| `tests/acciones.pl` (105) | Las acciones del jugador en combate: el efecto `alterar`, `efectos_accion/3`, el paso de los estados, los comandos `atacar` y `defender` (turno, objetivos, fases, errores sin efecto) y su prueba guardada para `explicar`. |
| `tests/bucle.pl` (73) | El combate de principio a fin: fin de combate (victoria y derrota), `terminar_combate` (los caídos se levantan con 1), el turno enemigo, el bucle de turnos y rondas, lo que ve el jugador y `explicar` tras un turno enemigo. |
| `tests/ia.pl` (75) | La IA enemiga: las seis reglas por prioridad con corte (`curarse`, `invocar_moho`, `robar_queso`, `embestir`, `atacar`, `defender`), cada acción como efectos, su gemela sin corte (el oráculo) en 15 escenarios, la lección del corte rojo y la IA dentro del bucle de combate. |
| `tests/contratos.pl` (144) | Los cuatro contratos de la versión mínima como datos, qué contratos se ven y cuáles se pueden aceptar (`puede_aceptar/1` y sus cinco condiciones), los efectos `contrato_aceptar` y `visitar`, los comandos `contratos` y `aceptar` y su prueba para `explicar`. |
| `tests/cierre.pl` (102) | Cómo acaba un contrato: `resultado/3` (éxito, a medias o fracaso según contadores y marcas), sus consecuencias, el cobro automático al llegar a la taberna, el combate que empieza al llegar a la zona de un contrato activo, y partidas completas de aceptar a cobrar. |
| `tests/eventos.pl` (114) | El motor mínimo de eventos y el comando `elegir`: cuándo se abre el evento del gato, sus opciones y cuáles están disponibles, los intentos, qué pasa al elegir cada una, cómo se resuelve el contrato con las marcas que dejan, la cadena gato → venda → gallina y las cabras tercas de la granja (éxito, a medias y fracaso). |
| `tests/campana.pl` (39) | La partida mínima de principio a fin: los finales (`chapuza`, `derrota_combate`, `derrota_hambre`), la fase final, partidas completas escritas como una lista de comandos (se gana en 7 días y es reproducible) y que `pelear` ya no existe. |
| `tests/equivalencia.pl` (42) | **La prueba de equivalencia del meta-intérprete**: más de 20 objetivos del juego (compañía, economía, combate, contratos, fase, negación, `->`, aritmética, `findall`, `forall`) × 8 escenarios (inicio, hambre, huelga, combate con rasgos, con venda, el jefe, contratos en marcha, partida acabada): ejecutarlos directamente y con `solve/2` da las **mismas soluciones en el mismo orden**; el oráculo del corte (IA con corte = IA sin corte), la prueba de modo, los casos de error y que demostrar no cambia el estado. |
| `tests/todas.pl` | El agregador: corre todas las suites en procesos separados y devuelve 0 o 1. |
| `tests/api.pl` (102) | El adaptador JSON y el servidor: el árbol como nodos (profundidad, estado, tipo, pliegue), todos los items con su JSON, `ejecutar_orden/2` (errores como la consola, nunca falla), estado y acciones habilitadas ciertos y sin tocar la partida, **lo que cuenta la web es lo que cuenta la consola**, y el servidor HTTP real (GET, POST, UTF-8, estáticos, 404, rutas fuera de `web/`, cerrojo). |
| `tests/agregador.pl` (4) | Vigila a `tests/todas.pl`: una suite buena da verde, una que falla da código 1, **también si falla con `assertion/1`** (en 5.10.4 eso abre el depurador y el proceso sale con 0). |
| `tests/contenido.pl` (46) | La ampliación de contenido: un **validador** que revisa todos los contratos y enemigos (zona, quién lo ofrece, resoluciones, consecuencias, textos, eventos con sus opciones y frases, paga que compensa el viaje), los dos enemigos nuevos (ganso del peaje y seta belicosa), los tres contratos nuevos jugados (peaje, fantasma charlatán con su evento, paz del moho) y la regla nueva: **el jefe exige dos contratos concretos**, no tres cualesquiera. |
| `tests/experiencia.pl` (49) | Niveles y experiencia (paquete D): la curva (0, 20, 50, 90, 140; definida hasta el 20 con contenido hasta el 5), **el nivel 1 son las cifras de la ficha**, el crecimiento y las pasivas en las cifras de combate, la ficha y el descanso, subir de nivel (aviso, pasiva nueva y la vida que crece), el reparto de la experiencia de un combate entre los que siguen en pie, la de un evento según el intento, los enemigos con el nivel de su zona (solo en los encuentros) y lo que se ve (aviso al llegar, `mirar` y `compania`). |
| `tests/dificultad.pl` (30) | Que atacar no baste siempre: los dos enemigos con truco (la **seta curandera** cura al más herido y no a sí misma, hasta lo que falta; el **ballestero oxidado** llega a la retaguardia y elige a Pimentina), **grupos de 3 a 5** en todos los encuentros y, en un combate de verdad, que el grupo más duro de las cuevas **se pierde pulsando solo `atacar` y se gana yendo primero a la curandera y al ballestero**. |
| `tests/encuentros.pl` (34) | Los encuentros al llegar a una zona: la tabla (probabilidades, grupos válidos, el jefe y el ganso del contrato no salen, zonas tranquilas), las reglas puras (dos dados que avanzan la semilla, la tirada justo igual a la probabilidad no sale, salen todos los grupos y la frecuencia se parece a la probabilidad), el viaje de verdad (combate al llegar, no es un contrato, mismo viaje con la misma semilla, interruptor apagado), **el contrato de la zona empieza cuando termina el encuentro** y `explicar`. |
| `tests/sucesos.pl` (55) | Los sucesos de zona (escenas únicas de un lugar): el validador de datos y del techo de queso, cuándo hay suceso (el altar solo si sabes que el moho tiene hambre), que **se abre solo al llegar** salvo que haya combate o evento de contrato, `explorar`, los efectos (el pozo cura a toda la Banda, **hay opciones que solo existen si ya sabes algo del diario**), los errores, la consola, la API y la web, y el balance. |
| `tests/usar.pl` (41) | Usar objetos: la regla `economia:puede_usar/2` (una poción, un miembro vivo y herido), la cura sin pasar de la vida máxima, `usar` fuera de combate (no pasa el tiempo) y **en combate (gasta el turno)**, los errores y `por_que_no`, la consola, la API (botón solo si hay poción y herido) y la web, y de dónde salen las pociones (contrato de las ratas y la charla con Ricota). |
| `tests/hablar.pl` (84) | Hablar con los NPC: el **validador de contenido** (cada personaje tiene escena, cada opción su texto y su frase, cada fragmento del diario sale de una opción, y **el queso que se puede sacar hablando tiene techo**), quién está y cuándo según el día, el flujo `hablar` → `elegir` (se hace una vez, queda a medias si te vas, un evento de contrato manda sobre la charla), los efectos de cada opción, los errores, el diario, la consola, la API y la web, y que **el jugador que habla con todos no gana menos ni se hace rico** (simulador). |
| `tests/botin.pl` (26) | El botín tras el combate: la tabla de datos `mundo:botin/3`, la regla pura `combate:botin_de/5` (una tirada por enemigo con la semilla del juego, la cantidad, el límite exacto de la probabilidad, la frecuencia en una racha larga), los efectos al ganar (el mensaje de lo que cae o de que no cae nada, y la semilla guardada), un combate de verdad y que **la misma semilla da el mismo botín**. Es el primer azar del juego. |
| `tests/ayuno.pl` (31) | La regla de hambre más justa: el contador de días seguidos sin comer y sus efectos, cuándo es derrota (queso a cero, nada por cobrar y ayuno agotado), el paso de los días (comerse la última ración ya no acaba la partida, un día alimentado pone la cuenta a cero, cobrar a tiempo salva), los avisos (`a_cero` suave y `hambre_mortal`), la consola, la API y la web, y lo que mide el simulador. |
| `tests/pago.pl` (28) | El pago de los contratos derivado de lo que cuestan: la distancia entre zonas, los días de ruta y los enemigos de cada contrato, la fórmula con otros números (cada término, el mínimo, monotonía), lo que paga el catálogo (14 / 12 / 21 y el jefe en 40), **que cada contrato compensa su viaje**, que el marcador `quesos(pago)` nunca llega al tablón y que el juego sigue siendo ganable (con el simulador). |
| `tests/objetivo.pl` (38) | El aviso de contrato nuevo y el objetivo actual: lo que falta para cada contrato (`faltas_de/2`), el paso que toca (`objetivo_actual/2`: cobrar, cumplir, aceptar, explorar, el contrato final), el aviso al visitar el castillo (una sola vez) y cuando el objetivo **cambia** (no en combate, ni al final, ni si la orden falla), su texto, la consola, la API y la web. Nace de una partida en la que el contrato del jefe apareció sin avisar. |
| `tests/simulador.pl` (33) | El simulador de balance (`herramientas/`): las órdenes que ofrece son las que el juego acepta, el camino más corto y el destino del jugador con plan, las rutas de referencia (la campaña de `examples/` se gana el día 7 y la de la partida perdida llega al día 6), episodios reproducibles y que cada uno acaba, que un jugador con plan **puede ganar** y uno sin plan casi nunca, y el informe. |
| `tests/comida.pl` (24) | La previsión de comida: ración diaria, días de comida y riesgo de un gasto (`economia`), el aviso en la consola y en la API (antes de viajar y tras hacerlo con la despensa justa) y el consejo de juntar contratos. Nace de una partida real perdida por hambre sin ningún aviso. |
| `tests/guia.pl` (15) | La ayuda al jugador nuevo: la bienvenida, el consejo de `ayuda.` según la fase (consola y JSON) y la guía rápida; **ejecuta de verdad** los comandos de la bienvenida y los «Primeros pasos» de la guía. |
| `tests/demo.pl` (37) | La demostración reproducible: las seis escenas (se montan, dejan el estado que dicen y dan siempre la misma pantalla), `demo.` y la escena desconocida, los guiones de `examples/` y que **lo guardado coincide carácter a carácter con lo que el juego produce ahora** (si cambia una frase hay que regenerar). |
| `tests/playtest.pl` (45) | El primer playtest guiado convertido en pruebas: la partida completa por la vía cómoda (se gana, en pocos días y comandos, sin pantallas crudas ni errores y reproducible), las tres rutas degeneradas (no pagar, ignorar la comida, contratos sin condiciones) y los ajustes que salieron de él: el estado del combate tras cada orden, el día y la ración, las variantes que rotan de verdad y las pistas de `por_que_no`. |
| `tests/banco.pl` (56) | El banco de frases del narrador, sano como conjunto: tamaño, marcas `~w` y argumentos, textos sin repetir, claves con identificadores que existen (detecta erratas), cobertura de las reglas explicables y de los casos reales de `por_que_no` (con frase propia, no la genérica), rotación de las frases frecuentes, comentarios de nodo del nivel detallado y el chiste de cada contrato. |
| `tests/niveles.pl` (64) | Los niveles `resumido`/`detallado` (comando `nivel`, el ajuste de sesión y cómo cambian `explicar`, `por_que_no` y la decisión de un enemigo) y `por_que_no` v2: varias cláusulas aplicables, la prueba de por qué es cierto lo que una negación niega y las negaciones anidadas (`\+ \+ X`). |
| `tests/turno_enemigo.pl` (55) | `explicar` tras el turno de un enemigo (demostración central 3): plegar el árbol a lo esencial, las reglas de mayor prioridad que no se aplicaron (calculadas al decidir con `por_que_no`) para cada una de las seis reglas de la IA, la pantalla, las frases del narrador y combates enteros explicados turno a turno. |
| `tests/por_que_no.pl` (82) | `por_que_no`, el segundo meta-intérprete: cada forma de diagnóstico con un módulo de juguete (`tests/spike/toy_diag.pl`), las dos demostraciones centrales (el miedo de Baldomero y la gallina noble), otras reglas del juego (viajar, descansar, pagar, huelga, aturdimiento, fila, hechizo), que las claves del narrador salgan igual que con los diagnósticos a mano, y el comando y su pantalla. |
| `tests/escolta.pl` (41) | La escolta de Clotilde: la regla (un golpe por ronda al primer enemigo que actúa), el aviso, el turno enemigo con su prueba guardada y el `explicar` de la escolta, el resultado por umbrales (2 / 4 / 5), el fracaso con reintento y que los demás combates no cuentan golpes. |
| `tests/habilidades.pl` (84) | Las habilidades: la tabla de datos `efecto_habilidad/2`, las reglas `puede_habilidad/2` y `/3`, los efectos de la carga, la fondue, la balada y rebuscar, el comando `habilidad` (errores sin efecto, prueba guardada, `explicar`), las pantallas y combates enteros jugados con habilidades. |
| `tests/aprendidas.pl` (52) | Las habilidades que se aprenden en el nivel 2: los datos (una por miembro, todas de una vez por combate), `conoce_habilidad/2` según el nivel, el aviso al subir, el **golpe de escudo** (aturde y el aturdido pierde su turno; no aturde al que tumba), la marca `ya_usada/2` (y que se borra al acabar el combate), la **raclette** (4 a cada enemigo vivo en cualquier fila, nunca a la Banda; 2 quesos), la **nana** (cura sin pasar del máximo; no levanta caídos), la **puñalada** (sin defensa; el doble contra un aturdido; la combinación con el escudo), los comandos por nombre y sus errores, `explicar` y `por_que_no`, y lo que enseña la API (botones, etiquetas, ficha, si ya se gastó, el enemigo aturdido). |
| `tests/diagnosticos.pl` (63) | Del diagnóstico de `por_que_no` a la frase: `claves_de_diag/2` y `comentario_diag/4` con diagnósticos escritos a mano (`neg_viola`, `fallo`, `tras`, `ninguna`, `sin_clausula`, `builtin_falso`, `limite`), las claves del núcleo (huelga, aturdido, fila, hechizo, viaje, descanso, contrato, miedo a los caballos) y las frases de reserva. |
| `tests/narrador.pl` (48) | El narrador: el banco de frases, la clave más específica, la rotación de variantes, los niveles, los nombres con artículo, las frases genéricas y el comentario de `explicar`. |
| `tests/spike_explicar.pl` (17) | El meta-intérprete de `src/explicar.pl`, con dos módulos de juguete (`tests/spike/`). |

Se ejecutan en procesos distintos porque los módulos de juguete del spike exportan nombres (como `vida/2`) que chocarían con los de `estado`.

## Estructura

```
banda_chapuza-lp/
├─ README.md
├─ docs/            documentación de diseño
├─ src/             código fuente (16 módulos)
├─ tests/           pruebas (plunit)
├─ web/             frontend web opcional (HTML, CSS y JavaScript sin dependencias)
├─ scripts/         verificar-entrega.ps1: la lista de verificación de la entrega, automatizada
├─ herramientas/    simulador de balance (simulador.pl) y barrido de parámetros (barrido.ps1)
└─ examples/        partidas y explicaciones de ejemplo
```

Los 16 módulos de `src/`:

| Módulo | Función |
|---|---|
| `main.pl` | Punto de entrada, bucle principal y el meta-comando `demo` (y la transcripción de sesiones para `examples/`). |
| `demo.pl` | Las escenas de la demostración (datos): estados del juego preparados para la exposición. |
| `juego.pl` | Orquestación de comandos: valida el comando y lo ejecuta con `ejecutar/2`. |
| `estado.pl` | Estado dinámico: único módulo que escribe en la base de datos y aplica efectos. |
| `mundo.pl` | Zonas, conexiones y hechos estáticos. |
| `compania.pl` | Personajes, rasgos y moral. |
| `economia.pl` | Queso, comida, sueldos y maduración. |
| `contratos.pl` | Contratos y sus reglas. |
| `combate.pl` | Turnos, filas, daño e IA enemiga. |
| `eventos.pl` | Eventos cómicos. |
| `charlas.pl` | Hablar con la gente (`hablar`, `diario`): quién está en cada zona según el día, sus escenas con opciones y el diario del Gran Rancio. Datos y reglas puras; los textos viven en `narrador.pl`. |
| `explicar.pl` | Meta-intérprete, árbol de derivación y modo explicar. |
| `narrador.pl` | Frases del narrador. |
| `ui.pl` | Entrada y salida por consola (único módulo con E/S). |
| `api.pl` | Adaptador JSON (gemelo de `ui` para la web): estado, resultados, árbol de `explicar` como nodos y acciones habilitadas. No escribe nada. |
| `servidor.pl` | Servidor HTTP mínimo sobre `api.pl` (extra opcional): `/api/estado`, `/api/orden`, `/api/nueva`, `/api/escenas` y los archivos de `web/`. |

Documentos en `docs/`:

| Archivo | Contenido |
|---|---|
| [DISENO.md](docs/DISENO.md) | Documento de diseño (canon). |
| [01-lore-y-ambientacion.md](docs/01-lore-y-ambientacion.md) | Lore y ambientación. |
| [02-arquitectura-codigo.md](docs/02-arquitectura-codigo.md) | Arquitectura del código. |
| [03-funcionalidades-y-etapas.md](docs/03-funcionalidades-y-etapas.md) | Funcionalidades, calendario y etapas. |
| [04-guion-y-contratos.md](docs/04-guion-y-contratos.md) | Guion y contratos. |
| [05-comedia-y-narracion.md](docs/05-comedia-y-narracion.md) | Comedia y narración. |
| [06-revision-y-decisiones.md](docs/06-revision-y-decisiones.md) | Revisión de coherencia y decisiones. |
| [07-playtest-1.md](docs/07-playtest-1.md) | Primer playtest completo (PT-1): resultados, ajustes y observaciones de balance. |
| [08-informe.md](docs/08-informe.md) | Informe del proyecto. |
| [09-guion-exposicion.md](docs/09-guion-exposicion.md) | Guion de la exposición, plan B y preguntas probables. |
| [guia-rapida.md](docs/guia-rapida.md) | Guía rápida para jugar en cinco minutos. |
| [10-checklist-entrega.md](docs/10-checklist-entrega.md) | Lista de verificación de la entrega y etiquetas propuestas. |
| [13-ampliacion.md](docs/13-ampliacion.md) | Valoración de ampliar el mundo (más contratos y enemigos, encuentros, más zonas con refugios, otro reino con peaje, eventos únicos): coste, riesgos, orden y calendario. |
| [12-npcs.md](docs/12-npcs.md) | Hablar con los NPC: el diseño (reparto por zonas y días, hilo de historia, balance) y su estado: los 27 personajes están escritos (18 de la entrega y 9 de las zonas del norte). |
| [11-balance.md](docs/11-balance.md) | Balance de la economía del queso medido con el simulador: qué se midió, variantes de pagos y qué sigue. |

## Contexto académico

Proyecto final individual de la asignatura **Programación Declarativa**. Aplica hechos y reglas, unificación, resolución SLD, corte y negación, aritmética, metaprogramación y base de datos dinámica de Prolog. Fecha de entrega: 11 de diciembre de 2026.

## Autor

[@solerch5510](https://github.com/solerch5510)
