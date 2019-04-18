Verwende die Scripts, um die neueste Version (unabhängig von deiner Distribution) direkt aus diesem Repository zu installieren:

**MERKEN:** Verwende den gleichen Befehl, um das Icons-Thema zu aktualisieren.

### Verzeichnis ROOT (empfohlen)

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | sh
```

### Verzeichnis HOME für GTK

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env DESTDIR="$HOME/.icons" sh
```

### Verzeichnis HOME für KDE

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env DESTDIR="$HOME/.local/share/icons" sh
```

### Systemen \*BSD

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env DESTDIR="/usr/local/share/icons" sh
```

### Deinstallieren

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env uninstall=true sh
```
