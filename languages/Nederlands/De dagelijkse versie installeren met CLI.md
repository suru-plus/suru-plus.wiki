U zult dagelijks of wekelijks de laatste *commits* rechtstreeks vanuit deze repository (onafhankelijk van uw distributie) ontvangen. Het is belangrijk om te zien dat de bètaversie mogelijk onstabiliteit, fouten en iets kapot vertoont.

**AANDACHT:** Gebruik dezelfde opdracht om het pictogramenthema bij te werken.

### Map `root` (aanbevolen)

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta sh
```

### Map `home` voor GTK

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="$HOME/.icons" sh
```

### Map `home` voor KDE

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="$HOME/.local/share/icons" sh
```

### Systemen \*BSD 

``` TAG=beta
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="/usr/local/share/icons" sh
```

### Deïnstallatie

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env uninstall=true sh
```
