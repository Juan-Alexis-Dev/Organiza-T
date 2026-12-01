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
9. [Manejo de estado](#9-manejo-de-estado)
10. [Pantallas y navegación](#10-pantallas-y-navegación)
11. [Widgets reutilizables](#11-widgets-reutilizables)
12. [Persistencia de datos](#12-persistencia-de-datos)
13. [Integración de cámara, GPS y APIs REST](#13-integración-de-cámara-gps-y-apis-rest)
14. [División del trabajo](#14-división-del-trabajo)
15. [Flujo de trabajo y control de versiones](#15-flujo-de-trabajo-y-control-de-versiones)
16. [Instalación y ejecución](#16-instalación-y-ejecución)
17. [Limitaciones y trabajo futuro](#17-limitaciones-y-trabajo-futuro)
18. [Conclusiones](#18-conclusiones)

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
| **Lista de pendientes** | Agregar y editar tareas mediante un formulario con validación, filtrarlas (todas, pendientes, completadas), marcarlas como completadas y eliminarlas deslizando. Las tareas completadas se borran solas 24 horas después. |
| **Hábitos con racha** | Crear hábitos, marcarlos como cumplidos cada día y llevar el conteo de días consecutivos. |
| **Evidencia fotográfica** | Para completar un hábito se requiere una foto tomada ese mismo día; las fotos se consultan en una galería por hábito. |
| **Check-in por ubicación** | Asociar un hábito a un lugar y, para completarlo, validar mediante GPS que el usuario está dentro del radio configurado. |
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
        ├── use_location_button.dart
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
| `completadaEn` | `DateTime?` | Momento en que se completó (`null` si no está completada). Se usa para borrar la tarea 24 horas después. |

Incluye `toJson` y `fromJson`.

### 7.2 `Habit` (`habit.dart`)

Es el modelo compartido por todos los módulos, por lo que su estructura se acordó antes de dividir el trabajo.

```dart
// Habit
String id, nombre;
String descripcion;
int icono;                        // codePoint del Icon
bool alAireLibre;
double? lat, lng;
String? direccionDestino;         // la llena Nominatim con "Usar mi ubicación"
List<String> fechasCompletadas;   // "2026-11-19"
List<String> fotos;               // rutas de archivo
```

| Campo | Descripción |
|---|---|
| `id`, `nombre` | Identificador y nombre del hábito. |
| `descripcion` | Descripción del hábito (opcional). |
| `icono` | `codePoint` del ícono elegido por el usuario. |
| `alAireLibre` | Indica si el hábito está ligado a un lugar (habilita el check-in por ubicación). |
| `lat`, `lng` | Coordenadas del lugar (opcionales). |
| `direccionDestino` | Dirección legible del lugar (opcional). Se llena con Nominatim al usar "Usar mi ubicación" y puede editarse en el formulario. |
| `fechasCompletadas` | Fechas en formato `AAAA-MM-DD` en que se cumplió el hábito. |
| `fotos` | Rutas de archivo de las fotos de evidencia. |

Incluye `toJson` y `fromJson`, además de propiedades calculadas a partir de `fechasCompletadas`: `doneToday`, `totalDays`, `currentStreak`, `longestStreak` y `last7Days`.

## 8. Providers (estado y lógica)

| Provider | Responsabilidad |
|---|---|
| `settings_provider.dart` | Lee y guarda con `SharedPreferences` el modo claro/oscuro, el nombre del usuario y el radio del check-in. |
| `task_provider.dart` | Agregar, editar, completar y eliminar tareas; borrar las completadas hace más de 24 horas; leer y guardar `tareas.json`. |
| `habit_provider.dart` | Agregar, eliminar, completar y deshacer hábitos; validar si el hábito puede completarse (foto del día y ubicación); obtener y copiar fotos; leer y guardar la lista de hábitos en `SharedPreferences`. |
| `location_provider.dart` | Permisos de ubicación, posición actual, posición en tiempo real, cálculo de distancia y consulta a Nominatim. |
| `weather_provider.dart` | Consulta a Open-Meteo con las coordenadas del usuario. |

Todos se registran en `main.dart` mediante `MultiProvider`.

### Cálculo de la racha

La racha es el número de días consecutivos en que el hábito fue completado. El cálculo no está en el provider sino en el modelo `Habit` (getter `currentStreak`) y se hace a partir de la lista `fechasCompletadas`: se parte de hoy (o de ayer, si hoy todavía no se completa) y se cuentan los días seguidos hacia atrás hasta encontrar un día sin registro. El mismo modelo ofrece `longestStreak` (racha más larga) y `last7Days` (cumplimiento de los últimos 7 días). Estos cálculos utilizan bucles, condicionales y colecciones de Dart.

## 9. Manejo de estado

Organiza-T maneja el estado en dos niveles, cada uno con su herramienta:

| Nivel | Herramienta | Se usa cuando… |
|---|---|---|
| **Estado global** | `provider` + `ChangeNotifier` | El dato lo comparten varias pantallas o debe conservarse al cerrar la app (tareas, hábitos, preferencias, ubicación, clima). |
| **Estado local** | `StatefulWidget` + `setState` | El dato pertenece a una sola pantalla o widget y se descarta al salir de ella (filtro seleccionado, campos de un formulario, valor temporal de un slider). |

`provider` es la única librería de manejo de estado del proyecto; no se emplea ningún otro patrón (Bloc, Riverpod, etc.).

### 9.1 Estado global con Provider

Cada módulo de la aplicación tiene una clase que extiende `ChangeNotifier` (ver la sección 8). Esa clase guarda el estado en atributos privados, lo expone mediante *getters* y llama a `notifyListeners()` cada vez que cambia, de modo que la interfaz se reconstruye sola.

#### Registro de los providers

Los cinco providers se crean una sola vez en `main.dart` con `MultiProvider`, por encima de `MaterialApp`. Así quedan disponibles en todas las pantallas. Los que persisten datos cargan su información al crearse (`..cargar()`).

```dart
void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => SettingsProvider()..cargar()),
        ChangeNotifierProvider(create: (_) => TaskProvider()..cargar()),
        ChangeNotifierProvider(create: (_) => HabitProvider()..cargar()),
        ChangeNotifierProvider(create: (_) => LocationProvider()),
        ChangeNotifierProvider(create: (_) => WeatherProvider()),
      ],
      child: const OrganizaApp(),
    ),
  );
}
```

#### Qué estado guarda cada provider

| Provider | Estado que mantiene | Persistencia | Pantallas / widgets que lo consumen |
|---|---|---|---|
| `SettingsProvider` | `modoOscuro`, `nombre`, `radio` del check-in (100 m por defecto) | `SharedPreferences` | `main.dart` (tema), `HomeScreen`, `SettingsScreen`, `HabitDetailScreen` |
| `TaskProvider` | Lista de tareas; derivados `pendientes` y `totalCompletadas` | Archivo `tareas.json` (en web, `SharedPreferences`) | `HomeScreen`, `TasksScreen`, `TaskFormScreen` |
| `HabitProvider` | Lista de hábitos | `SharedPreferences` | `HomeScreen`, `HabitsScreen`, `HabitFormScreen`, `HabitDetailScreen`, `HabitCard` |
| `LocationProvider` | Posición actual, dirección legible, indicador de rastreo en vivo, contador de peticiones (`cargando`) y `error` | No persiste | `WeatherCard`, `LocationPanel`, `UseLocationButton` |
| `WeatherProvider` | Temperatura, viento, código del clima, `cargando` y `error` | No persiste | `WeatherCard` |

#### Cómo se lee y se modifica el estado

Los widgets acceden a los providers con dos formas distintas de la extensión de `BuildContext`:

| Método | Dónde se usa | Efecto | Ejemplo en el proyecto |
|---|---|---|---|
| `context.watch<T>()` | Dentro de `build` | Se suscribe al provider: el widget se **reconstruye** cuando este notifica. | `main.dart` lee `SettingsProvider.modoOscuro` para cambiar el tema; `TasksScreen` lee la lista de `TaskProvider`. |
| `context.read<T>()` | En *callbacks* (`onPressed`, guardar) y en `initState` | Obtiene el provider **sin suscribirse**: sirve para ejecutar acciones. | `TaskFormScreen` llama a `agregar` o `editar` de `TaskProvider` al guardar. |

El flujo completo de una actualización es el siguiente:

```
Widget (acción del usuario)
   │  context.read<Provider>().metodo()
   ▼
Provider modifica su estado privado
   │  notifyListeners()   +   guarda en SharedPreferences / JSON
   ▼
Widgets que usan context.watch<Provider>() se reconstruyen
```

#### Prácticas aplicadas

- **Encapsulamiento:** `TaskProvider.tareas` y `HabitProvider.habitos` devuelven `List.unmodifiable(...)`. La interfaz no puede alterar las listas directamente; solo puede hacerlo a través de los métodos del provider (`agregar`, `editar`, `alternar`, `eliminar`, `completar`, etc.).
- **Estado derivado:** lo que se puede calcular no se guarda. `TaskProvider` calcula `pendientes` y `totalCompletadas`, y el modelo `Habit` calcula `currentStreak`, `longestStreak` y `last7Days` a partir de `fechasCompletadas`.
- **Estados de carga y error:** `WeatherProvider` y `LocationProvider` exponen `cargando` y `error`. `WeatherCard` los usa para mostrar un indicador de progreso, un mensaje de error con botón de reintento o los datos del clima.
- **Coordinación entre providers:** `WeatherCard` toma la posición de `LocationProvider` y con ella pide el clima a `WeatherProvider`. Además, `LocationProvider` reutiliza la consulta de GPS en curso (`_futureUbicacionEnCurso`) para no duplicarla cuando varios widgets piden la ubicación al mismo tiempo.
- **Liberación de recursos:** `LocationProvider` cancela su `StreamSubscription` de posición en `dispose()`, y `LocationPanel` detiene el rastreo en vivo al salir de la pantalla.

### 9.2 Estado local con StatefulWidget

Las pantallas y widgets con estado propio extienden `StatefulWidget` y modifican su estado con `setState`. Este estado vive únicamente mientras el widget está en pantalla.

| Widget | Estado local | Para qué sirve |
|---|---|---|
| `TasksScreen` | `_filtro` (todas / pendientes / completadas) | Guarda el filtro elegido en los `ChoiceChip`. La lista de tareas sigue viniendo de `TaskProvider`; la pantalla solo la filtra. |
| `TaskFormScreen` | `GlobalKey<FormState>`, `TextEditingController` de título y descripción, tarea que se está editando | Validación del formulario (título obligatorio, de 3 a 50 caracteres; descripción de hasta 200) y modo crear o editar. |
| `HabitFormScreen` | `GlobalKey<FormState>`, controladores de texto, `_nameLength`, `_hasPlace`, `_saving`, `_lat` y `_lng` | Contador de caracteres del nombre, activar o desactivar el lugar, deshabilitar el botón mientras se guarda y conservar las coordenadas obtenidas. |
| `SettingsScreen` | `_nombreCtrl`, `_radio` | `_radio` es el valor temporal mientras se mueve el *slider*; al soltarlo (`onChangeEnd`) se confirma en `SettingsProvider.cambiarRadio`. |
| `HabitDetailScreen` | `_dentroDeRango` | Indica si el usuario está dentro del radio del lugar del hábito. Lo actualiza el *callback* `onDentroDeRangoChanged` de `LocationPanel`. |
| `LocationPanel` | `_locationProvider`, `_ultimoDentroDeRango` | Inicia el rastreo en vivo en `initState`, lo detiene en `dispose` y evita avisar al padre si el resultado de rango no cambió. |
| `WeatherCard` | Sin variables propias | Usa `initState` para disparar la carga del clima una sola vez al aparecer. |

#### Ciclo de vida y buenas prácticas

- **`initState`:** inicializa controladores y lanza cargas iniciales (por ejemplo, `SettingsScreen` copia el nombre y el radio guardados, y `WeatherCard` pide el clima).
- **`dispose`:** libera los `TextEditingController` en los formularios y detiene el rastreo en vivo en `LocationPanel`.
- **`mounted`:** se verifica antes de usar `setState` o navegar después de una operación asíncrona (por ejemplo, al guardar un hábito o al recibir el resultado de rango del GPS).

#### Widgets sin estado propio

`OrganizaApp`, `HomeScreen`, `HabitsScreen`, `HabitCard`, `TaskTile`, `StreakBadge`, `PhotoGrid` y `UseLocationButton` son `StatelessWidget`. No guardan estado: muestran lo que reciben por parámetros o lo que leen de un provider con `watch`, y se reconstruyen cuando este cambia.

### 9.3 Cómo se combinan ambos tipos de estado

**Completar un hábito al aire libre.** La pantalla `HabitDetailScreen` combina estado local y global:

1. `LocationPanel` escucha a `LocationProvider` (global), calcula la distancia al lugar del hábito y la compara con el radio de `SettingsProvider` (global).
2. Cuando el usuario entra o sale del rango, `LocationPanel` avisa a la pantalla mediante `onDentroDeRangoChanged`, y esta guarda el resultado en `_dentroDeRango` (local).
3. La pantalla llama a `HabitProvider.motivoBloqueo(...)` con `_dentroDeRango` y la foto del día para decidir si habilita el botón **Completar**.
4. Al completar, `HabitProvider.completar` agrega la fecha, guarda y notifica.
5. `HomeScreen`, `HabitsScreen` y `HabitCard` se reconstruyen con la nueva racha, sin que nadie les avise de forma manual.

**Cambiar el modo oscuro.** `SettingsScreen` llama a `SettingsProvider.cambiarModoOscuro`, el provider notifica y `OrganizaApp` (que usa `watch` sobre ese valor) reconstruye `MaterialApp` con el tema oscuro o claro en toda la aplicación. La preferencia se guarda en `SharedPreferences`.

### 9.4 Justificación de las decisiones

- **Provider para lo compartido:** permite que varias pantallas lean y modifiquen los mismos datos sin pasarlos por parámetros de una pantalla a otra, y que los cambios se reflejen en todas a la vez.
- **`StatefulWidget` para lo temporal:** el filtro, los campos de un formulario o el valor de un *slider* no interesan fuera de su pantalla, por lo que subirlos a un provider solo agregaría complejidad.
- **Un provider por módulo:** cada integrante pudo trabajar su módulo (tareas, hábitos, ubicación, clima, ajustes) sin modificar el código de los demás.
- **Tamaño adecuado:** para una aplicación de este alcance, `provider` con `ChangeNotifier` resuelve el estado global con poco código y es una solución integrada en el ecosistema de Flutter.

## 10. Pantallas y navegación

### 10.1 Rutas nombradas

| Ruta | Pantalla | Notas |
|---|---|---|
| `/` | `HomeScreen` | Pantalla principal. |
| `/tareas` | `TasksScreen` | Lista de pendientes. |
| `/tarea-form` | `TaskFormScreen` | Formulario de tarea. |
| `/habitos` | `HabitsScreen` | Lista de hábitos. |
| `/habito-form` | `HabitFormScreen` | Formulario de hábito. |
| `/habito-detalle` | `HabitDetailScreen` | Recibe el **id del hábito** como argumento. |
| `/ajustes` | `SettingsScreen` | Configuración. |

### 10.2 Descripción de pantallas

| Pantalla | Contenido |
|---|---|
| `home_screen.dart` | Saludo, clima, pendientes de hoy y resumen de rachas. Usa `Text`, `Container`, `Row`, `Column`, `Image` e `Icon`. |
| `tasks_screen.dart` | Lista de tareas con `ListView`, filtros por estado (`ChoiceChip`), marcado como completada y eliminación deslizando (`Dismissible`). |
| `task_form_screen.dart` | Formulario con validación para crear y editar tareas. |
| `habits_screen.dart` | Lista de hábitos con su racha actual. |
| `habit_form_screen.dart` | Formulario con validación para crear hábitos y botón "Usar mi ubicación". |
| `habit_detail_screen.dart` | Recibe el hábito por argumento. Muestra la portada con `Stack`, el check-in por ubicación, el botón **Completar** y la galería de fotos. |
| `settings_screen.dart` | Cambio de tema y nombre del usuario. |

### 10.3 Flujo de navegación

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

## 11. Widgets reutilizables

| Widget | Contenido |
|---|---|
| `task_tile.dart` | Fila de una tarea con checkbox y animación al completarla; al tocarla se abre para editarla. |
| `habit_card.dart` | Tarjeta de hábito con su nombre, racha y estado del día; permite marcarlo o deshacerlo y eliminarlo deslizando (`Dismissible`) con confirmación. |
| `streak_badge.dart` | Indicador de racha con `AnimatedSwitcher`. |
| `photo_grid.dart` | `GridView` con las fotos de evidencia; al tocar una se amplía en un diálogo. |
| `location_panel.dart` | Ubicación en tiempo real y distancia al lugar del hábito. |
| `use_location_button.dart` | Botón "Usar mi ubicación": obtiene la ubicación actual y su dirección, y entrega latitud, longitud y dirección mediante un *callback*. |
| `weather_card.dart` | Tarjeta con el clima del día. |

## 12. Persistencia de datos

| Dato | Mecanismo | Archivo / clave |
|---|---|---|
| Tareas | Archivo JSON en la carpeta de la app (`path_provider`) | `tareas.json` |
| Hábitos | `SharedPreferences` (lista serializada como JSON) | Clave `habitos` |
| Fotos de evidencia | Copia del archivo a la carpeta de la app; en el hábito se guarda la ruta | `Habit.fotos` |
| Modo claro/oscuro, nombre del usuario, radio del check-in | `SharedPreferences` | Gestionado por `settings_provider.dart` |

Cada provider lee sus datos al iniciar y los guarda cada vez que cambian, por lo que la información se conserva al cerrar la aplicación. Las tareas completadas se eliminan automáticamente 24 horas después de completarse (`TaskProvider.limpiarCompletadas`, que se ejecuta al cargar la app).

## 13. Integración de cámara, GPS y APIs REST

### 13.1 Evidencia fotográfica

- El método `obtenerFoto()` de `habit_provider.dart` captura la imagen según la plataforma:
  - **Android:** cámara del dispositivo.
  - **Windows y Linux:** selector de archivos del equipo.
- La imagen se **copia a la carpeta de la app** y se guarda su ruta en `Habit.fotos`.
- Para completar un hábito se exige una **foto tomada el mismo día**: el nombre del archivo guarda el momento de captura (`<idHabito>_<milisegundos>.jpg`) y `HabitProvider.tieneFotoHoy` lo usa para validarlo.
- Las fotos se consultan en una galería por hábito (`photo_grid.dart`, `GridView`).

### 13.2 Check-in por ubicación

- `location_provider.dart` solicita los permisos de ubicación y obtiene la posición actual y en tiempo real con `geolocator`.
- Calcula la **distancia** entre el usuario y el lugar del hábito.
- La presencia se valida comparando esa distancia con el **radio del check-in**, configurable en Ajustes.
- Si el hábito es al aire libre y tiene lugar, el botón **Completar** solo se habilita cuando el usuario está dentro del radio; `HabitProvider.motivoBloqueo` indica qué falta (foto del día o estar en el lugar).
- `location_panel.dart` muestra la ubicación en tiempo real y la distancia al lugar.
- Al crear un hábito, el botón **"Usar mi ubicación"** toma la posición actual y la asocia al hábito.

### 13.3 APIs REST

| API | Propósito | Dónde se usa |
|---|---|---|
| **Nominatim** | Convertir coordenadas en dirección legible (`Habit.direccionDestino`). | `location_provider.dart` |
| **Open-Meteo** | Obtener el clima con las coordenadas del usuario. | `weather_provider.dart` → `weather_card.dart` |

Ambas se consumen con el paquete `http`.

## 14. División del trabajo

El trabajo se dividió **por funciones**: cada integrante es responsable de un módulo completo (modelo, lógica y pantallas), en lugar de repartir la misma cantidad de archivos a cada persona.

| Integrante | Módulo | Requisitos del PDF |
|---|---|---|
| **Persona 1** | Base de la app, rutas, tema, preferencias, tareas e inicio | 2, 3, 4, 5, 6, 7 |
| **Persona 2** | Hábitos, racha y animaciones | 1, 3, 5, 6 |
| **Persona 3** | Cámara, fotos y detalle del hábito | 4, 5, 8 |
| **Persona 4** | GPS, Nominatim y Open-Meteo | 9, 10 |

> _(Completar: nombre del integrante responsable de cada persona/módulo.)_

### 14.1 Persona 1 — Base de la app y tareas

Estructura que conecta la aplicación y módulo de pendientes.

- `main.dart`: `MultiProvider`, rutas nombradas y tema.
- Preferencias: `settings_provider.dart` y `settings_screen.dart` con `SharedPreferences`.
- Tareas: `task.dart`, `task_provider.dart`, `tasks_screen.dart`, `task_form_screen.dart` y `task_tile.dart`.
- Inicio: `home_screen.dart`, integrando los widgets de los demás módulos.
- Integró la documentación final del proyecto.

### 14.2 Persona 2 — Hábitos y racha

Lógica principal de los hábitos.

- Modelo y lógica: `habit.dart` (modelo con el cálculo de racha) y `habit_provider.dart` (crear, eliminar, completar y guardar los hábitos en `SharedPreferences`).
- Pantallas: `habits_screen.dart` y `habit_form_screen.dart` con validación.
- Widgets: `habit_card.dart`, `streak_badge.dart` y animaciones.

### 14.3 Persona 3 — Cámara y detalle del hábito

Evidencia fotográfica de los hábitos.

- Fotos: método `obtenerFoto()` en `habit_provider.dart` (cámara en Android, archivos del PC en Windows y Linux, copia a la carpeta de la app), en coordinación con la Persona 2.
- Detalle: `habit_detail_screen.dart` con `Stack`, botón Completar y `photo_grid.dart` (`GridView`).
- Integración: incorpora el `location_panel` de la Persona 4 en el detalle.

### 14.4 Persona 4 — Ubicación y APIs

Todo lo que usa GPS o conexión a internet.

- GPS: `location_provider.dart` con permisos, posición actual, posición en tiempo real y cálculo de distancia.
- Nominatim: conversión de coordenadas a dirección legible.
- Open-Meteo: `weather_provider.dart` y `weather_card.dart`.
- Widgets: `location_panel.dart` y `use_location_button.dart` (botón "Usar mi ubicación" del formulario de hábitos), en coordinación con la Persona 2.

## 15. Flujo de trabajo y control de versiones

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

## 16. Instalación y ejecución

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

## 17. Limitaciones y trabajo futuro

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

## 18. Conclusiones

Organiza-T integra en una sola aplicación multiplataforma una lista de pendientes y un seguimiento de hábitos con rachas respaldadas por evidencia real (foto y ubicación). El proyecto permitió aplicar los fundamentos de Dart, el diseño de interfaces con widgets, el manejo de estado con Provider, la navegación con rutas nombradas, la persistencia local de datos y la integración de cámara, GPS y APIs REST.

La organización modular (modelos, providers, pantallas y widgets) y la división del trabajo por funciones permitieron que cada integrante desarrollara su módulo en paralelo, con acuerdos iniciales claros sobre el modelo `Habit` y las rutas compartidas.
