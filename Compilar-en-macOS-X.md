## A continuación se presentarán los pasos a seguir para compilar Latino en macOS X.

La forma más fácil de compilar latino en macOS es la siguiente:

Tener instalado **CMake** y **Xcode**.

| Programa | Enlace de descarga |
| --- | --- |
| macOS | ^10.7 |
| CMake | [Descargar versión 3.13](https://github.com/Kitware/CMake/releases/download/v3.13.4/cmake-3.13.4-Darwin-x86_64.dmg) |
| Xcode | [Descargar ^Xcode 4](https://developer.apple.com/download/more/) |
* Para descargar Xcode desde la página de Apple se requiere una cuenta de developer, la cual se puede crear desde [aquí](https://appleid.apple.com/account?appId=632&returnUrl=https%3A%2F%2Fdeveloper.apple.com%2Fdownload%2Fmore%2F)
---
> Si se quiere compilar Latino en **macOS X 10.7**, se recomienda descargar la versión **CMake 1.13**, ya que es la última versión con soprte parar **Xcode 4**.
---

1. Una vez tengas todo instalado, solo descargas el repositorio de GitHub y con CMake creas una **solución(proyecto)** para Xcode. Esta solución la puedes crear dentro de la carpeta del repositorio en una carpeta a la que puedes llamar "build"

1. Ya cuando tengas la solución creada, ejecutas el archivo **latino.xcodeproj** que esta dentro de la carpeta que acabaste de crear llamada "build"

1. Cuando abre Xcode tendremos a nuestro lado un panel llamado **Solution Explorer** ahí damos clic derecho a la solución llamada **latino** y seleccionas la primera opción la cual es "Build" y ¡listo!

1. En caso de no producirse ningún error, la compilación estaría guardada en la siguiente dirección:

> **C:\tu-direccion-al-repositorio\Latino\build\src\Debug\latino.exe**