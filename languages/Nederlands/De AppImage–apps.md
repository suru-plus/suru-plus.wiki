Als AppImageLauncher is geïnstalleerd en u klikt op een AppImage, wordt deze automatisch geïntegreerd in `~/Applications` en worden `.desktop` bestanden automatisch gemaakt in `~/local/share/applications`. Maar als u een van het door AppImage-app `.desktop` bestand wijzigt om het pictogrampad te corrigeren, wordt het `.desktop` bestand automatisch door het AppImageLauncher teruggekeerd op het origineel en wordt het pictogrampad opnieuw hard gecodeerd. Het verwijdert ook de optie `StartupWMClass`. We raden u aan om `AppImageLauncher` te verwijderen.

1. Verwijd `appimagelauncher` in de terminal;
2. Maak `~/Applications/AppImages/`, verplaats alle AppImages naar deze map. Maak alle uitvoerbare en vertrouwde AppImages:

```bash
chmod a+x *.AppImage
```

3. Herstart;
4. Maak de `.desktop` bestanden handmatig in de map `~/.local/share/applications`. Vergeet niet om de optie `StartupWMClass` toe te voegen of het pictogram zal niet-erkend of lelijk zijn. Het `.desktop` bestand, bijvoorbeeld `ColourPicker.desktop`, zou moeten zijn:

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

En voer `update-desktop-database` uit.

**Tips**

1. Om te weten welke naam van de optie `StartupWMClass`, bijvoorbeeld,
  * Zie in vet: <b><code>ColorPicker</b>.AppImage</code>;
  * Als het niet werkt, moet u de AppImage uitpakken om de `bin` shell-naam te weten;
  * Als het nog niet werkt, controleer dan de titelnaam in het paneel wanneer u de AppImage-app opent.
2. Als u buitenlander bent en commentaar en een naam in uw moedertaal wilt, kunt u bijvoorbeeld `Comment[en_GB]`, `GenericName[en_GB]`, `Keywords[en_GB]`, `Name[en_GB]` and `X-GNOME-FullName [en_GB]` toevoegen. Als voor het Spaans is, zou het `[es]` zijn, en voor het Spaans uit Mexico, `[es_MX]`.
   1. Nederlands uit Nederland: `[nl_NL];
   2. Nederlands uit België: `[nl_BE];
3. De AppImage-namen moeten origineel blijven, maar als u de naam wilt wijzigen, bent u crij, maar voor de naam van de optie `StartupWMClass`, moet u de originele naam van die AppImage plaatsen, zoals in item 1 hierboven.
