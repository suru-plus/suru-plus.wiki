Comme l’AppImageLauncher est installé, si vous cliquez sur une AppImage, elle est automatiquement intégrée au dossier `~/Applications` et les fichiers `.desktop` sont automatiquement créés dans le dossier `~/local/share/applications`. Mais si vous modifiez l’un des fichiers `.desktop` de l’application d’AppImage pour corriger le chemin de l’icône, AppImageLauncher restaura automatiquement le fichier `.desktop` au fichier originel et nouvellement le chemin de l’icône codé en dur. Il supprime également l’option `StartupWMClass`. Nous vous recommandons de supprimer `AppImageLauncher`.

1. Supprimez `appimagelauncher` dans le terminal ;
2. Créez `~/Applications/AppImages/`, déplacez toutes les AppImages vers ce dossier. Rendez toutes les AppImages exécutables et fiables :

```bash
chmod a+x *.AppImage
```

3. Redémarrez ;
4. Créz les fichiers `/.desktop` fichiers manuellement dans le dossier `~/.local/share/applications`. Ne vous oubliez d’ajouter l’option `StartupWMClass` ou l’icône sera inconnue ou moche. Le fichier `.desktop`, par exemple, `ColourPicker.desktop`, devrait être ainsi :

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

Et lancez la commande  `update-desktop-database` dans le terminal.

**Tuyaux**

1. Pour découvrir le prénom de l’option `StartupWMClass`, par exemple,
  * Voyez en gras : <b><code>ColorPicker</b>.AppImage</code> ;
  * Si cela ne fonctionne pas, vous devez décompresser l’AppImage pour découvrir le prénom du *shell* `bin` ;
  * Si cela ne fonctionne pas encore, vérifiez le prénom du titre dans le panneau lorsque vous ouvrez l’application d’AppImage.
2. Si vous êtes étranger et souhaitez commenter et nommer dans votre langue maternelle, vous pouvez ajouter, par exemple, `Comment[en_GB]`, `GenericName[en_GB]`, `Keywords[en_GB]`, `X-GNOME-FullName[en_GB]`. Si en espagnol, ce serait `[es]`, et en espagnol du Mexique, `[es_MX]`.
3. Les prénoms des AppImages doivent rester originels, mais si vous voulez renommer, vous êtes libre, mais pour le nom de l’option `StartupWMClass`, vous devez mettre le prénom originel de cette AppImage comme indiqué dans l'élément 1 ci-dessus.
