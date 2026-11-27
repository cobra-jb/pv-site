# Potentiel PV hivernal — consignes pour Claude

Page web qui estime la production photovoltaïque d'octobre à mars en un point de Suisse (panneaux à 75° et façade à 90°, plein sud). Le fonctionnement, les données et les colonnes du CSV sont décrits dans [README.md](README.md) : le lire avant de toucher aux données ou à l'export.

## Langue

- Échanges, interface, messages de commit et README : en français.
- Le texte de l'interface tutoie l'utilisateur, comme le README.

## Structure

Tout est dans `index.html`, sans build ni dépendances à installer :

- lignes ~7–668 : CSS de Leaflet 1.9.4 (bibliothèque intégrée, ne pas modifier) ;
- lignes ~669–809 : CSS de l'application ;
- lignes ~811–976 : HTML (bannière `header.top`, puis `main`) ;
- lignes ~977–982 : JavaScript minifié de Leaflet (ne pas modifier, ne pas lire en entier) ;
- lignes ~983–fin : JavaScript de l'application (constantes en tête : `KEY`, `LAYER`, `LAYER75`, `SEUIL`, `MOIS`, `COLS`…).

Les numéros de ligne changent : retrouver les sections par `grep` plutôt que de lire tout le fichier (il fait ~220 Ko à cause de Leaflet).

## Règles à respecter

- **Compatibilité des données** : les résultats sont dans `localStorage` sous la clé `hibernation.pv.v1`. Ne jamais renommer cette clé ni supprimer de colonne sans migration (voir `migrate()`), sinon l'utilisateur perd ses emplacements enregistrés.
- **CSV** : séparateur point-virgule, colonnes dans l'ordre de `COLS`. Il doit rester importable par la page elle-même et compatible avec le Dashboard Claude « Potentiel PV hivernal — emplacements analysés ». Les anciens fichiers (`pv_*`, `ray_hiver`) doivent toujours s'importer.
- **75° = référence** (badge, couleurs, chiffres clés) ; 90° affiché à côté. Seuils de couleur : vert > 500 kWh/kW, orange 400–500, rouge < 400.
- **API** : uniquement les services publics de geo.admin.ch (identify, height, WMTS). Pas d'autre service externe ni de clé d'API.
- Pas de framework ni d'étape de build : garder un seul fichier HTML autonome.
- Mettre à jour le README quand une fonctionnalité visible change.

## Tester

Ouvrir `index.html` dans le navigateur intégré de l'app, analyser un point (par ex. un clic sur la carte en Valais), enregistrer, vérifier le tableau, puis exporter/réimporter le CSV. Vérifier la console (aucune erreur) et l'affichage en largeur mobile. La géolocalisation ne fonctionne qu'en https (GitHub Pages), pas en fichier local.

## Publication

Dépôt GitHub `cobra-jb/pv-site`, publié avec GitHub Pages depuis `main`. Un `git push` met donc la page en ligne : ne pousser que lorsque l'utilisateur le demande.
