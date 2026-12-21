<img src="android/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="110" alt="Ícono de SILFY">

# SILFY · App turística de San Ignacio

**SILFY** es la primera aplicación móvil gratuita y sin anuncios dedicada al turismo seguro y sostenible en la provincia de **San Ignacio (Cajamarca, Perú)**. La crearon estudiantes de la zona para dar a conocer su provincia: reúne mapas interactivos, hoteles, restaurantes, platos típicos y lugares turísticos, y tiene un museo en realidad aumentada.

> 📅 **Hecha entre abril y agosto de 2025**, programada a mano. Era una época en que la IA recién empezaba a ser una herramienta útil (2023-2025) y el *vibe coding* todavía no era una forma común de programar. Todo el código lo escribí yo mientras aprendía Flutter.

El proyecto **ganó concursos y una beca**, y salió en medios locales y nacionales (ver [Prensa](#prensa)).

<a href="https://play.google.com/store/apps/details?id=video.mondragon.app_san_ignacio"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/es_badge_web_generic.png" alt="Disponible en Google Play" height="80"></a>

## Funciones

- **Explorar:** lugares turísticos, hoteles, restaurantes y platos típicos, con fotos, carruseles y detalle de cada lugar.
- **Mapa interactivo** con Google Maps para ubicar cada sitio.
- **Museo 3D / realidad aumentada:** piezas del museo en modelos 3D (`model_viewer_plus`).
- **Guía turística:** recomendaciones para recorrer la provincia, con lectura en voz alta (`flutter_tts`) y videos de YouTube.
- **Favoritos** guardados en el teléfono (SQLite).
- **Cuenta:** inicio de sesión con Google (Firebase Auth) y datos en Cloud Firestore.
- Gratuita y **sin anuncios**.

## Capturas

| Bienvenida | Explorar | Museo | Mapa |
|---|---|---|---|
| <img src="docs/capturas/silfy-1.png" width="240" alt="Bienvenida"> | <img src="docs/capturas/silfy-2.png" width="240" alt="Explorar"> | <img src="docs/capturas/silfy-3.png" width="240" alt="Museo"> | <img src="docs/capturas/silfy-4.png" width="240" alt="Mapa"> |

## Tecnologías

- **Flutter** y **Dart** (SDK `^3.5.2`), Android.
- **Estado:** flutter_bloc y equatable.
- **Backend:** Firebase (firebase_core, firebase_auth, cloud_firestore) y google_sign_in.
- **Mapas y 3D:** google_maps_flutter y model_viewer_plus.
- **Datos locales:** sqflite, path_provider y shared_preferences.
- **Interfaz:** card_swiper, carousel_slider, smooth_page_indicator, flutter_staggered_grid_view, cached_network_image, flutter_svg y font_awesome_flutter.
- **Multimedia:** flutter_tts, youtube_player_flutter y url_launcher.
- **Arquitectura:** Clean Architecture (`Data`, `Domain`, `Presentation`) con principios SOLID.

## Requisitos

- Flutter 3.24 o superior.
- Android Studio y un dispositivo o emulador con Android 7.1 (API 25) o superior.
- Un proyecto de Firebase con Authentication (Google) y Cloud Firestore.
- Una clave de Google Maps SDK for Android.

## Instalación y ejecución

```powershell
git clone https://github.com/FabricioRCP/SILFY---APP-SAN-IGNACIO.git
cd SILFY---APP-SAN-IGNACIO
flutter pub get
```

### Claves y configuración (no se suben al repositorio)

1. **Firebase:** genera la configuración con tu propio proyecto.
   ```powershell
   dart pub global activate flutterfire_cli
   flutterfire configure
   ```
   Este comando crea `lib/firebase_options.dart` y `android/app/google-services.json`. Los dos están en `.gitignore`.
2. **Google Maps:** agrega tu clave a `android/local.properties`, que también está ignorado:
   ```
   MAPS_API_KEY=tu_clave
   ```
   `android/app/build.gradle` la lee y la pone en el `AndroidManifest.xml` al compilar.
3. **Firma de release** (opcional): crea `android/key.properties` con `storeFile`, `storePassword`, `keyAlias` y `keyPassword`. Sin ese archivo, la app se compila igual, pero sin la firma de release.

Para ejecutarla:

```powershell
flutter run
```

## Pruebas

El proyecto no tiene pruebas automatizadas. Para revisar el código:

```powershell
flutter analyze
```

## Estructura

| Carpeta | Contenido |
|---|---|
| `lib/1.CONFIG` | Constantes, errores, servicios (login con Firebase), utilidades y tema |
| `lib/2.FEATURES/SIL` | Datos, dominio y vistas: explorar, museo, mapa, favoritos, cuenta, guía, bienvenida |
| `lib/0.ARCHIVOS_BORRADOR` | Pruebas y borradores que la app no usa |
| `assets` | Fuentes, íconos e imágenes |
| `docs/notas-de-desarrollo.md` | Notas originales del desarrollo (abril de 2025) |

## Publicar

```powershell
flutter build appbundle --release
```

El `.aab` queda en `build/app/outputs/bundle/release/`. Se sube a Google Play Console.

## Prensa

- [RPP Noticias: entrevista en vivo](https://www.youtube.com/watch?v=PZFJFI0p9g4)
- [La Noticia (nacional): "Joven talento crea aplicación turística en San Ignacio y gana concursos y beca"](https://lanoticia.com.pe/joven-talento-crea-aplicacion-turistica-en-san-ignacio-y-gana-concursos-y-beca/)
- [AHORA Jaén (medio digital e impreso)](https://www.facebook.com/share/p/1ARdbDQFLR/)
- [San Ignacio Emprende: documental](https://www.youtube.com/watch?v=3bCwfX6YLVs)
- [San Ignacio TV: entrevista en vivo](https://www.youtube.com/watch?v=JPUG2yt-jpA&t=173s)
- [Ahora Noticias Jaén-San Ignacio](https://www.youtube.com/watch?v=-4goD-GojKA)
- [Poder Público Noticias Perú](https://www.facebook.com/share/p/16ZKn64rRa/)
- [Cajamarca Noticias](https://www.facebook.com/share/p/1WsXMY5L4b/)
- [Otra Prensa Noticias](https://www.facebook.com/share/p/1GWzMUwqhH/)
- Radio La Miel

## Redes del proyecto

- Facebook: [SILFY](https://www.facebook.com/profile.php?id=61575632282424)
- YouTube: [@silfy_project](https://www.youtube.com/@silfy_project)
- TikTok: [@silfy_project](https://www.tiktok.com/@silfy_project)
- Blog: [silfyproject.blogspot.com](https://silfyproject.blogspot.com/2025/05/sil-fy.html)

## Autor

**Fabricio Ricapa** · [GitHub @FabricioRCP](https://github.com/FabricioRCP), con el equipo de SILFY.
