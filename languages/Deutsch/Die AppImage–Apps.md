Mit installiertem AppImageLauncher, du klickst auf ein AppImage, es wird automatisch in `~/Applications` integriert, und Dateien `.desktop` werden automatisch in  `~/local/share/applications` erstellt. Aber wenn du jedoch eine der Dateien `.desktop` einer App AppImage modifizierst, um den Icon-Pfad zu korrigieren, setzt AppImageLauncher die Datei `.desktop` automatisch auf den originalen Iconsnam zurück und fest programmiert den Icon-Pfad ein wieder. Es löscht auch die vermisste Option `StartupWMClass`. Wir empfehlen dir, `AppImageLauncher` zu löschen.

1. Lösche `appimagelauncher` auf dem Terminal;
2. Erstelle `~/Applications/AppImages/`, stelle alle AppImages in diesem Ordner. Mache alle AppImages ausführbar und vertrauenswürdig:

```bash
chmod a+x *.AppImage
```

3. Reboote;
4. Erstelle manuell die Dateien `.desktop` in dem Ordner `~/.local/share/applications`. Vergiss nicht die Option `StartupWMClass` hinzuzufügen, da das Icon nicht erkannt wird oder unschön ist. Die Datei `.desktop`, zum Bespiel, `ColourPicker.desktop`, sollte so sein:

```
[Desktop Entry]
Categories = Graphics;
Comment = A minimal but complete color picker
Comment[en_GB] = A minimal but complete colour picker
Exec = $HOME/Applications/AppImages/ColorPicker.AppImages
GenericName = Color Picker
GenericName[en_GB] = Colour Picker
Icon = colorpicker
Keywords = colorpicker; color-picker
Keywords[en_GB] = colourpicker; colour-picker
# MimeType = application/illustrator; application/pdf;
Name = Color Picker
Name[en_GB] = Colour Picker
StartupNotify = true
StartupWMClass = ColorPicker
Terminal = false
Type = Application
Version = 1.0
# X-AppImage-Version = 9.0
X-Ayatana-Desktop-Shortcuts = Color Picker
X-GNOME-FullName = Minimal Color Picker
X-GNOME-FullName[en_GB] = Minimal Colour Picker
X-DBUS-ServiceName = ColorPicker
```

Und führe den Befehl `update-desktop-database` aus auf dem Terminal.

**Tipps**

1. Um zu wissen, welcher Name von `StartupWMClass` beispielsweise ist,
  * Siehe der Name fett geschrieben: <b><code>ColorPicker</b>.AppImage</code>;
  * Wenn es nicht funktioniert, musst du AppImage entpacken, um den Namen der Shell `bin` zu ermitteln.
  * Wenn es noch nicht funktioniert, kontrolliere den Titelnamen in der Taskleiste, wenn du die AppImage-App öffnest.
2. Wenn du Ausländer bist und kommentieren und nennen in deiner Muttersprache wünschen, kannst du, zum Beispiel, `Comment[de_DE]`, `GenericName[de_DE]`, `Keywords[de_DE]`, `Name[de_DE]` und `X-GNOME-FullName[de_DE]` hinzufügen. Wenn für Spanisch, würd es `[es]` sein, und für Spanisch von Mexiko, würd es `[es_MX]` sein.
3. Die AppImage-Namen sollten original bleiben, aber wenn du umbenennen möchtest, bist Sie frei, aber für den Namen der Option `StartupWNClass`, musst du den originalen Namen dieses AppImage behalten wie in Element 1 oben.
