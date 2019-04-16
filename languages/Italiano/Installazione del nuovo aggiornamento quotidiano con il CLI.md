Riceverai quotidianamente o settimanalmente gli ultimi *commit* direttamente da questo repository (indipendentemente dalla tua distribuzione). È importante osservare che la versione beta potrebbe mostrare instabilità, *bug* e qualcosa di rotto.

**OSSERVAZIONE:** Utilizzare lo stesso comando per aggiornare il tema di icone.

### Cartella `root` (raccomandata)

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta sh
```

### Cartella utente per GTK

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="$HOME/.icons" sh
```

### Cartella utente per KDE

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="$HOME/.local/share/icons" sh
```

### Sistemi \*BSD

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="/usr/local/share/icons" sh
```

### Disinstallazione

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env uninstall=true sh
```
