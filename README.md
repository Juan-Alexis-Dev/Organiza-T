# Organiza-T ✅

Aplicación de organización personal para **Android, Windows y Linux**, hecha en Flutter. Combina una **lista de pendientes** con un **seguimiento de hábitos con racha**, en el que cada día cumplido se respalda con una **foto de evidencia** y, si el hábito está ligado a un lugar, con un **check-in por GPS**.

Proyecto final de la materia de Desarrollo Móvil, hecho en equipo de 4 personas con una rama de Git por módulo.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Provider](https://img.shields.io/badge/Estado-Provider-6DB33F)
![Plataformas](https://img.shields.io/badge/plataformas-Android%20%7C%20Windows%20%7C%20Linux-informational)

## Capturas

| Inicio | Pendientes | Hábitos | Detalle del hábito |
|---|---|---|---|
| ![Inicio](docs/capturas/inicio.jpeg) | ![Pendientes](docs/capturas/pendientes.jpeg) | ![Hábitos](docs/capturas/habitos.jpeg) | ![Detalle](docs/capturas/detalles.jpeg) |

## El problema

Muchas rutinas se abandonan porque marcar algo como cumplido no exige ningún compromiso. En Organiza-T los hábitos no se marcan a ciegas: para completarlos hace falta una foto tomada ese mismo día y, en los hábitos al aire libre, estar dentro del radio del lugar. Así la racha refleja un progreso real.

## Funcionalidades

- **Pendientes:** crear y editar tareas con validación, filtrarlas (todas, pendientes o completadas), completarlas y eliminarlas deslizando. Las completadas se borran solas a las 24 horas.
- **Hábitos con racha:** racha actual, racha más larga y cumplimiento de los últimos 7 días.
- **Evidencia fotográfica:** cámara en Android y selector de archivos en Windows y Linux, con una galería por hábito.
- **Check-in por ubicación:** compara en tiempo real la distancia al lugar del hábito con un radio configurable (100 m por defecto).
- **Clima del día** en la pantalla de inicio, según la ubicación del usuario.
- **Ajustes:** modo claro/oscuro, nombre del usuario y radio del check-in.

## Tecnologías

| Paquete | Uso |
|---|---|
| `provider` | Estado global, con un `ChangeNotifier` por módulo |
| `shared_preferences` | Preferencias y lista de hábitos |
| `path_provider` | Archivo `tareas.json` y copias de las fotos |
| `image_picker` | Cámara y selección de imágenes |
| `geolocator` | Permisos, posición en tiempo real y cálculo de distancia |
| `http` | Consumo de las APIs REST |

**APIs externas:** [Nominatim](https://nominatim.org/) (coordenadas → dirección legible) y [Open-Meteo](https://open-meteo.com/) (clima). Ninguna requiere clave.

## Arquitectura

```
Screens / Widgets  →  Providers (ChangeNotifier)  →  Models  →  Almacenamiento
   (interfaz)          (estado y lógica)            (datos)     (JSON / SharedPreferences)
```

```
lib/
├── main.dart     MultiProvider, rutas nombradas y tema
├── models/       Task y Habit (con el cálculo de racha)
├── providers/    settings, task, habit, location y weather
├── screens/      7 pantallas con rutas nombradas
└── widgets/      componentes reutilizables (tarjetas, racha, galería, ubicación, clima)
```

- **Un provider por módulo**, así cada integrante trabajó sin modificar el código de los demás.
- **Estado global con Provider** para lo que comparten varias pantallas, y **estado local con `setState`** para filtros, formularios y sliders.
- **Estado derivado:** la racha se calcula a partir de las fechas completadas, no se guarda.
- **Listas encapsuladas** (`List.unmodifiable`): la interfaz solo las cambia a través de los métodos del provider.

La documentación técnica completa está en [docs/Documentacion_Final_Organiza-T.md](docs/Documentacion_Final_Organiza-T.md).

## Cómo ejecutarlo

Requisitos: Flutter SDK con `flutter doctor` sin errores para la plataforma que vayas a usar.

```bash
git clone https://github.com/Juan-Alexis-Dev/Organiza-T.git
cd Organiza-T
flutter pub get

flutter run -d android    # o: -d linux / -d windows
flutter test              # pruebas automatizadas
```

En Android, la app pide permiso de **ubicación**. Clima y direcciones necesitan conexión a internet.

## Equipo

El trabajo se dividió **por funciones**: cada integrante fue responsable de un módulo completo (modelo, lógica y pantallas) en su propia rama.

| Integrante | Módulo | Rama |
|---|---|---|
| **Juan Alexis Martínez Morán** | Base de la app, rutas, tema, ajustes, tareas, inicio, integración y pruebas | `tareas` |
| **Luisa Xiomara Chávez Cano** | Hábitos, cálculo de racha y animaciones | `habitos` |
| **Mauricio Martínez Navarrete** | Cámara, fotos de evidencia y detalle del hábito | `camara` |
| **Ángel Iván Pintor Flores** | GPS, Nominatim y Open-Meteo | `ubicacion` |

## Mi contribución — Juan Alexis Martínez Morán

**Rol:** desarrollador de la base de la app, integrador y tester.

### Base de la app
- Creé el proyecto, la estructura de carpetas y las **rutas nombradas** con pantallas vacías, para que el equipo trabajara en paralelo desde el primer día.
- Configuré `MultiProvider`, el tema claro/oscuro y las preferencias con `SharedPreferences` (`settings_provider.dart`, `settings_screen.dart`).

### Módulo de pendientes e inicio
- Desarrollé el módulo de tareas completo: modelo `Task`, `task_provider.dart` con persistencia en `tareas.json`, lista con filtros, formulario con validación y `task_tile.dart`.
- Armé la **pantalla de inicio**, integrando la tarjeta del clima y el resumen de hábitos de los demás módulos.

### Integración y pruebas
- **Resolví los conflictos entre los módulos** cuando el código de cada integrante no coincidía o no funcionaba en conjunto: unifiqué nombres de funciones y rutas, y conecté pantallas que no se mostraban.
- **Probé la app** en Android, Windows y Linux, y corregí errores como un *stack overflow* en la pantalla del clima en Android y la compatibilidad de Gradle.
- Integré la documentación final del proyecto.
