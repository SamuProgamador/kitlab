# KITLAB Studio 2.0

Evolución del editor KITLAB existente, sin reconstruir la aplicación. React 19, Next.js App Router, TypeScript, Tailwind CSS, Three.js y PostgreSQL con Drizzle ORM. Interfaz en español.

## Compatibilidad con KITLAB 1.0

Se conservan el editor SVG, su historial y sus gestos, las cinco zonas independientes de logotipos, la biblioteca de imágenes, nombres/dorsales y jugadores, plantillas, proyectos, atajos, pantalla completa y exportaciones 2D PNG/JSON.

El formato del diseño sigue aceptando `version: 1`. Las nuevas propiedades son opcionales: un proyecto antiguo se visualiza con valores de previsualización por defecto y no se reescribe hasta que el usuario realiza un cambio. Las tablas de proyectos y archivos siguen siendo las mismas. La migración añade únicamente la tabla de colecciones y columnas opcionales de vinculación en los proyectos.

## Mejoras de 2.0

### Materiales y geometría 3D

- La silueta y las coordenadas UV existentes se conservan. El perfil del cuerpo y las mangas incorpora volumen, pliegues configurables y aberturas en cuello, puños y bajo.
- Punto técnico, malla deportiva y satinado: mapas normales procedurales, rugosidad, brillo textil y reflejos de entorno diferentes.
- Costuras en geometría 3D y pespuntes en la textura; intensidad y detalle regulables. El interior y los paneles laterales usan tejido liso del color principal: no se reflejan logotipos hacia dentro ni se estira la textura frontal sobre los cantos.
- Impresión, bordado y silicona por elemento. Las máscaras de relieve/rugosidad usan los mismos trazados, textos y transparencia de imagen que el gráfico, no rectángulos de calcomanía.
- Iluminación de estudio, ambiente generado localmente y sombras de contacto.

Son acabados visuales procedurales y una geometría de previsualización: **no** son mediciones de tejidos comerciales, muestras certificadas, una simulación física de tela ni patrones CAD de confección.

### Editor avanzado

- Rectángulos, elipses, triángulos, líneas y trazos libres dibujados directamente sobre el editor 2D. Se convierten en capas del sistema existente y aparecen en 3D y en las exportaciones.
- Color, borde, grosor y transparencia del dibujo; transformación posterior con los controles existentes.
- Degradados lineales y radiales, dos colores, opacidad y ángulo para el modo lineal.
- Patrones de puntos, retícula y ondas; escala, rotación y opacidad. Una selección o un archivo propio puede convertirse en mosaico repetido.
- Los mosaicos vectoriales se pueden teñir. Los de imagen conservan sus colores originales y la interfaz lo indica.
- Renombrado, opacidad, bloqueo y cuatro acciones de orden de capas. El bloqueo protege transformaciones y borrado por teclado; se permite desbloquear o cambiar la visibilidad.
- Crear un patrón desde una capa oculta el original sin eliminarlo. Se puede recuperar con la visibilidad o con Deshacer.

### Colecciones de club

- El usuario introduce el nombre del club y, opcionalmente, la temporada. No hay clubes o colecciones ficticios presentados como datos reales.
- Cada colección admite una equipación local, visitante, tercera y portero, que son **proyectos existentes del mismo sistema**, no un segundo almacén de diseños.
- El proyecto actual puede vincularse como local. Las otras variantes se crean como copias editables del diseño actual; no se inventan diseños oficiales ni colores de un club.
- Compartir paleta y/o escudo y marca es una acción explícita desde una equipación abierta. No hay sincronización silenciosa: después cada camiseta se puede editar independientemente.
- Compartir identidad conserva patrocinadores, jugadores, patrones y las posiciones de los logotipos en los destinos.
- Renombrar colección/temporada y eliminar la agrupación. Eliminar una colección **conserva todos sus proyectos** como diseños independientes.
- Las rutas usan transacciones, restricciones de rol único y el mismo aislamiento por espacio de navegador que los proyectos.

### Presentación y exportación

- Modo fotografía con fondo de estudio, sólido, degradado o transparente; colores propios, exposición, tres esquemas de iluminación y sombras.
- Encuadres frontal, posterior, ambos laterales y tres cuartos, además del giro libre existente.
- La **misma escena Three.js** genera la vista interactiva, las previsualizaciones del diálogo y las fotografías descargadas. No se sustituye el render por una imagen 2D que se anuncie como 3D.
- PNG con/sin fondo transparente y JPEG de calidad 95%, hasta 2400 × 2720 por vista.
- Lámina de cuatro vistas en disposición 2 × 2: hasta 4800 × 5440 px.
- Se conserva la exportación 2D PNG de delantero, espalda o ambas juntas y la configuración JSON. Se añade SVG de la vista 2D actual, con imágenes incrustadas.
- **Importar JSON**: el archivo `.kitlab.json` exportado puede volver a abrirse desde Mis proyectos (selector de archivos o arrastrándolo al diálogo). Se acepta también un documento de diseño sin envolvente. El diseño validado se crea como proyecto nuevo; no sobrescribe el abierto.
- **Lámina de colección**: una única imagen PNG con todas las equipaciones del club agrupadas por tipo (local, visitante, tercera, portero) y por vista seleccionada. Usa el compositor vectorial del editor, con fondo transparente u oscuro, resolución estándar o alta. Es una lámina de diseño plano, no una fotografía 3D; la fotografía individual se consigue desde el modo Fotografía.
- Si WebGL no está disponible, se informa al usuario y el editor y las exportaciones 2D siguen funcionando; no se anuncia una foto 3D disponible.

