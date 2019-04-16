Utilizza lo *script* per installare la versione stabile e ufficiale più recente direttamente da questo repository (indipendentemente dalla tua distribuzione):

**OSSERVAZIONE:** Utilizzare lo stesso comando per aggiornare il tema di icone.

### Cartella `root` (raccomandata)

```bash
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | sh
```

### Cartella utente per GTK

```bash
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env DESTDIR="$HOME/.icons" sh
```

### Cartella utente per KDE

```bash
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env DESTDIR="$HOME/.local/share/icons" sh
```

### Sistemi \*BSD

```bash
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env DESTDIR="/usr/local/share/icons" sh
```

### Disinstallazione

```bash
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env uninstall=true sh
```
