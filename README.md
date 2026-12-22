# NORBIDATA — Sitio web

Sitio web estático de NORBIDATA. No requiere proceso de compilación.

## Contenido
- `index.html`: página principal, estilos responsive, catálogo de servicios, ventanas de detalle y chat informativo de NORA.
- Robot 3D original creado en Three.js, con animación de bienvenida, movimiento idle y saludo.

## Vista previa local
Abre `index.html` en un navegador con conexión a Internet. Three.js y las fuentes tipográficas se cargan desde CDN.

## Publicación
El proyecto está preparado como sitio estático. Para publicarlo en Cloudflare Pages:
1. Conecta únicamente el repositorio `serviciochat/Web`.
2. Selecciona la rama `main`.
3. Deja el comando de compilación vacío.
4. Usa `.` como directorio de salida (la raíz del repositorio).

## Pendiente antes de publicación definitiva
- Revisar el diseño visual en móvil y escritorio.
- Sustituir los espacios reservados por fotografías, muestras y tutoriales cuando estén disponibles.
- Configurar el número y enlace de WhatsApp cuando el propietario lo indique.
- Revisar el contenido comercial final y los datos de contacto.

El chat de NORA de esta versión responde con información local predefinida; todavía no está conectado a un servicio de IA ni a un backend.
