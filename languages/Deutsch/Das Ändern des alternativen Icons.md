- [Firefox](#firefox)
- [Alternatives Icon](#alternatives-icon)
- [Dateiverwaltung-Icon](#dateiverwaltung-icon)

### Firefox

1. Gehe zum Ordner `/usr/share/applications/`;
2. Gehe zur Datei `.desktop` von Firefox;
3. Öffne die Datei mit deinem liebstem Texteditor;
4. Finde `Icon=` und ersetze es durch eine von drei Alternativen: `Icon=firefox` oder `Icon=firefox-mozilla` oder `Icon=firefox-traditional`. Speicher dies.

### Alternatives Icon

1. Öffne das Terminal und führe `cd ~/Suru++/apps/scalable/` aus;
2. In diesem Ordner herunter, Um das Script in herunterzuladen und speichern, führe auf dem Terminal aus:

   ```
   wget https://raw.githubusercontent.com/suru-plus/suru-plus/master/tools/alternative-icon.sh
   ```

3. Mache es ausführbar und vertrauenswürdig:

   ```
   chmod a+x alternative-icon.sh
   ```

4. Führe das Script aus:

   ```
   ./alternative-icon.sh
   ```

   Du wirst gefragt, zum Beispiel:

	```bash
	~/alt-icon.sh
	=> Alte symbolische Verknüpfung
	user.svg
	=> Neue symbolische Verknüpfung
	user-alt1.svg
	```

	Wenn du diese Alternative magst und eine andere probieren möchtest, führe so aus:

	```bash
	=> Alte symbolische Verknüpfung
	user-alt1.svg
	=> Neue symbolische Verknüpfung
	user-alt2.svg
	```

### Dateiverwaltung-Icon

1. Gehe zum Ordner `/usr/share/applications`, zum Beispiel, wenn du das Standard-Icon von Nautilus, dein liebster Dateiverwaltung, ändern möchtest, finde `nautilus.desktop`;
2. Führe wie `sudo` aus und ersetze die Option `Icon=` durch eine dieser:

 * `Icon=file-manager`
 * `Icon=caja`
 * `Icon=nautilus`
 * `Icon=nemo`
 * `Icon=spacefm-find`
 * `Icon=thunar`

Merke, dass wenn du ein neues Update deines Systems installierst, diese Dateien `.desktop` werden neu mit dem originalem Namen geändert. Stelle sie zum Ordner `~./local/share/applications`. Beobachte dass, beim Upgrade deines Systems, es wird automatisch die Dateien `.desktop` zum `/usr/share/applications` hinzufügen, damit du neu sie löschen musst.
