# Watchlist+ (WatchlistPlus) - Documentacion Tecnica (v1.2.6)

*Ultima actualizacion: Diciembre 2026 (Version 1.2.6)*

## Descripcion General
Watchlist+ es una extension de navegador construida bajo el estandar Manifest V3 (compatible con Chromium 109+ y Firefox 109+) orientada a registrar, organizar y sincronizar de forma local y privada el progreso de visualizacion de series, anime, K-Drama y peliculas en sitios web de streaming estandar (sin compatibilidad ni integracion con plataformas DRM de suscripcion como Netflix, HBO/Max, Disney+ o Prime Video). Opera bajo arquitectura *local-first* con respaldo multi-nube opcional (Google Drive y Dropbox), asistente de inteligencia artificial conversacional y anti-spoilers (Google Gemini API), alertas semanales via Telegram Bot API, gestion multi-perfil y sistema bilingue 1:1 (espanol / ingles), desarrollado con cero dependencias externas en tiempo de ejecucion.

## Stack Tecnologico y Estructura Modular
* **Entornos de Ejecucion:** JavaScript vanilla (ES6+ modular, WebExtensions API, Service Worker Manifest V3, Content Scripts reactivos con `MutationObserver`). Node.js para pruebas automatizadas, verificacion de sintaxis (`node -c`) y empaquetado (`WatchlistPlus/package.ps1`).
* **Organizacion de Codigo Fuente (`WatchlistPlus/src/`, 19 modulos JS):**
  * `core/`: `config.js`, `storage.js` (persistencia transaccional y sanitizacion), `urlParser.js`, `api.js`, `i18n.js` (`1384` claves ES/EN con paridad 1:1 + `_locales/`).
  * `cloud/`: `driveSync.js` (fachada multi-nube + Google Drive REST v3) y `dropboxSync.js` (Dropbox API v2 con OAuth 2.0 PKCE).
  * `services/`: `aiService.js` (Gemini REST v1beta, AniList, TVmaze, Wikipedia) y `qrGenerator.js` (generador QR vectorial SVG nativo sin dependencias).
  * `ui/`: `library.js`, `popup.js`, `seriesEditor.js`, `pages.js`, `settings.js`, `schedule.js`, `export.js`, `ui.js`.
  * `content/`: `content.js` (deteccion universal `<all_urls>` y monitoreo SPA/video).
* **Base de Datos / Persistencia:**
  * *Local-First:* `chrome.storage.local` indexado por perfil activo, bus reactivo `chrome.storage.onChanged` y cache inmutable de resumenes por capitulo.
  * *Multi-Nube Opcional:* Google Drive REST API v3 (scope restringido `drive.appdata`) y Dropbox API v2 (`App Folder` + `token_access_type=offline`). Ambas nubes almacenan archivos modulares por perfil (`profile_${id}.json`) coordinados por `profiles_index.json` con algoritmo *Smart Merge* (`mergeChapterProgress`) y *Cloud Sync* bidireccional.
  * *Backend Complementario:* Arquitectura serverless hibrida con Cloudflare Workers + D1 SQLite (`backend/cloudflare/worker.js`, `schema.sql`) para dispositivos vinculados, alertas Telegram y salas CoWatch, integrada con Google Apps Script + Google Sheets (`backend/AppsScript_ProValidator.js`) para licencias PRO (`LockService`) y reportes de URLs rotas (`reportBrokenUrl`).
* **Motores de IA, Metadatos y Recursos Graficos:**
  * *Google Gemini API REST v1beta:* Modelos Gemini (`gemini-3.8-flash`, `gemini-2.5-flash`, etc.) con respaldo por proveedor, compresion minificada del catalogo (~90% ahorro de tokens), cooldown de 3s y cache inmutable por capitulo.
  * *Metadatos y Caratulas:* AniList GraphQL API (anime), TVmaze REST API (series, K-Drama y Live-Action, con coincidencia flexible de raices linguisticas) y Wikipedia REST API (posters con filtro audiovisual estricto anti-biografias y anti-ruido).
  * *Mascota Asistente Kuro-Byte:* 8 estados animados en WebP animado 2x Retina (`330x385`, `q=90`) con cambio estacional automatico segun fecha local (normal, `bruja` del 15 de octubre al 2 de noviembre, y `santa` del 1 de diciembre al 1 de enero).

## Flujo de Datos y Arquitectura
1. **Consentimiento Afirmativo y Entrada de Datos (`content.js`):**
   Antes de leer pestanas o URLs, `content.js` verifica el estado `privacy_consent_accepted` emitido por el *Consent Gate* del tutorial de bienvenida o del popup. Tras la aceptacion expresa, intercepta `history.pushState`, `history.replaceState`, `popstate`, `hashchange` y mutaciones DOM sobre `document.documentElement` para detectar navegacion en SPAs (el registro del minuto visto se realiza de forma manual desde el popup o la biblioteca).
