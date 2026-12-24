# CMS Inventory

**Gestión de inventario para el hogar, el taller y la empresa, con los datos en tu propio equipo.**

CMS Inventory pone orden en tu casa, tu taller o tu negocio. Lo instalas en un ordenador y lo usas desde él, desde la tableta o desde el móvil, conectados a tu misma red. Tus datos no pasan por ninguna nube.

### [Descargar para Windows o Ubuntu](../../releases/latest)

- **Windows 10 u 11**, de 64 bits: el archivo terminado en `.exe`.
- **Ubuntu 22.04 o posterior**, de 64 bits: el archivo terminado en `.deb`.

Las dos versiones tienen las mismas funciones e incluyen 7 días de prueba del plan Startup, sin tarjeta.

## Qué puedes hacer

- **Encontrar cualquier cosa en segundos.** La búsqueda te entiende aunque no escribas el nombre exacto.
- **Enterarte antes de que algo se acabe.** Recibes avisos de existencias y una lista de compra ya preparada.
- **Preguntarle a CMS Cortex, tu asistente.** «¿Qué me falta?», «¿Dónde están las tijeras?». Responde con tus datos y te lleva a la pantalla que buscas. También puedes hablarle por el micrófono si tienes las manos ocupadas.
- **Llevar el almacén con herramientas de verdad.** Etiquetas, recuentos, préstamos, pedidos a proveedores, entregas con albarán, caducidades, kits, revisiones, costes e informes. Cada una con su tutorial, según tu plan.
- **Aprender sin manuales.** 201 tutoriales animados y una ayuda por situaciones que te dice qué hacer en cada caso.
- **Trabajar en equipo.** Cada persona entra con su cuenta y ve solo lo que le corresponde.
- **Trabajar con tranquilidad.** Tus datos se guardan cifrados y las copias de seguridad se hacen solas.
- **Traer lo que ya tienes.** Importa tu lista de Excel, LibreOffice, CSV o el archivo que exporta tu programa actual, y empieza con todo dentro.

## Planes

| | **Hogar** | **Startup** | **Enterprise** |
|---|---|---|---|
| Pensado para | Casa y uso personal | Pequeños negocios y talleres | Empresas con varios equipos |
| Dispositivos | 2 | 10 | 60 |
| Cuentas | 3 | 25 | Sin límite práctico |
| Roles a medida | No | Sí | Sí |
| Herramientas de almacén | 9, sueltas o en pack | 3 incluidas | Las 12 incluidas |
| Soporte | Respuesta en 72 h | Respuesta en 24 h | Respuesta en 4 h |

Puedes contratarlos por 1, 3 o 6 meses, 1 año o para siempre. La renovación nunca es automática y tus datos se conservan aunque tu plan termine.

## Cómo empezar

1. Descarga el instalador de tu sistema y ábrelo. En Ubuntu, haz clic derecho sobre el archivo y elige abrirlo con el Centro de aplicaciones, o instálalo desde el terminal con `sudo apt install ./` seguido del nombre del archivo.
2. Sigue el asistente: pone nombre a tu inventario y te enseña cada pantalla.
3. Añade tu primer artículo o importa tu Excel.

¿Necesitas ayuda? Escríbenos desde la aplicación, en **Ayuda y soporte**.

---

## Para quien quiera los detalles técnicos

- **Arquitectura:** aplicación de escritorio (Electron) con servidor local. Los demás dispositivos entran por HTTPS en tu red, con sesión y permisos por rol comprobados en el servidor.
- **Datos:** base de datos SQLCipher (AES-256) y fotos y documentos cifrados con AES-256-GCM, con la clave protegida por el sistema operativo. Las copias de seguridad se verifican automáticamente.
- **Inteligencia artificial local:** Qwen3 1.7B para conversar y Whisper para pasar la voz a texto. Ambos van en el instalador y funcionan sin conexión.
- **Actualizaciones:** firmadas con Ed25519 y comprobadas con SHA-256 antes de instalarse, con copia de seguridad previa y vuelta atrás si algo falla.
- **Integridad:** la aplicación revisa sus propios archivos al arrancar.
- **Comprobar tu descarga:** cada publicación incluye `SHA256SUMS.txt`. En Windows: `Get-FileHash .\archivo.exe`. En Ubuntu: `sha256sum archivo.deb`
- **Requisitos:** 8 GB de memoria y 6 GB libres recomendados.

Este repositorio publica los instaladores oficiales. El código de la aplicación no es público. GitHub añade por su cuenta los archivos «Source code», que solo contienen esta página.

---

## In English

**Inventory management for homes, workshops and businesses, with your data on your own computer.**

CMS Inventory brings order to your home, workshop or business. Install it on one computer and use it from there, your tablet or your phone, on the same network. Your data never goes through a cloud.

- Find anything in seconds, even if you don't type the exact name.
- Get a warning before something runs out, with a ready-made shopping list.
- Ask CMS Cortex, your built-in assistant, by typing or by voice. It works offline.
- Work as a team, with an account and permissions for each person.
- Encrypted data and automatic backups.

[**Download for Windows or Ubuntu**](../../releases/latest): Windows 10 or 11 (`.exe`) and Ubuntu 22.04 or later (`.deb`), both 64-bit and with the same features. Includes a 7-day trial of the Startup plan, no card required.

© CMS Systems · Soluciones digitales
