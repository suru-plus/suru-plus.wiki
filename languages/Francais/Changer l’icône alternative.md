- [Firefox](#firefox)
- [Icône alternative](#ic%C3%B4ne-alternative)
- [Icône du gestionnaire de fichiers](#ic%C3%B4ne-du-gestionnaire-de-fichiers)

### Firefox

1. Allez au dossier `/usr/share/applications/` ;
2. Allez au fichier `.desktop` de l’application Firefox ;
3. Ouvrez-le avec votre éditeur de texte favori ;
4. Recherchez `Icon` et remplacez-la par l'une des trois alternatives suivantes : `Icon=firefox` ou `Icon=firefox-mozilla` ou `Icon=firefox-traditional`. Sauvegarde-le.

### Icône alternative

1. Ouvrez le terminal et lancez la commande `cd ~/Suru++/apps/scalable/` ;
2. Pour télécharger et sauvegarder dans ce dossier-ci, lancez le *script* :

   ```
   wget https://raw.githubusercontent.com/suru-plus/suru-plus/master/tools/alternative-icon.sh
   ```

3. Rendez-le exécutable et fiable :

   ```
   chmod a+x alternative-icon.sh
   ```

4. Lancez le *script* :

   ```
   ./alternative-icon.sh
   ```

   Vous serez demandé, par exemple :


	```bash
	~/alt-icon.sh
	=> Vieux lien symbolique
	user.svg
	=> Nouveau lien symbolique
	user-alt1.svg
	```

	Si vous n'aimez pas cette alternative-ci et souhaitez en essayer une autre, lancez :

	```bash
	=> Vieux lien symbolique
	user-alt1.svg
	=> Nouveau lien symbolique
	user-alt2.svg
	```

### Icône du gestionnaire de fichiers

1. Allez au dossier `/usr/share/applications`, par exemple, se vous voulez modifier l’icône par défaut du Nautilus, votre gestionnaire de fichiers favori, trouvez le fichier `nautilus.desktop` ;
2. Lancez comme `sudo` et remplacez l’`Icon=` par l’une de cettes :

 * `Icon=file-manager`
 * `Icon=caja`
 * `Icon=nautilus`
 * `Icon=nemo`
 * `Icon=spacefm-find`
 * `Icon=thunar`

N’oubliez pas que si vous installez une nouvelle mise à jour de votre système, ces fichiers `.desktop` restaureront le prénom originel de l'icône. Déplacez-les vers `~./local/share/applications`. Notez qu’après la mise à niveau de votre système, il ajoutera automatiquement les fichiers `.desktop` dans `/usr/share/applications`. Vous devez donc les supprimer nouvellement.
