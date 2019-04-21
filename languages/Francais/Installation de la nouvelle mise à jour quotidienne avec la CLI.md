Vous recevrez quotidiennement ou hebdomadairement les derniers *commits* directement à partir de ce dépôt (indépendamment de votre distribution). Il est important de noter que la version bêta peut montrer une certaine instabilité, des *bogues* et quelque chose de cassé.

**REMARQUE:** Utilisez la même commande pour mettre à jour le thème des icônes.

### Dossier `root` (recommandé)

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta sh
```

### Dossier `home` pour GTK

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="$HOME/.icons" sh
```

### Dossier `home` pour KDE

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="$HOME/.local/share/icons" sh
```

### Systèmes \*BSD

``` TAG=beta
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="/usr/local/share/icons" sh
```

### Désinstaller

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env uninstall=true sh
```
