# 🦁 Leópolis

> La ciudad donde **Leo** aprende a leer y escribir

Aplicación educativa multiplataforma (Windows, Android, iPad) construida con **Flutter** para que niños de 6 años aprendan el abecedario, las palabras y la escritura de forma divertida e interactiva.

---

## 🏗️ Arquitectura del proyecto

```
leopolis/
├── lib/
│   ├── main.dart                    # Punto de entrada
│   ├── app.dart                     # Widget raíz + router
│   ├── core/
│   │   ├── constants/               # Constantes globales
│   │   ├── router/                  # go_router + Riverpod
│   │   └── theme/                   # Colores, fuentes, estilos
│   ├── features/
│   │   ├── home/                    # Pantalla principal
│   │   ├── letters/                 # 🔤 Módulo: Las Letras
│   │   ├── words/                   # 📝 Módulo: Las Palabras
│   │   ├── games/                   # 🎮 Módulo: Juegos
│   │   └── rewards/                 # ⭐ Módulo: Mis Premios
│   └── shared/
│       ├── widgets/                 # Componentes reutilizables
│       └── models/                  # Modelos de datos
├── test/                            # Tests de widgets y unidad
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                   # CI: analyze + test + build
│   │   ├── ai-review.yml            # Revisión automática de PRs con Claude
│   │   └── ai-issue-agent.yml       # Agente de análisis de issues
│   └── ISSUE_TEMPLATE/              # Templates para bugs y features
├── docker/
│   ├── Dockerfile                   # Multi-stage: CI y build APK
│   └── docker-compose.yml           # Servicios de desarrollo
└── docs/
    └── FLUTTER_INSTALL.md           # Guía de instalación paso a paso
```

---

## 🚀 Setup rápido

### Prerequisitos
- Flutter SDK 3.22+
- VSCode con extensión Flutter
- Android Studio (para builds Android)

Consulta la **[Guía de instalación completa](docs/FLUTTER_INSTALL.md)**.

### Comandos principales

```bash
# Instalar dependencias
flutter pub get

# Generar código (Riverpod, Router)
dart run build_runner build --delete-conflicting-outputs

# Ejecutar en Windows (desarrollo)
flutter run -d windows

# Tests
flutter test

# Análisis estático
flutter analyze
```

---

## 🤖 Agentes de IA integrados

Este proyecto incluye tres agentes de IA que funcionan automáticamente:

| Agente | Cuándo actúa | Qué hace |
|--------|-------------|----------|
| **AI Code Review** | Al abrir un Pull Request | Analiza el diff, detecta bugs, sugiere mejoras |
| **Issue Analyzer** | Al crear un issue | Clasifica, prioriza y sugiere solución con código |
| **CI Pipeline** | En cada push/PR | Analiza, testea y compila para Android y Windows |

Para activarlos necesitas añadir en GitHub → Settings → Secrets:
- `ANTHROPIC_API_KEY` — tu API key de Anthropic

---

## 🧩 Módulos de la app

| Módulo | Estado | Descripción |
|--------|--------|-------------|
| 🔤 Las Letras | ✅ Base lista | Escuchar y reconocer cada letra del abecedario |
| 📝 Las Palabras | 🚧 Próximamente | Relacionar imagen con palabra |
| 🎮 Juegos | 🚧 Próximamente | Minijuegos de completar palabras y ordenar letras |
| ⭐ Mis Premios | 🚧 Próximamente | Logros y estrellas ganadas |

---

## 🎨 Stack tecnológico

- **Framework**: Flutter 3.22 + Dart 3.3
- **Estado**: Riverpod 2.x
- **Navegación**: go_router
- **Voz**: flutter_tts (pronunciación en español)
- **Animaciones**: Lottie
- **Fuentes**: Google Fonts (Fredoka — perfecta para niños)
- **CI/CD**: GitHub Actions
- **Agentes IA**: Claude (Anthropic API)
- **Contenedores**: Docker (entorno CI + futuro backend)

---

## 🗺️ Roadmap

- [ ] v1.0 — Las Letras completo (ver, escuchar, trazar con el dedo)
- [ ] v1.1 — Las Palabras (imagen + palabra + sílabas)
- [ ] v1.2 — Juegos (completar palabras, sopa de letras sencilla)
- [ ] v1.3 — Sistema de premios y progreso persistente
- [ ] v2.0 — Backend API + perfil de Leo en la nube
- [ ] v2.1 — Modo multijugador (Leo + papá/mamá)

---

## 👨‍💻 Contribuir

1. Crea un fork del repo
2. Crea una rama: `git checkout -b feature/mi-mejora`
3. Haz tus cambios y tests: `flutter test`
4. Abre un Pull Request — el agente de IA lo revisará automáticamente

---

*Hecho con ❤️ por papá, para Leo 🦁*

---

## Arquitectura y tecnologías

