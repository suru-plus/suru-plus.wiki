- [Firefox](#firefox)
- [Alternatief pictogram](#alternatief-pictogram)
- [Bestandsbeheerder-pictogram](#bestandsbeheerder-pictogram)

### Firefox

1. Ga naar de map `/usr/share/applications/`;
2. Ga naar de `.desktop` bestand van de app Firefox;
3. Open de bestand met uw favoriete teksteditor;
4. Vind `Icon=` en vervang het door een van de drie alternatieven: `Icon=firefox` of `Icon=firefox-mozilla` of `Icon=firefox-traditional`. Sla het op.

### Alternatief pictogram

1. Open de terminal en voer de opdracht `cd ~/Suru++/apps/scalable/` uit;
2. Om te downloaden en op te slaan in deze map, voert u het *script* uit:

   ```
   wget https://raw.githubusercontent.com/suru-plus/suru-plus/master/tools/alternative-icon.sh
   ```

3. Maak het uitvoerbaar en vertrouwd:

   ```
   chmod a+x alternative-icon.sh
   ```

4. Voer het *script* uit:

   ```
   ./alternative-icon.sh
   ```

   U zult gevraagd worden, bijvoorbeeld:


	```bash
	~/alt-icon.sh
	=> Oude symbolische link
	user.svg
	=> Nieuwe symbolische link
	user-alt1.svg
	```

	Als u niet van dit alternatief houdt en een andere wilt proberen, voer dan uit:

	```bash
	=> Oude symbolische link
	user-alt1.svg
	=> Nieuwe symbolische link
	user-alt2.svg
	```

### Bestandsbeheerder-pictogram

1. Ga naar de map `/usr/share/applications`, bijvoorbeeld, als u het standaardpictogram van Nautilus wilt wijzigen, uw favoriete bestandsbeheerder, vind `nautilus.desktop`;
2. Voer als `sudo` uit en vervang `Icon=` door een van deze:

 * `Icon=file-manager`
 * `Icon=caja`
 * `Icon=nautilus`
 * `Icon=nemo`
 * `Icon=spacefm-find`
 * `Icon=thunar`

Herinner dat als u een nieuwe bijwerking van uw systeem installeert, zullen deze `.desktop` bestanden terugkeren naar de originele pictogramnaam. Verplaats ze naar `~./local/share/applications`. Merk op dat na de *upgrade* van uw systeem, het automatisch de `.desktop` bestanden in de `/usr/share/applications` zal toevoegen, dus u moet ze weer verwijderen.
