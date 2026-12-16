<div align="center">

# Tercia

**Una empresa le pide un archivo a otra con el para qué y el hasta cuándo escritos. El archivo
sale cifrado del equipo de quien entrega, y las dos empresas se quedan con el mismo
comprobante.**

Y, con el mismo peso, lo que **no** hace: no guarda el archivo para consultarlo después, no puede
leerlo y no vigila lo que quien lo recibe hace con él.

[![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node](https://img.shields.io/badge/Node-24-5FA04E?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Pruebas](https://img.shields.io/badge/pruebas-3386-0B0B0C)](#calidad)
[![Estado](https://img.shields.io/badge/MVP-c%C3%B3digo%20terminado-5100BE)](#estado)
[![Licencia](https://img.shields.io/badge/licencia-propietaria-A39E94)](#licencia)

<br>

<img src="docs/capturas/12-detalle-recibido.png" width="900"
     alt="El panel de quien pide con la solicitud «Base de clientes 2026» ya descargada: el aviso «La huella coincide con el comprobante», el recorrido con sus cuatro pasos y sus fechas, el comprobante n.º 2026-000001 con el archivo, su huella, el para qué y el hasta cuándo, y el aviso de cuándo se elimina el paquete cifrado">

<sub>Quien pide, después de abrir el archivo en su equipo. Todas las capturas son del producto
real, en un ensayo con datos inventados: Contadores Andina S.A.S. le pide a Ferretería El Roble
su base de clientes.</sub>

</div>

> **In English.** Tercia lets one company ask another for a sensitive file, with the purpose and
> the retention date written down. The person who delivers opens a link, with no account, sees
> who is asking, for what and until when, and confirms with a one-time code sent to their email.
> Their browser encrypts the file (HPKE, RFC 9180) with the requester's public key, so the server
> only ever holds an encrypted package and never the key. Both companies receive the same
> numbered PDF receipt, with the file's SHA-256 fingerprint, and the package is deleted 168
> hours after delivery while the receipt stays. It does not store files for later, it cannot
> read them, and it does not watch what the recipient does next. Spanish-first, for the small
> service providers in Colombia who receive their clients' files over WhatsApp or email today.
> Built with TypeScript, Node 24, Fastify, React and PostgreSQL. The MVP code is complete, with
> 3,386 automated tests. It is not deployed yet.

---

## El problema

Un prestador pequeño, una firma contable, una tercerizadora de nómina o quien administra el CRM
de otras empresas, recibe de cada cliente nuevo archivos con datos de personas: la base de
clientes, la nómina, los soportes. Le llegan por WhatsApp o por correo. Nadie deja escrito para
qué son ni hasta cuándo se guardan, y un año después ninguna de las dos empresas puede mostrar qué
se entregó.

En un foro de contadores de India alguien lo puso así, en junio de 2026: «Almost every CA firm
receives client documents on WhatsApp». En Colombia no encontré a nadie que lo dijera por
escrito, y lo que sé de aquí viene de una sola empresa. Lo que sí está medido es que la
Superintendencia de Industria y Comercio abrió 55 investigaciones por datos personales en 2023,
83 en 2024 y 101 en 2025 hasta agosto, y que el informe de Verizon de 2025 encontró un tercero
involucrado en el 30 % de 12.195 brechas confirmadas. Las fuentes están al final.

## Qué hace Tercia

| | |
|---|---|
| **1 · Pide con un acuerdo** | Quien pide escribe el cliente, el correo de quien entrega, qué archivo, para qué y hasta cuándo lo conserva. Sin el para qué o sin la fecha, la solicitud no se crea: la niegan el formulario y la base de datos |
| **2 · Va por el chat que ya usan** | Arma un mensaje listo para pegar en WhatsApp, en el correo o en Teams. Por el chat viaja el enlace y nunca el archivo |
| **3 · Entrega sin cuenta** | Quien entrega abre el enlace, ve quién pide, para qué y hasta cuándo, y confirma que es el destinatario con un código de seis dígitos que le llega al correo |
| **4 · Cifra en el equipo** | Su navegador cifra el archivo, hasta 50 MB, con la llave pública de quien pide. Al servidor llega solo el paquete cifrado |
| **5 · Deja el mismo comprobante** | Las dos empresas reciben el mismo PDF numerado, con el archivo, su huella SHA-256, el para qué, el hasta cuándo y la hora. Quien pide abre el paquete en su equipo, la huella se compara con la del comprobante y el paquete se elimina 168 horas después. El comprobante se queda |

## El recorrido

<table>
<tr>
<th>Quien pide</th>
<th>Quien entrega</th>
</tr>
<tr>
<td width="62%"><img src="docs/capturas/04-nueva-solicitud.png" alt="Pida un archivo: los campos del acuerdo a la izquierda y, a la derecha, «Así lo verá su cliente», que se llena mientras se escribe"></td>
<td width="38%"><img src="docs/capturas/06-entrega-acuerdo.png" alt="Paso 1 de 4: quién pide, con su NIT, «Correo comprobado · NIT declarado por la empresa», qué pide, para qué y hasta cuándo, y «Aceptar y continuar»"></td>
</tr>
<tr>
<td><sub><b>El acuerdo.</b> A la derecha, lo mismo que verá el cliente, mientras se escribe.</sub></td>
<td><sub><b>Lo que le piden.</b> Quién, para qué y hasta cuándo, y qué se comprobó de quien pide.</sub></td>
</tr>
<tr>
<td><img src="docs/capturas/05-enlace-creado.png" alt="Su enlace está listo: el enlace recortado, la fecha en que vence, el mensaje para pegar en el chat y el botón «Copiar enlace»"></td>
<td><img src="docs/capturas/07-entrega-codigo.png" alt="Paso 2 de 4: confirme que es usted, con el código de seis dígitos enviado al correo tapado"></td>
</tr>
<tr>
<td><sub><b>El enlace, con su mensaje.</b> Se pega en la conversación que ya existe.</sub></td>
<td><sub><b>Un código al correo.</b> Confirma que es el destinatario.</sub></td>
</tr>
<tr>
<td><img src="docs/capturas/10-resumen.png" alt="Sus solicitudes: una fila con el cliente, el archivo pedido, el estado «Entregada» y la fecha"></td>
<td><img src="docs/capturas/08-entrega-archivo.png" alt="Paso 3 de 4: el archivo elegido, clientes-2026.csv, de 0,1 MB, que se cifra en el equipo antes de salir"></td>
</tr>
<tr>
<td><sub><b>El panel.</b> Cada solicitud con su estado, calculado de la bitácora.</sub></td>
<td><sub><b>El archivo.</b> Se cifra en su equipo antes de salir, sin crear cuenta.</sub></td>
</tr>
<tr>
<td><img src="docs/capturas/11-detalle.png" alt="El detalle de la solicitud entregada: el recorrido, el comprobante y el aviso de cuándo se elimina el paquete cifrado"></td>
<td><img src="docs/capturas/09-entrega-comprobante.png" alt="Paso 4 de 4: entrega registrada, con el comprobante n.º 2026-000001, las dos empresas, el archivo y su huella, el para qué, el hasta cuándo y la fecha de entrega"></td>
</tr>
<tr>
<td><sub><b>El detalle.</b> El recorrido con sus fechas, el comprobante y cuándo se elimina el paquete.</sub></td>
<td><sub><b>El comprobante.</b> El mismo PDF les llega a las dos empresas.</sub></td>
</tr>
</table>

## Preparar el equipo

<table>
<tr>
<td width="33%"><img src="docs/capturas/01-crear-cuenta.png" alt="Crear la cuenta de la empresa: nombre de la empresa, NIT, nombre, correo y una clave de 25 caracteres, marcada como correcta"></td>
<td width="33%"><img src="docs/capturas/02-preparar-el-equipo.png" alt="Preparar este equipo para recibir: la llave para abrir lo que le envíen no sale del equipo, con los botones «Guardar copia de recuperación» y «Seguir sin copia»"></td>
<td width="33%"><img src="docs/capturas/03-codigo-de-la-copia.png" alt="Anote el código de su copia: el nombre del archivo descargado y el código de 24 caracteres, con el aviso de que no se volverá a mostrar"></td>
</tr>
<tr>
<td><sub><b>La cuenta.</b> Solo la tiene quien pide. La clave pide 15 caracteres como mínimo.</sub></td>
<td><sub><b>La llave.</b> Se crea en el navegador de quien pide y no sale de él.</sub></td>
<td><sub><b>La copia de recuperación.</b> Un archivo cifrado y un código que se muestra una vez.</sub></td>
</tr>
</table>

## De dónde salió la forma

La primera idea era un chat neutral de WhatsApp por donde pasaran los archivos. Leí la política
de mensajería para empresas en la fuente, y prohíbe pedir por el chat números de documentos de
identidad o de cuentas bancarias, y pasar información del chat de un cliente a otro. Por eso
Tercia es un enlace que se pega en la conversación que ya existe: el archivo no pasa por WhatsApp
y el producto no depende de que esas reglas cambien.

Antes de buscar escribí cinco señales de «no construir». Una se encendió del todo (las reglas de
WhatsApp, para el chat), y la idea cambió de forma en vez de morir. Otra quedó a medias: la gente
paga hoy por dejar de perseguir documentos, y nadie cobra todavía por la constancia entre dos
empresas pequeñas. Es lo que la primera entrega real tiene que probar.

## Con qué se conecta

La página de entrega dice hoy «Correo comprobado · NIT declarado por la empresa». El sistema
revisa que el dígito de verificación del NIT cuadre, pero no que ese NIT sea de esa empresa. El
diseño deja previsto el punto donde un servicio de verificación de identidad diría qué comprobó
de quien pide. No está construido: depende de un acuerdo con ese servicio.

## Principios

- **El servidor nunca tiene la llave.** Recibe y guarda solo paquetes cifrados en el navegador.
- **El paquete se elimina y el comprobante se queda.** A las 168 horas de la entrega.
- **La bitácora solo admite añadir.** Lo hace cumplir la base de datos misma, no solo el código.
- **Lo que no se necesita no se recoge.** Ni teléfono, ni ubicación, ni documento de identidad de quien entrega, ni su dirección IP.
- **Los registros técnicos no guardan** nombres de archivo, correos ni códigos.
- **Ninguna pantalla promete lo que no se comprobó.** El comprobante dice qué registra: la entrega, no lo que pasa después.
- **Sin prueba social inventada.** Ni testimonios, ni logos de clientes, ni cifras de uso hasta que sean reales.

## Calidad

Cada regla del producto tiene una prueba automática que la hace cumplir, y en cada paso se dañó
el código a propósito para ver que las pruebas caen. Son 3386 pruebas: unitarias, contra bases de
datos desechables y con la página dibujada. El cifrado reproduce byte a byte el vector de ejemplo
que publica el RFC 9180. Las decisiones grandes están escritas en 14 registros de arquitectura, y
sus 26 auditorías no dejaron ningún bloqueo abierto. El recorrido entero se probó en Chrome real.
La revisión automática de accesibilidad no encontró fallas en 29 pantallas, en celular y en
escritorio, y lo que encontró la revisión a mano se arregló.

## Stack

TypeScript 7 de punta a punta · Node 24 · Fastify 5 · React 19 con Vite · PostgreSQL 18 con
Drizzle · Web Crypto · Vitest · Docker y Caddy para el servidor. Las reglas del producto viven en
un núcleo puro, sin entrada ni salida, separado de la web, de la API y de la base de datos.

## Estado

**El código del MVP está terminado.** Las cinco funciones obligatorias y las siete historias de
usuario están construidas, y las pruebas pasan en local y en GitHub.

Falta el despliegue: todavía no hay un sitio público. Antes de la primera entrega real faltan el
servidor, la consulta del nombre ante la Superintendencia de Industria y Comercio y el concepto
de un abogado. Este repositorio se actualiza en hitos.

## Fuentes

| Dato | Fuente | Fecha |
|---|---|---|
| «Almost every CA firm receives client documents on WhatsApp» | [CAclubindia, foro de contadores de India](https://www.caclubindia.com/forum/whatsapp-document-sharing-client-sends-aadhaar-pan-and-bank-statement-is-this-risky-under-dpdpa--615411.asp) | 2026-06-12 |
| 55, 83 y 101 investigaciones por datos personales | [Superintendencia de Industria y Comercio](https://sedeelectronica.sic.gov.co/noticias/por-violacion-las-normas-de-proteccion-de-datos-personales-la-superintendencia-de-industria-y-comercio-ha-iniciado-101-investigaciones-e) | 2025-08-14 |
| Un tercero involucrado en el 30 % de 12.195 brechas | [Verizon, informe de brechas de 2025](https://www.verizon.com/about/news/2025-data-breach-investigations-report) | 2025-04-23 |
| Lo que no se puede pedir ni pasar por el chat | [Política de mensajería de WhatsApp para empresas](https://whatsappbusiness.com/es-la/policy/) | Actualizada el 2026-09-23 |
| HPKE | [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180) | 2022-02 |

## Licencia

Software propietario. Este repositorio publica **solo** una presentación (texto e imágenes). No
contiene código fuente y su visibilidad no concede ningún derecho de uso. Ver [LICENSE](LICENSE).

Tercia es un proyecto independiente. No está afiliado ni avalado por ninguna autoridad ni por
ningún servicio de mensajería. Los nombres de terceros pertenecen a sus propietarios.

© 2026 Rubén Agudelo Alzate · Hecho en Medellín, Colombia.
