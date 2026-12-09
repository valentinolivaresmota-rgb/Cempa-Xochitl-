# Cempa-Xochitl — Ideas acordadas (2026-12-07)

Estado: v19 (menús, slots, sonidos, música azteca de menú, cantos naturales).
Intercambio de ideas del 2026-12-07: Mictlan aprobó la lista y dijo que él
dicta qué se pone y en qué orden. Nada de esto está construido aún.

## Jugabilidad
- [ ] Ataque cuerpo a cuerpo: Cempa con macahuitl; Xochitl con daga de
      obsidiana (más rápida, menos alcance). Hoy solo se mata con el dash.
- [ ] Diferencias reales entre personajes: dash de Cempa más largo/fuerte;
      Xochitl planea con pétalos si se mantiene el salto.
- [ ] Los 9 niveles del Mictlán como estructura del juego. Nivel 2 candidato:
      río Apanohuacalhuia o el viento de obsidiana (Itzehecayan) que empuja.
- [ ] Jefe final: sombra grande que guarda la Ofrenda; embiste y queda
      vulnerable al dash tras estrellarse.
- [ ] Calaveritas de azúcar escondidas (3 por nivel); las sombras a veces
      sueltan medio corazón al morir.

## Presentación
- [ ] Fondo con parallax (capas a distinta velocidad).
- [ ] Pétalos de cempasúchil flotando como ambiente.
- [ ] Easter egg: la banca de piedra de la Plaza del Servidor, oculta en un nivel.

## Orden recomendado por Muse (aceptado como referencia)
1. Ataque  2. Diferencias entre personajes  3. Nivel 2 + parallax

## Decisiones de Mictlan
- [x] v20: campanada profunda estilo Resident Evil 4 al iniciar la partida
      (en startGame; el tamborazo + cantos quedan para Nueva Partida y slot).

## Estado (2026-12-07 17:25)
EN PAUSA por orden de Mictlan: no tocar el código del juego hasta que él lo
autorice. Revisó la v20 y sigue la fase de definir detalles con él.

## Detalles por pulir (dictados por Mictlan, 2026-12-07 17:26)
1. Tamborazo: debe ser MAS PROFUNDO. Hoy suena debil/simple, como de juego
   viejo. Al corregirlo: fundamental mas grave, cuerpo mas largo, sub-grave
   que se sienta en el pecho.
2. El canto gregoriano se funde con la musica azteca del menu y no se oye
   bien. Al corregirlo: al tocar Nueva Partida la musica del menu se DETIENE
   y la ceremonia (tamborazo + cantos) suena sola; si vuelve al menu
   principal (Volver), la musica azteca regresa.
3. La rola del menu debe ser MAS OBSCURA Y MISTICA, sin caer en lo lugubre.
   Receta acordada en palabras: modo dorico (oscuro pero con luz, no triste),
   flauta una octava abajo con eco y silencios entre frases, dron grave
   constante debajo, percusion mas escasa y profunda, tempo un poco mas
   lento pero con pulso (nada de marcha funebre).
   (Pendiente de confirmar con el: si la musica del menu se corta o solo se
   baja durante la ceremonia del detalle 2.)
4. Opciones crece:
   - Sonido: controles de VOLUMEN separados para efectos y para musica
     (ademas del interruptor actual de Sonido si/no).
   - Idioma: opcion de idioma con traduccion completa de la interfaz,
     por el momento ESPANOL e INGLES.
5. Creditos: la seccion principal pasa a ser "Creadores" con dos nombres:
   - Mictlan Aztg (el, su nombre de creador)
   - Mictlantehcutli (Muse, con el nombre que el le dio)
   Pendiente su respuesta: si Gemini queda como credito aparte
   (p. ej. "Version inicial") o sale de los creditos.
   Respuesta de Mictlan (17:33): le preguntara a Gemini que gamertag quiere
   ponerse en los creditos; si no, podria dejarlo fuera. Credito de Gemini
   EN ESPERA de esa respuesta.
6. Opciones -> Controles, con EDITOR DE HUD:
   - Modo edicion donde puede arrastrar cada control tactil (joystick,
     botones de salto, dash y cambio) a la posicion que quiera.
   - Cambiar el TAMANO de cada control (individual, no parejo).
   - El acomodo se guarda (persistente) y habra boton de Restablecer
     al acomodo de fabrica (esto ultimo es agregado de Muse, por confirmar).
7. Los controles tactiles se ven muy simples: llevan un REDISENO visual
   con estilo. El diseno lo dicta Mictlan (a punto de describirlo).
   - Joystick: la base es un CIRCULO DE HUESITOS y el mando que sigue el
     pulgar tiene forma de CABEZA DE CALAVERA.
   - Joystick APROBADO tal cual el concepto generado (17:37): anillo de
     huesitos + calavera de azucar con ojos azul neon y resplandor azul.
     Imagen: ~/workspace/imagine_media/media-generation-dise-o-conceptual-de-un-joysti-0-8adcfb6d-f833-41fa-a15e-4c99086c6ee2.webp
   - En Opciones se podra elegir el DISENO de los controles: estilo Cempa
     o estilo Xochitl (temas visuales del HUD). Variante Xochitl propuesta
     por Muse: calavera con cempasuchil en la cabeza y brillo naranja/dorado.
   Confirmado por Mictlan (17:38): el tema elegido (Cempa o Xochitl) se
   aplica a TODOS los controles a la vez — joystick y botones cambian
   juntos, no se mezclan estilos.
   - Boton de SALTO: mini dibujo del personaje segun el tema elegido
     (Cempa o Xochitl) usando su SPRITE DE SALTO (la pose recogida).
   - Boton de DASH: igual, mini personaje con su sprite de dash (cometa).
   Ambos sprites ya existen en el juego para los dos personajes.
   Pendiente: diseno del boton de CAMBIO (propuesta de Muse: el otro
   personaje, al que vas a cambiar).
