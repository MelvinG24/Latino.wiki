Para compilar Latino en ArchLinux y Manjaro, primero abrimos la consola (Terminal) y ejecutamos los siguientes comandos:

- `sudo pacman -Syu`
- `sudo pacman -S base-devel`

Una vez concluido esto, pasamos a instalar propiamente Latino en nuestro sistema

- `cd ~`
- `sudo git clone https://github.com/lenguaje-latino/latino-core`
- `cd latino-core`
- `sudo ./gcc_compilar.sh`

… y listo! para ejecutar Latino solo escribimos en nuestra terminal el comando latino