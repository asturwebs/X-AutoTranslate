# X AutoTranslate

Extensión de Chrome que **traduce al español** por ti en X lo que va entrando en pantalla: las respuestas de un hilo, las citas y cualquier publicación que X no traduce sola.

**Complementa a la traducción nativa de X.** X traduce sola algunas publicaciones, pero deja muchas en su idioma, sobre todo las respuestas de un hilo, y a menudo sin ningún botón para traducirlas. La extensión las traduce donde están, sin entrar en nada, y lo que X ya tradujo lo deja como está.

La última versión está en [Releases](https://github.com/asturwebs/X-AutoTranslate/releases/latest), en un zip listo para cargar en Chrome. El registro de cambios está en [CHANGELOG.md](CHANGELOG.md).

## Por qué

La traducción automática de X no llega a todo. Cuando se escribió la extensión (noviembre de 2026), en un hilo se quedaba en el post principal: las respuestas salían en su idioma y **sin ningún enlace de traducir**, y leer un hilo obligaba a entrar en cada una. Con la página nueva de X (diciembre de 2026) X traduce sola más publicaciones, pero sigue dejando muchas respuestas sin traducir y sin botón. La extensión de la tienda que hacía esto tiene un tope de 50 traducciones al día en su versión gratuita.

## Qué hace

- Según scrolleas, traduce al español cada publicación visible que X dejó sin traducir.
- Lo que X ya tradujo sola (lleva su «Mostrar original») lo deja como está, y si vuelves al original con ese botón de X, esa publicación no la toca. Si X traduce una publicación después de que la extensión pusiera su traducción, quita la suya y deja la de X: nunca salen las dos.
- Si X pone un enlace «Traducir publicación», lo pulsa.
- Si no pone nada (es lo que pasa en las respuestas), le pide a X su traducción, a su propio servicio de traducción y con tu sesión, y la pone en el sitio del original, con la misma letra que el texto de X y una barra «Traducido del inglés · Mostrar original».
- Con «Mostrar original» vuelves al texto de X; con «Mostrar traducción», a la traducción. Lo que devuelves al original no se vuelve a traducir en esa página.
- Va de una en una y con ritmo: una petición cada vez, con un hueco aleatorio de 0,6 a 1,5 s.
- Si se para (por su techo, porque al cupo de X le queda poco o porque X falla), te lo dice con un aviso abajo en la página: qué pasa y qué hacer. Se cierra con su ×.
- **Va al idioma de tu interfaz de X**: español, si usas X en español. Por eso necesitas tener X en español (en [Instalación](#instalación) está cómo). La extensión está hecha para X en español: su barra y sus botones están solo en español, y de los botones de X reconoce los de X en español y en inglés.

## Tu cuenta, por delante

La extensión habla con X en tu nombre. Para no poner tu cuenta en riesgo:

- **Techo:** 90 traducciones cada 15 minutos por pestaña, por debajo de las 100 que permite X en ese tiempo, y 500 por página. Al llegar, para de pedir y lo dice con un aviso en la página: con el de 15 minutos espera a que pase el tiempo (el aviso dice a qué hora sigue y se quita solo), y con el de página hasta que recargues. X no recarga la página al pasar de un hilo a otro, así que las 500 se cuentan desde que abriste o recargaste la pestaña, no por hilo.
- **Cupo de X:** X limita sus traducciones a **100 por ventana** (de unos 15 minutos, a juzgar por la hora de reinicio que da; medido el 26-nov-2026). Cuando quedan 10 o menos, la extensión deja de pedir hasta que la ventana se reinicia, para no chocar con ese límite. Un aviso en la página dice a qué hora sigue.
- **Pestaña oculta:** con la pestaña oculta (estás en otra) no pide nada hasta que vuelves a ella. Solo cuenta eso: una ventana tapada por otra no la detecta.
- **Si X responde «demasiadas peticiones» (429):** espera lo que X diga y reintenta una sola vez.
- **Si X rechaza las peticiones (401 o 403):** para del todo hasta que recargues la página, y te lo dice con un aviso.
- **Si X falla sin remedio** (no encuentra la publicación, su servicio está caído): la deja en paz tras un reintento y el original se queda como estaba. Tres fallos seguidos, pausa de un minuto (sin aviso: sigue sola); dos pausas seguidas sin ningún éxito, para hasta que recargues, con su aviso.
- Varias pestañas de X abiertas: cada una lleva su cuenta de techo, pero el límite de X cuenta para toda la cuenta, así que se agota antes.

## Seguridad

- **Sin permisos.** El manifiesto no pide ninguno, así que la extensión no tiene acceso a las API de Chrome: ni pestañas, ni historial, ni portapapeles, ni almacenamiento.
- **Habla solo con X.** Hace peticiones a las rutas de traducción de X: su servicio de Grok desde x.com; la misma ruta en `api.x.com` si la primera no existe (una llamada a otro origen, como la que hace el propio cliente de X desde la página); y, como último recurso, el servicio clásico. No hay terceros, no hay dependencias y no guarda nada en disco.
- **Con tu sesión.** Lee la cookie `ct0` de X (su token anti-falsificación de petición; no es `httpOnly`, la lee cualquier script de la página) y hace las peticiones como quien navega. Nunca escribe el valor de una cookie en consola.
- **Lleva escrita la clave pública del cliente web de X** (`CLIENTE_PUBLICO_X` en `content.js`). No es un secreto: va a la vista en el código de x.com y en todos los clientes de código abierto, y solo sirve junto con una sesión. Si X la cambia, responde 401 aunque haya sesión: la extensión para y lo dice con un aviso en la página.
- **Pinta con `textContent`.** El texto traducido nunca se interpreta como HTML. No hay `innerHTML` ni `eval`.
- **Clics cerrados.** Solo pulsa botones cuyo nombre accesible coincide exactamente con una etiqueta de la lista `ETIQUETAS_TRADUCIR`, solo dentro de un `<article>`, y nunca los suyos propios.
- **La caja es suya.** La barra y el texto traducido son elementos de la extensión, pintados con `content.css`. El original de X no se toca: solo se esconde mientras la caja está delante, y si la caja desaparece, vuelve a verse. El aviso de paro también es suyo: un elemento aparte al final de la página, con su texto puesto con `textContent`, que desaparece al cerrarlo.

Riesgo que queda: X puede cambiar o limitar su servicio de traducción, o tomar estas peticiones por actividad automática. Por eso el techo, el ritmo y los paros.

Si crees que has encontrado un agujero, dínoslo en privado en vez de en un issue: [SECURITY.md](SECURITY.md).

## Estado

**v2.3.1 en `main`, pendiente de probar en la X real.** La última publicada es la 2.3.0, probada en la X real el 19-dic-2026: traduce y el diagnóstico de la consola sale en cada hilo. El aviso de paro solo sale al llegar a un tope o si X falla, y en la X real aún no ha salido: está comprobado en la bancada.

- La 2.3.1 arregla las publicaciones que salían traducidas dos veces (la traducción de la extensión y, debajo, la de X) cuando X las traducía después.
- La 2.3.0 traduce igual que la 2.2.0. Añade el aviso en la página cuando la extensión se para, arregla las tildes de las respuestas que X manda cifradas y repite el diagnóstico de la consola al cambiar de hilo.
- Entre el 27-nov y el 19-dic de 2026 X estrenó una página nueva. En ella, **las versiones anteriores a la 2.2.0 no traducen nada**, sin avisar: si tienes una, actualiza. No se sabe si la página nueva ya la tiene todo el mundo.
- La 2.2.0 reconoce las dos páginas, la de noviembre y la nueva, y trae los topes de la 2.1.0 (90 traducciones cada 15 minutos y 500 por página).
- La bancada de pruebas simula las dos páginas de X y su servicio de traducción. La forma de pedir la traducción se comprobó con una sesión real de X el 26-nov-2026.

Si no traduce, mira [Si no traduce](#si-no-traduce).

## Instalación

Antes de nada, comprueba tres cosas:

- **X en español.** La extensión traduce al idioma en que tengas la interfaz de X. Para ponerla en español, en la web: **Más → Configuración y privacidad → Accesibilidad, visualización e idiomas → Idiomas → Idioma de visualización**. Puede que te pida la contraseña; pulsa **Guardar**. Es la ruta que da [la ayuda de X](https://help.x.com/es/managing-your-account/how-to-change-language-settings).
- **La sesión de X iniciada** en ese navegador: la extensión le pide a X las traducciones con tu sesión.
- **Chrome, en el ordenador.** Es una extensión de Chrome, así que no se puede instalar en la app del móvil. Está probada solo en Chrome.

1. Descarga el zip de la [última versión](https://github.com/asturwebs/X-AutoTranslate/releases/latest) y descomprímelo, o clona el repo.
2. Chrome → `chrome://extensions`.
3. Activa «Modo de desarrollador» (arriba a la derecha).
4. «Cargar descomprimida» y elige la carpeta descomprimida, la que tiene `manifest.json`.
5. Recarga la pestaña de X. Si usas X como web app (una ventana de Chrome sin barra de direcciones), la extensión también corre en ella: recarga esa ventana con F5.

Para quitarla, «Quitar» en esa misma página. Para actualizarla, descomprime el zip de la versión nueva sobre la misma carpeta, pulsa el botón de recargar de la extensión y recarga la pestaña de X: la versión nueva aparece en `chrome://extensions`. Todas las versiones están en [Releases](https://github.com/asturwebs/X-AutoTranslate/releases).

## Si no traduce

1. Abre el hilo que no se traduce.
2. Pulsa F12 y ve a **Console**. También vale en la ventana de la web app (F12 o Ctrl+Shift+I).
3. Recarga la página. El diagnóstico sale 5 s después de cargarla y, desde la 2.3.0, 5 s después de cada cambio de hilo (con la 2.2.0 y anteriores sale una sola vez, así que abre la consola antes de recargar).
4. Busca la línea que empieza por `[X AutoTranslate] Página:`. Empieza con **la versión que tienes cargada** (por ejemplo `v2.3.0`): si no es la que esperabas, la extensión no llegó a recargarse. El resto cuenta lo que hay en la página y explica casi todos los casos:
   - `cupo de X en esta ventana`: cuántas peticiones le quedan a tu cuenta en la ventana en curso (unos 15 minutos). Baja y no sube hasta que pasa el rato.
   - `bloques de texto 0` aunque a los 5 s ya había publicaciones a la vista: X cambió su página y la extensión no encuentra el texto de las publicaciones. Abre un issue con esa línea. Si X tardó más de 5 s en cargar, ese 0 no dice nada: recarga ya dentro del hilo y espera a que se vea.
   - `sin enlace permanente` sube y no se traduce nada: X cambió dónde pone el enlace o la ruta de cada publicación. Abre un issue con esa línea.
   - `ya traducidas por X`: se quedan como están, X las tradujo.
   - `en el idioma de la interfaz`: no hace falta traducirlas.
   - `pedidas` y `traducidas` se quedan en 0 con candidatos en pantalla: mira si hay algún aviso de los de abajo.

   Otros avisos que pueden salir. Desde la 2.3.0, los paros (los topes, el cupo de X, el rechazo de X y el de X sin traducir nada) también salen en un aviso abajo en la página:

   - *No hay sesión de X (falta la cookie ct0)*: no estás conectado a X en esa pestaña.
   - *X rechazó las peticiones de traducción (401 o 403…)*: sesión caducada, cuenta sin acceso al servicio o X cambió su clave pública. Recarga la página para volver a intentar.
   - *X no tradujo la publicación … HTTP 404 … Respondió: …*: X no conoce esa publicación o su servicio cambió; tras «Respondió:» va lo que contestó, en sus primeras 240 letras. Abre un issue con la línea entera.
   - *Tope de … traducciones por página*: recarga la página. *… en 15 minutos*: espera un rato.
   - *X está cerca de su límite de traducciones en esta ventana*: se espera al reinicio de la ventana para no pasarse del límite de X.
   - *X no está traduciendo nada: dos pausas seguidas por fallos sin ningún éxito*: su servicio falla para todo. Recarga la página más tarde.
   - *No reconozco estos botones de traducir…*: X usa un texto que no está en la lista. Añádelo a `ETIQUETAS_TRADUCIR` en `content.js` y pulsa el botón de recargar de la extensión.

Si te traduce a **otro idioma**, tu interfaz de X no está en español: la extensión traduce al idioma de tu interfaz de X. En [Instalación](#instalación) está cómo cambiarlo.

## Desarrollo

Las pruebas no necesitan dependencias. Probadas con Node 26 y Chromium 159.

```sh
node test/run.mjs            # todos los escenarios
node test/run.mjs hilo       # solo algunos
XAT_CHROME=/ruta/a/chrome node test/run.mjs
```

Abren un Chromium sin cabeza con un perfil temporal que se borra al salir, dirigido por el canal de depuración, sobre una página que simula a X (`test/mock-x.html`) en sus dos versiones, la de noviembre de 2026 y la nueva de diciembre, con un servicio de traducción de X falso. No abren ningún puerto de depuración y no tocan tu perfil de navegador. La página se sirve por HTTP en `127.0.0.1`, con puerto aleatorio y solo mientras duran las pruebas, porque las cookies no existen sobre `file://`. Antes de los escenarios comprueban `manifest.json`: sin permisos, corriendo solo en x.com y twitter.com, y con la misma versión que la última del registro de cambios.

El diseño está en `docs/`: [el de la v1](docs/diseno-v1.md) y [el de la v2](docs/diseno-v2.md). Cada escenario se comprueba rompiendo el código a propósito: una prueba que no cae en rojo cuando se rompe lo que vigila no vale. Para trabajar en el proyecto, las reglas están en [AGENTS.md](AGENTS.md).

## Crédito

Ideas tomadas de [`llpgf/x-grok-visible-translate`](https://github.com/llpgf/x-grok-visible-translate) y de `Noctyn/x-native-translator` (ambos MIT): observar el botón y no el texto, mirar también `aria-label`, volver a examinar el artículo después de un clic y llamar al servicio de traducción de X. El contrato de ese servicio, de la documentación pública de `dfrnoch/liquidX` y `rien7/twitter-extension-api`, y comprobado después con una sesión real de X.

## Licencia

[MIT](LICENSE). Puedes usarla, cambiarla y compartirla, también dentro de tus propios proyectos. Lo único que pide es conservar el aviso de copyright y el de permiso. Se ofrece tal cual, sin garantía.
