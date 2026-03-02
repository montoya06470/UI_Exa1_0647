# myapp
Prompt: Crear una aplicación móvil de tres pantallas en Flutter para una cafetería ficticia llamada "Caffenio".
Objetivo: Crear una aplicación móvil de tres pantallas en Flutter para una cafetería ficticia llamada "Caffenio". La aplicación debe tener una navegación clara, un diseño consistente y utilizar imágenes de una fuente externa.
Boceto: ![alt text](image-2.png)

Especificaciones Generales:

Estructura de archivos:

Crea un archivo principal lib/main.dart.
Crea una carpeta lib/mispantallas/.
Dentro de lib/mispantallas/, crea tres archivos: Inicio.dart, pantalla2.dart, y pantalla3.dart.
Navegación:

En main.dart, configura MaterialApp para usar rutas nombradas:
/ debe apuntar a la pantalla Inicio.
/pantalla2 debe apuntar a la pantalla Pantalla2.
/pantalla3 debe apuntar a la pantalla Pantalla3.
Implementa un BottomNavigationBar que sea visible en las tres pantallas.
Diseño y Estilo Consistente (para las 3 pantallas):

AppBar:

Color de fondo: Rojo Caffenio, con el código hexadecimal #C42831.
Título: El texto "CAFFENIO", en mayúsculas, color blanco y FontWeight.bold.
Acciones (derecha): Un único IconButton con un icono de campana (Icons.notifications_outlined) de color blanco.
BottomNavigationBar:

Debe tener 4 elementos (BottomNavigationBarType.fixed).
Iconos y etiquetas:
Inicio: Icons.home
Promos: Icons.favorite
Menú: Icons.list_alt
Perfil: Icons.person_outline
Color del ítem seleccionado: Rojo Caffenio (#C42831).
Color del ítem no seleccionado: Gris.
El currentIndex debe corresponder a la pantalla activa.
Contenido Específico por Pantalla:

1. Pantalla de Inicio (lib/mispantallas/Inicio.dart): * El AppBar y BottomNavigationBar deben seguir el diseño consistente. * El cuerpo de la pantalla debe tener un Padding de 16.0. * En la parte superior, muestra el texto "Andrea Montoya" con fontSize: 18 y fontWeight: FontWeight.bold. * Debajo del nombre, implementa una Row que contenga: * Un TextField para búsqueda con el hintText "Buscar productos..." y un icono de lupa (Icons.search) al inicio. * Un IconButton con el icono de filtro (Icons.filter_list). * Debajo de la barra de búsqueda, muestra una GridView con crossAxisCount: 2. * La GridView debe mostrar 6 imágenes (Card con Image.network) obtenidas de la siguiente URL, cambiando el número del 1 al 6: https://raw.githubusercontent.com/montoya06470/Imagenes-para-flutter-6to-I-fecha-11-feb-2026/refs/heads/main/AnyConv.com__cof{index}.jpg

2. Pantalla de Promociones (lib/mispantallas/pantalla2.dart): * El AppBar y BottomNavigationBar deben seguir el diseño consistente. * El cuerpo debe ser un SingleChildScrollView. * En la parte superior, muestra una imagen grande (banner) usando la URL: https://raw.githubusercontent.com/montoya06470/Imagenes-para-flutter-6to-I-fecha-11-feb-2026/refs/heads/main/AnyConv.com__grancof1.jpg * Debajo de la imagen, muestra el texto "¡Nueva Promoción!" centrado y en negrita. * Debajo del título, agrega un párrafo de texto descriptivo. * Al final, incluye un ElevatedButton con el texto "OK" que, al ser presionado, cierre esta pantalla (Navigator.pop).

3. Pantalla de Menú (lib/mispantallas/pantalla3.dart): * El AppBar y BottomNavigationBar deben seguir el diseño consistente. * En la parte superior del cuerpo, muestra una imagen grande (banner) usando la URL: https://raw.githubusercontent.com/montoya06470/Imagenes-para-flutter-6to-I-fecha-11-feb-2026/refs/heads/main/AnyConv.com__grancof2.jpg * Debajo del banner, usa una ListView para mostrar los elementos del menú. * Cada elemento del menú debe ser una Card que contenga una Row. El diseño es: * Izquierda: Una Column con el título del producto (negrita) y una descripción. * Derecha: Una ClipRRect con la imagen del producto. * Crea al menos dos elementos en la lista con los siguientes datos: * Item 1: Título: "Café del Día", Descripción: "Nuestro café de grano recién molido...", Imagen: .../AnyConv.com__cof1.jpg * Item 2: Título: "Kafé Global", Descripción: "Una mezcla especial de la casa...", Imagen: .../AnyConv.com__cof2.jpg
A new Flutter project.
Imágenes (Android):
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-3.png)
Imágenes (Web):
![alt text](image-4.png)
![alt text](image-5.png)
![alt text](image-6.png)

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