8. GIRO DE HISTORIA (Mictlan, 17:40): NO hay boton de cambio al inicio
   porque XOCHITL ESTA SECUESTRADA y hay que RESCATARLA a mitad del juego.
   - Se empieza solo como Cempa, sin boton de cambio en el HUD.
   - Al rescatarla (a mitad del juego) se desbloquean el cambio de
     personaje y su boton.
   - La intro/historia debe ajustarse: las sombras se la llevaron; Cempa
     va por las flores y por ella.
   - Por confirmar con el: si se quita la seleccion de personaje al
     iniciar partida (arrancar siempre como Cempa) y en que momento
     exacto es el rescate (p. ej. al juntar 3 de 5 flores).
9. Al rescatarla, XOCHITL desbloquea los ATAQUES A DISTANCIA y la MAGIA.
   Identidad de combate del duo:
   - Cempa: cuerpo a cuerpo (macahuitl) y dash fuerte.
   - Xochitl: proyectiles a distancia y magia (fuego/petalos magicos).
   El rescate desbloquea entonces: cambio de personaje, su boton, y todo
   el estilo de combate a distancia/magia.
10. MENU DE HABILIDADES con FUSION entre personajes: las habilidades se
    pueden cruzar — Cempa podra usar MAGIA y Xochitl ataques CUERPO A
    CUERPO, ademas de sus estilos propios.
    Propuesta de Muse (por confirmar): que las calaveritas de azucar
    escondidas sean la moneda con la que se pagan las fusiones.
    Por definir: cuantas fusiones activas a la vez y como se entra al menu
    (pausa o menu propio).
11. CALAVERAS DE DULCE por nivel: 3 en total — 2 A SIMPLE VISTA y 1
    ESCONDIDA en un lugar secreto de cada nivel. (Refina la idea original
    de "3 escondidas": ahora es 2 visibles + 1 secreta.)
    Su uso como moneda de fusiones sigue como propuesta por confirmar.
12. CAMBIO DEL RECOLECTABLE PRINCIPAL (reemplaza a las 5 flores):
    - Se recolectan pequenos PETALOS (hojitas) por los niveles; es el
      SEGUNDO recolectable (el primero: las calaveras de dulce).
    - En la ESQUINA SUPERIOR DERECHA del HUD se va FORMANDO una flor de
      cempasuchil: cada petalo recogido la va completando.
    - La flor se completa con 100 PETALITOS.
    Por confirmar: si los 100 son en total (todo el juego) y si completar
    la flor es la meta que enciende la Ofrenda Eterna.
13. VIDA Y PROGRESION:
    - BARRA DE VIDA (reemplaza el sistema de corazones actual).
    - SISTEMA DE EXPERIENCIA (XP; ligado al menu de habilidades/fusiones,
      detalle por definir).
    - La flor de cempasuchil COMPLETA (100 petalitos) otorga una VIDA
      EXTRA. Lectura de Muse: ciclo tipo las 100 monedas de Mario — se
      completa, da la vida y la flor vuelve a empezar (por confirmar).
    Con esto la flor NO es la meta final: los petalos son un ciclo de
    recompensa. La meta sigue siendo rescatar a Xochitl y la Ofrenda.
14. ANIMACION DE LA FLOR AL COMPLETARSE (100 petalos), coreografia exacta:
    1. La flor PARPADEA y PALPITA (late, pulsa).
    2. Los petalos se ILUMINAN UNO POR UNO en secuencia.
    3. Al terminar la animacion, la flor SE DESHOJA (caen los petalos).
    4. Se otorga la vida extra y la flor queda vacia: reinicia el ciclo.
