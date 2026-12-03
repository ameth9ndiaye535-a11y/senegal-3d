# DAKAR 3D — NDIAYE DIGITAL

Expérience web immersive dédiée à Dakar, avec carte inclinable, bâtiments 3D lorsque les données cartographiques les fournissent, repères urbains et navigation parmi les 19 communes de la Ville de Dakar.

## Aperçu
- Interface responsive noir et or.
- Carte interactive MapLibre GL centrée sur Dakar.
- Vue inclinée et bâtiments extrudés en 3D à partir des données vectorielles disponibles.
- Repères : Plateau, Médina, Gorée, Mamelles, Ngor, Almadies, Yoff, Sandaga et Place du Souvenir.
- Sélection des 19 communes de la Ville de Dakar et recentrage de la carte.
- Déploiement statique sur GitHub Pages.

## Publication
Dans GitHub : **Settings → Pages → Build and deployment → Source → GitHub Actions**. Le workflow `.github/workflows/pages.yml` publiera ensuite le site à chaque mise à jour de la branche `main`.

URL attendue : https://ameth9ndiaye535-a11y.github.io/senegal-3d/

## Sources cartographiques et limites
La carte utilise MapLibre GL JS et le style vectoriel public OpenFreeMap (données OpenStreetMap). La disponibilité des bâtiments 3D dépend du niveau de zoom et des données fournies par la source. Les coordonnées des repères et des centres de communes sont indicatives ; elles ne représentent pas des limites administratives officielles. Les limites communales précises pourront être ajoutées avec un jeu de données géographiques officiel vérifié.

Les bibliothèques cartographiques et les tuiles nécessitent une connexion internet.
