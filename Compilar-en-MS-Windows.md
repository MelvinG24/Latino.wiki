## Pasos para compilar Latino en MS-Windows.

Tener instalado **CMake** y **visual Studio**.

| Programa | Enlace de descarga |
| --- | --- |
| CMake | [Descargar versión 3.18.1](https://github.com/Kitware/CMake/releases/download/v3.18.1/cmake-3.18.1-win64-x64.msi) |
| Visual Studio | [Descargar versión 2019](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16) |
> Para **Windows 7**, se recomienda VS-2017, el cual se puede descargar desde [aquí](https://visualstudio.microsoft.com/vs/older-downloads/).

* Cuando se esté instalando Visual Studio, se tiene que **seleccionar** los paquetes de **Desktop development win C++** para ser instalados.

![](https://github.com/MelvinG24/Latino/blob/master/.readme/wiki_imgs/DesktopDevelopment.png)

1. Una vez tengas todo instalado, solo descargas el repositorio de GitHub.

1. Con CMake creas una **solución(proyecto)** para Visual Studio.
   > Esta solución la puedes crear dentro de la carpeta del repositorio en una carpeta a la que puedes llamar "build".

1. ya cuando tengas la solución creada, ejecutas el archivo **latino.sln** que esta dentro de la carpeta que acabaste de crear llamada "build"

1. Cuando abre Visual Studio tendremos a nuestro lado un panel llamado **Solution Explorer** ahí damos clic derecho a la solución llamada **latino** y seleccionas la primera opción la cual es "Build" y ¡listo!

1. En caso de no producirse ningún error, la compilación estaría guardada en la siguiente dirección:
   > **C:\tu-direccion-al-repositorio\Latino\build\src\Debug\latino.exe**