Helaas zijn de Snap-apps bijna niet compatibele meet enige pictogrammenthema's, omdat de pictogrammenpaden van Snap-apps hard gecodeerd zijn en hun `.desktop` bestanden niet worden gehost in de map `~/.local/share/applications` of `/usr/share/applications`.

Volg de instructies om het probleem op te lossen:

1. Maak:

```bash
# Kopieer alle `.desktop` bestanden van alle Snap-apps naar ~/.local/share/applications"
sudo cp /var/lib/snapd/desktop/applications/*.desktop ~/.local/share/applications
# Om de bestanden openbaar toegankelijk te maken
sudo chmod -R 777 ~/.local/share/applications
# Om de duplicaten te verwijderen
sudo rm /var/lib/snapd/desktop/applications/*.desktop
```

1. Ga naar de map `~/.local/share/applications`;
2. Open elk `.desktop` bestand van Snap-app met uw favoriete teksteditor en vervang het hard gecodeerd pad van `Icon` vor het gemakkelijke pad zonder extensie. Als u bijvoorbeeld Insomnia gebruikt:

```bash
# Vervang...
Icon=snap/icons/icon.png
# voor
Icon=insomnia
```

1. Voer de opdracht `update-desktop-database` uit in de terminal om de lijst van `.desktop` bestanden bij te werken.
