# NextRide: contexto de la página web

Documento para retomar el trabajo de la página web de NextRide en otro chat. Tiene todo lo necesario para continuar sin repetir pasos.

## 1. Enlaces

| Qué | Dónde |
| --- | --- |
| Página publicada (dominio propio) | https://www.nextride.com.co/ (`nextride.com.co` redirige aquí) |
| Dirección de respaldo (Vercel) | https://nextridecom.vercel.app/ |
| Repositorio de GitHub | https://github.com/haydeersco2145/NEXTRIDE (rama `main`; quedó **público**) |
| Versión de vista previa en claude.ai | https://claude.ai/artifact/Lkc55eU712crVnsPG8PRL6 (privada) |
| Manual de identidad | PDF "NextRide-Manual-de-Identidad.pdf" (9 páginas). Súbelo de nuevo al chat si hace falta. |

**Cómo se publica:** Vercel está conectado al repositorio. Cada cambio que se sube a `main` se publica solo en el mismo link. No hay comando de build: es un sitio estático (Framework Preset "Other").

## 2. La empresa

- **NextRide** es una empresa de movilidad en moto con sede en **Cali** y planes de llegar a **Medellín** y **Bogotá**.
- Administra flotas de motocicletas y conecta a **conductores**, **inversionistas** y **ensambladoras** en un mismo modelo.
- **Propósito:** poner a rodar a más personas, con motos bien administradas y reglas claras.
- **Promesa / lema:** «Tu próxima ruta empieza aquí».
- **Valores:** Transparencia en las cuentas · Cumplimiento · Cuidado del activo · Crecimiento compartido.
- **Personalidad:** confiable como un buen administrador, ágil como una moto en la ciudad, cercana como el vecino que te presta la herramienta.
- Se está evaluando **cambiar el nombre** de la marca. Si cambia, hay que rehacer el logo y actualizar textos, `<title>` y metadatos de la página.

## 3. Reglas de marca (del manual)

**Nombre:** se escribe **NextRide**, una palabra, con N y R mayúsculas. Nunca «Next Ride», «NEXTRIDE» ni «Nextride» en textos.

**Logo:** moto estilizada con el cuerpo azul y la rueda delantera naranja; debajo, «Next» en azul y «Ride» en naranja.
- No cambiar ni invertir colores, no deformar, no rotar, sin sombras ni efectos.
- Sobre fondo naranja o azul, usar la versión blanca.
- Área de protección: la altura de la «x» de «Next» por cada lado.
- Tamaño mínimo digital: 120 px de ancho (isotipo 32 px).

**Colores**

| Nombre | HEX | Uso |
| --- | --- | --- |
| Azul Ruta | `#0271B6` | Estructura, títulos, 30 % |
| Naranja Impulso | `#F65A05` | Solo lo que debe llamar la atención, 10 % |
| Noche | `#172228` | Fondos, 60 % (con blanco) |
| Blanco | `#FFFFFF` | Fondos |
| Azul claro (apoyo) | `#5AAEE6` | Texto azul sobre fondo oscuro |
| Naranja oscuro (apoyo) | `#B84203` | Texto naranja sobre blanco |

Legibilidad: texto Noche sobre naranja ✓, texto blanco sobre azul ✓, azul claro sobre Noche ✓, texto blanco pequeño sobre naranja ✗.

**Tipografías:** **Poppins** 600/700 para títulos y cifras; **Inter** 400/600 para texto corrido. Alternativas: Segoe UI o Arial.

**Recurso gráfico:** el arco abierto de la rueda naranja, siempre en trazo, nunca relleno.

**Voz:** frases cortas y cifras concretas. Tuteo con conductores; «usted» con fondos, bancos y ensambladoras. Sin superlativos vacíos ni promesas imposibles.
- Así sí: «Recibe tu moto y empieza a producir esta semana.» / «Cuota semanal fija, sin sorpresas.»
- Así no: «¡¡La oportunidad de tu vida!!» / «Somos líderes absolutos del mercado.»

**Fotografía:** personas reales trabajando con su moto, luz natural, casco puesto, motos limpias.

## 4. Archivos del repositorio

```
index.html   Toda la página (HTML + CSS + JS en un solo archivo)
logo.png     Logo completo a color, fondo transparente (720×353), sacado del manual
og.png       Imagen de vista previa al compartir el link (1200×630, logo sobre fondo blanco)
logo-270.png Logo reducido (270 px) para encabezado y pie; `logo.png` queda como original
404.html     Página de "dirección no encontrada" con la marca
robots.txt   Permiso para buscadores y ubicación del sitemap
sitemap.xml  Mapa del sitio para Google (una sola página)
vercel.json  Encabezados de seguridad que aplica Vercel
iso.png      Isotipo (solo la moto), fondo transparente (256×141); también es el favicon
```

## 5. Estructura de la página (en orden)

Diseño sobrio y corporativo (referencia de estilo: motai.app), con la marca NextRide.

