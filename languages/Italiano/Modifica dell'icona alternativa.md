- [Firefox](#firefox)
- [Alternative icon](#alternative-icon)
- [File manager icon](#file-manager-icon)

### Firefox

1. Vai alla `/usr/share/applications/`;
2. Trova il file di configurazione di *desktop* `Firefox`;
3. Apri il file con il tuo editore di testo favorito;
4. Trova l'opzione `Icon=...` e sostituiscila con una di tre alternative: `Icon=firefox` o `Icon=firefox-20` o `Icon=firefox-mozilla`. Salvalo.

### Icona alternativa

1. Apri il terminale ed esegui`cd ~/Suru++/apps/scalable/`;
2. Dentro questa cartella, scarica e salva lo *script* nel terminale:

   ```
   wget https://raw.githubusercontent.com/suru-plus/suru-plus/master/tools/alternative-icon.sh
   ```

3. Rendilo eseguibile e affidabile:

   ```
   chmod a+x alternative-icon.sh
   ```

4. ESegui lo *script*:

   ```
   ./alternative-icon.sh
   ```

   Ti verrà chiesto, ad esempio:


	```bash
	~/alt-icon.sh
	=> Vecchio collegamento simbolico
	user.svg
	=> Nuovo collegamento simbolico
	user-alt1.svg
	```

	Se non te la piace e ne vuoi l'altra, esegui così:

	```bash
	=> Vecchio collegamento simbolico
	user-alt1.svg
	=> Nuovo collegamento simbolico
	user-alt2.svg
	```

### Icona di gestore dei file

1. Vai alla cartella `/usr/share/applications`, ad esempio, se vuoi cambiare l'icona predefinita di Nautilus, il tuo gestore dei file preferitor, trovi `nautilus.desktop`
2. Esegui come `sudo` e sostituisci `Icon=` con una di esse:

 * `Icon=file-manager`
 * `Icon=caja`
 * `Icon=nautilus`
 * `Icon=nemo`
 * `Icon=spacefm-find`
 * `Icon=thunar`

Ricorda che se installi un nuovo aggiornamento del tuo sistema, questi file di configurazione di *desktop* torneranno al nome dell'icona originale. Muovile alla cartella `~./local/share/applications`. Osservi che dopo l'aggiornamento del tuo sistema, aggiungerà automaticamente i file configurazione di *desktop* alla `/usr/share/applications`, quindi dovrai rimuoverli nuovamente.
