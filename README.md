# Lumen — website

Sitio estático de Lumen, servido por GitHub Pages desde `main`.
Sin build, sin npm, sin CDN ni fuentes externas, sin cookies ni analítica.
<https://xavierbasc.github.io/lumen-ai/> · repo <https://github.com/xavierbasc/lumen-ai>

| Fichero | Qué es |
|---|---|
| `index.html` | Portada en inglés (el material público va en inglés) |
| `es/index.html` | La misma portada en español |
| `privacy.html`, `es/privacy.html` | Política de privacidad (URL que pide App Store Connect) |
| `support.html`, `es/support.html` | Soporte: enlace a las issues del repo. **Sin email** a propósito |
| `style.css` | Todos los estilos, compartidos por las seis páginas |
| `img/` | Icono, favicon, imágenes para redes (`og-en.jpg`, `og-es.jpg`) y capturas |

Todo se escribe **a mano**: no hay generador. Las rutas son relativas para que
funcione igual en `/lumen-ai/` y en local (`python3 -m http.server` dentro de
esta carpeta). Las únicas URL absolutas son las `hreflang`, `og:url` y `og:image`/`twitter:image`, que
tienen que serlo.

## Diseño

- **Identidad de la app**: los colores salen de `app/Sources/Design/Theme.swift`
  y del asset catalog (`Background`, `Surface`, `Surface2`, `Stroke`,
  `AccentColor`), en claro y oscuro con `prefers-color-scheme`. En claro, el
  acento se oscurece a `#a4500a` cuando es texto, para llegar a AA (5,1:1).
- **El orbe** de la portada es el sol de la conversación de voz, en CSS:
  cian (`opPool`) al escuchar, violeta (`opHead`) al pensar, ámbar (`opAttn`)
  al hablar, en un ciclo de 12 s (`@property --orb` interpola el color).
- **Tipografía del sistema**: serif (`ui-serif`, New York en Apple) para los
  titulares, la sans del sistema para el texto y `ui-monospace` para rótulos
  y cifras.
- Fondo de papel cuadriculado muy tenue: es una app de aprender.
- `prefers-reduced-motion`: sin animaciones; el orbe se queda en ámbar.

## Capturas de `img/`

Todas son de la app real. Las de `docs/screenshots/` se copian tal cual
(390 × 844); el resto, redimensionadas con `sips -Z 1200` a JPEG de calidad 80.

| Fichero | Origen (en el repo de la app) |
|---|---|
| `chat.jpg`, `motor-matematico.jpg`, `vision-objetos.jpg`, `vision-matematicas.jpg`, `voz-escuchando.jpg`, `voz-hablando.jpg` | `docs/screenshots/` |
| `learn-hub-en.jpg` | `build/lessons-wt/build/lessons-shots/v2/hub-en-dark-all.png` |
| `lesson-ohm-es.jpg` | `…/v2/lesson-katex-es-light.png` |
| `related-lesson-en.jpg`, `related-lesson-es.jpg` | `…/v2/chat-card-en-dark.png`, `chat-card-es-light.png` |
| `gradient-en.jpg`, `gradient-es.jpg` | `build/courses/ai-bach2/render/ai-bach2-gradiente-{en,es}-dark-03.png` |
| `icon.png`, `apple-touch-icon.png`, `favicon.png` | `app/Resources/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png` |
| `og-en.jpg`, `og-es.jpg` | `store/tools/og.html` del repo de la app: `python3 store/tools/render_og.py <web>/img` (Chrome sin ventana, 1200 × 630, < 300 KB). Cada página enlaza la de su idioma en `og:image` y `twitter:image` (`summary_large_image`), con medidas y `alt` |
| `og.jpg` | La imagen para redes anterior (sólo el orbe, 1200 × 1200). Ya no la enlaza ninguna página; se deja sin borrar |

Varias capturas tienen la interfaz en español (la voz, Visión › Matemáticas, el
motor matemático); en la portada inglesa el pie lo dice.

## Cambiar los textos

Están en las seis páginas HTML. Cada cifra sale de `README.md` y
`.claude/rules/STATE.md` del repo de la app, medida en un iPhone 13 Pro: si
cambian allí, hay que cambiarlas aquí, en inglés y en español.

**La web no nombra los componentes ni la arquitectura de la app** (petición de
Javier, 2026-12-31): ni el modelo, ni las bibliotecas, ni el motor de
inferencia, ni el detector, ni de dónde sale la voz F1; tampoco jerga como
`tok/s`, tokens, parámetros o cuantización. Las cifras van en lenguaje de
usuario. Las licencias de terceros están en la app (Acerca de › Licencias),
que es donde obligan; la web no tiene sección de créditos.

La sección «Everyday help» / «Para el día a día» describe funciones en
desarrollo: cada tarjeta lleva «Coming soon» / «Próximamente», y la política
de privacidad describe las consultas web como próximas. Se quitan las
etiquetas función a función, cuando esté en la app.

Cuando la app salga, la píldora «Coming soon to the App Store — free» /
«Muy pronto en el App Store, gratis» se cambia por el enlace a la ficha.

**Lumen es gratis** (decisión de Javier del 2026-12-31, `notes/decisiones.md`
→ «Precio»): la web lo dice en la portada (hero, píldora, franja, meta
description) y en las preguntas de soporte. Nunca «para siempre»; las compras
dentro de la app, sólo «no hay» mientras siga siendo cierto.
