---
title: "Privacidad"
heading: "Esto es todo lo que sabemos de ti."
description: "Qué datos recopila LearnBitcoin, quién los ve y cuánto tiempo se guardan. Versión corta: casi nada, a menos que te suscribas al boletín."
published: "2026-10-14"
updated: "2026-12-21"
translationOf: "privacy"
sourceHash: "088c605281f5"
sourceCommit: "d3cf790"
sourceUpdated: "2026-12-21"
translation:
  method: "llm-draft"
---

Esta traducción es informativa. [La versión en inglés](/privacy) es la
que rige; si difieren, vale la inglesa.

**Cambio del 17 de noviembre de 2026:** algunas páginas
ahora tienen tarjetas "Hazlo" que abren un paso de nuestra billetera de
práctica en practice.learnbitcoin.com. El registro de progreso de
lectura que guarda tu navegador ahora anota también cuáles de esos
pasos están marcados como hechos. La billetera de práctica es un sitio
aparte, con su propia declaración de privacidad. Las dos cosas están
más abajo, en "Cookies y almacenamiento local". También decimos ahora,
en el apartado de Plausible, qué más reporta su script: cada clic en un
enlace que sale de este sitio, la página o el sitio del que vienes, y
cuánto tiempo estuvo abierta una página y hasta dónde se bajó en ella.
Y decimos que nuestro servidor pasa cada reporte con tu dirección IP y
los datos de tu navegador. Los clics y la dirección IP llegan a
Plausible desde mayo de 2026, y esta página no lo decía.

**Cambio del 15 de noviembre de 2026:** el registro de nuestro servidor
se guarda durante 7 días, no 3. Es así desde finales de octubre, cuando
pasamos a un plan de pago de Cloudflare que lo conserva más tiempo, y
en ese momento no actualizamos esta página. Lo que contiene el registro
no cambió; está más abajo, en "Tu dirección IP, por poco tiempo".

La versión corta de este aviso de privacidad: casi nada. Si te
suscribes al boletín, también tenemos tu dirección de correo, y
Buttondown, la empresa que envía el boletín por nosotros, guarda un
registro de qué correos abres y en qué enlaces haces clic.

