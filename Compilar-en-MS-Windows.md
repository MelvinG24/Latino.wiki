### A continuación se presentarán los pasos a seguir para compilar Latino en MS-Windows.

La forma más fácil de compilar latino en Windows es la siguiente:

Tener instalado **CMake** y **visual Studio**.

* Enlace para descargar CMake: [aquí](https://github.com/Kitware/CMake/releases/download/v3.18.1/cmake-3.18.1-win64-x64.msi)
* Enlace para descargar Visual Studio: [aquí](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16)
  - (Si se quiere compilar Latino en **Win-7**, se recomienda descargar la versión **VS-2017**, ya que es la última versión con el SDK para Windows 7)
  - Visual Studio 2017 y posteriores se pueden descargar desde [aquí](https://visualstudio.microsoft.com/vs/older-downloads/).
* Cuando se esté instalando Visual Studio, se tiene que **seleccionar** los paquetes de **Desktop development win C++** para ser instalados.

Una vez tengas todo instalado, solo descargas el repositorio de GitHub y con CMake creas una **solución(proyecto)** para Visual Studio. Esta solución la puedes crear dentro de la carpeta del repositorio en una carpeta a la que puedes llamar "build"

ya cuando tengas la solución creada, ejecutas el archivo **latino.sln** que esta dentro de la carpeta que acabaste de crear llamada "build"

Cuando abre Visual Studio tendremos a nuestro lado un panel llamado **Solution Explorer** ahí damos clic derecho a la solución llamada **latino** y seleccionas la primera opción la cual es "Build" y ¡listo!

En caso de no producirse ningún error, la compilación estaría guardada en la siguiente dirección:

**C:\tu-direccion-al-repositorio\Latino\build\src\Debug\latino.exe**