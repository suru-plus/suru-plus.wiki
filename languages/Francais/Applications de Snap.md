Malheureusement, les applications de Snap ne sont presque pas compatibles avec les thèmes des icônes, parce que les chemins des icônes des applications de Snap sont codés en dur et leurs fichiers `.desktop` ne sont pas dans le dossier `~/.local/share/applications` ou `/usr/share/applications`.

Pour le résoudre, veuillez suivre les instructions :

1. Do:

```bash
# Copiez tous les fichiers `.desktop` de toutes les applications de Snap dans « ~/.local/share/applications »
sudo cp /var/lib/snapd/desktop/applications/*.desktop ~/.local/share/applications
# Pour rendre les fichiers accessibles au public
sudo chmod -R 777 ~/.local/share/applications
# Pour supprimer les duplications
sudo rm /var/lib/snapd/desktop/applications/*.desktop
```

2. Allez au dossier `~/.local/share/applications`;
3. Ouvrez chaque `.desktop` de l’application Snap avec votre éditeur de texte favori et modifiez le chemin durement codé de `Icon` en chemin simple sans extension. Par exemple, si vous utilisez Insomnia :

```bash
# Remplacez ...
Icon=snap/icons/icon.png
# pour
Icon=insomnia
```

4. Lancez la commande `update-desktop-database` dans le terminal pour mettre à jour la liste d’applications.