## Desarrollo

1. Instala dependencias con `npm install`.
2. Configura `DATABASE_URL` en `.env`.
3. Ajusta `drizzle.config.json` si no usas el PostgreSQL local del sandbox y aplica el esquema con `npx drizzle-kit push`.
4. Inicia desarrollo con `npm run dev`.

Producción se compila con `npm run build`. La plataforma de previsualización gestiona su arranque y comprueba `/api/health`.

## Arquitectura conservada y ampliada

- `src/lib/design.ts`: tipos compatibles, estado inicial y bibliotecas existentes.
- `src/lib/studio.ts`: tipos opcionales, parámetros y utilidades de Studio 2.0.
- `src/lib/kit-svg.ts`: único compositor SVG para 2D, texturas, miniaturas, máscaras y exportación.
- `src/lib/jersey-geometry.ts`: geometría y UV extraídas del componente anterior y ampliadas.
- `src/lib/jersey-scene.ts`: único motor de escena, materiales, cámara, sombras y capturas de producto.
- `src/lib/photo-export.ts`: composición de fotos y láminas a partir de la captura real; reutiliza la descarga existente.
- `src/components/kitlab/jersey-3d.tsx`: adaptador React de la escena.
- `src/components/kitlab/editor-context.tsx`: mismo estado/historial, guardado, archivos y proyectos, ampliado con dibujo, colecciones y fotografía.
- `src/components/kitlab/kit-canvas.tsx`: mismos gestos de edición, con dibujo integrado.
- `src/components/kitlab/*-panel.tsx`: herramientas originales y nuevos paneles modulares.
- `src/app/studio.css`: estilos adicionales sin reemplazar el tema original.
- `src/db/schema.ts`: `kitlab_projects`, `kitlab_assets` y `kitlab_collections`.

API adicional: `GET/POST /api/collections`, `PATCH/DELETE /api/collections/[id]`, `POST /api/collections/[id]/kits`. El resto de rutas se conserva.

`src/lib/validate.ts` contiene una única copia de las comprobaciones de diseño y de `parseImportedKit`. Las rutas del servidor la reexportan desde `src/lib/server.ts` y el navegador la usa directamente para validar archivos importados, por lo que API e importación comparten exactamente los mismos límites.

## Persistencia y límites reales

Los diseños, archivos y colecciones se guardan en **PostgreSQL**, no únicamente en almacenamiento local. La cookie HTTP-only identifica el espacio del navegador; `localStorage` conserva solamente el identificador del proyecto activo.

No hay cuentas de usuario, colaboración multiusuario ni sincronización entre dispositivos. Borrar la cookie puede impedir recuperar el espacio anterior. No se incluyen fabricación, pedidos ni pagos. Una fotografía de producto es un render del diseño, no una foto de una camiseta fabricada.

Límites: 60 proyectos, 20 colecciones y 40 archivos por espacio; 40 elementos y 50 jugadores por diseño; hasta 256 puntos por trazo. La importación de JSON admite archivos de hasta 16 MB y el diseño debe cumplir los mismos límites de 40 elementos, 12 MB de imágenes y rangos de transformación. El original de subida admite 12 MB y se optimiza a un máximo de 1024 px. Cada imagen procesada admite aproximadamente 2 MB; el proyecto admite 12 MB de datos de imagen serializados, incluidos los mosaicos. Borrar una imagen de la biblioteca no rompe diseños ni patrones que ya la incorporan.

Validación de configuración, rangos, firmas y tamaños de archivos; consultas restringidas al espacio; comprobación de origen en mutaciones; cookie `Secure` detrás de HTTPS o con `COOKIE_SECURE=true`.

## Marcas, ejemplos y licencias

Se mantienen los cinco SVG verificados de Simple Icons 11.15.0: Nike, Adidas, Puma, New Balance y Under Armour, con URL de procedencia. Joma, Kappa, Macron y Umbro son nombres tipográficos editables, **no logotipos oficiales**. El usuario puede subir archivos con autorización.

KITLAB, Northside, los escudos de ejemplo y los patrocinadores de la biblioteca son gráficos originales ficticios y se identifican como ejemplos. No se representan como clubes, fabricantes o acuerdos comerciales reales. Los derechos de marca pertenecen a sus titulares.

Avisos: `public/asset-notices.txt`. Fuentes locales bajo SIL OFL en `public/fonts/`.

## Validación y pruebas

Con la aplicación en el puerto 3000, instala el navegador si hace falta: `npx playwright install --with-deps chromium`.

- `node scripts/functional-check.mjs`: regresión funcional original.
- `node scripts/resilience-check.mjs`: regresión original de red, guardado, teclado y responsive.
- `node scripts/import-export-check.mjs`: ida y vuelta del JSON exportado, rechazo de archivos no válidos o manipulados, lámina de colección (dimensiones, contenido, alfa y fondo) y persistencia tras recargar.
- `node scripts/studio-v2-check.mjs`: compatibilidad de diseños antiguos, dibujos, capas, degradados, patrones, materiales, colecciones, aislamiento, fotografía y exportaciones reales, persistencia y móvil.
- `node scripts/visual-check.mjs`: capturas de escritorio y móvil, WebGL y desbordamiento.
- `npm run lint`.
- `npm run typecheck`.
- `npx next typegen`.
- `npm exec tsc -- --noEmit --pretty false`.
- `npm run build`.

Las pruebas generan capturas y descargas en `.artifacts/`. Las suites anteriores se mantienen y se ejecutan contra 2.0 para detectar regresiones.
