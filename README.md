# 🗡️ Shadowhunters Flutter App

Aplicación móvil **simulada** desarrollada con **Flutter** y **Dart**, inspirada en la serie *Shadowhunters*. Presenta contenido visual de la serie (personajes, runas e imágenes) en una interfaz móvil.

> ⚠️ Proyecto con fines educativos y de práctica. No está afiliado ni respaldado por los creadores de la serie; las imágenes y marcas pertenecen a sus respectivos propietarios.

## 📌 Descripción

El proyecto sirve como ejercicio de desarrollo de interfaces con Flutter: navegación entre pantallas, uso de recursos multimedia (imágenes y GIFs) y organización de una app basada en widgets.

## ✨ Características

- Interfaz móvil construida con widgets de **Material Design**.
- Galería de recursos temáticos: personajes, runas y fondos.
- Soporte para imágenes estáticas y **GIFs animados**.
- Estructura estándar de Flutter, lista para extender con nuevas pantallas.

## 🏗️ Estructura del proyecto

| Carpeta / Archivo | Descripción |
|---|---|
| `lib/` | Código fuente de la aplicación (Dart). |
| `assets/` | Imágenes y GIFs utilizados en la app. |
| `android/` | Configuración de la plataforma Android. |
| `test/` | Pruebas de la aplicación. |
| `pubspec.yaml` | Dependencias y declaración de assets. |
| `analysis_options.yaml` | Reglas de análisis estático y buenas prácticas. |

## 🛠️ Tecnologías

- Flutter
- Dart (SDK `>=2.12.0 <3.0.0`)
- Material Design / `cupertino_icons`
- `flutter_lints`

## 🚀 Cómo ejecutarlo

1. Instala [Flutter](https://docs.flutter.dev/get-started/install) y verifica el entorno:
```bash
   flutter doctor
```
2. Clona el repositorio:
```bash
   git clone https://github.com/Astra-Dev01/ShadowhuntersFlutterApp.git
   cd ShadowhuntersFlutterApp
```
3. Descarga las dependencias:
```bash
   flutter pub get
```
4. Ejecuta en un emulador o dispositivo:
```bash
   flutter run
```

> Nota: el proyecto usa una versión antigua del SDK de Dart (2.x). Si usas una versión reciente de Flutter, puede requerir ajustes de compatibilidad.

## 🔮 Posibles mejoras

- Conectar la app a una API para datos reales de la serie.
- Fichas detalladas por personaje y secciones de episodios.
- Gestión de estado (Provider, Bloc o Riverpod).
- Migrar a null safety y a versiones actuales de Flutter.
- Pruebas de widgets y mejoras de accesibilidad.

## 👤 Autor

Desarrollado por [Astra-Dev01](https://github.com/Astra-Dev01).
