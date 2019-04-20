Utilisez les *scripts* pour installer la dernière version directement à partir de ce dépôt (indépendamment de votre distribution) :

**REMARQUE:** Utilisez la même commande pour mettre à jour le thème des icônes.

### Dossier `root` (recommandé)

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | sh
```

### Dossier `home` pour GTK

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env DESTDIR="$HOME/.icons" sh
```

### Dossier `home` pour KDE

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env DESTDIR="$HOME/.local/share/icons" sh
```

### Systèmes \*BSD

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env DESTDIR="/usr/local/share/icons" sh
```

### Désinstaller

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env uninstall=true sh
```
