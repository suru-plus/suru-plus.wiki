Purtroppo le app create tramite Snap non sono supportate quasi da alcun tema di icone, perché le icone sono predefinite e i file di configurazione di *desktop* non sono ospitati nella cartella `~/.local/share/applications` o `/usr/share/applications`.

Per risolverlo, segui le istruzioni:

1. Fai:

```bash
# Copia tutti i file di configurazione di desktop di tutte le app create tramite Snap per la "~/.local/share/applications"
sudo cp /var/lib/snapd/desktop/applications/*.desktop ~/.local/share/applications
# Per rendere pubblicamente accessibili i file
sudo chmod -R 777 ~/.local/share/applications
# Per rimuovere i duplicati
sudo rm /var/lib/snapd/desktop/applications/*.desktop
```

2. Vai alla cartella `~/.local/share/applications`;
3. Apri ciascun file desktop dell'app Snap con il tuo editor di testo favorito e sostituisci il percorso codificato di `Icon=` per il percorso semplice senza estensione. Ad esempio, se utilizzi Insonnia:

```bash
# Sostituisci...
Icon=snap/icons/icon.png
# per
Icon=insomnia
```

4. Esegui il commando `update-desktop-database` nel terminale.