1. **Encabezado fijo** (fondo Noche): logo, menú (Modelo, Cómo empezar, Cifras, Ciudades, Preguntas) y botón naranja «Quiero mi moto». En celular el menú se abre con el botón de tres rayas.
2. **Portada** (`#hero`): título «Motos para trabajar, con cuota fija y reglas claras.», texto de apoyo y botones «Quiero mi moto» / «Soy inversionista». A la derecha, **la moto del logo en 3D** (Three.js). En celular la moto va arriba y el texto abajo.
3. **Franja «Lo que recibes con tu moto»**: cuatro beneficios con ícono.
4. **Un modelo, tres aliados** (`#modelo`): tres paneles (Conductores en Noche, Inversionistas en azul, Ensambladoras en gris claro), cada uno con 3 beneficios y su enlace al formulario.
5. **La operación, en cifras reales** (`#cifras`, fondo Noche): motos en la flota, conductores activos y mantenimientos registrados, con fecha de corte. **Las cifras salen de la plataforma de gestión; actualizarlas a mano en el HTML (`data-n` y el texto).**
6. **De la solicitud a la calle en cuatro pasos** (`#como`).
7. **Cuota fija, sin sorpresas** (fondo azul) con tres claves.
8. **Lo que nos guía**: los cuatro valores en tarjetas con el arco de la rueda.
9. **Ciudades** (`#ciudades`): Cali «Operando», Medellín y Bogotá «Próximamente».
10. **Preguntas frecuentes** (`#preguntas`).
11. **Contacto** (`#contacto`, fondo Noche): «Tu próxima ruta empieza aquí.» y formulario en tarjeta blanca. Arma un mensaje de WhatsApp.
12. **Pie** con logo y columnas de enlaces (Servicios, NextRide, Contacto).

Los enlaces con `data-perfil="conductor|inversionista|ensambladora"` llevan al formulario con ese perfil ya marcado.

## 6. Detalles técnicos

- **Sin build ni dependencias locales.** Librerías por CDN:
  - Three.js `0.186.0` (jsDelivr, con `importmap`) para la moto 3D.
  - Google Fonts: Poppins 600 e Inter 400/600.
  - Ya no se usa GSAP: las apariciones al bajar y el conteo de las cifras se hacen con `IntersectionObserver`.
- **Moto 3D:** el contorno se trazó desde el isotipo del manual y está embebido como polígonos en la constante `MOTO` dentro del `<script type="module">`. Se balancea y se inclina hacia el mouse. Si no hay WebGL, se muestra `iso.png` como imagen fija (`.hero-poster`).
- **WhatsApp:** el botón flotante, el dato de contacto y el botón «Abrir WhatsApp» permanecen ocultos hasta que se configure el número (sección 7).
- **Accesibilidad:** respeta `prefers-reduced-motion`, foco visible, enlace «Saltar al contenido», la página se lee completa aunque falle el JavaScript.
- **Diseño:** un solo estilo de marca (no cambia con modo oscuro). Funciona desde 320 px de ancho sin desbordes.
- **Buscadores:** dirección canónica, etiquetas para compartir y datos estructurados (`Organization` y `FAQPage`) en el `<head>`. Si se cambian las preguntas frecuentes, actualizar también ese bloque `application/ld+json`.

## 7. Configuración del WhatsApp (pendiente)

En `index.html`, buscar:

```js
window.NR_CONFIG = { whatsapp: "" }; // e.g. "573001234567" (country code + number, digits only)
```

Poner el número con indicativo y sin espacios, por ejemplo `"573001234567"`. Con el número puesto, el botón «Abrir WhatsApp» abre el chat con el mensaje listo y desaparece la nota de «Vista previa». Sin número, el formulario solo deja copiar el mensaje.

## 8. Pendientes

- [ ] Número de WhatsApp de NextRide (sección 7).
- [ ] Cifras reales (motos administradas, recaudo, etc.). No se inventaron números; el manual pide usar cifras reales.
- [ ] Fotos reales de conductores para portada y sección de pasos.
- [ ] Validar las respuestas de las preguntas frecuentes con cómo opera el negocio (mantenimiento, requisitos).
- [ ] Decidir si se cambia el nombre de la marca. Ideas propuestas: Rodá, Rumbo, Flota Clara, Motora, Ruta Fija, Moveo.
- [x] Dominio propio: nextride.com.co conectado en Vercel (DNS en GoDaddy, registro A `@`). La dirección principal es `www.nextride.com.co`.
- [ ] Confirmar cómo se cobra de verdad (la plataforma registra cuota diaria de lunes a sábado; la página habla de cuota semanal con pago el domingo) y ajustar textos.
- [ ] Decidir si la página dice que el conductor recibe la moto al terminar el contrato, y con qué palabras.
- [ ] Datos legales para el pie: razón social, NIT, dirección y política de tratamiento de datos (Ley 1581 de 2012).
- [ ] Opcional: poner el repositorio de GitHub en privado (Settings → Change visibility).
- [ ] Opcional: conectar el formulario a un correo o CRM.

## 9. Cómo conectar en otro chat

**En Claude Code (con acceso a GitHub):**
1. Abre una sesión con el repositorio `haydeersco2145/NEXTRIDE` seleccionado, o pide que lo agreguen a la sesión.
2. Edita `index.html` (y las imágenes si hace falta), haz commit y push a `main`.
3. Vercel publica solo en https://www.nextride.com.co/ en menos de un minuto.

**En un chat sin acceso al repositorio:**
1. Pega este documento y adjunta `index.html`, `logo.png`, `iso.png` y el manual de identidad.
2. Pide los cambios y luego sube los archivos actualizados al repositorio en GitHub (botón «Add file» → «Upload files» → «Commit changes»). Vercel publica solo.

**Instrucción sugerida para el nuevo chat:**

> Estoy trabajando la página web de NextRide. Lee el documento adjunto antes de hacer cualquier cambio. Respeta las reglas de marca (colores, tipografías, voz) y mantén el estilo sobrio actual y la moto 3D de la portada. No inventes cifras ni datos de contacto. Los cambios se publican subiendo a la rama `main` del repositorio `haydeersco2145/NEXTRIDE`.
