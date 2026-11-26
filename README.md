# Chaleur, fraîcheur et fréquentation dans le 18e arrondissement de Paris : carte de référence

Une carte qui réunit, en **données ouvertes**, ce qui fait chauffer le 18e, les lieux frais, la population exposée et la fréquentation des lieux d'attente. Elle sert à repérer les **points chauds** : zones chaudes, éloignées d'un lieu frais, densément peuplées ou habitées par des personnes fragiles.

🗺️ **[Ouvrir la carte uMap](https://umap.incubateur.anct.gouv.fr/fr/map/chaleur-fraicheur-et-frequentation-18e-reference_7188#16/48.889873/2.346449)** (novembre 2026)

## Principal résultat

Environ **17 600 habitants sur 184 000 (10 %)**, sur 11 % de la surface du 18e, vivent à plus de 200 m à vol d'oiseau d'un lieu frais, dont environ 2 100 personnes de 65 ans et plus et 900 enfants de 0-3 ans.

La part de personnes fragiles à la chaleur y est de 17 %, proche de la moyenne du 18e (19 %) : ces zones ne sont pas plus « âgées » que le reste, elles sont surtout denses.

Les sept principales zones éloignées d'un lieu frais (les chiffres de population sont des estimations) :

| Zone, autour de | Surface | Habitants | 65 ans et plus | Part en QPV |
|---|---:|---:|---:|---:|
| Rue Ordener, entre Poissonniers et Marx Dormoy | 31 ha | 10 800 | 1 280 | 4 % |
| Porte des Poissonniers | 18 ha | 670 | 80 | 28 % |
| Rue de Sofia (Barbès – Rochechouart) | 7 ha | 2 900 | 330 | 34 % |
| Rue Cugnot (La Chapelle) | 6 ha | 330 | 30 | 0 % |
| Rue Damrémont | 2 ha | 800 | 130 | 0 % |
| Rue Coustou | 1 ha | 550 | 70 | 0 % |
| Rue d'Aubervilliers | 1 ha | quasi aucun | 0 | 0 % |

## Lire la carte

- Le panneau des calques (icône en haut à gauche) permet d'afficher ou de masquer chaque couche et de lire sa légende.
- Un clic sur un objet affiche ses chiffres.
- Pour repérer les points chauds : afficher l'aléa chaleur de jour, puis la population et les zones éloignées du frais.
- Les données de la carte sont téléchargeables depuis uMap (menu « Exporter »).

## Ce que contient la carte

| Thème | Couches |
|---|---|
| **Chaleur** | îlots de chaleur urbains, aléa de jour et de nuit |
| **Fraîcheur** | îlots de fraîcheur (espaces verts ; équipements et activités), brumisateurs et autres fontaines Eau de Paris, ombrières existantes hors squares |
| **Éloignement du frais** | distance au lieu frais le plus proche, zones à plus de 200 m |
| **Population** | carreaux de 200 m : habitants, enfants, personnes âgées, ménages pauvres, logements sociaux |
| **Fréquentation** | validations du métro (cercles proportionnels), bouches de métro, passages de bus et tram, commerces et cafés |
| **Lieux d'attente et de séjour** | rues aux écoles, aires piétonnes, marchés, Paris Respire, écoles, crèches, aires de jeux, bancs |
| **Contexte** | quartiers prioritaires de la politique de la ville (QPV 2024), limite de l'arrondissement |

## Méthode

### Lieux frais

Sont comptés comme lieux frais :

- les espaces verts « frais » recensés par la Ville, sauf les décorations sur la voie publique (plates-bandes) et les jardins privés ;
- les équipements et activités « îlots de fraîcheur » de la Ville : piscines, bains-douches, bibliothèques, églises, musées, mairie, brumisateurs, ombrières de square, etc. ;
- les brumisateurs Eau de Paris en service.

Un square, même peu arboré, a des sols en partie perméables et de l'ombre : il reste plus frais que la rue.

### Éloignement du frais

Sur une grille de 50 m, on mesure la distance à vol d'oiseau entre le centre de chaque cellule et le lieu frais le plus proche. À pied, il faut compter environ 1,3 fois plus. Au-delà de 200 m (3 à 4 minutes de marche), la cellule est jugée éloignée. Les cellules éloignées contiguës forment des zones ; seules celles d'au moins 5 cellules (1,25 ha) sont affichées.

### Population

Les données INSEE (Filosofi, millésime 2019, carreaux de 200 m, obtenues via la Géoplateforme IGN) sont réparties sur la grille au prorata de la surface. Les variables ont été renommées :

| Nom dans la carte | Signification |
|---|---|
| `habitants` | individus |
| `enfants_0_3_ans` | enfants de 0 à 3 ans révolus |
| `personnes_65_ans_et_plus`, `personnes_80_ans_et_plus` | personnes âgées |
| `menages`, `menages_pauvres` | ménages, dont ceux sous le seuil de pauvreté |
| `logements_sociaux` | logements sociaux |
| `habitants_par_ha` | densité |
| `personnes_fragiles`, `pct_fragiles` | enfants de 0-3 ans et personnes de 65 ans et plus : les **personnes fragiles à la chaleur** |

Les champs `pct_…` sont des pourcentages des habitants, ou des ménages pour la pauvreté et le logement social. Les valeurs INSEE sont arrondies, et parfois imputées dans les carreaux peu peuplés.

### Fréquentation

- **Bus et tram** : passages entre 11h et 19h un mardi ordinaire (10 novembre 2026), d'après les horaires théoriques GTFS. La présence d'un abri est déduite du plan de voirie de la Ville.
- **Métro** : moyenne des validations par jour ouvré en juin 2026. La surface de chaque cercle est proportionnelle à ce nombre.
- **Commerces, bancs, écoles, crèches, aires de jeux** : OpenStreetMap (extrait du 21 avril 2026).

## Limites

C'est une aide à la lecture du territoire, **pas une mesure de température** : aucun capteur ne couvre finement le 18e en données ouvertes. Les couches décrivent ce qui fait chauffer et qui y est exposé.

- Les horaires ne sont pas pris en compte (squares fermés la nuit, équipements fermés certains jours ou payants).
- La distance est à vol d'oiseau, pas par les rues.
- La population date de 2019 et est supposée répartie uniformément dans chaque carreau.
- Les passages de bus et tram sont des horaires de novembre, pas un comptage de voyageurs.
- Les bancs d'OpenStreetMap sont incomplets.
- Les positions des ombrières existantes sont approximatives.

## Sources

### Disponibles sur data.gouv.fr

| Jeu de données | Producteur | Usage dans la carte |
|---|---|---|
| [Ilots de fraîcheur - Espaces verts « frais »](https://www.data.gouv.fr/datasets/ilots-de-fraicheur-espaces-verts-frais) | Ville de Paris | lieux frais |
| [Ilots de fraîcheur - Equipements / Activités](https://www.data.gouv.fr/datasets/ilots-de-fraicheur-equipements-activites) | Ville de Paris | lieux frais |
| [Fontaines à boire](https://www.data.gouv.fr/datasets/fontaines-a-boire-3) | Ville de Paris (Eau de Paris) | fontaines et brumisateurs |
| [Aires piétonnes et assimilées](https://www.data.gouv.fr/datasets/aires-pietonnes-et-assimilees) | Ville de Paris | aires piétonnes, rues aux écoles |
| [Marchés découverts](https://www.data.gouv.fr/datasets/marches-decouverts) | Ville de Paris | marchés |
| [Paris Respire - Secteurs](https://www.data.gouv.fr/datasets/paris-respire-secteurs) | Ville de Paris | Paris Respire |
| [Plan de voirie - Abris voyageurs, points d'arrêts bus](https://www.data.gouv.fr/datasets/plan-de-voirie-mobiliers-urbains-abris-voyageurs-points-darrets-bus) | Ville de Paris | abris aux arrêts |
| [Arrondissements](https://www.data.gouv.fr/datasets/arrondissements-1) | Ville de Paris | limite du 18e |
| [Quartiers populaires](https://www.data.gouv.fr/datasets/quartiers-populaires) | Ville de Paris | périmètres des QPV 2024 |
| [Horaires prévus sur les lignes de transport en commun (GTFS)](https://www.data.gouv.fr/datasets/horaires-prevus-sur-les-lignes-de-transport-en-commun-dile-de-france-gtfs-datahub) | Île-de-France Mobilités | passages de bus et tram, bouches de métro |
| [Validations sur le réseau ferré par jour, 2e trimestre 2026](https://www.data.gouv.fr/datasets/validations-sur-le-reseau-ferre-nombre-de-validations-par-jour-2eme-trimestre-2026) | Île-de-France Mobilités | fréquentation du métro |
| [Référentiel des arrêts : zones de correspondance](https://www.data.gouv.fr/datasets/referentiel-des-arrets-zones-de-correspondance) | Île-de-France Mobilités | position des stations |
| [Revenus, pauvreté et niveau de vie - Données carroyées](https://www.data.gouv.fr/datasets/revenus-pauvrete-et-niveau-de-vie-donnees-carroyees) (millésime 2019) | INSEE | population |
| [Base Adresse Nationale](https://www.data.gouv.fr/datasets/base-adresse-nationale) | Base Adresse Nationale | nom des zones éloignées du frais |

### Disponibles sur d'autres sites

| Jeu de données | Producteur | Usage dans la carte |
|---|---|---|
| [Îlots de chaleur urbains : zones climatiques locales, aléas et vulnérabilités](https://data-iau-idf.opendata.arcgis.com/datasets/2846134ea6b94177af1366d11e517187_18/explore) | L'Institut Paris Region | aléa chaleur de jour et de nuit |
| [Extrait OpenStreetMap Île-de-France](https://download.geofabrik.de/europe/france/ile-de-france.html) (Geofabrik) | contributeurs OpenStreetMap | bancs, commerces, écoles, crèches, aires de jeux, marchés |

Les ombrières existantes ne viennent pas d'un jeu de données : leurs positions ont été saisies à la main.

## Licence

- **Texte et données produites** : [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), car elles contiennent des données OpenStreetMap et Ville de Paris sous ODbL. Mentionner : « © [nom de l'auteur], données Île-de-France Mobilités, Ville de Paris, Eau de Paris, L'Institut Paris Region, INSEE, Base Adresse Nationale, © contributeurs OpenStreetMap ».
- **Code** (`scripts/`) : licence MIT, voir [LICENSE](LICENSE).
