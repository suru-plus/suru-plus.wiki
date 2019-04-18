- [Firefox](#firefox)
- [Alternative icon](#alternative-icon)
- [Icono del Gestor de Archivos](#icono-del-gestor-de-archivos)

### Firefox

1. Va a la carpeta `/usr/share/applications/`;
2. Va al archivo `.desktop` de la aplicación Firefox;
3. Abre el archivo con tu editor de texto favorito;
4. Encuentra la opción `Icon=` y reemplázala por una de tres alternativas: `Icon=firefox` o `Icon=firefox-mozilla` o `Icon=firefox-traditional`. Guárdalo. 

### Alternative icon

1. Abre la terminal y ejecuta `cd ~/Suru++/apps/scalable/`;
2. Para descargar y guardar dentro de esta carpeta, ejecuta el *script*:

   ```
   wget https://raw.githubusercontent.com/suru-plus/suru-plus/master/tools/alternative-icon.sh
   ```

3. Hazlo ejecutable y confiable:

   ```
   chmod a+x alternative-icon.sh
   ```

4. Ejecuta el *script*:

   ```
   ./alternative-icon.sh
   ```

   Si te preguntará, por ejemplo:

	```bash
	~/alt-icon.sh
	=> Viejo enlace simbólico
	user.svg
	=> Nuevo enlace simbólico
	user-alt1.svg
	```

	Si no te gusta una alternativa y quieres probar otra, ejecuta como:

	```bash
	=> Viejo enlace simbólico
	user-alt1.svg
	=> Nuevo enlace simbólico
	user-alt2.svg
	```

### Icono del Gestor de Archivos

1. Va a la carpeta `/usr/share/applications`, por ejemplo, si quieres cambiar el ícono predeterminado de Nautilus, tu gestor de archivos favorito, encuentra `nautilus.desktop`;
2. Ejecuta como `sudo` y cambia `Icon=` para cualquiera de estas:

 * `Icon=file-manager`
 * `Icon=caja`
 * `Icon=nautilus`
 * `Icon=nemo`
 * `Icon=spacefm-find`
 * `Icon=thunar`

Recuerda que si instalas una nueva actualización de tu sistema, estos archivos `.desktop` volverán al nombre del icono original. Ponlos en la `~./local/share/applications`. Ten en cuenta que después de la actualización de tu sistema, agregará automáticamente los archivos `.desktop` en la `/usr/share/applications`, por eso, deberás eliminarlos nuevamente.