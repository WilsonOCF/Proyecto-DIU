# Contexto del proyecto Lueur (Proyecto-DIU)

Documento para continuar el trabajo en **otra PC** o con **otra IA**.  
Última actualización: 15 diciembre 2026 · Autor de trabajo local: Pieers (WilsonOCF en GitHub).

---

## 1. Qué es este proyecto

**Lueur** es una app móvil Flutter de journaling / bienestar emocional con una compañera de IA llamada **Luna**.

- El usuario elige un mood (emoji) y escribe cómo se siente.
- Puede hablar con Luna, respirar, dibujar o jugar sudoku.
- Tiene diario (journal), timeline, racha/planta, carta semanal, perfil, tema claro/oscuro e idiomas.

**No es terapia médica**; es compañía y actividades calmadas.

### Stack

| Capa | Tecnología |
|---|---|
| Frontend | Flutter (Dart), Cubit/Bloc, GoRouter, Hive, SharedPreferences, Firebase Auth |
| Backend | Django REST Framework, PostgreSQL, Groq LLM |
| Auth | Firebase Auth (email/password + Google) + verificación de token en Django |
| Hosting API | Railway: `https://web-production-f8628.up.railway.app` |
| Repo personal | https://github.com/WilsonOCF/Proyecto-DIU |

### Origen

- Frontend original: https://github.com/Riyam224/lueur  
- Backend original: https://github.com/Riyam224/lueur-backend  

Este repo (`Proyecto-DIU`) es una copia de trabajo para DIU / continuación personal.

---

## 2. Estructura del repositorio GitHub

```
Proyecto-DIU/
├── README.md
├── CONTEXTO-PROYECTO.md          ← este archivo
├── .gitignore
├── prototipo-lueur.html          ← prototipo HTML
├── capturas-pantallas/           ← screenshots light/dark + store/
├── lueur-app/                    ← FRONTEND Flutter (versión en español)
└── lueur-backend/                ← BACKEND Django
```

### Importante: `lueur` vs `lueur-app`

En la PC original de Pieers existen:

| Carpeta local | Rol |
|---|---|
| `C:\Users\ASUS\Desktop\ProyectoUscu\lueur\` | Copia de trabajo con `.git` propio (rama `feature/spanish-primary-remove-arabic`). Cursor a veces bloqueaba su `.git`. |
| `C:\Users\ASUS\Desktop\ProyectoUscu\lueur-app\` | **Copia publicada en GitHub** del frontend con los cambios en español. **Usar esta carpeta al clonar.** |
| `C:\Users\ASUS\Desktop\ProyectoUscu\lueur-backend\` | Backend Django (también en GitHub). |

**Al clonar en otra PC, el frontend a abrir es `lueur-app/`.**

---

## 3. Frontend vs backend (cómo encaja)

```
[App Flutter / lueur-app]  --HTTPS-->  [Django en Railway]  --->  [Groq LLM]
         |                                      |
         |                                      +--> PostgreSQL
         +--> Firebase Auth (login)
         +--> Hive local (dibujos, quotes, sudoku, cache)
```

- **Solo corre el frontend en local.** El backend de producción ya está online.
- La **API key de Groq NO está en la app**; vive en el servidor (variables de entorno de Railway / `.env` del backend).
- Guest mode **no llama a la IA** (para no gastar la API key).

### Qué es local vs nube

| Dato | Dónde |
|---|---|
| Login / sesión | Firebase |
| Journal, chat Luna, carta semanal, log de actividades | Backend Railway |
| Dibujos, citas guardadas, historial sudoku | Hive en el teléfono |
| Tema / idioma | SharedPreferences |

---

## 4. Actividades / funcionalidades de ánimo

| Actividad | Descripción |
|---|---|
| Hablar con Luna | Mood + texto → respuesta IA + chat |
| Afirmaciones | Tarjetas antes de una actividad |
| Respirar | Guiado inhale/exhale |
| Dibujo libre | Canvas + guardado local |
| Sudoku | Puzzle + historial local |
| Journal / Timeline | Historial de entradas |
| Carta semanal | Si hay suficientes entradas |
| Planta / racha | Gamificación de consistencia |
| Citas guardadas | Frases de Luna en el dispositivo |

Flujo típico: **Home → mood + texto → Talk to Luna → elegir actividad → Affirmation → actividad**.

En **Profile**, “Saved quotes / My Drawings / Sudoku History” son **galerías** (vacías si no hay nada guardado), no botones para empezar esas actividades.

---

## 5. Qué se hizo en esta sesión de trabajo (resumen histórico)

### Setup inicial
1. Se clonó `Riyam224/lueur` en `ProyectoUscu` (luego se reorganizó a `ProyectoUscu/lueur`).
2. Se instaló Android Studio + SDK + emulador `Medium_Phone_API_37.0`.
3. Se configuró Flutter con **JDK 17** (`C:\Program Files\Java\jdk-17`) porque Java 25 rompía Gradle 8.14.
4. Se creó `android/app/google-services.json` local (a partir de `firebase_options.dart`) porque está en `.gitignore`.
5. Se ajustó `android/app/build.gradle.kts` para no romper el build si falta `key.properties` (signing release condicional).
6. Se levantó la app con:
   ```bash
   flutter run -d emulator-5554 --dart-define=APP_ENV=development --android-skip-build-dependency-validation
   ```

### Backend
- Confirmado: **no está dentro del repo Flutter**.
- Repo backend: `Riyam224/lueur-backend` (también copiado a `lueur-backend/` en este monorepo).
- API base: `https://web-production-f8628.up.railway.app` (hardcodeada en `ApiEndpoints`).

