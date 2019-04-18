Du erhältst täglich oder wöchentlich die neuesten Commits direkt aus diesem Repository (unabhängig von deiner Distribution). Es ist wichtig zu merken, dass die Betaversion einige Instabilitäten, Fehler und kaputt etwas hat.

**MERKEN:** Verwende den gleichen Befehl, um das Icons-Thema zu aktualisieren.

### Verzeichnis ROOT (empfohlen)

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta sh
```

### Verzeichnis HOME für GTK

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="$HOME/.icons" sh
```

### Verzeichnis HOME für KDE

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="$HOME/.local/share/icons" sh
```

### Systemen \*BSD

``` TAG=beta
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="/usr/local/share/icons" sh
```

### Deinstallieren

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env uninstall=true sh
```
