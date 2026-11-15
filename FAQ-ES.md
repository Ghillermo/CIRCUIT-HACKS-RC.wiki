# Preguntas frecuentes

*[English version](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/wiki/FAQ) · [Inicio](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/wiki/Home#en-español) · [Hoja de ruta](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/wiki/Roadmap-ES) · [Guía por vistas](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html) · [Cambios](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/blob/main/docs/CHANGELOG.md)*

Versiones actuales (2026-11-13): **RC4.11** y **RC4.11S**, y la **Beta 5.56**.

## Instalar

**1. ¿Qué es CIRCUIT-HACKS?**
Un conjunto de parches para el firmware oficial 1.2.1 (build 4486) del **Novation Circuit Tracks**. El instalador toma el firmware oficial que descargas de Novation, lo parchea en el navegador y lo envía al aparato. Añade funciones en todas las vistas: un sinte en las pistas MIDI, controles nuevos de drums, Master FX, arpegiador, escalas y acordes, y más. Ver la [lista de características](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/index.html) y la [guía por vistas](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html).

**2. ¿Es seguro? ¿Puedo volver al firmware original?**
El bootloader de Novation no se toca nunca: siempre se puede enviar otra vez el firmware oficial. Si el aparato no arranca, mantén **Scales + Preset + Note** al encenderlo: es el modo bootloader de Novation, y desde ahí se puede enviar cualquier firmware. **Haz una copia de la tarjeta SD antes de instalar** cualquier versión. Ver [Instalar y volver atrás](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#instalar).

**3. RC, RC «S» o Beta: ¿cuál instalo?**
- **RC** (versión candidata, ahora RC4.11): las funciones probadas en conjunto.
- **RC S** (RC4.11S): lo mismo, pero el mod nunca escribe ficheros propios en la tarjeta SD (sin guardar patches propios, samples ni copias entre packs). La opción más segura.
- **Beta** (ahora la Beta 5.56, probada en parte en el aparato): la RC + las funciones más nuevas. Todo arreglo va a la RC y a la beta; las funciones nuevas, primero a la beta.

**4. ¿Funciona en el Circuit original o en el Circuit Rhythm?**
No: CIRCUIT-HACKS es solo para el **Circuit Tracks** (firmware 1.2.1, build 4486). Para el **Circuit Rhythm** hay un proyecto aparte, [Circuit Remix](https://github.com/Ghillermo/CIRCUIT-REMIX), que lleva estas funciones y añade otras propias.

**5. ¿Cómo se instala?**
1. Descarga [`rc_uploader.zip`](https://ghillermo.github.io/CIRCUIT-HACKS-RC/rc_uploader.zip), descomprímelo y abre `rc_uploader.html` en **Chrome o Edge** (admiten Web MIDI con SysEx).
2. Descarga el firmware oficial 1.2.1 (build 4486) de [Novation Components](https://components.novationmusic.com/api/v2/firmwares/168/file) y cárgalo en la página.
3. Pon el Circuit Tracks en **modo bootloader** (mantén **Scales + Preset + Note** al encenderlo), conéctalo por USB, elige la versión y envía. Enviar con el aparato en su firmware normal también suele funcionar, pero el modo bootloader es la forma segura (ver la pregunta 7).

El instalador lleva la última RC y las betas posteriores; las versiones anteriores están en el [instalador antiguo](https://ghillermo.github.io/CIRCUIT-HACKS-RC/rc_uploader_old.zip) (`rc_uploader_old.zip`), que se usa igual.

**6. El instalador no encuentra el aparato o rechaza el fichero.**
Usa Chrome o Edge y permite el acceso a MIDI / SysEx cuando lo pida el navegador. Cierra cualquier programa que tenga el puerto MIDI abierto (Components, un DAW). El fichero tiene que ser exactamente el `.syx` oficial 1.2.1 build 4486: el instalador lo comprueba y rechaza cualquier otro.

**7. El instalador dijo que todo fue bien, pero el aparato sigue con la versión anterior.**
Ha pasado (Beta 5.39, 2026-11-08): el instalador dio éxito, el aparato se reinició y seguía con la versión anterior. Aún no se sabe la causa; lo más probable es que el firmware en marcha use la tarjeta SD o la memoria interna mientras se guarda el nuevo. Para evitarlo:
- **Envía en modo bootloader:** apaga el aparato, mantén **Scales + Preset + Note** al encenderlo y envía desde el instalador.
- Para saber si la versión nueva está en marcha, busca uno de sus cambios visibles (están en el [changelog](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/blob/main/docs/CHANGELOG.md#changelog)).
- Si sigue la anterior, instala cualquier otra versión (la RC, por ejemplo) y después otra vez la que quieres.

## Guardar y datos

**8. ¿Qué se guarda y dónde?**
En cinco sitios: el **patrón**, el **proyecto** (los dos, al guardar el proyecto), el **pack** (se escribe al momento en la tarjeta), los **ajustes del aparato** (para todos los proyectos) y ninguno (se pierde al apagar). Las tablas completas están en [Qué vuelve tras reiniciar](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#guardado).

**9. Cambié un sonido y al apagar se perdió.**
- Pulsa **Save dos veces** antes de apagar o de cargar otro proyecto, como en el original.
- Un knob girado sin Record cambia el sonido del proyecto, no el patrón. Para que cambie a lo largo del patrón, grábalo.
- El sinte propio de MIDI 1 / 2 guarda sus valores en los ajustes del aparato y, desde RC4, también con el proyecto al guardarlo; para usar un sonido en otros proyectos o packs, guárdalo como patch (vista Preset de MIDI, Clear + pad dos veces).
- Para el secuenciador y espera dos segundos antes de apagar, y apaga con el botón de encendido.

Detalles: [Qué guarda un patrón y cómo asegurarte de que se guarda](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#datos-patron) y [Qué se pierde al reiniciar](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#datos-perdido).

**10. ¿Por qué se pone rojo el LED de Save?**
El mod no ha querido escribir en la tarjeta. O el pack es el de la **memoria interna** (sin tarjeta SD: solo lectura para el mod), o usas una versión **S**. Los proyectos se guardan igual, como en el original.

**11. ¿Funciona sin tarjeta SD?**
Sí. Las funciones del mod que guardan cosas propias (patches, samples, copias) no escriben en la memoria interna, así que guarda tu trabajo importante en una tarjeta. Con las versiones que no acaban en «S», no guardes proyectos importantes en la memoria interna.

**12. ¿Los proyectos y packs hechos con el mod funcionan en el firmware original?**
Sí. El mod guarda lo suyo en partes de los ficheros que el original no usa, y el original no las lee.

**13. ¿Puedo seguir usando Novation Components?**
Sí, como siempre. Components no conoce los patches del sinte propio (MIDI 1 / 2), que van dentro de los ficheros de patches del pack: la pestaña **Parches custom** de la app de la tarjeta y del aparato ([en línea](https://ghillermo.github.io/CIRCUIT-HACKS-RC/app.html) o [`hr_app.zip`](https://ghillermo.github.io/CIRCUIT-HACKS-RC/hr_app.zip)) los lista, edita, copia y exporta, y su **Snapshot…** los guarda con el resto de la tarjeta. Haz una copia de la tarjeta antes de sincronizar packs. Ver [App de la tarjeta y del aparato](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#app-sd).

## Sonido y comportamiento

**14. Oigo un zumbido o una realimentación que late.** ([#5](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/issues/5))
En la vista **Setup** (no en Advanced Setup), los **pads 22 / 23** llevan los retornos de reverb / delay por las pistas 3 / 4 del mixer. Con envíos de efecto en esas pistas, la señal vuelve sobre sí misma: es a propósito. Apaga los pads 22 / 23 si no la quieres. Ver [Setup](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#setup).

**15. Los samples de los drums no suenan como en un Circuit original.** ([#7](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/issues/7))
Arreglado desde RC2 (Beta 1.16): los proyectos nuevos o sin tocar suenan como en el original. Si un proyecto antiguo sigue sonando distinto, pon el modo de filtro del drum (**Shift + K5**) en el EQ tilt de stock. Ver [Vista de pista de un drum](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#drum-pista).

**16. El delay tartamudea al mover los knobs del sinte de MIDI.** ([#6](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/issues/6))
Arreglado desde RC2 (los ajustes se escriben en la tarjeta solo con el transporte parado). Actualiza a la RC o la beta actual.

**17. ¿Cómo encuentro los atajos?**
Mantén **Shift**: todo lo que tiene atajo en la vista se ilumina en **amarillo**, y la opción ya elegida en otro color. **Clear + knob** vuelve el knob a su valor por defecto (lavanda) o borra su automatización (rojo). Ver [Botones que funcionan en todas las vistas](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#botones).

**18. ¿Puedo cambiar de patch en cada paso (como un «modo AFX»)?** ([#11](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/issues/11))
Sí, con el **patch flip**. En la vista Setup, pon una pista MIDI en el canal del sinte. Después enciende el pad 26 en su vista Preset: las notas de esa pista pasan a ser Program Change, así que los cambios de patch se secuencian como notas. Ver [Vista Preset de MIDI 1 / 2](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#midi-preset).

**19. ¿Cuántas voces toca el sinte de MIDI 1 / 2?**
Desde RC4 depende del modo de voz (pad 32 de la vista Preset de MIDI 1 / 2) y del motor. **Poly** toca hasta **4 notas** por pista con el oscilador, el VA-drum y el motor de muestra, y **6** con FM (**3 cada una** si MIDI 1 y MIDI 2 tocan las dos FM poly; en la Beta 5.56, 6 cada una también entonces). Retrigger, legato y glide tocan una nota, y el motor granular es siempre de una voz. Cuando el DSP va justo, el límite de voces apaga una voz del sinte propio (primero la que ya se está soltando y suena más bajo) para que el audio no traquetee; Synth 1 / 2 no pierden voces por el sinte propio. Ver [Voces del sinte propio](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#midi-voces). Si aun así el audio se ralentiza o da chasquidos, avísanos.

## MIDI

**20. ¿Qué CC y NRPN controlan las funciones nuevas?**
Ver [MIDI: comportamientos propios, CC y NRPN nuevos](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#midi) y la [referencia MIDI](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/midi.html). Los parámetros de stock siguen con los números de la [Programmer's Reference Guide](https://fael-downloads-prod.focusrite.com/customer/prod/downloads/circuit_tracks_programmer_s_reference_guide_v3.pdf) de Novation.

**21. Mi teclado externo no toca el sinte de MIDI 1 / 2 ni el arpegiador.** ([#13](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/issues/13), [#14](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/issues/14))
Desde RC2.08, las notas que llegan por el canal de MIDI 1 / 2 tocan su sinte. Para que pasen por el arpegiador, enciende el **botón Note de la vista Setup** (desde RC4; apagado de fábrica, para que no choque con un teclado que tenga su propio arpegiador). Ver [Setup](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#setup).

**22. ¿Puedo tener la entrada MIDI DIN en el ordenador por USB?** ([#10](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/issues/10))
Sí: **pad 23 de Advanced Setup** (fusión USB, desde RC4). Sin el reloj del DIN con Clock Tx encendido, y sin SysEx.

**23. ¿Qué son la matriz de modulación y los destinos de los macros?**
Ver [Matriz de modulación y destinos de los macros](https://ghillermo.github.io/CIRCUIT-HACKS-RC/beta/guia.html#destinos): la matriz y los macros de stock de Synth 1 / 2 (con la lista de los 70 destinos de macro) y la matriz propia de MIDI 1 / 2.

## El proyecto

**24. ¿Cómo informo de un fallo?**
Abre un [issue](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/issues) con la versión (por ejemplo RC4.11, RC4.11S o la Beta 5.56), lo que hiciste paso a paso, lo que esperabas y lo que pasó. Si puedes, adjunta el proyecto o el pack, o una grabación corta. **Si el panel se quedó colgado mientras la música seguía** (Beta 5.51 y posteriores; desde la 5.56 también si el aparato se reinicia solo por un fallo): a los 15 s el aparato se reinicia solo y Save parpadea en violeta; abre la app de la tarjeta y del aparato ([en línea](https://ghillermo.github.io/CIRCUIT-HACKS-RC/app.html) o [`hr_app.zip`](https://ghillermo.github.io/CIRCUIT-HACKS-RC/hr_app.zip)) con el aparato conectado, pulsa **Caja negra…**, luego **Guardar…**, y adjunta el fichero `.json`.

**25. ¿Cómo propongo una función?**
En [Discussions](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/discussions) o con un issue. Mira antes la [hoja de ruta](https://github.com/Ghillermo/CIRCUIT-HACKS-RC/wiki/Roadmap-ES): las propuestas sobre control, usabilidad y cómo se guardan los datos son especialmente bienvenidas.

**26. ¿Tiene relación con Novation?**
No. Es un proyecto independiente. El firmware que parchea es de Novation y es propietario: el instalador solo instala en un Circuit Tracks.

**27. ¿Es una descompilación?**
No, no es una descompilación: no se reconstruye ni se publica código fuente. El código escrito hasta ahora es nuestro y no depende de procesos ni herramientas de descompilación: está escrito para este proyecto con sus propios ensambladores para el procesador principal del aparato y su DSP. Va en espacio libre de la imagen del firmware y se une al firmware de stock en unos pocos sitios elegidos (saltos cortos). **El código de Novation nunca se expone, se revela ni se comparte:** el repositorio, el instalador y la documentación no contienen ninguna imagen del firmware, ninguna copia de su código ni ningún listado descompilado o desensamblado. La documentación solo dice dónde se conectan los parches y qué hace el aparato ahí. El instalador parchea el firmware oficial que descargas tú de Novation, en tu navegador, y el firmware parcheado solo va a tu Circuit Tracks.

**28. ¿Cómo puedo apoyar el proyecto?**
[PayPal](https://PayPal.me/ghillermo), informes de fallos con pasos claros y probar las betas.
