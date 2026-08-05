# Guía para usar Regolith y WSL juntos

## Cómo instalar regolith-i3 en WSL2

### 1. Instalar WSL2 con Ubuntu
```shell
wsl.exe --install
```
Puedes seguir este [tutorial](https://docs.microsoft.com/en-us/windows/wsl/install-win10) para más detalles.

### 2. Instalar Vcxsrv (servidor X para Windows)
Sigue este enlace de Sourceforge: [Vcxsrv](https://sourceforge.net/projects/vcxsrv/).

### 3. Instalar Regolith (https://regolith-linux.org/)
En WSL, ejecuta los siguientes comandos:
```shell
sudo add-apt-repository ppa:regolith-linux/release
sudo apt install regolith-desktop-standard
```

### 4. Crear archivos de inicio
- Copia la carpeta `wsl/scripts` en tu directorio de inicio de Linux (WSL).
- Copia el archivo `windows/wslup.vbs` en la ubicación deseada.
- Modifica el archivo `Linux.Ink` para que apunte al archivo `wslup.vbs`.

### 5. Configurar WSL2
Es necesario desactivar la función WSLg, que es la integración oficial para ejecutar aplicaciones gráficas de Linux en Windows.
Al desactivarla, podremos utilizar el servidor X que acabamos de instalar en lugar de WSLg.
Para ello, copia el archivo `windows/.wslconfig` en tu directorio de usuario de Windows.

### 6. Configurar Vcxsrv para DPI (pantallas de alta resolución)
Si has activado la opción de DPI (escalado de pantalla) en Windows debido a una pantalla de alta resolución, es necesario desactivarla para la aplicación Vcxsrv.
Esto resolverá el problema de desenfoque en Vcxsrv.
Abre el panel de propiedades de la aplicación vcxsrv.exe y modifícala como se muestra en la imagen:
![Hola](vcxsrv.png)

### 7. Configurar Regolith
Puedes ajustar el escalado de DPI según tus preferencias en el archivo Xresources.
Copia la carpeta `wsl/regolith/config/regolith` en `~/.config/`.
Para aplicar el tema personalizado de Regolith Github-dark, coloca la carpeta `wsl/regolith/styles/github-dark` en `/etc/regolith/styles`.

### 8. ¡Todo listo!
Así es como debería verse el resultado:
![Imagen](expectations.png)