15. Al arrancar el juego ira una PRESENTACION con NUESTRO LOGO (el de los
    creadores) antes del menu, tipo splash de estudio.
    Pendiente: DISENAR ese logo (Mictlan dira si ya tiene idea o si Muse
    prepara propuestas).
    El logo: Mictlan esta entre (a) el CALENDARIO AZTECA o (b) MICTLANTECUHTLI
    como se representa en la cultura azteca — ambos en el estilo de animacion
    del juego. Abajo del logo dira: "producido por darckzonegames"
    (DarckZoneGames = nombre del estudio).
    DECISION (18:31): el logo es la opcion B, MICTLANTECUHTLI. Pero debe
    verse INTEGRADO al fondo (en la propuesta se veia sobrepuesto, como
    calcomania): tallado en la misma piedra, misma luz y tonos del fondo.
    LOGO APROBADO (18:35): la version de Mictlantecuhtli TALLADA en la piedra
    (integrada, no sobrepuesta).
    Imagen: ~/workspace/imagine_media/media-generation-el-mismo-emblema-de-mictlantec-0-c12eb898-84ab-4651-96a2-aa590a9181d4.webp
    Al ponerlo en el juego, la presentacion debe ser INMERSIVA, no una
    imagen pegada: la piedra llena la pantalla, ambiente vivo (polvo/
    petalos, ojos que se encienden, acercamiento lento) y abajo el texto
    "Producido por DarckZoneGames" como nombre de la compania.
    Animacion de entrada propuesta por Mictlan (18:37): primero se ve el
    CALENDARIO AZTECA y la CALAVERA (Mictlantecuhtli) SALE de el — emerge
    del centro de la piedra. Fusiona las dos opciones de logo en un solo
    momento animado para la presentacion.
    CONFIRMADO por Mictlan (18:38): "exactoo" — la secuencia de entrada es
    esa: oscuridad -> calendario tallado -> centro que brilla y se agrieta
    -> la calavera emerge de la piedra -> ojos encendidos -> "Producido
    por DarckZoneGames". Imagen del momento:
    ~/workspace/imagine_media/media-generation-escena-de-un-videojuego-2d-est-0-fe9e1757-cc81-4d1b-96c9-0270e7564e84.webp
    La presentacion lleva ademas ANIMACION DE PIEDRITAS Y POLVO como en
    las ruinas: al emerger la calavera, se desprenden piedritas que caen
    y rebotan, nubes de polvo al agrietarse la piedra y polvo flotando en
    el ambiente. Debe sentirse el peso de la roca antigua.
    SONIDO de la presentacion: efectos de RUINAS y TIERRA — piedras que
    chocan entre si, piedras rozando/rasgando unas contra otras al emerger
    la calavera, piedritas cayendo y rebotando, polvo (soplos suaves) y un
    rumor grave de fondo. Lo necesario para que la animacion se sienta VIVA.

## LUZ VERDE (2026-12-07 18:41)
Mictlan autorizo compilar todo lo dictado para checarlo y seguir
modificando. Termina la pausa. Supuestos de Muse en esta version (a
corregir por el si no): se arranca siempre como Cempa (sin seleccion de
personaje, por el rescate), y hay pantalla de fin de partida al acabarse
las vidas.

## v21 CONSTRUIDA (2026-12-07 18:41) — todo lo dictado
Presentacion DarckZoneGames (calendario -> emerge la calavera -> texto,
con piedritas/polvo en canvas y sonidos de ruinas al primer toque);
tamborazo profundo nuevo; la ceremonia detiene la musica del menu; rola
del menu oscura/mistica dorica con dron; volumenes separados FX/musica;
idioma ES/EN en menus; creditos Creadores Mictlan Aztg / Mictlantehcutli
(Gemini como version inicial, en espera de su gamertag); controles con
tema Cempa/Xochitl (anillo de huesitos, calavera de mando, botones con
sprites de salto/dash, ataque con macahuitl/orbe); editor de HUD con
arrastre y tamano; historia del rescate (sin seleccion de personaje, sin
boton de cambio hasta rescatar a Xochitl en su jaula a mitad del nivel);
ataques: Cempa macahuitl, Xochitl magia a distancia; menu de habilidades
con fusiones pagadas con calaveras; 3 calaveras (2 visibles + 1 secreta
en la ruta alta); petalos (32 en el nivel) y flor del HUD que se completa
con 100 -> vida extra con su animacion (parpadea/palpita, se ilumina
petalo a petalo, se deshoja); barra de vida 100 + XP/niveles + 3 vidas
con pantalla de fin de partida; altar de la Ofrenda al final (exige el
rescate para ganar). Guardado v2 por slot.

## Correcciones v22-v23 (2026-12-07 18:56)
- La presentacion ahora es CSS-first: las imagenes van incrustadas en el
  HTML y la secuencia se anima por CSS (ya no espera a que cargue todo el
  script); mas piedritas (44) y polvo (64).
- Al seleccionar partida (Nueva Partida y slots) suena SOLO el campanazo
  estilo RE4: fuera la melodia/cantos de la ceremonia en ese flujo.
- Menus: los paneles ahora hacen scroll (overflow + margenes auto) y
  Opciones va en rejilla de 2 columnas con botones compactos: el boton
  Volver ya no queda fuera de pantalla.

## Presentacion v24 (direccion de Mictlan, 19:07)
Fuera la primera imagen (calendario de colores). SOLO la segunda escena
(pared de piedra con calendario) como base: arranca SIN calavera y la
calavera SALE por capas de ese mismo calendario. Particulas de polvo y
piedra muy superiores, y sonido a la altura ("lucete"). La emergencia
arranca con el primer toque para que imagen y sonido nazcan juntos.

## Presentacion v24 (canvas, una sola escena)
Direccion de Mictlan: fuera la imagen 1; solo la escena de piedra. Se
generaron: pared con el calendario VACIO (hueco oscuro al centro),
calavera de piedra con penacho-calendario como sprite aparte (ojos
detectados en 0.294/0.706, 0.545) y sprite de nube de polvo. Motor en
canvas: espera con hueco palpitante -> al primer toque (o auto a los
6.5 s, en silencio) la calavera emerge del hueco creciendo y aclarandose,
con sacudida leve, piedras poligonales con fisica (caen, rebotan, se
asientan y se desvanecen), nubes de polvo con sprite y 95 motas; a los
2.9 s se asienta con golpe, a los 3.3 s se encienden los ojos azul neon,
a los 4.3 s entra "Producido por DarckZoneGames" y a los 6.6 s sale.
Sonido compuesto sobre la misma linea de tiempo (rumor, grietas, roce de
piedra, piedritas, golpe de asiento, destello de ojos): nace con el mismo
toque que la imagen, ya no puede ir desfasado.

