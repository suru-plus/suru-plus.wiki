Con AppImageLauncher instalado, si haces un clic en una AppImage, ella es integrada automáticamente a la `~/Applications`, y los archivos de escritorio son creados automáticamente en la `~/local/share/applications`. Pero si modifica uno de los archivos de `.desktop` de la aplicación AppImage para corregir la ruta del icono, AppImageLauncher revierte automáticamente el archivo `.desktop` al original y mantiene nuevamente la ruta del icono duramente codificada. También elimina la opción `StartupWMClass`. Te recomendamos eliminar `AppImageLauncher`.

1. Elimina `appimagelauncher` en la terminal;
2. Crea `~/Applications/AppImages/`, pon todas las AppImages para esta carpeta. Haz que todas las AppImages sean ejecutables y confiables:

```bash
chmod a+x *.AppImag
```

1. Reinicia;
2. Crea los archivos `.desktop` manualmente en la carpeta `~/.local/share/applications`. No te olvides de añadir la opción `StartupWMClass` o el icono será no reconocido o feo. El archivo `.desktop`, por ejemplo, `ColourPicker.desktop`, debería ser así: 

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

Y ejecuta el comando

**Sugerencias**

1. Para descubrir el nome de la `StartupWMClass`, por ejemplo,
  * Ve en negrita: <b><code>ColorPicker</b>.AppImage</code>;
  * Si no funciona, necesitas extraer AppImage para descubrir el nombre del shell `bin`;
  * Si aún no funciona, verifica el nombre del título en el panel cuando abres la aplicación AppImage.
2. Si eres extranjero y deseas comentar y nombrar en tu idioma nativo, puedes agregar, por ejemplo, `Comment[en_GB]`, `GenericName[en_GB]`, `Keywords[en_GB]`, `Name[en_GB]` y `X-GNOME-FullName[en_GB]`. Se para español de España, sería `[es]`, y para español de México, sería `[es_MX]`.
3. Los nombres de las AppImage deben permanecer originales, pero si deseas cambiar el nombre, eres libre, pero para el nombre de la `StartupWMClass`, debes poner el nombre original de esa AppImage como ves en el elemento 1.