### Lenguajes

Dart ~92 % · C++ ~4 % · CMake ~2 % · Dockerfile ~0,7 % · HTML ~0,3 % · C ~0,2 % · Kotlin <0,1 % (según GitHub; C++,
CMake, C y Kotlin son el código de los *runners* de Windows y Android que genera Flutter).

### Stack

Versiones resueltas en `pubspec.lock`:

| Capa | Tecnología |
|---|---|
| Framework | Flutter + Dart (el lock exige Dart ≥ 3.11 y Flutter ≥ 3.38.4) |
| Plataformas en el repo | Android, Windows y Web |
| Estado | flutter_riverpod 2.6.1 + riverpod_annotation / riverpod_generator (código generado con build_runner) |
| Navegación | go_router 14.8.1 (router generado con `@riverpod`) |
| Persistencia local | Isar 3.1.0+1 (colecciones de progreso de letras y palabras, premios, sesiones y ajustes) + path_provider 2.1.5 |
| Nube | Firebase: firebase_core 3.15.2 · firebase_auth 5.7.0 + google_sign_in 6.3.0 (acceso de los padres) · cloud_firestore 5.6.12 (copia del progreso) |
| Conectividad | connectivity_plus 6.1.5 (dispara la sincronización al recuperar la red) |
| Voz | flutter_tts 4.2.5 (pronunciación en español) |
| UI | Material 3 · google_fonts 6.3.3 y fuente Fredoka empaquetada · `CustomPainter` para el trazado de letras |
| Declaradas, sin uso aún en `lib/` | audioplayers 6.6.0 · lottie 3.3.3 · flutter_svg 2.3.0 |
| Contenedor | `docker/Dockerfile` multi-stage (Debian + Flutter) con etapas de CI y de APK · `docker/docker-compose.yml` |

### Arquitectura

```mermaid
flowchart TD
    UI[features/*/presentation<br/>pantallas y juegos] -- ref.watch / ref.read --> P[Providers Riverpod<br/>features/*/data]
    P --> REPO[Repositorios y datos estáticos<br/>letras, palabras, cuentos]
    P --> ISAR[(Isar<br/>core/database)]
    UI --> TTS[AudioService<br/>flutter_tts]
    ISAR <--> SYNC[SyncService<br/>core/sync]
    SYNC -- solo con padre autenticado --> FS[(Cloud Firestore<br/>users/uid/...)]
    AUTH[AuthRepository<br/>Firebase Auth + Google] --> SYNC
```

Arquitectura por *features* con dos capas en cada una: `presentation/` (pantallas y juegos) y `data/` (datos del
contenido, repositorios y providers de Riverpod). `core/` reúne lo transversal: router, tema, constantes, audio,
base de datos y sincronización. La app es *offline-first*: `main.dart` inicializa Firebase, abre Isar y arranca el
registro de sesiones y el escucha de conectividad. El progreso se guarda siempre en Isar y, si un padre ha iniciado
sesión, `SyncService` lo fusiona con Firestore en `users/{uid}/…` al recuperar la conexión; las reglas de
`firestore.rules` limitan cada documento a su propio usuario.

### Estructura del repositorio

```
lib/
  core/            # Router, tema, constantes, audio (TTS), Isar, Firebase y sincronización
  features/
    onboarding/    # Bienvenida
    home/          # Pantalla principal
    letters/       # Abecedario: detalle, trazado y rachas
    words/         # Palabras, sílabas, rimas, primera letra y dictado
    stories/       # Cuentos de una frase y lector
    games/         # Letras que caen, memoria, letra que falta y ordenar letras
    rewards/       # Estrellas y premios
    settings/      # Ajustes persistidos en Isar
    auth/          # Acceso y panel de los padres
  shared/widgets/  # Mascota, botones, celebraciones y lienzo de trazado
test/              # Tests de unidad y de widgets (espejo de lib/)
assets/            # Fuente Fredoka (pubspec declara además images/, audio/ y animations/)
android/ windows/ web/   # Proyectos de plataforma de Flutter
docker/            # Imagen de CI y de build del APK
docs/              # Guía de instalación de Flutter
```

### Calidad

- **Tests**: `flutter_test` con tests de unidad y de widgets para el núcleo y cada feature (`flutter test --coverage`).
- **Lint**: `flutter_lints` 4 (`analysis_options.yaml`); en CI, `dart format --set-exit-if-changed` y
  `flutter analyze --fatal-infos`.
- **CI (GitHub Actions)**: `ci.yml` en `main` y `develop` (formato + análisis, tests con subida a Codecov, APK debug
  en Ubuntu y build de Windows); `ai-review.yml` e `ai-issue-agent.yml` (Claude en PR e issues);
  `issue-lifecycle.yml` y `telegram-notify.yml` para el seguimiento de issues y avisos al cerrar PR.