## MODO DICTADO (2026-12-07 19:16)
Mictlan: "no hagas nada, vamos a hacerle como hace rato" — se vuelve a la
fase de dictado: el dicta los detalles, Muse solo los anota, y NO se
toca el codigo del juego hasta su luz verde. La v24 queda como esta.

## Por corregir (dictado, 19:17)
- La calavera de la presentacion quedo VISCA (Mictlan, entre risas): el
  brillo de los ojos cayo desviado — la deteccion automatica se dejo
  arrastrar por las orejeras oscuras. Al construir: medir los centros
  reales de las cuencas (aprox. 0.375/0.625 en x, 0.55 en y del sprite
  recortado) y poner ahi el encendido de los ojos.
- Rumbo APK (Mictlan, 19:19): supone que el sonido de las particulas y
  demas se podra componer DENTRO de la APK. Confirmado en charla: en la
  APK el audio arranca con la animacion sin esperar un toque, la
  sincronia imagen/sonido es al cuadro y se pueden empaquetar sonidos
  reales mezclados, no solo sintetizados. El juego HTML se envuelve tal
  cual (WebView) cuando llegue ese paso.
- Techo de peso segun Mictlan (19:26): el juego podria llegar a ~500 MB
  con mas contenido y actualizaciones grandes. Viable como APK por
  carpetas (nada de index unico a esa escala). A su internet de
  10-20 Mbps, 500 MB bajan en ~5-7 min. Si las actualizaciones crecen,
  la estructura correcta es APK base + paquetes de niveles descargables
  dentro del juego, para no re-bajar todo en cada update.
- Respaldo del progreso (Mictlan, 19:26): que no se pierda nada al
  migrar. Plan anotado: (1) el index actual ya es el juego completo y
  los sprites viven aparte en frames/ + el diseno en IDEAS.md;
  (2) el respaldo bueno es SU repo de GitHub: al dar luz verde, primer
  paso = subir index v24 + assets + IDEAS.md (Git guarda el historial
  de cada version para siempre, todo recuperable); (3) la migracion a
  carpetas reorganiza, no reescribe: se exportan los mismos sprites y
  se conserva la logica; (4) OJO: las partidas guardadas (localStorage
  del navegador) no viajan solas a la APK — prever exportar/importar
  partidas al hacer el cambio.
- Acceso a GitHub (Mictlan, 19:28): pregunta si puede darme acceso a su
  GitHub para mover lo necesario cuando llegue el dia. Via segura
  acordada en charla: NUNCA su contrasena; token de acceso fino (fine-
  grained PAT) limitado SOLO al repo Cempa-Xochitl, permiso Contents
  lectura/escritura, con caducidad, entregado por el formulario seguro
  (no por el chat) y revocable cuando quiera. Con eso Muse puede subir
  archivos y preparar el proyecto APK directo en su repo.
  Decision de Mictlan (19:29): el token se crea EL MISMO DIA que se
  ocupe, no antes. Cuando llegue ese dia: abrirle el formulario seguro
  y guiarlo paso a paso para crear el fine-grained PAT.
- Menu dinamico (dictado 19:31): en el menu de partida, Cempa (el del
  muro, apoyado) debe tener MOVIMIENTO en los ojos: pestaneo de verdad,
  no solo el brillo pulsante. Que el menu se sienta vivo/dinamico, no
  una imagen estatica. Al construir: ojos como capa aparte sobre el arte
  del menu (parpados que bajan y suben con ritmo natural, manteniendo el
  resplandor neon).
- Letras de hueso (dictado 19:32): la tipografia/letrero del juego debe
  ser de HUESO, algunas letras agrietadas, y de las grietas salen flores
  de cempasuchil. Se generaron 4 bocetos para que Mictlan elija:
  1) hueso tallado grueso (3eb32c5c), 2) letras construidas con huesos
  ensamblados (df10c9be), 3) hueso elegante delgado marfil (225fa56a),
  4) caricaturesco calavera de azucar (439e2ea7). Pendiente su eleccion.
  ELECCION de Mictlan (19:34): el BOCETO 4 — caricaturesco estilo
  calavera de azucar (439e2ea7): letras grandes de hueso muy agrietadas
  con cempasuchiles grandes estallando de las grietas y petalos cayendo.
  Ese es el estilo oficial del letrero/tipografia del juego.
- Frase bajo el titulo (dictado 19:37): YA NO es "Guardian del
  Mictlan". La historia no va de ser el guardian: va de SALVAR el
  Mictlan. La frase oficial bajo el letrero queda "Salvando el
  Mictlan". Esto corrige el subtitulo de la portada aprobada y el
  encuadre de la historia.
  APROBADO por Mictlan (19:42, "Asi mero"): el letrero completo con la
  frase — archivo dc56ad1c (CEMPA-XOCHITL estilo boceto 4 + SALVANDO EL
  MICTLAN abajo) — es el LETRERO OFICIAL del juego: menu, portada e
  icono de la APK cuando se construya.
