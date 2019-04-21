* `alternative-icon.sh` – laat u het alternatieve pictogram wijzigen;
* `build_color_folders.sh` – genereert nieuwe mappenkleuren;
* `build_gradient_folders.sh` – vervangt de kleurengradiënt van mappen:
  * De standaardmap ist `folder-discodingo`;
  * Herinner `discodingo` te kopiëren, uit de map `folders`, op deze repository, naar een nieuwe safe map. In de safe map kunt u de gradiëntkleuren vervangen;
  * Erna, gebruik KRename om `discodingo` met uw nieuwe naam te hernoemen. Sommige pictogrammen zullen worden kapot, maar u kunt het corrigeren met behulp van de opdracht in de terminal: `rename -s 'discodingo' -- 'uw_nieuwe_naam' *.svg`;
* `ffsvg.sh PATH...` – vindt, corrigeert en reinigt SVG-bestanden;
* `_clean_attrs.sed` – verwijdert ongebruikte attributen en attributen met standaardwaarden van elementen in SVG-bestanden (deel van `ffsvg.sh`);
* `_clean_style_attr.sed` – verwijdert ongebruikte eigenschappen en eigenschappen met standaardwaarden uit stijlattributen in SVG-bestanden (deel van `ffsvg.sh`);
* `_fix_color_scheme.sh FILE...` – zoekt in de SVG-bestanden naar bepaalde kleuren en vervangt deze door de overeenkomstige stylesheetklasse. Corrigeert een kleurenschema na Inkscape (deel van `ffsvg.sh`);
* `_scour.sh FILE...` – Wrapper-klasse Scour (deel van `ffsvg.sh`);
* `_svgo.yml` – de configuratie van [SVGO](https://github.com/svg/svgo) (deel van `ffsvg.sh`).

**Merk op dat SVGO meer wordt aanbevolen dan Scour. U moet SVGO eerder met `npm` installeren.**

## Nuttige snippets

Optimaliseer en repareer SVG-bestanden die zijn toegevoegd of gewijzigd maar niet naar de repository zijn verzonden (aanbevolen)

```
git status --porcelain | awk '/A|M/{print $2}' | xargs ./tools/ffsvg.sh
```
