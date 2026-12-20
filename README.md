# Évolution du prix des carburants

Page web qui montre l'évolution du prix du gazole, du SP95-E10 et du SP98 dans les stations-service de France métropolitaine. Elle s'appuie sur les [données ouvertes de prix-carburants.gouv.fr](https://www.prix-carburants.gouv.fr/rubrique/opendata/), sous Licence Ouverte 2.0.

La page est publiée sur GitHub Pages : https://planification-ecologique.github.io/evol-prix-carburants/

Elle n'est pas destinée à l'indexation par les moteurs de recherche (`noindex, nofollow` dans `site/index.html`, et `site/robots.txt` qui interdit l'exploration).

- Carburants : gazole, SP95-E10, SP98, côte à côte dans le graphique et les tableaux (une courbe et une colonne par carburant). La carte montre un carburant à la fois (petit sélecteur sur la carte, gazole par défaut). Chacun est calculé séparément, avec les mêmes règles.
- Période : date de début et date de fin libres depuis le 1er janvier 2025 (par défaut les 7 derniers jours), avec des raccourcis 48 h, 7 jours, 3 mois. Points horaires sur les 3 derniers jours, journaliers sinon.
- Échelles : France, région, département, station (cliquables sur la carte).
- Indicateur affiché : prix médian, avec une courbe et un tableau de synthèse. Le prix moyen est aussi calculé, mais il est actuellement masqué dans la page.
- Tableau des stations (hors échelle station) : stations actives en fin de période, stations avec un prix au début et à la fin, et baisses d'au moins 0,05 €, 0,10 €, 0,15 € et 0,20 €.
- Carte colorée selon l'évolution sur la période : vert quand le prix baisse, rouge quand il monte ; la couleur est d'autant plus foncée que l'écart est grand.

## Fonctionnement

- `pipeline/build.py` télécharge les flux XML (archives annuelles, année en cours, jours récents, flux instantané). Il en extrait les prix de chaque carburant suivi (liste `FUELS`), puis calcule des fichiers JSON statiques : `_site/data/meta.json` (commun) et, dans `_site/data/<carburant>/`, les agrégats par zone sur deux grilles, chaque jour à minuit depuis 2025 et chaque heure sur 3 jours (`series.json`), la liste des stations avec leur dernier prix (`stations.json`), et le prix de chaque station à chaque point (`prix-jour.bin`, `prix-heure.bin`, entiers 16 bits compressés en deflate brut, sans extension .gz que certains pare-feu bloquent). La page découpe dans ces grilles la période choisie.
- `site/` contient la page (HTML, CSS, JS sans étape de build, avec Leaflet et Chart.js chargés depuis un CDN).
- `.github/workflows/update.yml` recalcule les données (planning GitHub Actions, deux créneaux par heure) et publie le site sur GitHub Pages. Pour l'activer : Settings › Pages › Source : **GitHub Actions**.

Les hypothèses de calcul sont détaillées en bas de la page.

## Nettoyage des données

- Prix hors de la plage 1 à 3 €/L écartés ; doublons (même station, même horodatage) supprimés.
- Un prix non mis à jour depuis plus de 30 jours n'est plus compté.
- Fautes de saisie écartées : un ou deux prix qui s'écartent d'au moins 0,30 € du prix précédent et que la station corrige dans les 72 heures par un prix plus proche du prix précédent (par exemple 2,25 € → 1,25 € → 2,25 €, ou 2,36 € → 2,99 € → 2,30 €) ; et prix inférieur de plus de 0,50 € à la médiane nationale du jour. La station garde son prix valide précédent.
- Ruptures du carburant et fermetures : la station n'est pas comptée pendant ces périodes (balises `rupture` et `fermeture` des flux, et ruptures en cours du flux instantané). Sans date de fin, la période s'arrête au prix suivant publié par la station.
- Dernier point : seules les stations qui affichent un prix pour ce carburant dans le flux instantané sont comptées (même périmètre que l'export officiel de data.economie.gouv.fr).
- Stations sans coordonnées valides : comptées dans les statistiques, absentes de la carte.

## Audit de la qualité des données

`.github/workflows/audit.yml` (lancement manuel, ou à chaque push sur une branche `claude/audit-…`) recalcule les données, puis `pipeline/audit.py` (un passage par carburant, `--fuel`) relit les mêmes flux et refait toute la chaîne de calcul avec une implémentation indépendante. Il compare le résultat aux fichiers publiés, à l'export officiel de data.economie.gouv.fr et aux prix hebdomadaires publiés par le ministère (gazole seulement pour l'instant). Le rapport s'affiche dans le résumé de l'exécution (onglet Actions).

## En local

Le calcul de la page n'a besoin que de numpy. Shapely sert à l'audit (contrôle des positions des stations).

```bash
pip install numpy
python pipeline/build.py --out _site/data   # nécessite un accès à donnees.roulez-eco.fr
cp site/* _site/ && python -m http.server -d _site
```

Test sans réseau, sur un flux synthétique :

```bash
pip install numpy shapely
python tests/make_fixture.py /tmp/fixture.xml
python pipeline/build.py --local-xml /tmp/fixture.xml --out /tmp/out/data --now 2026-11-02T14:00 --no-geojson --dump-events '/tmp/events-{fuel}.npz'
python pipeline/audit.py --fuel e10 --local-xml /tmp/fixture.xml --data /tmp/out/data --events /tmp/events-e10.npz
```
