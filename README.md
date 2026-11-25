# Potentiel PV hivernal

Petite page web qui estime la production photovoltaïque attendue d'octobre à mars en un point de Suisse, pour une surface verticale (90°) orientée plein sud.

## Utilisation

- **Analyser** : clic sur la carte, géolocalisation ou saisie de coordonnées (WGS84 ou LV95), puis « Analyser ». La page affiche la production mois par mois, la commune, le canton et l'altitude.
- **Enregistrer** : si le résultat t'intéresse, donne un nom (facultatif), choisis l'affectation (vigne, camping, terrain de foot, terrain de tennis, piscine, autre), puis « Enregistrer ».
- **Résultats** : carte et tableau avec nom, affectation, commune, canton, altitude, mois d'octobre à mars, total de l'hiver et production annuelle. « Modifier » permet de changer le nom et l'affectation d'une ligne (Entrée pour valider, Échap pour annuler).
- **Code couleur** du total d'hiver : vert au-dessus de 500 kWh/kW, orange de 400 à 500, rouge en dessous de 400.
- **Export / import** : CSV séparé par des points-virgules, compatible avec le Dashboard Claude « Potentiel PV hivernal — emplacements analysés ».

La géolocalisation demande une page servie en https, d'où la publication sur GitHub Pages.

## Données

- Couche OFEN `ch.bfe.solarenergie-einstrahlung_90_grad` (cellules de 50 m), lue avec l'endpoint `identify` d'api3.geo.admin.ch.
- Commune et canton : limites communales swissBOUNDARIES3D (`ch.swisstopo.swissboundaries3d-gemeinde-flaeche.fill`) de l'année en cours, ou de l'année précédente à défaut.
- Altitude : service `height` de geo.admin.ch (modèle altimétrique swisstopo), au point choisi.
- Fond de carte © swisstopo (WMTS geo.admin.ch).
- Ce sont des productions modélisées, pas des mesures. Les ombrages locaux ne sont pas forcément pris en compte.

## Où vont les données

- Les coordonnées de chaque point analysé sont envoyées à l'API geo.admin.ch (trois requêtes : production, commune, altitude).
- Les résultats restent dans le navigateur (localStorage) : rien n'est stocké sur GitHub.
- Safari peut effacer ce stockage après 7 jours sans visite. Ajoute la page à l'écran d'accueil et exporte le CSV régulièrement.

## Technique

Un seul fichier `index.html`, sans étape de build. Leaflet 1.9.4 est intégré au fichier.