### Cambio de idioma (principal deliverable de producto)
Rama de trabajo: **`feature/spanish-primary-remove-arabic`** (en la copia local `lueur/`).

Cambios incluidos en **`lueur-app/`** (GitHub):

1. **Árabe eliminado** (`app_ar.arb`, locale `ar`, UI RTL específica, tests árabes).
2. **Español añadido** como idioma principal (`app_es.arb`, `AppLanguage.es`, default `Locale('es')`).
3. Toggle en Profile: **Español | English** (ya no English | عربي).
4. `l10n.yaml`: template `app_es.arb`, `preferred-supported-locales: [ es ]`.
5. Inicialización de `initializeDateFormatting('es')` y `'en'` en `app_initializer.dart`.
6. Tests de language/l10n/profile actualizados.

**Nota:** si el emulador tenía `preferred_language=en` guardado, la UI seguía en inglés hasta limpiar datos (`adb uninstall` / `pm clear`). En install limpia arranca en español.

### APK
- Se generó un APK release de prueba en local: `lueur-app-release.apk` (**no** subido a GitHub; ~72 MB).

### Capturas
- Carpeta `capturas-pantallas/` con ~71 PNG (app + store).

### Repo GitHub personal
- Se creó/usó: https://github.com/WilsonOCF/Proyecto-DIU  
- Push a `main` con frontend (`lueur-app`), backend (`lueur-backend`), capturas y prototipo.
- **Excluido:** Android Studio download (~1.5 GB), APK, builds, `google-services.json`, `firebase_options.dart`, `.env`.

---

## 6. Cómo continuar en otra computadora

### 6.1 Clonar

```bash
git clone https://github.com/WilsonOCF/Proyecto-DIU.git
cd Proyecto-DIU/lueur-app
```

### 6.2 Requisitos

- Flutter SDK (stable)
- Android Studio + Android SDK + emulador (o dispositivo físico)
- JDK 17 (recomendado; Java 25 puede romper Gradle 8.14)
- Configurar:
  ```bash
  flutter config --jdk-dir="RUTA/A/jdk-17"
  flutter config --android-sdk="RUTA/A/Android/Sdk"
  ```

### 6.3 Firebase (obligatorio para Auth)

Estos archivos **no están en GitHub** (secretos/config). Hay que traerlos de la PC original o regenerarlos:

1. `lueur-app/android/app/google-services.json`
2. `lueur-app/lib/firebase_options.dart`

En la PC original de Pieers están en:
- `C:\Users\ASUS\Desktop\ProyectoUscu\lueur\android\app\google-services.json`
- `C:\Users\ASUS\Desktop\ProyectoUscu\lueur\lib\firebase_options.dart`

### 6.4 Instalar y correr

```bash
cd lueur-app
flutter pub get
# si hace falta codegen:
dart run build_runner build --delete-conflicting-outputs
flutter run
# o:
flutter run -d emulator-XXXX --dart-define=APP_ENV=development --android-skip-build-dependency-validation
```

### 6.5 Backend

- Para usar la app como hasta ahora: **no hace falta levantar backend local**; usa Railway.
- Para cambiar prompts de Luna / API / módulos de servidor: trabajar en `lueur-backend/` y desplegar (hace falta `.env` con Groq, Firebase admin, DB, etc. — **no está en el repo**).

