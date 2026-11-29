# Organiza-T — Documentación Final

**Aplicación de organización personal en Flutter**

## Equipo

- Luisa Xiomara Chavez Cano
- Juan Alexis Martinez Moran
- Mauricio Martinez Navarrete
- Angel Ivan Pintor Flores

**Plataformas objetivo:** Android, Windows y Linux
**Repositorio:** (https://github.com/Juan-Alexis-Dev/Organiza-T.git)
**Fecha:** Noviembre de 2026

---

## Índice

1. [Descripción general](#1-descripción-general)
2. [Objetivo](#2-objetivo)
3. [Público objetivo](#3-público-objetivo)
4. [Funcionalidades](#4-funcionalidades)
5. [Tecnologías y paquetes](#5-tecnologías-y-paquetes)
6. [Arquitectura y estructura del proyecto](#6-arquitectura-y-estructura-del-proyecto)
7. [Modelos de datos](#7-modelos-de-datos)
8. [Providers (estado y lógica)](#8-providers-estado-y-lógica)
9. [Pantallas y navegación](#9-pantallas-y-navegación)
10. [Widgets reutilizables](#10-widgets-reutilizables)
11. [Persistencia de datos](#11-persistencia-de-datos)
12. [Integración de cámara, GPS y APIs REST](#12-integración-de-cámara-gps-y-apis-rest)
13. [División del trabajo](#13-división-del-trabajo)
14. [Flujo de trabajo y control de versiones](#14-flujo-de-trabajo-y-control-de-versiones)
15. [Instalación y ejecución](#15-instalación-y-ejecución)
16. [Limitaciones y trabajo futuro](#16-limitaciones-y-trabajo-futuro)
17. [Conclusiones](#17-conclusiones)

---

## 1. Descripción general

Organiza-T es una aplicación de organización personal desarrollada en Flutter para Android, Windows y Linux. Reúne en un solo lugar dos herramientas:

- Una **lista de pendientes** (to-do list).
- Un **seguimiento de hábitos con sistema de rachas**.

### Problema que aborda

Muchas personas empiezan rutinas y listas de tareas que abandonan pronto, en parte porque marcar algo como cumplido no exige ningún compromiso.

### Propuesta de solución

En Organiza-T los hábitos no se marcan a ciegas. El usuario puede respaldar su cumplimiento con:

- una **fotografía de evidencia**, y
- si el hábito está ligado a un lugar, un **check-in por ubicación** validado mediante GPS.

De esta forma la racha refleja un progreso real.

## 2. Objetivo

Desarrollar una aplicación multiplataforma que ayude al usuario a organizar sus pendientes diarios y a crear hábitos constantes, aplicando:

- Los fundamentos de Dart.
- El diseño de interfaces con widgets.
- El manejo de estado local y global con Provider.
- La navegación entre pantallas.
- La persistencia de datos.
- La integración de cámara, GPS y APIs REST.

## 3. Público objetivo

Estudiantes y jóvenes que buscan organizar sus actividades diarias y construir rutinas (hacer ejercicio, estudiar, leer o asistir a un lugar con regularidad) y que necesitan una herramienta sencilla que los motive a mantener la constancia.

## 4. Funcionalidades

| Funcionalidad | Descripción |
|---|---|
| **Lista de pendientes** | Agregar tareas mediante un formulario con validación, consultarlas en una lista y marcarlas como completadas. |
| **Hábitos con racha** | Crear hábitos, marcarlos como cumplidos cada día y llevar el conteo de días consecutivos. |
| **Evidencia fotográfica** | Adjuntar una foto al completar un hábito y consultarlas en una galería por hábito. |
| **Check-in por ubicación** | Asociar un hábito a un lugar y validar la presencia del usuario mediante GPS. |
| **Personalización** | Modo claro/oscuro y nombre del usuario, guardados en la app. |
| **Clima del día** | Tarjeta en la pantalla de inicio con el clima según las coordenadas del usuario (Open-Meteo). |

## 5. Tecnologías y paquetes

- **Lenguaje:** Dart
- **Framework:** Flutter

| Paquete | Uso en el proyecto |
|---|---|
| `provider` | Manejo de estado local y global. |
| `shared_preferences` | Preferencias del usuario (tema, nombre, radio del check-in). |
| `http` | Consumo de APIs REST (Nominatim y Open-Meteo). |
| `image_picker` | Captura de fotos con la cámara (Android) y selección de archivos (escritorio). |
| `geolocator` | Permisos de ubicación, posición actual, posición en tiempo real y cálculo de distancia. |
| `path_provider` | Acceso a la carpeta de la app para guardar archivos JSON y copias de fotos. |

**APIs externas:**

- **Nominatim (OpenStreetMap):** convierte coordenadas en una dirección legible.
- **Open-Meteo:** consulta el clima con las coordenadas del usuario.

## 6. Arquitectura y estructura del proyecto

El proyecto se organiza en las carpetas `models`, `providers`, `screens`, `widgets` y `assets`. Cada provider se encarga de su propia lógica y de su propio archivo de datos, de modo que los módulos quedan separados y cada integrante puede trabajar sin modificar el código de los demás.

```
Organiza-T/
├── assets/
│   └── images/
└── lib/
    ├── main.dart
    ├── models/
    │   ├── task.dart
    │   └── habit.dart
    ├── providers/
    │   ├── settings_provider.dart
    │   ├── task_provider.dart
    │   ├── habit_provider.dart
    │   ├── location_provider.dart
    │   └── weather_provider.dart
    ├── screens/
    │   ├── home_screen.dart
    │   ├── tasks_screen.dart
    │   ├── task_form_screen.dart
    │   ├── habits_screen.dart
    │   ├── habit_form_screen.dart
    │   ├── habit_detail_screen.dart
    │   └── settings_screen.dart
    └── widgets/
        ├── task_tile.dart
        ├── habit_card.dart
        ├── streak_badge.dart
        ├── photo_grid.dart
        ├── location_panel.dart
        └── weather_card.dart
```

### Capas

```
Screens / Widgets  →  Providers (ChangeNotifier)  →  Models  →  Almacenamiento
   (interfaz)          (estado y lógica)           (datos)     (JSON / SharedPreferences)
```

- **Models:** clases de datos con serialización `toJson` / `fromJson`.
- **Providers:** contienen la lógica de negocio y notifican a la interfaz cuando el estado cambia.
- **Screens:** pantallas completas, accesibles mediante rutas nombradas.
- **Widgets:** componentes reutilizables de interfaz.
- **Assets:** logo de la aplicación e imágenes para los estados vacíos (cuando no hay tareas o hábitos registrados).

## 7. Modelos de datos

### 7.1 `Task` (`task.dart`)

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | `String` | Identificador de la tarea. |
| `titulo` | `String` | Título de la tarea. |
| `descripcion` | `String` | Descripción de la tarea. |
| `completada` | `bool` | Estado de la tarea. |

Incluye `toJson` y `fromJson`.

### 7.2 `Habit` (`habit.dart`)

Es el modelo compartido por todos los módulos, por lo que su estructura se acordó antes de dividir el trabajo.

```dart
// Habit
String id, nombre;
int icono;                        // codePoint del Icon
bool alAireLibre;
double? lat, lng;
String? direccion;                // la llena Nominatim
List<String> fechasCompletadas;   // "2026-11-19"
List<String> fotos;               // rutas de archivo
```

| Campo | Descripción |
|---|---|
| `id`, `nombre` | Identificador y nombre del hábito. |
| `icono` | `codePoint` del ícono elegido por el usuario. |
| `alAireLibre` | Indica si el hábito está ligado a un lugar (habilita el check-in por ubicación). |
| `lat`, `lng` | Coordenadas del lugar (opcionales). |
| `direccion` | Dirección legible, obtenida con Nominatim (opcional). |
| `fechasCompletadas` | Fechas en formato `AAAA-MM-DD` en que se cumplió el hábito. |
| `fotos` | Rutas de archivo de las fotos de evidencia. |

Incluye `toJson` y `fromJson`.

## 8. Providers (estado y lógica)

| Provider | Responsabilidad |
|---|---|
| `settings_provider.dart` | Lee y guarda con `SharedPreferences` el modo claro/oscuro, el nombre del usuario y el radio del check-in. |
| `task_provider.dart` | Agregar, completar y eliminar tareas; leer y guardar `tareas.json`. |
| `habit_provider.dart` | Agregar, eliminar y completar hábitos; cálculo de racha; obtener y copiar fotos; leer y guardar `habitos.json`. |
| `location_provider.dart` | Permisos de ubicación, posición actual, posición en tiempo real, cálculo de distancia y consulta a Nominatim. |
| `weather_provider.dart` | Consulta a Open-Meteo con las coordenadas del usuario. |

Todos se registran en `main.dart` mediante `MultiProvider`.

### Cálculo de la racha

La racha es el número de días consecutivos en que el hábito fue completado. Se calcula a partir de la lista `fechasCompletadas`: se recorre la colección contando los días seguidos hacia atrás desde la fecha más reciente, y se interrumpe al encontrar un día sin registro. Este cálculo utiliza bucles, condicionales y colecciones de Dart.

## 9. Pantallas y navegación

### 9.1 Rutas nombradas

| Ruta | Pantalla | Notas |
|---|---|---|
| `/` | `HomeScreen` | Pantalla principal. |
| `/tareas` | `TasksScreen` | Lista de pendientes. |
| `/tarea-form` | `TaskFormScreen` | Formulario de tarea. |
| `/habitos` | `HabitsScreen` | Lista de hábitos. |
| `/habito-form` | `HabitFormScreen` | Formulario de hábito. |
| `/habito-detalle` | `HabitDetailScreen` | Recibe el **id del hábito** como argumento. |
| `/ajustes` | `SettingsScreen` | Configuración. |

### 9.2 Descripción de pantallas

| Pantalla | Contenido |
|---|---|
| `home_screen.dart` | Saludo, clima, pendientes de hoy y resumen de rachas. Usa `Text`, `Container`, `Row`, `Column`, `Image` e `Icon`. |
| `tasks_screen.dart` | Lista de tareas con `ListView` y opción de marcarlas como completadas. |
| `task_form_screen.dart` | Formulario con validación para crear tareas. |
| `habits_screen.dart` | Lista de hábitos con su racha actual. |
| `habit_form_screen.dart` | Formulario con validación para crear hábitos y botón "Usar mi ubicación". |
| `habit_detail_screen.dart` | Recibe el hábito por argumento. Muestra la portada con `Stack`, el check-in por ubicación, el botón **Completar** y la galería de fotos. |
| `settings_screen.dart` | Cambio de tema y nombre del usuario. |

### 9.3 Flujo de navegación

```
                    ┌──────────────┐
                    │ HomeScreen   │ (/)
                    └──────┬───────┘
        ┌──────────────────┼───────────────────┐
        ▼                  ▼                   ▼
  TasksScreen        HabitsScreen        SettingsScreen
  (/tareas)          (/habitos)          (/ajustes)
        │                  │
        ▼                  ├──────────────┐
  TaskFormScreen           ▼              ▼
  (/tarea-form)      HabitFormScreen   HabitDetailScreen
                     (/habito-form)    (/habito-detalle, recibe id)
```

## 10. Widgets reutilizables

| Widget | Contenido |
|---|---|
| `task_tile.dart` | Fila de una tarea con checkbox y animación al completarla. |
| `habit_card.dart` | Tarjeta de hábito con `Stack`: última foto de fondo y la racha encima. |
| `streak_badge.dart` | Indicador de racha con `AnimatedSwitcher`. |
| `photo_grid.dart` | `GridView` con las fotos de evidencia. |
| `location_panel.dart` | Ubicación en tiempo real y distancia al lugar del hábito. |
| `weather_card.dart` | Tarjeta con el clima del día. |

## 11. Persistencia de datos

| Dato | Mecanismo | Archivo / clave |
|---|---|---|
| Tareas | Archivo JSON en la carpeta de la app (`path_provider`) | `tareas.json` |
| Hábitos | Archivo JSON en la carpeta de la app (`path_provider`) | `habitos.json` |
| Fotos de evidencia | Copia del archivo a la carpeta de la app; en el hábito se guarda la ruta | `Habit.fotos` |
| Modo claro/oscuro, nombre del usuario, radio del check-in | `SharedPreferences` | Gestionado por `settings_provider.dart` |

Cada provider lee su archivo al iniciar y lo guarda cada vez que cambian los datos, por lo que la información se conserva al cerrar la aplicación.

## 12. Integración de cámara, GPS y APIs REST

### 12.1 Evidencia fotográfica

- El método `obtenerFoto()` de `habit_provider.dart` captura la imagen según la plataforma:
  - **Android:** cámara del dispositivo.
  - **Windows y Linux:** selector de archivos del equipo.
- La imagen se **copia a la carpeta de la app** y se guarda su ruta en `Habit.fotos`.
- Las fotos se consultan en una galería por hábito (`photo_grid.dart`, `GridView`).

### 12.2 Check-in por ubicación

- `location_provider.dart` solicita los permisos de ubicación y obtiene la posición actual y en tiempo real con `geolocator`.
- Calcula la **distancia** entre el usuario y el lugar del hábito.
- La presencia se valida comparando esa distancia con el **radio del check-in**, configurable en Ajustes.
- `location_panel.dart` muestra la ubicación en tiempo real y la distancia al lugar.
- Al crear un hábito, el botón **"Usar mi ubicación"** toma la posición actual y la asocia al hábito.

### 12.3 APIs REST

| API | Propósito | Dónde se usa |
|---|---|---|
| **Nominatim** | Convertir coordenadas en dirección legible (`Habit.direccion`). | `location_provider.dart` |
| **Open-Meteo** | Obtener el clima con las coordenadas del usuario. | `weather_provider.dart` → `weather_card.dart` |

Ambas se consumen con el paquete `http`.

## 13. División del trabajo

El trabajo se dividió **por funciones**: cada integrante es responsable de un módulo completo (modelo, lógica y pantallas), en lugar de repartir la misma cantidad de archivos a cada persona.

| Integrante | Módulo | Requisitos del PDF |
|---|---|---|
| **Persona 1** | Base de la app, rutas, tema, preferencias, tareas e inicio | 2, 3, 4, 5, 6, 7 |
| **Persona 2** | Hábitos, racha y animaciones | 1, 3, 5, 6 |
| **Persona 3** | Cámara, fotos y detalle del hábito | 4, 5, 8 |
| **Persona 4** | GPS, Nominatim y Open-Meteo | 9, 10 |

> _(Completar: nombre del integrante responsable de cada persona/módulo.)_

### 13.1 Persona 1 — Base de la app y tareas

Estructura que conecta la aplicación y módulo de pendientes.

- `main.dart`: `MultiProvider`, rutas nombradas y tema.
- Preferencias: `settings_provider.dart` y `settings_screen.dart` con `SharedPreferences`.
- Tareas: `task.dart`, `task_provider.dart`, `tasks_screen.dart`, `task_form_screen.dart` y `task_tile.dart`.
- Inicio: `home_screen.dart`, integrando los widgets de los demás módulos.
- Integró la documentación final del proyecto.

### 13.2 Persona 2 — Hábitos y racha

Lógica principal de los hábitos.

- Modelo y lógica: `habit.dart` y `habit_provider.dart` (crear, eliminar, completar, cálculo de racha y `habitos.json`).
- Pantallas: `habits_screen.dart` y `habit_form_screen.dart` con validación.
- Widgets: `habit_card.dart`, `streak_badge.dart` y animaciones.

### 13.3 Persona 3 — Cámara y detalle del hábito

Evidencia fotográfica de los hábitos.

- Fotos: método `obtenerFoto()` en `habit_provider.dart` (cámara en Android, archivos del PC en Windows y Linux, copia a la carpeta de la app), en coordinación con la Persona 2.
- Detalle: `habit_detail_screen.dart` con `Stack`, botón Completar y `photo_grid.dart` (`GridView`).
- Integración: incorpora el `location_panel` de la Persona 4 en el detalle.

### 13.4 Persona 4 — Ubicación y APIs

Todo lo que usa GPS o conexión a internet.

- GPS: `location_provider.dart` con permisos, posición actual, posición en tiempo real y cálculo de distancia.
- Nominatim: conversión de coordenadas a dirección legible.
- Open-Meteo: `weather_provider.dart` y `weather_card.dart`.
- Widgets: `location_panel.dart` y el botón "Usar mi ubicación" del formulario de hábitos, en coordinación con la Persona 2.

## 14. Flujo de trabajo y control de versiones

1. **Día 1:** la Persona 1 crea el proyecto, las rutas y las pantallas vacías; la Persona 2 escribe los modelos. Todo el equipo revisa los acuerdos iniciales (modelo `Habit` y rutas nombradas), ya que son los elementos que comparten todos los módulos.
2. **Desarrollo en paralelo:** cada integrante trabaja en su propia rama de Git:

   | Rama | Módulo |
   |---|---|
   | `tareas` | Base y tareas |
   | `habitos` | Hábitos y racha |
   | `camara` | Cámara y detalle |
   | `ubicacion` | GPS y APIs |

3. **Integración:** la Persona 3 agrega el `location_panel` al detalle del hábito y la Persona 1 agrega el `weather_card` y el resumen de hábitos a la pantalla de inicio.
4. **Pruebas:** cámara y GPS en Android; funcionamiento general en Windows y Linux.
5. **Documentación y presentación:** cada integrante documenta y presenta su módulo; la Persona 1 integra la documentación final.

## 15. Instalación y ejecución

### Requisitos previos

- Flutter SDK instalado y configurado (`flutter doctor` sin errores para las plataformas a usar).
- Para Android: Android Studio / SDK y un dispositivo o emulador.
- Para Linux: dependencias de escritorio de Flutter habilitadas.
- Para Windows: Visual Studio con la carga de trabajo "Desarrollo para el escritorio con C++".

### Pasos

```bash
# 1. Clonar el repositorio
git clone <URL-del-repositorio>
cd Organiza-T

# 2. Instalar dependencias
flutter pub get

# 3. Ejecutar la aplicación
flutter run -d android    # Android
flutter run -d linux      # Linux
flutter run -d windows    # Windows
```

### Permisos

- **Android:** la app solicita permiso de **cámara** y de **ubicación**. Deben declararse en `AndroidManifest.xml` (por ejemplo `CAMERA`, `ACCESS_FINE_LOCATION` y `ACCESS_COARSE_LOCATION`) y `INTERNET` para las APIs.
- **Escritorio:** se requiere conexión a internet para Nominatim y Open-Meteo.

## 16. Limitaciones y trabajo futuro

### Limitaciones

- El almacenamiento es **local** (archivos JSON y `SharedPreferences`): los datos no se sincronizan entre dispositivos.
- Clima y direcciones dependen de **conexión a internet** y de la disponibilidad de las APIs externas.
- La validación de la evidencia es de **confianza razonable**: la foto no se verifica automáticamente.
- La cámara y el GPS se probaron principalmente en Android; en escritorio la foto se elige desde archivos y la precisión de la ubicación depende del equipo.

### Trabajo futuro

- Sincronización en la nube y respaldo de datos.
- Recordatorios y notificaciones para pendientes y hábitos.
- Estadísticas e historial de rachas (gráficas).
- Metas semanales o frecuencia personalizada por hábito.
- Soporte para iOS y macOS.

## 17. Conclusiones

Organiza-T integra en una sola aplicación multiplataforma una lista de pendientes y un seguimiento de hábitos con rachas respaldadas por evidencia real (foto y ubicación). El proyecto permitió aplicar los fundamentos de Dart, el diseño de interfaces con widgets, el manejo de estado con Provider, la navegación con rutas nombradas, la persistencia local de datos y la integración de cámara, GPS y APIs REST.

La organización modular (modelos, providers, pantallas y widgets) y la división del trabajo por funciones permitieron que cada integrante desarrollara su módulo en paralelo, con acuerdos iniciales claros sobre el modelo `Habit` y las rutas compartidas.
