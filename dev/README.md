# Mis Hábitos — guía para editar y publicar

App personal de hábitos, Foco (pomodoro), Estado (notas por materia) y Plan (planificador de estudio).
Se usa desde el navegador en notebook y PC, y como app instalada en el celular.
Los datos se sincronizan entre dispositivos con un Gist privado de GitHub.

- Sitio: https://santistark-ctrl.github.io/Mis-Habitos/ (GitHub Pages, rama `main`, raíz del repo)
- Repo: https://github.com/santistark-ctrl/Mis-Habitos

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La app completa (bundle). Es lo que se publica. **Es la fuente de verdad.** |
| `sw.js` | Service worker *network-first*: si hay internet siempre baja la versión nueva; sin internet usa la última guardada. |
| `.nojekyll` | Para que Pages sirva los archivos tal cual. |
| `dev/tool.py` | Desarma y vuelve a armar `index.html` para poder editarlo. |

## Cómo editar (paso a paso)

1. Cloná el repo y entrá a la carpeta.
2. `python3 dev/tool.py check`: confirma que el desarmado y armado de `index.html` deja el archivo idéntico.
3. `python3 dev/tool.py unpack`: crea `dev/work/` (no se sube a git) con:
   - `template.html`: la app (HTML + React por runtime x-dc con `<sc-if>` / `<sc-for>` y `{{ }}`). La instancia del componente queda en `window.__fusInst`.
   - `widget.js`: el planificador (pestaña 🗓️ Plan y la tarjeta "Hoy toca" en Foco › Estudio).
   - `sync.js`: la sincronización con GitHub (el chip ☁ arriba a la izquierda).
4. Editá esos archivos. Conviene hacer reemplazos de texto exactos y verificar que cada uno aparezca una sola vez.
5. `python3 dev/tool.py pack`: rearma `index.html` (verifica la sintaxis JS con `node --check` si está instalado).
6. Probalo localmente: `python3 -m http.server` y abrí `http://localhost:8000/`. Con Playwright se puede automatizar; el fondo WebGL hace lenta la carga, conviene usar `page.evaluate(...click())`.
7. Commit y push a `main`. Pages publica en 1 o 2 minutos.
8. En cada dispositivo, recargar con **Ctrl + F5** (en el celu, cerrar y abrir la app).

No cambiar nada que no se pidió: el dueño quiere que la app no se rompa ni cambie de más.

## Datos (localStorage, prefijo `rastreador-habitos:`)

- `v1` hábitos · `fusion` rituales/foco por día/materias/notas · `pomodoro` materias, duración, segundos por materia, historial
- `juego` · `pausa` · `name` · `wallpaper` · `plan-estudio` (evaluaciones, ajustes, feriados/paros, log)
- No se sincronizan: `sync-*` (token, gist, meta, backup, dispositivo, usuario), `plan-estudio-ui`, `foco-vivo` (foco en curso, sobrevive a recargas), `estudio-libre` (sesión libre en curso y modo elegido).

## Planificador (widget.js)

- 1 h de plan = 1 pomodoro (foco + descanso, p. ej. 50 + 10 min). Las horas hechas se calculan con los minutos de Foco.
- Modos Auto (reparte según importancia y fecha) y Manual (horas por día de la semana, más cambios por día).
- Días libres, feriados y paros, con horas disponibles por día.
- Vistas: Evaluaciones (Editar cambia la fecha y todo lo demás), Horario, Calendario, Ajustes.
- Viaja en Exportar/Importar de la app (`planEstudio`).

## Sincronización (sync.js)

- Cada dispositivo pega una vez un token de GitHub con permiso **gist**. El token queda solo en ese navegador: nunca va al código, ni al repo, ni al chat.
- Archivo `mis-habitos-sync.json` en un Gist privado: `{app, v, rev, pushId, hist, updatedAt, device, data:{clave:valor}}`.
- Detecta cambios envolviendo `localStorage.setItem` y `removeItem`. Sube 3 s después del cambio (como máximo 15 s). Antes de subir, siempre lee la nube.
- Si la nube cambió y este dispositivo no tiene cambios propios, baja los datos y recarga la página. Si los dos cambiaron, muestra un aviso con tres opciones: **Combinar las dos** (recomendada: suma pomodoros, hábitos y notas), Solo la del otro, o Solo la de este. Lo que se descarta queda como copia restaurable.
- `hist` (últimos pushIds) detecta cuando otro dispositivo guardó sin ver lo último que subió este.
- Si hay más de un Gist de sincronización en la cuenta, todos los dispositivos pasan al **más viejo** y el que cambia de copia combina sus datos.
- Robustez:
  - Timeout de 20 s por pedido.
  - Si una sincronización queda trabada, se libera a los 60 s.
  - Revisa la nube cada 45 s con la ventana visible, al volver a la ventana, al recuperar la conexión y si pasaron más de 2 min sin comprobar.
  - Si hay otra pestaña de la app abierta en el mismo navegador y cambia los datos, esta se recarga.
