Desafortunadamente, las aplicaciones de Snap no son compatibles con la mayoría de los temas de los íconos, porque las rutas de los íconos de las aplicaciones de Snap están duramente codificadas y sus archivos `.desktop` no están alojados en la carpeta `~/.local/share/applications` o `/usr/share/applications`.

Para resolverlo, por favor sigue las instrucciones:

1. Haz:

```bash
# Copie todos los archivos `.desktop` de todas las aplicaciones de Snap para "~/.local/share/applications"
sudo cp /var/lib/snapd/desktop/applications/*.desktop ~/.local/share/applications
# Para que los archivos sean de acceso público y editables
sudo chmod -R 777 ~/.local/share/applications
# Para eliminar los duplicados
sudo rm /var/lib/snapd/desktop/applications/*.desktop
```

2. Va a la carpeta `~/.local/share/applications`;
3. Abre cada archivo `.desktop` de aplicación de Snap con tu editor de texto favorito y modifica la ruta duramente codificada de `Icon=` para la ruta simple sin extensión. Por ejemplo, si usas Insomnia:

```bash
# Reemplaza...
Icon=snap/icons/icon.png
# por
Icon=insomnia
```

4. Ejecuta `update-desktop-database` para actualizar la lista de archivos `.desktop` en la terminal.
