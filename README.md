# NORBIDATA — Sitio web

Sitio web estático de NORBIDATA, preparado para publicarse con **GitHub Pages** directamente desde este repositorio.

## Estructura multipágina
- `index.html`: portada principal de NORBIDATA.
- `soluciones.html`: catálogo independiente para elegir una categoría.
- `servicios/`: una página propia para cada servicio: sistemas, asistentes virtuales, páginas web, catálogos/logotipos, traducción e interpretación y tarjetas digitales.
- `assets/site.css`: diseño adaptable, animaciones, efectos de botones y estilos del chatbot.
- `assets/site.js`: navegación conversacional local de NORA, respuestas y control de voz.
- `assets/robot.js`: personaje NORA en 3D mediante Three.js, tanto en la portada como dentro del chat.
- `favicon.svg`: icono del sitio.

## NORA
NORA permanece visible mediante el acceso al chat y aparece como robot 3D animado dentro de la conversación. Sus gestos cambian según el tipo de mensaje. La voz es opcional y usa la síntesis de voz disponible en el navegador/dispositivo; el visitante la activa o silencia desde el botón de sonido.

**Importante:** el chatbot todavía usa respuestas locales predefinidas. No está conectado a una IA real ni a un backend. La voz depende de las voces disponibles en el dispositivo.

## Publicar con GitHub Pages
1. Abre el repositorio `serviciochat/Web` en GitHub.
2. Entra en **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. En **Branch**, selecciona `main` y la carpeta `/ (root)`.
5. Pulsa **Save** y espera a que GitHub Pages complete la publicación.

No necesita comando de compilación ni carpeta `dist`: GitHub Pages sirve directamente el archivo `index.html` de la raíz.

## Pendiente para completar el contenido comercial
- Añadir fotografías, muestras reales de proyectos y enlaces a tutoriales en los espacios reservados.
- Configurar el número y enlace de WhatsApp cuando el propietario lo indique.
- Revisar el diseño visual en móvil y escritorio después de publicar en GitHub Pages.

No se ha configurado ningún número de WhatsApp.
