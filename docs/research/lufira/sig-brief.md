# Cadrage cartographique SIG — Lufira, Mwadingusha et Kundelungu

## Objet et limites

Ce cadrage prépare une analyse cartographique pour revue scientifique et géospatiale. Il ne constitue ni une carte de terrain, ni un constat d'inclusion dans une aire protégée, ni une instruction de patrouille ou d'intervention.

L'analyse proposée porte sur les relations spatiales entre le bassin de la Lufira, le site Ramsar 2318, les limites officielles disponibles du Parc National des Kundelungu et les objets associés à Mwadingusha. Elle doit distinguer les couches qui décrivent un bassin, un site Ramsar, une aire protégée, un ouvrage et une étendue d'eau: ces objets ne sont pas interchangeables.

À ce stade, aucune superposition n'a été exécutée et aucune inclusion de l'ouvrage ou de la retenue de Mwadingusha dans un périmètre protégé n'est établie. Les noms et limites de sites, les relations hydrologiques et les zones écologiques restent à confirmer par les sources décrites dans la [checklist SIG](sig-checklist.md).

## Questions à instruire

1. Quelles portions des limites officielles disponibles du site Ramsar 2318 et du Parc National des Kundelungu intersectent le bassin hydrographique documenté de la Lufira?
2. Où les couches vérifiées situent-elles l'ouvrage de Mwadingusha et l'étendue d'eau qui lui est associée par rapport à ces périmètres?
3. Quelles unités écologiques générales — par exemple zones humides, plaines inondables et milieux riverains — sont documentées dans l'aire d'étude, et quelles sources soutiennent leur délimitation?
4. Quelles conclusions sont robustes compte tenu de l'échelle, de la date, de la précision et des incertitudes des données?

## Couches requises et conditions d'admission

| Couche | Contenu attendu | Condition avant analyse |
|---|---|---|
| Bassin de la Lufira | Limite hydrographique et, si disponibles, réseau de cours d'eau | Source et méthode d'extraction documentées; ne pas assimiler le bassin au site Ramsar |
| Site Ramsar 2318 | Limite officielle issue de RSIS ou d'une source institutionnelle traçable | Identifiant du site, version/date, CRS et métadonnées conservés |
| Parc National des Kundelungu | Limite officielle ou institutionnellement confirmée | Distinguer le parc de ses zones tampon et domaines de chasse adjacents |
| Mwadingusha | Géométrie vérifiée de l'objet étudié (centrale, barrage ou autre) | Source, date, définition de l'objet, CRS et incertitude documentés |
| Retenue et lac Tshangalele | Polygones distincts, si leurs limites sont disponibles | Source, saison/date d'observation et méthode de délimitation documentées |
| Zones écologiques | Habitats ou unités hydrologiques cartographiés à une échelle adaptée | Méthode, date, résolution et validation scientifique consignées |
| Observations de biodiversité | Données d'observation nécessaires à l'analyse | Revue des droits, consentements et risques de divulgation avant accès ou dérivation |

Chaque couche doit avoir un identifiant, une source, une date d'acquisition, une licence ou autorisation, un CRS déclaré, une échelle/résolution, une empreinte de fichier et un statut de preuve. Les valeurs inconnues restent inconnues; elles ne sont pas déduites d'un nom de lieu ou d'une carte à petite échelle.

## Zones écologiques à examiner

Les classes ci-dessous sont des thèmes de travail, et non des délimitations déjà vérifiées:

- cours d'eau, zones riveraines et confluences documentées;
- plaines inondables, marais, papyrus et autres zones humides;
- lacs, étangs et retenues, conservés comme types d'objets distincts;
- forêts marécageuses et autres habitats si une source compétente en confirme la présence;
- corridors écologiques seulement si leur définition et leur méthode sont explicites;
- aires protégées et zones de gestion, représentées selon leurs limites juridiques confirmées.

