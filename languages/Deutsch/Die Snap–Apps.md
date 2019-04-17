Leider die von Snap-Apps fast kompatibel mit keinen Ikonenthemen sind, da die Iconspfade der Snap-Apps fest einprogrammiert werden und ihre Dateien `.desktop` nicht gehostet werden im Ordner  `~/.local/share/applications` oder `/usr/share/applications`.

Um dies aufzuklären, folge bitte den Anweisungen:

1. Mache:

```bash
# Kopiere alle Dateien `.desktop` aller Snap-Apps zum Ordner "~/.local/share/applications"
sudo cp /var/lib/snapd/desktop/applications/*.desktop ~/.local/share/applications
# Um die Dateien öffentlich zugänglich zu werden
sudo chmod -R 777 ~/.local/share/applications
# Um die Duplikate zu löschen
sudo rm /var/lib/snapd/desktop/applications/*.desktop
```

2. Gehe zum Ordner `~/.local/share/applications`;
3. Öffne jede Datei `.desktop` der Snap-App mit deinem liebstem Texteditor und ändere den fest einprogrammierten Pfad von `Icon=` in den einfachen Pfad ohne Dateinamenserweiterung. Wenn du beispielsweise Insomnia verwendest:

```bash
# Ersetze...
Icon=snap/icons/icon.png
# für
Icon=insomnia
```

4. Führe `update-desktop-database` aus auf dem Terminal, um die Liste der Dateien `.desktop` zu aktualisieren.
