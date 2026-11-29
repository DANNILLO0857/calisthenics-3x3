# CALISTHENICS 3×3 — Foundation
## Publicación
1. Crea un repositorio público `calisthenics-3x3` en GitHub.
2. Descomprime el ZIP y sube todos los archivos a la raíz del repositorio.
3. Settings → Pages → Deploy from a branch → main → / (root) → Save.
4. Abre la URL que GitHub Pages muestra. En Safari: Compartir → Añadir a pantalla de inicio.
## Uso
Los datos se guardan en el dispositivo. Exporta copias JSON desde Laboratory. Las semanas se calculan por fecha local; el historial no se borra. Los domingos de descanso no rompen la racha. Los vídeos son enlaces de búsqueda, no vídeos individuales verificados. La movilidad es provisional hasta consultar I Can Run. El modo offline requiere una primera carga online correcta. No incluye notificaciones push; usa recordatorios de iOS. Para actualizar la caché cambia su versión en sw.js.

## V2
Nutrition sustituye Progress en el menú. El historial de fuerza sigue en Laboratory. Los objetivos nutricionales son opcionales y manuales. Para actualizar, exporta una copia y reemplaza los archivos en el mismo repositorio.

## V2.1 Signature Edition
Nuevo icono, firma by Daniel D. y referencia a la fábula. Conserva los datos existentes. Si iOS mantiene el icono anterior, exporta primero una copia de seguridad antes de retirar y volver a añadir la app.

## V3: IA real (configuración necesaria)
1. Exporta tus registros antes de actualizar. Sube los archivos de la app al repositorio habitual; worker.js es para Cloudflare, no necesita subirse a GitHub.
2. En https://aistudio.google.com/apikey crea una clave de un proyecto sin facturación, si la modalidad gratuita está disponible. Elige un modelo Gemini multimodal con cuota gratuita vigente; copia su ID exacto (sin models/).
3. En https://dash.cloudflare.com crea un Worker en el plan gratuito, pega worker.js en su editor y despliega. En Settings > Variables and Secrets configura GEMINI_KEY (secret), ACCESS_CODE (secret, contraseña larga aleatoria), GEMINI_MODEL (texto). Nunca publiques esos secretos en GitHub. No habilites facturación si quieres evitar cargos.
4. En Nutrition > Configurar conexión IA pega la URL HTTPS del Worker y el código. El código se conserva durante la sesión; vuelve a introducirlo si se cierra. Las fotos y preguntas se transmiten a Gemini; revisa sus condiciones de privacidad. Los registros confirmados permanecen locales.
5. Prueba el chat y una foto. Si se agota la cuota, espera o registra manualmente. La IA requiere internet. Las estimaciones son aproximadas y editables. No se ha probado con una clave real.

## V3.1
Firma filosófica: 井底之蛙. Sin cambios en los registros.

## V4.0
Perfil adulto, balance energético, peso y promedio de días registrados. Conserva la clave local de datos. No requiere cambios al Worker. Subir todos los archivos web, incluido balance.js. IA requiere código de acceso y prueba real.

## V4.1
Recordar acceso opcional en el dispositivo y botón Olvidar acceso. El código del Worker se guarda localmente sin cifrar si se activa la opción; no usar en dispositivos compartidos. No se guardan las claves de proveedores en la app. Actualizar ai.js, index.html y sw.js. No requiere cambios en Cloudflare.

V5.0: subir todos los archivos a la raíz del mismo repositorio. Exportar copia JSON antes de actualizar. Running reemplaza Laboratory en navegación; notas y copias siguen accesibles. GPS requiere HTTPS, permisos y pantalla abierta; caminadora usa velocidad manual. Tarjeta PNG con trazado sin mapa base. No hay notificaciones push, frecuencia cardíaca, parciales por km, plan de running ni fotografías nuevas en esta entrega. Kilometraje supone un único par. No se ha probado en iPhone. No cambiar Worker.

## V5.1 Design Edition
Upload all files including the `images/` directory, preserving its structure. Original supplied photos are copied without AI modification. CSS overlays provide the three quotes. To replace a photo, retain its filename or update the CSS and service worker asset list. GitHub Pages is public: only publish photos you have permission to share. Existing localStorage key and AI scripts are unchanged. No new backend or push notifications. GPS background limitations remain. 

V5.2: diseño compacto, iconos SVG, pestañas Workout, corrección de agua, ilustraciones SVG provisionales de Buda y caminadora. Conserva datos y conexión IA.