Ne pas transformer ces thèmes en « zones prioritaires » réglementaires ou en présence d'espèces sans données et validation correspondantes. Les menaces ou pressions ne sont pas quantifiées par cette carte à moins de disposer de données spatiales appropriées et vérifiées.

## Méthode de superposition

1. Conserver les fichiers sources originaux en lecture seule et enregistrer leurs métadonnées.
2. Vérifier CRS, emprise, topologie, géométries invalides, dates, unités et différences d'échelle; consigner toute correction.
3. Choisir et justifier un CRS adapté aux mesures de surface et de distance. Ne jamais calculer des superficies planaires à partir de coordonnées géographiques sans méthode adaptée.
4. Calculer séparément les intersections entre les limites officielles, le bassin hydrographique, l'objet Mwadingusha confirmé et les surfaces d'eau documentées.
5. Rapporter les surfaces et distances avec les données, CRS et méthodes employés. Quantifier l'incertitude lorsque les métadonnées le permettent; sinon signaler qu'elle n'est pas quantifiée.
6. Examiner la sensibilité aux dates, saisons, résolutions et décalages de limites. Une proximité apparente ne prouve ni inclusion légale ni connexion hydrologique.
7. Faire relire la méthode et les résultats par une personne qualifiée en SIG et par un spécialiste compétent pour les interprétations écologiques.

Les zones tampons, cartes de densité et analyses de connectivité ne sont ajoutées que si elles répondent à une question scientifique définie, avec paramètres justifiés. Elles ne doivent pas être interprétées comme des frontières légales ou des itinéraires d'accès.

## Confidentialité et diffusion

- Ne pas publier de coordonnées exactes, de points d'observation précis, de nids, de gîtes, de sites de reproduction ou d'autres localisations d'espèces vulnérables ou menacées.
- Ne pas afficher publiquement les détails de sécurité, d'accès, de surveillance ou d'exploitation d'infrastructures critiques.
- Séparer les couches de recherche à accès restreint des cartes de synthèse publiques. L'accès restreint requiert une finalité, un responsable, des permissions minimales et une durée de conservation définie.
- Avant toute publication, faire évaluer le risque de réidentification par combinaison de couches, même si les coordonnées ont été retirées. Généraliser ou agréger les données selon l'avis scientifique et de gouvernance; ne pas choisir arbitrairement une résolution prétendument sûre.
- Pour les données communautaires ou autochtones, obtenir les autorisations et appliquer les règles de consentement, de gouvernance et de partage convenues avec les détenteurs des données.
- Ne pas envoyer de données sensibles vers un service tiers, un dépôt public, une prévisualisation ou un environnement de production sans autorisation explicite.

## Livrables de revue

1. Inventaire des couches avec provenance, licences, métadonnées, statut de preuve et restrictions d'accès.
2. Projet SIG reproductible, paramètres d'analyse et journal des transformations.
3. Carte de synthèse sans détails sensibles, avec légende, échelle, date des données, CRS et avertissement sur les limites d'interprétation.
4. Rapport séparant résultats mesurés, interprétations, incertitudes et questions non résolues.
5. Revue signée par les personnes responsables des volets SIG, scientifique et gouvernance/confidentialité.

## Portes de validation

- **Sources:** couches officielles ou traçables obtenues et droits d'utilisation vérifiés.
- **Science:** classes écologiques et interprétations revues par des spécialistes compétents.
- **Géospatial:** CRS, précision, topologie et analyses reproductibles documentés.
- **Sécurité et confidentialité:** aucune divulgation risquée de données d'espèces ou d'infrastructures; accès restreint autorisé.
- **Qualité des données:** provenance, dates, incertitudes et contradictions visibles dans le rapport.
- **Intégration:** aucun raccordement à une base partagée, à un système opérationnel ou à un service de production n'est inclus dans ce cadrage.

Une porte non satisfaite bloque la publication de la conclusion correspondante; elle ne peut pas être remplacée par une hypothèse cartographique.