---

## 7. Qué se puede cambiar solo en frontend vs qué necesita backend

### Solo frontend (`lueur-app`)
- UI, colores, pantallas, onboarding  
- Dibujo, sudoku, breathing (lógica local)  
- Textos / idiomas (ARB)  
- Módulos nuevos locales (ej. sonidos del mar con assets)  
- Validaciones de formularios  

### Requiere backend (`lueur-backend` + Railway)
- Prompt / tono / idioma de respuestas de Luna  
- Nuevos endpoints o datos en nube  
- Sync entre dispositivos de dibujos/quotes/sudoku  
- Cambiar proveedor LLM / API keys  
- Lógica de weekly letter, crisis flags, etc.  

---

## 8. Problemas conocidos / tips

1. **Gradle lento** la primera vez del día (5–10+ min).
2. **Java 25 + Gradle 8.14** = fallo; usar JDK 17.
3. **ADB “Broken pipe”** al instalar: reiniciar emulador en frío (`-no-snapshot-load`).
4. **App sigue en inglés** tras el cambio a español: borrar datos de la app / reinstalar (preferencia `preferred_language=en` antigua).
5. **Profile vacío** en quotes/drawings/sudoku: normal; hay que crear contenido primero.
6. **Signing release** sin `key.properties`: el `build.gradle.kts` ya tolera ausencia (usa debug para release local).
7. Flag Flutter: a veces hace falta `--android-skip-build-dependency-validation` por versiones AGP/Gradle/Kotlin.

---

## 9. Endpoints principales del API

Base: `https://web-production-f8628.up.railway.app`

- `POST /api/v1/auth/verify/`
- `GET/PATCH /api/v1/accounts/me/`
- `DELETE /api/v1/accounts/delete-account/`
- `POST /api/v1/companion/generate/` ← Luna (IA)
- `GET /api/v1/companion/history/`
- `GET /api/v1/companion/weekly-letter/`
- `POST /api/v1/companion/activity/`
- `POST /api/v1/companion/report/`
- `DELETE /api/v1/companion/entries/...`

Auth: Bearer token = Firebase ID token (`AuthTokenInterceptor`).

---

## 10. Arquitectura Flutter (capas)

Clean Architecture: **presentation → domain → data**.

- Estado: Cubit (no Freezed; sealed classes nativas).
- DI: get_it (`core/injection/injection.dart`).
- Rutas: go_router (`core/routing/`).
- Errores: `Either<Failure, T>` (dartz).
- Local: Hive boxes + SharedPreferences.
- Idiomas actuales en esta versión: **es (default), en**.

---

## 11. Checklist para otra IA / otro developer

- [ ] Clonar `WilsonOCF/Proyecto-DIU`
- [ ] Trabajar en `lueur-app/` como frontend
- [ ] Restaurar `google-services.json` + `firebase_options.dart`
- [ ] JDK 17 + Flutter + emulador
- [ ] `flutter pub get` && `flutter run`
- [ ] Confirmar UI en español (install limpia)
- [ ] Backend Railway accesible (internet)
- [ ] Leer este archivo + `lueur-app/README.md` (upstream) + `LUEUR-RESUMEN.md` si existe en `lueur-app/`
- [ ] Si se modifican modelos anotados: `dart run build_runner build --delete-conflicting-outputs`
- [ ] No commitear secretos ni APK ni Android Studio

---

## 12. Contacto / cuentas

- GitHub del trabajo: **WilsonOCF** → repo **Proyecto-DIU**
- PC original Windows: `C:\Users\ASUS\Desktop\ProyectoUscu\`

---

## 13. Estado actual (snapshot)

| Ítem | Estado |
|---|---|
| Frontend español en GitHub (`lueur-app`) | Sí |
| Backend código en GitHub (`lueur-backend`) | Sí |
| Backend producción (Railway) | Online |
| Capturas | Sí |
| Firebase configs en GitHub | No (llevar aparte) |
| APK en GitHub | No |
| Rama local original con cambios | `feature/spanish-primary-remove-arabic` dentro de `lueur/` (la copia publicada ya incorpora esos archivos) |

**Objetivo de este documento:** permitir retomar el proyecto sin perder contexto de setup, decisiones, cambios de idioma y cómo levantar el frontend modificado en cualquier máquina.
