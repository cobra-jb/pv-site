# Potentiel PV hivernal

Petite page web qui estime la production photovoltaïque attendue d'octobre à mars en un point de Suisse, pour une surface verticale (90°) orientée plein sud.

## Utilisation

- **Ajouter un emplacement** : clic sur la carte, géolocalisation ou saisie de coordonnées (WGS84 ou LV95), puis « Analyser et enregistrer ».
- **Résultats** : carte, tableau mois par mois (octobre à mars), total de l'hiver et production annuelle.
- **Seuil** : les emplacements au-dessus de 500 kWh/kW en hiver sont mis en évidence.
- **Export / import** : CSV séparé par des points-virgules, compatible avec le Dashboard Claude « Potentiel PV hivernal — emplacements analysés ».

La géolocalisation demande une page servie en https, d'où la publication sur GitHub Pages.

## Données

- Couche OFEN `ch.bfe.solarenergie-einstrahlung_90_grad` (cellules de 50 m), lue avec l'endpoint `identify` d'api3.geo.admin.ch.
- Fond de carte © swisstopo (WMTS geo.admin.ch).
- Ce sont des productions modélisées, pas des mesures. Les ombrages locaux ne sont pas forcément pris en compte.

## Où vont les données

- Les coordonnées de chaque point analysé sont envoyées à l'API geo.admin.ch.
- Les résultats restent dans le navigateur (localStorage) : rien n'est stocké sur GitHub.
- Safari peut effacer ce stockage après 7 jours sans visite. Ajoute la page à l'écran d'accueil et exporte le CSV régulièrement.

## Seuil de 500 kWh/kW

Bonus hiver fédéral (OEneR, révision de novembre 2025) pour les grandes installations, dès 100 kW, mises en service à partir du 1er janvier 2026. L'éligibilité se juge sur la production mesurée (moyenne des trois premiers hivers), pas sur ce modèle. À vérifier dans le texte en vigueur : le projet mis en consultation excluait les installations ajoutées ou intégrées à un bâtiment.

## Technique

Un seul fichier `index.html`, sans étape de build. Leaflet 1.9.4 est intégré au fichier.