## V5.3 Personal Edition
Portadas de Consistency y Nutrition nuevas; almacenamiento sin cambios. Las fotografías nuevas se cargan desde URLs externas (no se pudieron descargar en el entorno de compilación). Sin conexión o si el servidor impide la carga, Nutrition conserva el SVG local y Consistency conserva fondo oscuro y texto. Para uso offline completo sustituir por archivos locales con permiso de uso. Fuentes: https://www.unternehmercoach.com/blog/balance-ist-die-grundlage-fuer-erfolg/ y https://www.starsinsider.com/lifestyle/546608/mudras-the-meaning-behind-the-buddhist-hand-gestures . Frases originales de la aplicación, no citas atribuidas.

## V5.5.1.22 — development build
- Nutrition camera/gallery controls, local WebP copies of three original portraits, names on all covers, Mind Beta from Home.
- Mind uses device speech synthesis, three original guided scripts, silent timer, daily goal and independent streak/calendar. No pre-recorded voice or ambient audio yet. Keep screen active; background playback not validated.
- Existing database key retained; export before installing. No production or Worker changes.
- Buddha and Shi Heng Yi remain remote; treadmill remains illustration. Local photo acquisition pending. Browser/iPhone tests pending.

## V5.5.1.23 — Development build
- Mind: modal with introduction, countdown, pause/resume, cancel and local optional synthetic pink-noise ambience with volume. Previous device narration removed; timed written cues remain. Completed sessions retain existing database format.
- Jay Shetty is named as Mind inspiration; user-selected quotation attribution unverified. Photo pending; gradient placeholder. Treadmill illustration hidden pending approved real photograph.
- Workout technique links restyled; existing YouTube search destinations unchanged.
- Closed accordions for eight-week history, energy target and weight tracking.
- Cache version updated; local ambience included. No production deployment or storage migration.
- Natural recorded voice and both approved photographs not included: external asset access unavailable. Browser/iPhone testing pending. JavaScript syntax and archive integrity checked.

## V5.5.1.24 — partial QA refinement
Rest timer presets, start/pause/reset; running totals and indoor card styling; local synthesized bowl-like tones replacing pink noise; cache-first for precached assets. No real recordings, natural narration or new photographs available: external downloads failed DNS. Existing remote photo references remain. No claim of measured speed improvement. Production unchanged. Browser/iPhone functional testing pending.

## V5.5.1.25 — Mind Atmosphere
Six selectable atmospheres (five local synthesized MP3s and silence), original bowls preserved, saved sound and volume preferences, three local vector landscape illustrations. Jay Shetty photo and real photography unavailable (network DNS failure); no new portrait or verified quote. Guided voice and previous functional bugs remain pending. No changes to other section layouts. Browser/iPhone and offline playback tests pending.

## V5.5.1.28
Partial stability build: modal cleanup, responsive containment, navigation scroll reset, PNG share/download fallback. Existing names verified in markup. Photos and natural voice remain pending (network DNS unavailable). GPS unchanged.

### V5.5.1.28 — Running & Mind Experience
- Optional online Leaflet 1.9.4 / OpenStreetMap map for recorded GPS routes; user must explicitly load it. CDN and tile availability require network. No offline tile caching or API key. Attribution retained. Public tile service has usage limits/policy, not guaranteed for production scale.
- New 1080×1350 PNG card with proportion-preserving route trace, not map tiles. Existing share/download mechanism retained.
- Running viewport safeguards and scroll reset on start/summary. No GPS algorithm changes.
- Mind audio and images unchanged: natural voice and original photos remain pending. External downloads unavailable in build environment. Browser/iPhone and online map tests pending.

## V5.5.1.28
Native canvas map removes external Leaflet dependency. Live GPS map and automatic summary map request OSM tiles; successful complete tile load is included in PNG. Offline or failed requests show explicit route-only fallback. No new photography or narration: external downloads unavailable. Existing illustrations and audio unchanged. Map requests disclose approximate route area to tile provider. Live map uses online tiles only, no offline tile downloads.

## V5.5.1.29 — Photo wiring
Optional local WebP files: images/jay-shetty.webp, images/mind-present.webp, images/mind-stress.webp, images/mind-night.webp. Actual photos not supplied; existing fallbacks remain. Optional cache entries cannot block installation. After adding photos, bump service worker cache version to refresh offline assets. No Running changes except version references.
