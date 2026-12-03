# DAKAR 3D — NDIAYE DIGITAL

Une expérience web immersive pour découvrir Dakar, au Sénégal, depuis un téléphone ou un ordinateur.

## Accès au site

- **Accueil / carte interactive :** https://ameth9ndiaye535-a11y.github.io/senegal-3d/
- **Visite architecturale 3D :** https://ameth9ndiaye535-a11y.github.io/senegal-3d/architecture.html

## Fonctionnalités

### Carte de Dakar
- Carte interactive MapLibre GL centrée sur la presqu'île de Dakar.
- Vue inclinée, navigation, zoom et bâtiments extrudés en 3D lorsque les données cartographiques les fournissent.
- Repères urbains : Plateau, Médina, Gorée, Mamelles, Ngor, Almadies, Yoff, Sandaga et Place du Souvenir.
- Sélection des 19 communes de la Ville de Dakar avec recentrage de la carte.
- Mise en page responsive pour mobile et ordinateur.

### Architecture immersive
- Villa contemporaine conceptuelle construite en 3D dans le navigateur avec Three.js.
- Déplacement de caméra synchronisé avec le défilement de la page.
- Présentation par chapitres : façade, terrasse, piscine et vision architecturale.
- Modèle de démonstration, pas une maquette d'un bâtiment réel.

## Publication automatique

Le dépôt est publié avec GitHub Pages par le workflow `.github/workflows/pages.yml`. Chaque mise à jour de la branche `main` déclenche une publication. Le workflow peut également être lancé manuellement depuis l'onglet **Actions**.

## Sources et limites à connaître

- La carte utilise MapLibre GL JS et le style vectoriel public OpenFreeMap, alimenté par des données OpenStreetMap.
- Les bibliothèques, polices, cartes et tuiles nécessitent une connexion internet.
- Les bâtiments 3D dépendent du niveau de zoom et de la disponibilité des données dans la zone.
- Les centres des communes et les repères sont indicatifs. Ils ne constituent pas des limites administratives officielles.
- Les descriptions des communes sont synthétiques. Pour une cartographie administrative de référence, il faudra intégrer des limites géographiques officielles vérifiées.

## Technologies

HTML, CSS, JavaScript, MapLibre GL JS et Three.js.
