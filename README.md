# Cero — Android Compose + Clean Architecture

App Android modular en **Kotlin** y **Jetpack Compose**: catálogo de películas con **TMDB**, persistencia **Room**, inyección **Hilt** y módulo nativo **NDK** de ejemplo. Incluye una UI interactiva de pedidos de cafetería con animaciones custom.

## Características

### Rama `aplicacionPeliculas` (default)

- Listado de películas populares vía **The Movie Database (TMDB)**.
- **MVVM** + estados UI tipados (`MovieUiState`).
- **Retrofit** + interceptor de API key (Bearer desde `local.properties`).
- **Room** para persistencia local (`UserEntity`, `AppDatabase`).
- Imágenes con **Coil Compose**.
- Módulo `:security` con código nativo C++ (ejemplo JNI, sin secretos embebidos).

### Feature `coffe` (cafetería)

- UI interactiva para armar pedidos de café.
- Animaciones custom: morphing, loaders espaciales, fondo geométrico.
- Estado con `DragState` y `OrderState` (datos mock locales).

## Stack

| Área | Tecnología |
|------|------------|
| UI | Jetpack Compose, Material 3 |
| Arquitectura | Clean Architecture, MVVM, Repository |
| DI | Hilt (kapt) |
| Red | Retrofit + Gson |
| Local | Room |
| Nativo | CMake, NDK (módulo `security`) |
| Imágenes | Coil |

## Estructura del proyecto

```
cero-peliculas-compose/
├── app/                    # Módulo principal (Compose)
│   └── feature/
│       ├── movies/         # TMDB — películas populares
│       └── coffe/          # Pedidos de café + animaciones
└── security/               # Biblioteca JNI (módulo nativo de ejemplo)
    └── src/main/cpp/
        └── security.cpp
```

## Decisiones técnicas

- **Modularización acotada.** El proyecto se divide en `:app` y `:security`; dentro de `:app` la separación es por capas y feature (`data`, `domain`, `feature/movies`, `feature/coffe`) en lugar de un módulo Gradle por feature. Para el tamaño actual del proyecto eso mantiene tiempos de build y configuración simples, y deja la frontera nativa —la que sí tiene requisitos de compilación distintos— como módulo independiente.
- **DTOs que no llegan a la UI.** `MovieRepositoryImpl` mapea la respuesta de TMDB a modelos de dominio (`Movie`) y la presentación consume un caso de uso (`GetPopularMoviesUseCase`) cuyo resultado el ViewModel expone como `StateFlow<MovieUiState>` con estados tipados (`Loading`, `Success`, `Empty`, `Error`). La pantalla no conoce Retrofit ni el formato de la API.
- **Conectividad comprobada antes de pedir datos.** Un `NetworkMonitor` basado en `ConnectivityManager` permite al ViewModel distinguir «sin conexión» de un error de red genérico y mostrar el estado adecuado sin lanzar la petición.
- **La API key vive fuera del repo.** El token de TMDB se lee de `local.properties`, Gradle lo inyecta en `BuildConfig` y un interceptor OkHttp (`ApiKeyInterceptor`) añade el header `Authorization: Bearer` en un solo punto, en lugar de repetirlo en cada llamada de la API. Si la clave no está configurada, el interceptor falla con un mensaje claro.
- **Room con alcance deliberadamente pequeño.** La base local solo persiste `UserEntity`; el catálogo de películas no se cachea en Room y cada carga va a la API de TMDB. Es el estado actual del proyecto: la persistencia local está preparada (Hilt + Room) pero todavía no se usa como caché offline del catálogo.
- **NDK como ejemplo aislado, no como caja fuerte.** El módulo `:security` compila código C++ con CMake y lo expone vía JNI (`NativeLib.stringFromJNI()`). Su propósito es demostrar la integración nativa; no guarda secretos ni la API key, porque una clave embebida en un `.so` sigue siendo extraíble.
- **Imágenes con Coil.** Los pósters se cargan con `AsyncImage` de Coil Compose a partir de la URL que se construye desde `poster_path`, delegando caché y decodificación a la librería en lugar de gestionar bitmaps a mano.

## Ramas

| Rama | Descripción |
|------|-------------|
| `aplicacionPeliculas` | App de películas TMDB (default) |
| `main` | Línea base |

## Requisitos

- Android Studio Ladybug o superior
- JDK 17
- Android SDK 34
- NDK (para compilar `:security`)
- minSdk 24

## Configuración

### 1. Clonar y abrir

```bash
git clone https://github.com/FernandoRP-nan/cero-peliculas-compose.git
cd cero-peliculas-compose
git checkout aplicacionPeliculas
```

Abre el proyecto en Android Studio y deja que Gradle sincronice.

### 2. API key de TMDB

Las claves **no van en el código ni en Git**. Configúralas en `local.properties`:

```bash
cp local.properties.example local.properties
```

Edita `local.properties`:

```properties
sdk.dir=/ruta/a/Android/Sdk
TMDB_API_KEY=tu_token_v4_de_lectura
```

Obtén el token en [TMDB → API Settings](https://www.themoviedb.org/settings/api).

Gradle inyecta la clave en `BuildConfig` en tiempo de compilación. Si falta, la app falla al iniciar la red con un mensaje claro.

### 3. Cambiar pantalla activa

En `MainActivity.kt` puedes alternar entre:

```kotlin
setContent {
    MovieScreen()           // Películas TMDB
    // CoffeeOrderScreen()  // UI de cafetería
}
```

## Ejecución

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## Seguridad

- `local.properties` está en `.gitignore` — nunca commitees tokens.
- El módulo `:security` expone solo un string de ejemplo vía JNI; **no almacena API keys**.
- Si un token llegó a quedar expuesto en el historial de Git, revócalo en TMDB y genera uno nuevo.

## Tests

```bash
./gradlew test
./gradlew :security:connectedAndroidTest   # requiere dispositivo/emulador
```

## Colaboradores

- [Fernando Rodríguez Prianti](https://github.com/FernandoRP-nan)
- [Marco Antonio](https://github.com/Marco-Antonio-AH)

## Licencia

Uso educativo y como base de referencia. Consultar a los autores antes de uso comercial.
