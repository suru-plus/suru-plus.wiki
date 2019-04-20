Recibirás diariamente o semanalmente los últimos *commits* directamente de este repositorio (independientemente de tu distribución). Es importante observar que la versión beta puede mostrar algo de inestable, errores y algo roto.

**NOTA:** Usa el mismo comando para actualizar el tema del iconos.

### Directorio `root` (recomendado)

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta sh
```

### Directorio `home` para GTK

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="$HOME/.icons" sh
```

### Directorio `home` para KDE

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="$HOME/.local/share/icons" sh
```

### Sistemas \*BSD

``` TAG=beta
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="/usr/local/share/icons" sh
```

### Desinstallación

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env uninstall=true sh
```