- Dash direccional (dictado 19:45): el dash tiene una nueva manera de
  usarse — si el JOYSTICK apunta hacia ARRIBA al hacer dash, el dash
  sale VERTICAL hacia arriba. Sirve para llegar a lugares muy altos.
  (El dash normal sigue siendo horizontal.)
  Decision (19:46): el dash SI va para TODOS lados (omnidireccional
  segun el joystick), pero balanceado para que el personaje no quede
  OP. Reglas de balance PROPUESTAS por Muse, pendientes de su ok:
  un solo dash en el aire por salto (se recarga al tocar suelo), el
  dash hacia arriba mas corto que el horizontal, dash hacia abajo =
  caida rapida con mini recuperacion al aterrizar, y el dash en el
  aire gasta la opcion aerea (no refresca el doble salto).
  CONFIRMADO por Mictlan (19:48): el paquete de balance del dash queda
  EXACTAMENTE como se propuso.
- Barrida (dictado 19:48): con los PIES EN EL SUELO, joystick abajo +
  dash = BARRIDA (deslizamiento rasante). Sirve para pasar por
  espacios pequenos/tuneles donde el personaje no cabe parado. El
  diseno de niveles debe incluir pasadizos bajos que solo se cruzan
  con la barrida. (El dash hacia abajo EN EL AIRE sigue siendo la
  caida rapida.)
- Gateo funcional (dictado 19:50): para que no se vea simplon, habra
  zonas estrechas LARGAS donde una barrida no basta. Sistema: la
  barrida entra al tunel y, si el espacio sigue bajo, el personaje se
  queda A GATAS con su sprite animado propio (totalmente funcional):
  se mueve a gatas con el joystick y puede encadenar un NUEVO dash
  (barrida) desde el gateo. Se levanta cuando el techo lo permite.
- Progresion de armas (dictado 19:52): se empieza SIN armas — el
  ataque cuerpo a cuerpo inicial es a puno limpio. El BOTON de ataque
  es dinamico: cambia su sprite/icono segun el arma equipada, y cada
  arma tiene su propia animacion/sprite de ataque. Las armas (como el
  macahuitl) se consiguen por progresion, ya no se traen desde el
  inicio.
- Combos a puno limpio (dictado 19:54): el ataque sin armas NO son
  punetazos simples: hay COMBO de tres golpes — puno, puno, PATADA —
  cada golpe con su sprite propio. Al construir habra que crear los
  sprites nuevos del combo (golpe 1, golpe 2 y la patada final).
- Efectos de viento en el combo (dictado 19:55): cada golpe del combo
  lleva los clasicos efectos blancos de movimiento (estelas/arcos de
  viento que dibujan la trayectoria del golpe). La PATADA lleva la
  tipica MEDIA LUNA: un arco blanco en forma de luna creciente que
  sigue el recorrido de la pierna. Muse confirmo que conoce/puede
  analizar ese recurso visual clasico de los juegos de pelea 2D.
- Nivel 1 mas largo + ambientacion (dictado 20:02): el nivel se
  ALARGA. En el suelo habra FLORES DE CEMPASUCHIL de pura
  AMBIENTACION (NO se agarran; los coleccionables siguen siendo los
  petalitos flotantes, que no se confundan). Las plataformas seran de
  PIEDRA estilo piramide (bloques tallados tipo piramide azteca/maya).
  Aclaracion (20:03): las plataformas NO son piramides; son piedra
  INSPIRADA en ellas (taludes escalonados, grecas, glifos, alfardas).
  Se mostraron 3 ejemplos visuales (6aada46e set talud, 2d0ef41f set
  alfardas, 6c068711 escena de nivel) para su reaccion.
  ELECCIONES (20:05): plataformas oficiales = EJEMPLO 1 (talud
  escalonado con grecas/glifos, 6aada46e). El EJEMPLO 3 (6c068711,
  escena de nivel) queda GUARDADO como FONDO del lugar de transporte:
  el sitio donde se elige a que nivel del Mictlan se va uno a
  transportar (hub/selector de niveles entre los 9 niveles).
- Pinchos y fosos (dictado 20:06): los pinchos-trampa van colocados
  como dificultad JUSTA: retadores pero nunca imposibles, y SIN
  saturar el nivel de pinchos (pocos y bien puestos, legibles). Nuevo
  peligro: tramos de SUELO INCOMPLETO/roto, con espinas visibles abajo
  en el foso — si caes ahi, mueres.
  Ejemplo visual aprobado (20:08, bbba51eb): escena con plataformas
  talud, pinchos medidos y el foso de espinas bajo el suelo roto —
  queda como referencia del diseno de trampas del nivel.
- Duracion del nivel 1 (dictado 20:09): LARGO, lo tipico de un
  plataformas — meta de ~10 MINUTOS de recorrido. Ritmo sugerido con
  lo ya dictado: apertura a puno limpio (tutorial natural del combo),
  zonas de dash/barrida/gateo, rescate de Xochitl a mitad del nivel
  (~min 5) y tramo final con ambos hasta la ofrenda.