Somos un sitio de contenido. No vendemos publicidad. El sitio no tiene
ningún rastreador. No tenemos un embudo de marketing. No hay nada que
monetizar en tu visita, así que no tenemos ninguna razón para armar un
perfil tuyo. El boletín es la única excepción: sus correos registran
aperturas y clics de cada suscriptor, y [la sección del
boletín](#el-boletin), más abajo, dice exactamente qué.

## Lo que realmente recopilamos

**Tu dirección IP, por poco tiempo.** Todo servidor web ve la IP de
cada visitante. El nuestro también. La mayoría de las solicitudes nunca
llegan a nuestro propio código: las páginas son archivos estáticos,
servidos por Cloudflare. Las que sí llegan (el script de analítica y
su ping, las imágenes de vista previa para compartir, el formulario del
boletín) se registran durante 7 días. La entrada contiene tu dirección
IP, la cadena user-agent de tu navegador (el texto con el que se
identifica), la página desde la que vino la solicitud y la ubicación
que Cloudflare deduce a partir de la IP, hasta el nivel de ciudad y
código postal. Nunca contiene lo que escribiste en el formulario.
Guardamos ese registro para mantener el sitio funcionando y detectar
abusos, lo que en términos de la Unión Europea es nuestro interés
legítimo.
[Cloudflare](https://www.cloudflare.com/cloudflare-customer-dpa/)
también está delante de todo el sitio y usa tu IP para bloquear
abusos, limitar la frecuencia de los bots y servir páginas desde su
caché. Guarda sus propios registros según su propia política de
retención. Cuando una búsqueda mira dentro de los mensajes de las
listas de correo, de las reuniones de desarrolladores o de los
boletines de Bitcoin Optech, o entre las preguntas de
Bitcoin Stack Exchange, tu navegador pide archivos pequeños y
numerados que corresponden a tus palabras, al año o a la persona que
hayas elegido y a los mensajes, apartados de boletín o preguntas que
te muestra, así que esos registros podrían mostrar buena parte de lo
que buscaste.

**Visitas agregadas por página, con Plausible.** Usamos [Plausible Analytics](https://plausible.io/data-policy),
que no usa cookies, no toma la huella digital (fingerprint) de tu
navegador y no arma ningún perfil. Nos dice "esta página tuvo N visitas
esta semana" sin saber cuáles fueron las tuyas. El mismo script también
reporta cada clic en un enlace que sale de este sitio, con la dirección
a la que lleva el enlace. Una tarjeta "Hazlo" es uno de esos enlaces,
así que un clic en ella se reporta con el paso y la página donde está
la tarjeta, que van en su dirección. El script también reporta cada
clic en una tarjeta que lleva a una página relacionada: la página donde
está la tarjeta, la página a la que lleva y el lugar de la tarjeta en
la página. También reporta cada uso de un botón para compartir: cuál
de los tres fue y en qué página está. La búsqueda del sitio funciona en
tu navegador. El script sí
reporta cada búsqueda: las palabras que buscaste, una vez que te
detienes en ellas o abres un resultado; cuántos resultados encontraron;
qué grupo de resultados se mostraba; y qué resultado abriste y su lugar
en la lista. También reporta que se abrió la búsqueda desde
una página, y si fue con el teclado, con el botón de búsqueda o con un
cuadro de búsqueda. Antes de enviarlas, las palabras se pasan a minúsculas y se
cortan a 100 caracteres, y se quita todo lo que parezca una dirección
de correo, una dirección web o una serie de seis o más dígitos. Si
escribes o pegas un dato completo, sea una dirección de Bitcoin, el
identificador de una transacción (txid) o el hash de un bloque, el
reporte dice de qué tipo es, no cuál es. Si es solo una parte, o si lo
escribes con espacios, se envía como las demás palabras.
Con cada visita y cada clic el script envía también la
página o el sitio del que vienes, si tu navegador lo da, con una
excepción: cuando el enlace de la billetera de práctica te trae de
vuelta, la visita que se cuenta nombra la página y el paso, a veces
con los pasos que ya hiciste, y nunca de dónde vienes. Cuando sales de
una página o cambias a otra cosa, el script reporta cuánto tiempo
estuvo la página frente a ti y hasta dónde bajaste. Nuestro servidor
pasa cada uno de estos reportes a Plausible con tu dirección IP y lo
que tu navegador envía en cada solicitud: su nombre, su versión, su
sistema y sus idiomas. Plausible dice que los usa para contar a cada
visitante una vez al día y para deducir un país, una región y una
ciudad, y que no guarda ninguno de los dos.

**Unas pocas solicitudes pequeñas a ChainQuery para las cifras en
vivo.** La página de inicio, la página del nodo y cualquier capítulo o
entrada del glosario con un widget en vivo (hoy, los capítulos sobre
minería, el mempool, el calendario de emisión, los halvings y las
unidades de bitcoin, y la entrada del glosario sobre el bloque) piden
las cifras que muestran, como la altura de bloque, la oferta, las
comisiones, la dificultad y el precio, a
[ChainQuery.com](https://chainquery.com), un servicio que también
operamos; la mayoría repite la solicitud cada 30 a 60 segundos mientras
la página sigue abierta. Cada solicitud llega al servidor de ChainQuery
como cualquier solicitud web llega al nuestro: ve tu dirección IP, la
cadena user-agent de tu navegador y que la solicitud vino de este
sitio, y no viaja ninguna cookie con ella. ChainQuery guarda registros
ordinarios de servidor web, está detrás de Cloudflare como nosotros y
tiene su propia [política de privacidad](https://chainquery.com/privacy-policy).

**Buscar algo en ChainQuery.** Si escribes en la búsqueda una dirección
de Bitcoin, un ID de transacción o el hash de un bloque, la búsqueda te
ofrece un enlace para consultarlo en ChainQuery. Lo que escribiste va
allí solo cuando haces clic en ese enlace, como parte de la dirección
web de la página que se abre, y ChainQuery ve entonces lo mismo que en
las solicitudes descritas arriba. El reporte de ese clic dice solo de
qué tipo es lo que escribiste, no cuál es.

**Lo que tú decidas mandarnos.** Si escribes a
[hello@learnbitcoin.com](mailto:hello@learnbitcoin.com), tenemos tu
dirección de correo y lo que hayas escrito. Lo leemos. Borramos lo que ya no
necesitamos.

**Tu dirección de correo, si te suscribes al boletín.** Más lo que
Buttondown guarda alrededor de ella, incluidos los registros de
aperturas y clics, todo descrito más abajo, en
[El boletín](#el-boletin).

Esa es la lista completa.

## Lo que el sitio no recopila

- Nada de cookies publicitarias, nunca.
- Nada de rastreadores de terceros.
- Nada de píxeles de redes sociales (Facebook, X, LinkedIn, etc.).
- Nada de scripts de huella digital (fingerprinting).
- Nada de grabación de sesiones.
- Nada de identificadores "anónimos" que al final no lo son.

El boletín es la única excepción, en dos lugares. Sus correos llevan
el seguimiento de aperturas y clics de Buttondown. Y su formulario de
inscripción, cuando haces clic en él, carga una comprobación contra
bots de Cloudflare que examina tu navegador para distinguir a una
persona de un script. Nada más en el sitio hace ninguna de las dos
cosas. [El boletín](#el-boletin), más abajo, dice qué registra cada
una.

No vendemos ni alquilamos nada sobre ti. Si te suscribes al boletín,
Buttondown y las empresas cuyos servicios usa manejan tu dirección y
tus registros de aperturas y clics para que el correo te llegue. No se
los damos a nadie más.

## Cookies y almacenamiento local

Este sitio usa dos tipos de almacenamiento en el navegador, ambos
estrictamente necesarios, y ninguno de los dos requiere tu
consentimiento:

- **Cookies de Cloudflare** (`cf_clearance`, `__cf_bm` y similares) -
  las pone Cloudflare para mantener el sitio en línea y bloquear el
  tráfico malicioso. No las leemos. No podríamos desactivarlas sin romper
  el sitio.
- **localStorage** (clave: `lb_progress_v1`) - tu navegador recuerda
  qué temas a fondo y qué capítulos del Recorrido has leído, qué puntos
  de las listas de verificación has marcado, y cuándo, para que el
  sitio pueda mostrar marcas de verificación y la página de inicio
  pueda señalarte el siguiente capítulo del Recorrido. También anota
  qué pasos "Hazlo" están marcados como hechos, y
  cuándo. Los datos viven solo en tu dispositivo. Nunca se envían a nuestro servidor. Si la página de inicio
  en inglés muestra la línea "Pick up where you left off" (retoma donde
  lo dejaste), su botón "Clear my reading progress" (borrar mi progreso
  de lectura) los elimina. Borrar el almacenamiento de tu navegador
  para este sitio también los elimina. Eso puede borrar además una
  billetera de práctica guardada en el mismo navegador. Su llave de
  acceso (passkey) o sus 12 palabras en papel la traen de vuelta.

Por eso no hay banner de cookies. Leer el sitio no te pide nada. El
boletín te pide tu consentimiento una sola vez, cuando te inscribes y
haces clic en el enlace de confirmación. El manifiesto prometió que no
habría patrones oscuros; así se ve eso en la práctica.

**Tarjetas "Hazlo".** Una tarjeta "Hazlo"
abre nuestra billetera de práctica en practice.learnbitcoin.com, en la
misma pestaña. Es un sitio aparte, con
[su propia declaración de privacidad](https://practice.learnbitcoin.com/es/about).
El enlace de la tarjeta le dice de qué página vienes, para que pueda
enviarte de vuelta. El enlace de vuelta de la billetera nombra el paso
y dice si está hecho, y cuando lo está nombra también los otros pasos
de esa página que ya hiciste. Así es como este sitio sabe qué
tarjetas marcar. Un paso se marca una sola vez: su tarjeta aparece
como hecha en todas las páginas que la tienen. La billetera de práctica guarda en tu navegador la
billetera misma y su propia nota de tus pasos, y cuenta unas pocas
cosas que la gente hace ahí, como las pantallas que abre y los pasos
que termina; su declaración las enumera todas, y dice cómo borrar la
nota. El botón "Clear my reading progress" no la toca.

**El historial de lectura.** El sitio puede guardar una lista de las
últimas entradas, temas a fondo, capítulos, perfiles y páginas del
archivo que abriste aquí, 20 como máximo, para que puedas volver a una
de ellas o pasarle la lista a alguien. Está desactivado hasta que lo
actives. La lista contiene el título y la dirección de cada página,
sin horas. Se queda en tu navegador (localStorage, clave:
`lb_trail_v1`) y nunca se envía a nuestro servidor ni a Plausible.
Mientras el historial está activado, tu navegador pide un pequeño
script adicional con cada página. Cloudflare, que sirve este sitio y ve
cada solicitud de una página, podría saber por ese script que un
navegador guarda un historial. Un solo botón la vacía. Desactivar el historial la
borra, y borrar el
almacenamiento de tu navegador para este sitio también. El botón
"Clear my reading progress" no la toca. Si copias un enlace a tu
historial, el enlace contiene las páginas que elegiste, después del
signo #. Abrirlo no nos envía la lista. Cualquiera que tenga el enlace
puede leerla.

<h2 id="el-boletin">El boletín</h2>

El boletín es opcional. Si nunca te inscribes, nada de esto te afecta.

**Quién lo opera.** Treib Holdings, LLC, la empresa detrás de
LearnBitcoin y ChainQuery, administra la lista y responde por ella en
[hello@learnbitcoin.com](mailto:hello@learnbitcoin.com).
[Buttondown](https://buttondown.com/legal/privacy) guarda la lista y
envía los correos por nosotros, bajo un
[acuerdo de procesamiento de datos](https://buttondown.com/legal/data-processing-agreement),
en servicios que operan otras empresas
([su lista](https://buttondown.com/legal/subprocessors)).

**Qué te pedimos.** Tu dirección de correo. Nada más.

**Qué pasa con ella.** El formulario envía tu dirección a nuestro
propio servidor, que se la pasa a Buttondown y no guarda copia. Nada
sobre ti viaja con ella: ni tu dirección IP, ni tu navegador, ni la
página de la que venías. Nuestro servidor registra la solicitud durante
7 días, como registra cada solicitud que le llega (ver "Tu dirección
IP, por poco tiempo", más arriba).

**La comprobación contra bots.** El formulario no se envía hasta que
[Turnstile](https://www.cloudflare.com/turnstile-privacy-policy/), de
Cloudflare, haya juzgado que lo está llenando una persona y no un
script. Para decidirlo, mira tu navegador y tu conexión, y de vez en
cuando te pide marcar una casilla. Se carga cuando haces clic en el
formulario y no antes, nunca ve la dirección que escribes, y
Cloudflare dice que usa lo que averigua para distinguir a los bots de
las personas y para nada más. El formulario necesita JavaScript para
esto. Si prefieres no pasar por la comprobación, escribe a
[hello@learnbitcoin.com](mailto:hello@learnbitcoin.com) y te
agregamos a mano.

**Qué guarda Buttondown.** Tu dirección; cuándo te inscribiste y
confirmaste; que llegaste a través de nuestro servidor; la dirección IP
desde la que llamó nuestro servidor, que es de Cloudflare, no tuya, y
un país deducido a partir de ella, que no tiene por qué ser el tuyo;
una puntuación de spam que calcula para cada suscriptor nuevo; la
dirección anterior, si alguna vez la cambias; y, por cada correo que te
envía, si llegó, si lo abriste y en qué enlaces hiciste clic.
Buttondown también guarda un registro de cada solicitud que nuestro
servidor le hace. Ese registro contiene tu dirección, y no podemos
borrarlo.

**Las aperturas y los clics se cuentan.** Cada correo lleva una imagen
diminuta y enlaces con seguimiento alojados en buttondown.com, así que
cada apertura y cada clic quedan asociados a tu dirección.
Usamos los conteos para ver qué se lee, y no se los pasamos a nadie.
Para que casi no te cuenten, configura tu app de correo para que no
cargue imágenes remotas, y busca las páginas en el sitio por tu cuenta
en lugar de hacer clic en los enlaces. El correo que te pide confirmar
no lleva seguimiento.

**Las páginas de Buttondown.** Los enlaces para confirmar, darte de
baja y administrar la suscripción abren páginas en buttondown.com, que
ponen las cookies propias de Buttondown
([su política de cookies](https://buttondown.com/legal/cookies)).
Después de confirmar, vuelves a una página de este sitio que no carga
ninguna analítica.

**Dónde, y con qué base.** La lista se guarda en Estados Unidos. Si
estás en la Unión Europea, el Reino Unido o Suiza, la base legal es tu
consentimiento, que das al enviar el formulario y confirmar el correo,
y el acuerdo de Buttondown con nosotros incluye las cláusulas
contractuales tipo de la UE. El enlace para darte de baja que hay en
cada correo lo retira.

**Por cuánto tiempo.** Una dirección sin confirmar se elimina a los 30
días; una dada de baja, 7 días después de irte. Por defecto,
Buttondown oculta un registro eliminado en lugar de borrarlo, y activa
el borrado completo boletín por boletín cuando se le pide, así que
da por hecho que existe una copia oculta hasta que esta página diga lo
contrario. El registro de solicitudes mencionado arriba sobrevive a
todo esto. Si algún día cerramos el boletín, borramos la lista.

**Edad.** 16 años o más. Si eres menor, el
[feed RSS (en inglés)](/rss.xml) te da cada capítulo nuevo sin ningún
correo.

**Tus datos.** Cada correo tiene un enlace para cambiar tu dirección o
darte de baja. Para recibir una copia de todo lo que Buttondown tiene
sobre ti, o para que se borre (todo menos el registro de solicitudes),
escribe a [hello@learnbitcoin.com](mailto:hello@learnbitcoin.com)
desde la dirección con la que te suscribiste. También puedes presentar
una queja ante la autoridad de protección de datos del lugar donde
vives.

**Sin ningún correo.** El [feed RSS (en inglés)](/rss.xml) lista todos
los capítulos y temas a fondo nuevos y no necesita nada de ti. No
incluye entradas del glosario, correcciones ni noticias.

## Tus derechos

Si vives en la Unión Europea, el Reino Unido, California o cualquier
lugar con leyes comparables, tienes derecho a saber qué tenemos sobre
ti, corregirlo, borrarlo o irte con tus datos a otra parte. Escribe a
[hello@learnbitcoin.com](mailto:hello@learnbitcoin.com) y te
responderemos.

Siendo realistas: a menos que te suscribas al boletín, no tenemos nada
significativo que devolverte, porque no recopilamos casi nada. Si te
suscribes, podemos enviarte todo lo que Buttondown tiene sobre ti,
incluidos los registros de aperturas y clics, y borrarlo cuando lo
pidas, todo menos el registro de solicitudes descrito en la sección del
boletín. El derecho es tuyo en cualquier caso, y te diremos con
honestidad qué encontramos.

## Niños

El sitio es apto para cualquier edad, pero no está dirigido a niños
menores de 13 años. El boletín es para personas de 16 años o más.
Aparte de las direcciones del boletín, lo que la gente decide
mandarnos por correo y el breve registro del servidor descrito arriba,
que el navegador de cualquier visitante puede dejar, no recopilamos a
sabiendas nada de nadie, de ninguna edad.

## Cambios

Esta página vive en nuestro [repositorio público de contenido](https://github.com/treib-holdings/learnbitcoin-content/blob/main/pages/privacy.md).
Cada cambio queda en el historial de git. No vamos a reescribir en
silencio nuestra postura sobre privacidad.

## Contacto

[hello@learnbitcoin.com](mailto:hello@learnbitcoin.com).
