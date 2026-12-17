# Noticias_Vd.Rs.Semanal_Revista

![Android](https://img.shields.io/badge/Plataforma-Android-3DDC84?logo=android&logoColor=white) ![Kotlin](https://img.shields.io/badge/Lenguaje-Kotlin-7F52FF?logo=kotlin&logoColor=white) ![XML](https://img.shields.io/badge/Interfaces-XML-orange) ![Gradle](https://img.shields.io/badge/Build-Gradle-02303A?logo=gradle)

## Descripción

Proyecto académico de aplicación móvil Android desarrollado en Android Studio con Kotlin y layouts XML. Su propósito es implementar una estructura de navegación entre diferentes interfaces, incluyendo Inicio, Clientes, Detalle del cliente, Productos, Noticias UTEQ, Revistas UTEQ, Videos UTEQ y TikTok UTEQ.

La aplicación utiliza un menú lateral (Navigation Drawer), una barra de herramientas y un grafo de navegación para organizar el acceso a las distintas pantallas.

## Tecnologías utilizadas

- **Android Studio:** entorno de desarrollo.
- **Kotlin:** lógica de la aplicación y comportamiento de las pantallas.
- **XML:** diseño de interfaces, menús y recursos.
- **Android Fragments y Navigation:** organización y navegación entre pantallas.
- **Gradle (Kotlin DSL):** configuración y compilación del proyecto.

## Estructura del proyecto

```text
Noticias_Vd.Rs.Semanal_Revista/
├── .gitignore
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── local.properties                 # Archivo local: NO subir a GitHub
├── README.md
├── docs/
│   └── imagenes/
│       ├── diseno/
│       └── interfaces/
├── gradle/
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
└── app/
    ├── build.gradle.kts
    ├── proguard-rules.pro
    └── src/
        ├── main/
        │   ├── AndroidManifest.xml
        │   ├── java/
        │   │   └── com/
        │   │       └── example/
        │   │           └── navviewt2026/
        │   │               ├── ClientesFragment.kt
        │   │               ├── DetalleFragment.kt
        │   │               ├── HomeFragment.kt
        │   │               ├── MainActivity.kt
        │   │               ├── NoticiasFragment.kt
        │   │               ├── ProductosFragment.kt
        │   │               ├── RevistasFragment.kt
        │   │               ├── TikTokFragment.kt
        │   │               └── VideosFragment.kt
        │   └── res/
        │       ├── drawable/
        │       │   ├── header_uteq.png
        │       │   ├── ic_home.xml
        │       │   ├── ic_inventory.xml
        │       │   ├── ic_launcher_background.xml
        │       │   ├── ic_launcher_foreground.xml
        │       │   ├── ic_noticias.xml
        │       │   ├── ic_person.xml
        │       │   ├── ic_revistas.xml
        │       │   ├── ic_tiktok.xml
        │       │   ├── ic_videos.xml
        │       │   └── me.png
        │       ├── layout/
        │       │   ├── activity_main.xml
        │       │   ├── fragment_clientes.xml
        │       │   ├── fragment_detalle.xml
        │       │   ├── fragment_home.xml
        │       │   ├── fragment_noticias.xml
        │       │   ├── fragment_productos.xml
        │       │   ├── fragment_revistas.xml
        │       │   ├── fragment_tiktok.xml
        │       │   ├── fragment_videos.xml
        │       │   └── nav_header.xml
        │       ├── menu/
        │       │   ├── drawer_menu.xml
        │       │   └── toolbar_menu.xml
        │       ├── mipmap-anydpi-v26/
        │       │   ├── ic_launcher.xml
        │       │   └── ic_launcher_round.xml
        │       ├── mipmap-mdpi/
        │       ├── mipmap-hdpi/
        │       ├── mipmap-xhdpi/
        │       ├── mipmap-xxhdpi/
        │       ├── mipmap-xxxhdpi/
        │       ├── navigation/
        │       │   └── nav_graph.xml
        │       ├── values/
        │       │   ├── colors.xml
        │       │   ├── strings.xml
        │       │   └── themes.xml
        │       ├── values-night/
        │       │   └── themes.xml
        │       └── xml/
        ├── androidTest/
        │   └── java/
        │       └── com/example/navviewt2026/
        └── test/
            └── java/
                └── com/example/navviewt2026/
```

## Componentes principales

| Componente | Función |
|---|---|
| `MainActivity.kt` | Controla la actividad principal y coordina la navegación. |
| `AndroidManifest.xml` | Declara los componentes, permisos y configuración general. |
| `activity_main.xml` | Define la estructura visual de la interfaz principal. |
| Fragments de Kotlin | Gestionan la lógica y las interacciones de cada sección. |
| Layouts de los Fragments | Definen el diseño visual de cada pantalla. |
| `navigation/nav_graph.xml` | Define los destinos y acciones de navegación. |
| `menu/` | Define las opciones e iconos de los menús. |
| `app/build.gradle.kts` | Configura dependencias, SDK y parámetros de compilación. |

## 1. Imágenes referentes al diseño de la interfaz

Las siguientes capturas presentan los componentes utilizados durante el desarrollo en Android Studio, en el orden del documento de referencia.

### Imagen 1. MainActivity.kt

Controla el menú principal y coordina la navegación entre las interfaces.

<p align="center">
  <img src="docs/imagenes/diseno/01-main-activity.jpg" alt="Código MainActivity en Android Studio" width="900">
</p>

### Imagen 2. AndroidManifest.xml

Declara los componentes, permisos y configuraciones generales de la aplicación.

<p align="center">
  <img src="docs/imagenes/diseno/02-android-manifest.jpg" alt="Archivo AndroidManifest.xml" width="900">
</p>

### Imagen 3. activity_main.xml

Define la estructura y distribución visual de la interfaz principal.

<p align="center">
  <img src="docs/imagenes/diseno/03-activity-main.png" alt="Diseño de la actividad principal" width="900">
</p>

### Imagen 4. Fragments de Kotlin

Gestionan la lógica, el comportamiento y las interacciones de cada sección.

<p align="center">
  <img src="docs/imagenes/diseno/04-fragments-kotlin.png" alt="Clases Kotlin de los Fragments" width="299">
</p>

### Imagen 5. Layouts de los Fragments

Definen el diseño visual y la distribución de los elementos de cada sección.

<p align="center">
  <img src="docs/imagenes/diseno/05-layouts-fragments.png" alt="Archivos XML de las interfaces" width="302">
</p>

### Imagen 6. Navigation

El archivo `nav_graph.xml` organiza los destinos y las transiciones entre Fragments.

<p align="center">
  <img src="docs/imagenes/diseno/06-navigation.jpg" alt="Grafo de navegación" width="900">
</p>

### Imagen 7. Menús

Los archivos `drawer_menu.xml` y `toolbar_menu.xml` definen las opciones e iconos del menú lateral y de la barra de herramientas.

<p align="center">
  <img src="docs/imagenes/diseno/07a-drawer-menu.jpg" alt="Diseño del menú lateral" width="900">
  <img src="docs/imagenes/diseno/07b-toolbar-menu.png" alt="Diseño del menú de la barra de herramientas" width="900">
</p>

## 2. Imágenes referentes a las interfaces ya terminadas

Las siguientes capturas muestran el resultado visual de las interfaces y su organización dentro de la aplicación.

### Imagen 1. Interfaz principal

Menú lateral con las opciones de navegación y pantalla de inicio.

<p align="center">
  <img src="docs/imagenes/interfaces/01a-menu-lateral.jpg" alt="Menú lateral UTEQ" width="260">
  <img src="docs/imagenes/interfaces/01b-inicio.png" alt="Pantalla de inicio" width="260">
</p>

### Imagen 2. Clientes y detalle del cliente

Pantalla de clientes con el botón Ver Detalles y pantalla de detalle del cliente.

<p align="center">
  <img src="docs/imagenes/interfaces/02a-clientes.jpg" alt="Pantalla Clientes" width="260">
  <img src="docs/imagenes/interfaces/02b-detalle-cliente.png" alt="Pantalla Detalle del cliente" width="260">
</p>

### Imagen 3. Productos

Pantalla correspondiente a la sección Productos.

<p align="center">
  <img src="docs/imagenes/interfaces/03-productos.png" alt="Productos" width="280">
</p>

### Imagen 4. Noticias UTEQ

Interfaz destinada a la sección de noticias UTEQ.

<p align="center">
  <img src="docs/imagenes/interfaces/04-noticias.png" alt="Noticias UTEQ" width="280">
</p>

### Imagen 5. Revistas UTEQ

Interfaz destinada a la sección de revistas UTEQ.

<p align="center">
  <img src="docs/imagenes/interfaces/05-revistas.png" alt="Revistas UTEQ" width="280">
</p>

### Imagen 6. Videos UTEQ

Interfaz destinada a la sección de videos UTEQ.

<p align="center">
  <img src="docs/imagenes/interfaces/06-videos.png" alt="Videos UTEQ" width="280">
</p>

### Imagen 7. TikTok UTEQ

Interfaz destinada a la sección de TikTok UTEQ.

<p align="center">
  <img src="docs/imagenes/interfaces/07-tiktok.png" alt="TikTok UTEQ" width="280">
</p>

## Instalación y ejecución

1. Clonar o descargar el repositorio desde GitHub.
2. Abrir la carpeta del proyecto en Android Studio mediante **Open**.
3. Sincronizar el proyecto con Gradle e instalar los componentes del SDK que solicite el IDE.
4. Seleccionar un emulador Android o conectar un dispositivo con depuración USB habilitada.
5. Ejecutar la aplicación mediante **Run**.

> No subir `local.properties` al repositorio. Verificar que esté excluido en `.gitignore`.

## Alcance del proyecto

Las evidencias muestran el diseño de las pantallas y la navegación entre ellas. No se documenta una integración con APIs, bases de datos ni reproducción de contenido multimedia en línea.

## Autor

**Jehiel Rodríguez** — Proyecto académico de desarrollo de aplicaciones móviles.