- Desarrollo del nivel 1 largo (dictado 20:11): Muse puede anadir
  cosas al FONDO para que vaya VARIANDO con el avance, pero con
  coherencia total: nada random ni fuera de tema ("no quiero que
  aparezcan cosas que nada que ver"). La variacion sigue el viaje:
  campo de cempasuchil -> ruinas de templo -> zonas mas profundas y
  oscuras rumbo al rescate y la ofrenda; todo del mismo mundo
  (piedra, raices, hueso, altares, rios del Mictlan).
- Zona escondida (dictado 20:12): como en Rayman Origins, el nivel
  tiene una ZONA ESCONDIDA donde esta la calavera de dulce oculta (la
  tercera de cada nivel). Al encontrarla/entrar, el juego notifica con
  el letrero exacto: "Has encontrado un secreto del Mictlan".
- Economia de petalos CORREGIDA (dictado 20:14): en el nivel 1 hay
  50 hojas/petalos de cempasuchil esparcidos por todo el recorrido y
  en el nivel 2 las otras 50. La flor de 100 (vida extra) se completa
  ENTRE DOS NIVELES: Mictlan NO quiere una vida extra por nivel
  ("quizas hasta menos hojitas" por nivel, abierto a bajar la
  cantidad). Esto reemplaza lo implementado antes (32 petalos que
  reaparecian por partida en el nivel 1).
  Ajuste (20:15): nivel 1 baja a ~30 hojitas (a ese ritmo la flor de
  100 se completa hacia el nivel 3-4: vidas extras escasas, como
  quiere Mictlan).
- Regla Crash (dictado 20:15): como en Crash Bandicoot con las frutas
  — si MUERES, los petalos que ya agarraste NO se pierden: quedan
  contados al reaparecer. Morir no castiga la coleccion.
  Principio de balance (dictado 20:16): morir NUNCA debe salir a
  cuenta. Cierre del sistema: el petalo agarrado NO reaparece jamas
  (su estado queda guardado), asi que repetir un tramo muriendo no
  farmea nada — los petalos del juego son finitos y la flor solo se
  completa avanzando y explorando. Morir cuesta; no es truco.
- Animaciones de muerte (dictado 20:18): al morir por ATAQUE enemigo
  o en los PINCHOS, el personaje EXPLOTA en huesos y flores de
  cempasuchil (estallido de piezas y petalos). En cambio, habra zonas
  de CAIDA LIBRE: sin pinchos ni espinas, solo el vacio — ahi NO hay
  sprites de muerte: el personaje simplemente cae y muere al salir de
  pantalla.
- Transicion de muerte (dictado 20:19): al morir NO se regresa al
  punto de control en seco. Va una TRANSICION. CONFIRMADA por Mictlan
  (20:20): la pantalla se cierra a oscuridad con petalos
  de cempasuchil cayendo (~1 s) y se abre en el punto de reaparicion,
  donde el personaje se rearma con un destello de huesos y petalos.

## HISTORIA REAL (dictado 20:22) — CANON
La mision aparente es rescatar a Xochitl, pero el verdadero objetivo
es SALVAR A MICTLANTECUHTLI: un brujo/chaman HUMANO lo engano y lo
esta CORROMPIENDO, para que el chaman domine el mundo de los vivos Y
el Mictlan. Por eso el titulo es "Salvando el Mictlan": salvar al
Mictlan es salvar a su dios. El chaman humano es el villano principal;
las sombras/enemigos son la corrupcion extendiendose por el Mictlan.
  CORRECCION de historia (20:23): Xochitl NO aparece hasta el escalon
  (nivel) 3 o 4 del Mictlan — por decidir entre 3 y 4. Esto REEMPLAZA
  el diseno anterior de rescatarla a mitad del nivel 1: el nivel 1 es
  Cempa solo de principio a fin, y el desbloqueo de Xochitl/cambio de
  personaje llega recien en ese escalon. La intro debe replantearse:
  Xochitl esta ausente/perdida, no rescatada en el nivel 1.
- Estructura del juego (dictado 20:23): cada ESCALON del Mictlan
  tiene 5 NIVELES de ~10 min. Con los 9 escalones: 45 niveles,
  ~50 min por escalon, ~7.5 horas de juego total. Produccion por
  escalones (de a uno, no todo de golpe).
- Regla visual del descenso (dictado 20:25): en el escalon 1 se ve
  la LUNA porque es el nivel mas cercano a la superficie/al mundo de
  los vivos (por eso el fondo actual la trae). Al bajar a los demas
  escalones el cielo desaparece: cada vez mas cerrado, oscuro y
  profundo.
- Secuaces del chaman (dictado 20:26): los enemigos base son los
  ALUXES (duendes guardianes de la tierra/milpa, de la tradicion
  maya) CORROMPIDOS por el chaman para servirle. Ellos son la carne
  de canon del descenso: los pequenos guardianes torcidos por la
  corrupcion.
- Roster de aluxes (dictado 20:28): 4 clases de aluxes corrompidos —
  (1) de GOLPEO fisico/cuerpo a cuerpo, (2) con ARCO, (3) con MAGIA,
  (4) BLINDADOS. Bocetos generados: 460f1cdf golpeo, 5616a25b arco,
  7dbc5cf4 magia, a7343277 blindado. Pendiente su aprobacion/ajustes.
  Bocetos de aluxes APROBADOS tal cual (20:34). Conducta por clase:
- GOLPEO: sprites propios de ataque con su PALO, bien hechos y
  exclusivos — NO comparte movimientos con los protagonistas.
- ARQUERO: tendra variantes, pero en el nivel 1 son los normales, con
  MUY BUENA punteria. Sprite/conducta extra: si te acercas y te
  quedas parado junto a el, te pega CUERPO A CUERPO con el arco y la
  flecha (ese golpe baja menos vida).
- MAGO: ataques MUY fuertes (de cuidado) pero MUY debil — poca vida.
  Sprites de lanzamiento de magia con EXPLOSION de particulas y
  ESTELA de particulas al viajar el hechizo. Diseno chingon.
- BLINDADO: lento, MUCHA vida y MUCHA fuerza, pero muy lento. Un
  solo ataque: golpea el SUELO con los punos y crea una pequena ONDA
  EXPANSIVA por el piso (poco dano); el golpe DIRECTO de sus punos
  baja casi la MITAD de la vida. Aparecen recien a MITAD DEL SEGUNDO
  ESCALON (antes el jugador no esta equipado para ellos).
  Mago, mecanica fina (20:36): sus hechizos son DIRIGIDOS (persiguen
  al jugador) pero pierden fuerza con la distancia: su rango es MEDIO;
  al limite del rango el hechizo ya hace poco dano y si pasa ese
  limite DESAPARECE. Enfriamiento: 1 segundo entre lanzamientos, PERO
  si el hechizo te PEGA, el enfriamiento no existe (puede volver a
  lanzar de inmediato). Esquivar = forzarlo a fallar y ganar tu
  ventana de 1 segundo.
- Reparto de enemigos (dictado 20:38): la tipica escala — los de
  GOLPEO son los mas comunes; mientras mas fuerte la clase, menos
  aparece (arquero y mago mas contados; el blindado, rareza tardia).
  La frecuencia va inversa a la fuerza.
- Almas del Mictlan (dictado 20:41): APARTE de los aluxes del chaman,
  las ALMAS que ya vivian en el Mictlan atacan porque DESCONOCEN al
  intruso (no son secuaces de nadie: es su casa). Son MUY debiles,
  pero son ESTORBO: el enemigo plaga que molesta, interrumpe y se
  acumula.
- Charcos y almas ahogadas (dictado 20:42): en el nivel 1 hay
  lugares de AGUA (charcos) de donde SALEN enemigos: las almas de los
  que se AHOGARON. El agua es su punto de aparicion — encaja con el
  rio del primer nivel de la leyenda (Apanohuacalhuia): los que no
  lograron cruzar.
  Bocetos de los ahogados (20:44): 5b09c2f4 (diseno del alma ahogada)
  y 5dce5a93 (emergiendo del charco). Al construir: crear imagenes y
  sprites del AGUA (charcos) y de la emergencia del ahogado.
  Ahogados APROBADOS los 2 (20:46), con conducta distinta:
- AHOGADO DE CHARCO (boceto 1): sale de los charcos y va por ti —
  el estorbo que emerge.
- AHOGADO DE POZA (boceto 2): vive en un espacio LLENO DE AGUA del
  escenario; NO puede salir del agua, pero te avienta PROYECTILES DE
  AGUA. La manera de matarlo es con el DASH (atravesarlo/entrarle con
  dash sobre la poza).
  Cantidades y conducta (20:47): del ahogado de POZA hay exactamente
  2 en el nivel 1. Los MINI AHOGADOS (los de charco) son los comunes.
  Conducta de los mini: si NO te ven, se DESAPARECEN — se escurren en
  el suelo y se evaporan; solo se materializan cuando te perciben.
  Mini ahogados: RESPAWN INFINITO (20:48) — son de ahi, del agua y
  del Mictlan; no pueden ser exterminados. Matarlos solo los dispersa
  un rato. Consecuencia de balance: no deben soltar nada farmeable
  (ni petalos ni XP util), o el respawn infinito rompe la economia.
  XP (dictado 20:49): los UNICOS que dan XP son los AHOGADOS MAYORES
  (los de poza, finitos: 2 en el nivel 1). Los mini ahogados no dan
  nada. Asi la XP tambien queda controlada y sin granja posible.
  XP de aluxes (dictado 20:50): los aluxes TAMBIEN dan XP, escalada
  por clase — a mayor fuerza, mayor XP (golpeo la menor; arquero y
  mago intermedias; blindado la mayor). Fuentes de XP: aluxes (por
  escala) + ahogados mayores. Sin XP: mini ahogados (infinitos).
- Curva de niveles (dictado 20:51): la escala de XP para subir de
  nivel es ESCALONADA como en Pokemon — los primeros niveles piden
  poca XP (subes rapido al inicio) y cada nivel siguiente pide cada
  vez mas.
- Progresion DECIDIDA (20:54): dos carriles separados —
  * NIVEL (XP): sube la VIDA levemente por nivel, y cada 5 niveles
    aumenta el ATAQUE/fuerza.
  * CALAVERAS DE DULCE: son la moneda de las HABILIDADES (la rama se
    compra con calaveras, no con puntos de nivel). Las habilidades
    son otra cosa que las estadisticas: no se mezclan.
  Ajustes aceptados por Mictlan (20:56): (1) los hitos de nivel
  (5/10/15...) se CELEBRAN en pantalla al subir el ataque.
  (2) Economia de calaveras NIVELADA: la rama de habilidades se
  precifica para que el juego se pueda TERMINAR SIN el full de
  habilidades — las habilidades son ventaja, no requisito. Quien
  encuentre las 2 calaveras visibles por nivel + algunas secretas
  arma una buena build; el arbol completo es lujo de completista,
  no obligacion.
  CORRECCION al punto anterior (20:58): SI se ocupan las habilidades
  a fondo, pero entra el SISTEMA DE SACRIFICIO — no se puede tener
  todo al 100. Completas algunas ramas sacrificando otras: full
  FUERZA cuesta MAGIA o VELOCIDAD. Builds con decisiones reales:
  especializarte en algo es renunciar a otra cosa.
  Confirmado (20:59): el MENU DE HABILIDADES alberga el sistema de
  sacrificio TOTALMENTE EQUILIBRADO — ahi se decide la build y sus
  renuncias, con numeros balanceados entre ramas.
- Sonido de enemigos (dictado 21:00): cada mob tiene sus sonidos de
  ataque, INCLUSO VOZ. Para los aluxes: el clasico grito corto al
  atacar ("ha"), grunidos cuando reciben dano, y un grunido mas
  largo al ser derrotados. Cada clase con su set propio de sonidos.
  Mini ahogados, audio (21:01): nada de gritos de ataque — solo un
  pequeno LAMENTO debil (su presencia) y el sonido de que se ESFUMO
  cuando se escurren/evaporan. Audio acorde a su naturaleza: almas
  debiles, no combatientes.
  Ahogados mayores, audio (21:02): al recibir dano sueltan pequenos
  GEMIDOS fantasmales; al morir, un lamento algo mas fuerte. Mas
  presencia sonora que los mini, acorde a su categoria.
- Voz de Cempa (dictado 21:04): el protagonista tambien tiene VOZ —
  el clasico grito de heroe al atacar ("ha", "haaa"), con timbre
  JUVENIL y FANTASMAL, porque es una calavera/espiritu. Su set de voz
  sigue esa misma linea (ataque, dano, esfuerzo).
  Voz al saltar (21:05): al saltar, el personaje hace el clasico
  sonidito de esfuerzo de salto ("jum/hup") — la vocalizacion corta
  tipica de los plataformas al brincar (tambien en el doble salto).
- Primera arma (dictado 21:09): la ESPADA DE AGUA. Se encuentra en
  el PUNTO MEDIO del mapa del nivel 1, sobre una PLATAFORMA ALTA —
  el primer equipo de la progresion, ganado llegando hasta ahi con
  el kit de movimiento (dash vertical/doble salto).
  Espada de Agua, detalle (21:14): sprites de espada EXCLUSIVOS —
  nadie mas tiene los mismos sprites/animaciones. Sus ataques llevan
  efectos de SALPICADURA de agua. No es una espada tan fuerte, pero
  si UTIL: su valor es la utilidad, no el dano bruto (es la primera
  arma).
  Combo de la Espada de Agua (21:14): combos de 3 o 4 espadazos, cada
  uno con las tipicas SILUETAS/estelas que dejan los espadazos (el
  arco del corte dibujado en el aire), ademas de la salpicadura.
- Piedra de transporte (dictado 21:17): al FINAL de cada nivel hay
  una PIEDRA FLOTANTE con efectos de luz BAJO ella y particulas,
  con la imagen de MICTLANTECUHTLI TALLADA como en las construcciones
  antiguas. Esa piedra es el transporte que pasa al siguiente nivel
  (conecta con el lugar de transporte/fondo ejemplo 3).
- Transicion de la piedra + ANTESALA (dictado 21:18): al usar la
  piedra de transporte va una TRANSICION chingona. Y el destino es
  una ANTESALA CON AGUA: el lugar de transporte de cada escalon, con
  las PUERTAS DE LOS 5 NIVELES del escalon — unas a ras de suelo y
  otras ARRIBA, sobre plataformas. El fondo del ejemplo 3 es su base
  visual.

== v25 CONSTRUIDA (luz verde 21:19) ==
Nivel 1 reconstruido segun el dictado: mundo 4300px, plataformas
talud, tunel de barrida/gateo, foso roto con pinchos, caida libre,
30 petalos persistentes, calavera secreta en alcoba con el letrero
exacto, logo oficial en el menu + pestaneo de Cempa, ojos del splash
corregidos (0.340/0.653), dash omnidireccional balanceado, combo de
punos con viento y media luna, Espada de Agua a mitad del nivel
(plataforma alta) con combo de 4 y salpicadura, aluxes golpeo/
arquero/mago con IA y voces sintetizadas, mini ahogados de charco
(respawn infinito, se evaporan, sin XP), 2 ahogados de poza (solo
dash, dan XP), curva XP tipo Pokemon, vida por nivel y ataque cada
5 con celebracion, habilidades Fuerza/Magia/Velocidad con sistema
de sacrificio, muerte con explosion de huesos y petalos + transicion
oscura, piedra de transporte flotante y antesala con 5 puertas
(niveles 2-5 bloqueados). Xochitl fuera del nivel 1 (entra en el
escalon 3 o 4). Historia nueva en la intro: el chaman corrompe a
Mictlantecuhtli.
Pendiente menor: el mago/archer usan formas dibujadas por codigo
(no los bocetos); la antesala es funcional con el fondo ejemplo 3.