2. **Inferencia de Rutas y Reglas de Progresion (`background.js`, `urlParser.js`, `storage.js`):**
   El Service Worker procesa `notifyUrlChange` y `checkCurrentTab` usando reglas regex locales y reglas remotas de `rules.json`. Al avanzar al capitulo canon N, `storage.js` normaliza la serie (`sanitizeSeries`), conserva capitulos marcados como relleno (`relleno` / `relleno_rangos`), marca los capitulos canon previos no vistos como `"visto"` y actualiza `watch_history`. La funcion `isIndexPageMatchingSerie` evita falsos positivos de pagina indice en slugs cortos (ej. `/serie/.../x/temporada/1/episodio/1`).
3. **Gestion Rapida y Experiencia en Biblioteca (`library.js`, `seriesEditor.js`, `popup.js`):**
   * *Categorias Soportadas:* `Anime`, `Serie`, `K-Drama`, `Serie Animada`, `Pelicula`, `Pelicula Animada`, `Pelicula Anime` y `Otro`, con soporte ortogonal de demografia japonesa (`demografia`), multiples generos (`generos`) y notas personales (`notas`).
   * *Controles de 1 Clic en Detalle:* La barra del modal de detalle incluye selector rapido de estado (`#detail-quick-status`, adaptando `Terminada`/`Vista` en peliculas) y selector rapido de puntuacion (`#detail-quick-rating`) con sincronizacion bidireccional entre la nota general y el input de puntuacion en peliculas.
   * *Salto Automatico de Relleno:* Tanto "Continuar viendo" como el popup saltan automaticamente capitulos de relleno hacia el proximo episodio canon e informan el salto al usuario.
4. **Sincronizacion Multi-Nube y Reactiva (`driveSync.js`, `dropboxSync.js`):**
   Permite conectar Google Drive, Dropbox o ambos de manera independiente (el proveedor primario conectado autentica el dispositivo en backend). Los cambios locales emiten eventos `SERIES_UPDATED` y `chrome.storage.onChanged` para refrescar interfaz y scroll sin recargar pestanas.

## Consideraciones de Seguridad y Buenas Practicas
* **Privacidad Local-First y Consent Gate:**
  La biblioteca, historial, notas, perfiles y API Key opcional de Gemini residen exclusivamente en `chrome.storage.local`. Ningun script de seguimiento inicia actividad antes de la aceptacion explicita en el Consent Gate (`PRIVACY_POLICY.md` v1.2.6).
* **Principio de Minimo Privilegio (Manifest V3) y Anti-Pirateria:**
  Cero dependencias de terceros, cero `eval()` o `new Function()`, y cero codigo remoto ejecutable. `background.js` valida los IDs oficiales de tienda mediante `OFFICIAL_IDS` (Chrome Web Store, Edge Add-ons y Opera Add-ons).
* **Proteccion Anti-CSRF y Alcance Restringido en OAuth:**
  * *Google Drive:* Scope restringido `https://www.googleapis.com/auth/drive.appdata` y `userinfo.email`, con generacion y validacion estricta de parametro criptografico `state` (`crypto.getRandomValues`) en `_authenticateGoogleInteractive()` y `refreshToken()`.
  * *Dropbox:* Flujo OAuth 2.0 con PKCE (`S256`) y validacion de `state` anti-CSRF limitado exclusivamente a su `App Folder`.
* **Control de Concurrencia y Aislamiento por Perfil:**
  Candado asincrono (`isLoadSeriesRunning`, `hasPendingLoadSeries`, `activeLoadSeriesPromise`) para serializar lecturas/renderizados ante rafagas de `chrome.storage.onChanged`, `LockService` en Google Apps Script y claves aisladas por `profile_${id}` en nube y local.

## Desafios Tecnicos y Resoluciones (Troubleshooting)
* **Condiciones de Carrera y Duplicacion de Tarjetas:**
  Resuelto mediante semaforo de ejecucion unica en `loadSeries()` y retencion de promesa compartida (`activeLoadSeriesPromise`), preservando pestana activa y posicion de scroll tras acciones optimistas.
* **Falsos Positivos de Pagina Indice en Slugs Cortos:**
  Resuelto con `isIndexPageMatchingSerie()`, que exige `parsed.isIndex || !parsed.molde`, coincidencia de hostname normalizado y comparacion exacta por segmento decodificado (`decodeURIComponent(pathname)`) en lugar de subcadenas arbitrarias.
* **Falsos Positivos en Auto-Caratulas por Wikipedia o Diferencias de Genero:**
  Resuelto en `aiService.js` aplicando coincidencia por raiz en TVMaze (`doctora` -> `doctor`), incluyendo `'K-Drama'` en `isLiveAction` y filtrando resultados de Wikipedia mediante `isAudiovisualWikiSummary()` para descartar biografias de actores y articulos no audiovisuales.
* **Peso del Paquete con Variantes Estacionales de Kuro-Byte:**
  Resuelto migrando los 24 GIFs originales (`27.76 MB`) a WebP animado 2x Retina (`330x385`, `q=90`, `17.06 MB`), logrando un paquete universal final de `18.3 MB` validado para Chrome Web Store.