- El panel ☁ muestra la versión (#rev), quién la subió, la copia de la nube (primeros 6 caracteres del Gist) y los minutos de foco de hoy. Si dos dispositivos muestran la misma versión y la misma copia, tienen los mismos datos.

## Problemas ya resueltos (por si reaparecen)

- **Un dispositivo no recibe datos aunque esté en verde:**
  - Comparar en ☁ la "Copia en la nube". Si es distinta, había dos Gists; ahora se unifican solos.
  - Comparar la versión. Si está atrasada, recargar con Ctrl + F5.
- **Una pestaña abierta durante días no sincronizaba:** un pedido colgado dejaba la sincronización trabada. Se resolvió con el timeout y la liberación automática.
- **Un modal oculto bloqueaba los clics:** `.me-modal` usa `display:flex`, así que hace falta `[hidden]{display:none!important}`.
- **En el celular la página se desbordaba:** la grilla de 14 días necesita `minmax(0,1fr)`.
- **Pausa de hábitos:** el cargador tiene que conservar `pausaDesde` y `pausas`.
- **Un pomodoro que terminó con la app cerrada, otro día, se descartaba:** ahora se suma al día en que terminó (`focoVivo` en widget.js).
- **Conflicto contra el mismo dispositivo:** si GitHub guardaba pero la respuesta se perdía, la siguiente sincronización pedía elegir. Ahora `meta.tryId` reconoce esa subida como propia.
- **Tocar algo mientras bajaban datos de la nube los pisaba:** entre que se escriben los datos y la recarga, `frozen` ignora las escrituras hechas con el estado viejo.
- **El escudo de racha nunca estaba "listo":** `dailyStreakInfo` contaba como usado el día anterior al inicio de la racha.

## Cambios del 9/11/2026

- **Aviso al terminar un bloque de Foco:** `avisarFin` muestra una notificación del sistema si la app no está a la vista (pide permiso la primera vez que se inicia un foco). `focoVigia` usa un Web Worker para terminar el bloque en el segundo exacto aunque la pestaña esté en segundo plano, donde el navegador frena los timers.
- **Semana de lunes a domingo en toda la app:** `weekStart` ahora devuelve el lunes. Las marcas de hábitos semanales viejas (clave `W` + domingo) se convierten al cargar con `semanasALunes` (en memoria; se guardan con el próximo cambio).
- **Limpieza:** se quitaron los métodos sin pantalla (lecturas, tareas del día, cadena de identidad) y el bloque inalcanzable del shader de fondo. Los datos `libros`, `ident` y `tarjetas` se siguen conservando en `fusion`.

## Cambios del 14/11/2026

- **Estudio libre en Foco › Estudio:** selector 🍅 Pomodoro / ⏱ Libre. En Libre, un cronómetro cuenta desde 0 sin descansos (Iniciar estudio, Pausar, Continuar). **Terminar y sumar** suma los minutos a la materia elegida (`pomoSeg`), al día en que empezó la sesión (`focoMin` y `foco` +1, con `mutarFusDiaKey`) y al historial como "Sesión libre · materia · N min", que se puede deshacer. Por eso también cuenta en el Plan. ↺ descarta la sesión con doble toque.
- La sesión en curso se guarda en `estudio-libre`: sobrevive a recargas y no se sincroniza (está en `EXCL` de sync.js). Métodos: `persistLibre`, `libreSeg`, `libreIniciar`, `librePausar`, `libreTerminar`, `libreDescartar`.
- No se puede iniciar un pomodoro con una sesión libre corriendo, ni al revés.

## Cambios del 28/11/2026

- **Se quitó la pestaña Revisión:** la pantalla, el botón de la barra de abajo y sus métodos (`revSemDias`, `revAgg`, `revCorrel`, `revisionVals`). El estado `revSem` quedó sin uso.
- **Sueño de otros días:** en "Anotar la noche" se elige el día en que te despertaste. Hay chips para los últimos 7 días (✓ si ya tiene registro), un campo "Otra fecha" para días anteriores y "Volver a hoy". También se puede tocar una barra de "Últimas 7 noches" para elegir ese día. Al elegir un día que ya tiene datos, se cargan sus horas para corregirlas. Se guarda en `fusion.done[día].sueno` con `mutarFusDiaKey`. Métodos: `sueDiaSel`, `elegirDiaSueno`, `etiquetaDiaSueno`; estado `sueDia` (null = hoy).
- **Arreglo (mismo día):** la primera versión de este cambio cortó la pantalla de Revisión por la mitad (buscaba `    </sc-if>` sin anclarlo al inicio de línea y se detuvo en uno anidado), y el resto ("Tu semana típica", "Ánimo y hábitos") quedó visible al pie de todas las pestañas. Se rehízo desde la versión anterior. Al borrar bloques del template, buscar el cierre con `'\n    </sc-if>\n'` y verificar que `<sc-if` y `</sc-if>` queden en igual cantidad.
- **Arreglo de Estudio libre:** deshacer una "Sesión libre" ahora resta del día al que se sumó (`undo.dia`), no de hoy, cuando la sesión empezó otro día.

## Cambios del 16/12/2026

- **Por año en Foco › Estudio:** tarjeta con chips por año (los que tienen foco, más el actual), total del año, comparación con el anterior, barras por mes y horas por materia. El total sale de `fusion.done[día].focoMin` (se guarda para siempre); por materia sale de `plan-estudio.log`, que existe solo desde que se usa el planificador (la tarjeta avisa desde qué fecha). Estado `anioSel`.
- **Se quitó la carpeta `finanzas/`:** Mis Finanzas ahora tiene su propio repo.
- **Diario completo en Progreso:** muestra todas las entradas (ánimo y/o nota), agrupadas por mes, de a 14 con "Ver más" (+30), filtro por ánimo (Todos / 😞…😄) y cantidad total. Antes mostraba solo las últimas 14. Estado `diarioN`, `diarioAnimo`.
- **Hábitos internalizados:** al tocar 🗑 aparece también "🏆 Internalizado". El hábito sale de la lista y de los conteos de Hoy, pero conserva `done` y queda en `h.intern` `{fecha, racha, record, dias, inicio, pausadoAntes}` y en pausa (`pausaDesde`) para congelar la racha. Se muestra en la tarjeta "Hábitos internalizados" debajo de "Agregar hábito"; "Reactivar" quita `intern` y cierra la pausa (la racha sigue). Sigue contando para logros y récords. `moveHabit` saltea los internalizados. Métodos: `internalizarHabito`, `reactivarHabito`.
- **Más liviana:** íconos de instalación (I192/I512) recomprimidos sin pérdida con oxipng (los píxeles son idénticos): index.html pasó de 826 KB a 616 KB. El fondo WebGL dibuja como máximo 30 cuadros por segundo (`_wpLast`); el seguimiento del mouse se ajusta por tiempo para que se sienta igual.
- **Fondos:** Plasma y Metaballs menos saturados y más oscuros; Túnel más lento y tenue. **Modo foco:** mientras corre un bloque de foco o una sesión libre, `_wpCalm` sube a 1 (suave) y el fondo se oscurece/desatura en la composición (`uCalm` en COMP_FS) y anda a 1/4 de velocidad (`_wpT` es un reloj acumulado).
- **Fondo por dispositivo:** el celular guarda su fondo en `wallpaper-movil` y la PC en `wallpaper` (`wpKey()`, `esMovil()` = puntero táctil y pantalla < 820 px). Los dos se sincronizan; cada equipo lee el suyo (el celu arranca con el de la PC si todavía no tiene). **Agujero negro (fondo 7):** canvas aparte en WebGL2 (`#wp-bh`, objeto `BH`) con el shader de shader-skills (MIT). La trayectoria de la luz se calcula una vez por tamaño en una textura RGBA32F (EXT_color_buffer_float); si no está, calcula todo por cuadro a 0,6x; sin WebGL2 cae al fondo liviano. Respeta modo foco y 30 fps. **Editar hábito:** cambiar la frecuencia ya no "pierde" la racha. Al pasar a semanal se agregan las marcas `W` de las semanas con algún día marcado, no se borra nada y aparece un aviso en el panel (`editFreqAviso`).
- **Cielo del día (fondo 8):** modo 8 del shader principal (`cieloDia`, uniform `uHour` = hora local del dispositivo). Noche con estrellas y luna, amanecer, día con sol y nubes, atardecer y colinas; de día se oscurece un poco para que se lean las tarjetas. `window.__cieloHora` fuerza una hora (solo para pruebas).
- **Flexibles (N veces por semana):** el número grande, la llama y el récord se calculan en días (`flexDias`: días marcados dentro de la cadena de semanas que cumplieron la meta, más los de la semana en curso; las semanas en pausa no cortan). Las semanas se muestran en el chip de frecuencia ("5×/semana · 24 semanas"). Logros y "récord histórico" de Hoy siguen usando `computeRecord`.
- 2026-12-17: Agujero negro con más detalle solo en PC (HQ): estrellas de colores que titilan, Vía Láctea y nebulosa, cielo que gira y se curva en vivo, puntos calientes en el disco y brillo (bloom por mipmaps). En el celu queda igual.
- 2026-12-17: Eventos en el calendario del Plan (P.cal: fecha, hasta opcional, hora, ícono, nota). No suman horas al plan; se ven en el calendario, en el detalle del día, en 'Próximos eventos' y en Hoy toca si son de hoy. Viajan en la sincronización y en Exportar.
- 2026-12-17: 'Por año' por materia suma al primer año de uso la diferencia entre el total de cada materia (pomoSeg) y el registro diario (plan-estudio.log), así incluye lo estudiado antes del 30/9.
