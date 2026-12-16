# Vérification SIG — Mwadingusha et le site Ramsar 2318

## Objet

Déterminer, à partir de données géographiques traçables, si le barrage/la centrale de Mwadingusha et la retenue associée se trouvent dans le périmètre officiel du site Ramsar « Bassin de la Lufira » (site 2318), et décrire leur relation spatiale au lac Tshangalele.

Le fait que Mwadingusha soit sur la Lufira, ou que le site Ramsar couvre le bassin et inclue la Réserve du lac Tshangalele, ne suffit pas à démontrer l'inclusion de l'ouvrage ou de la retenue. Jusqu'à conclusion documentée, le statut demeure **non vérifié**.

## Données à obtenir

- [ ] Limite vectorielle officielle du site Ramsar 2318, issue de la fiche/cartographie RSIS ou d'une source institutionnelle qui en confirme l'origine.
- [ ] Métadonnées de la limite: date/version, système de coordonnées, échelle ou résolution, méthode de production et éventuelles incertitudes.
- [ ] Coordonnée SNEL ou institutionnelle de Mwadingusha, avec datum et description de l'objet représenté (centrale, barrage, prise d'eau ou autre).
- [ ] Géométrie vérifiable du barrage et de la retenue; si elle est dérivée d'imagerie, consigner le capteur, la date d'acquisition, la résolution et la méthode de délimitation.
- [ ] Limite officielle ou source cartographique identifiable du lac Tshangalele et, séparément, de la réserve/domaine de chasse, si ces objets sont utilisés dans l'analyse.
- [ ] Pour chaque fichier: URL/source, date d'accès, licence/conditions d'utilisation, nom de fichier et empreinte SHA-256.

## Contrôles de préparation

- [ ] Confirmer que toutes les couches couvrent la bonne zone et que leurs métadonnées sont cohérentes avec la RDC et le site 2318.
- [ ] Identifier le système de référence de chaque couche à partir de ses métadonnées; ne pas deviner le CRS.
- [ ] Transformer les couches dans un CRS projeté approprié pour calculer distances et surfaces; conserver les originaux inchangés.
- [ ] Vérifier géométries invalides, géométries vides, doublons, unités et précision. Documenter toute réparation plutôt que la faire silencieusement.
- [ ] Distinguer les limites de site Ramsar, de réserve, du lac et de retenue; ne pas substituer l'une à l'autre.
- [ ] Valider le point SNEL sur la carte et avec sa définition. Une coordonnée de centrale ne représente pas nécessairement l'axe du barrage.

## Analyse spatiale reproductible

- [ ] Calculer la relation du point confirmé de l'ouvrage avec le polygone Ramsar: intérieur, extérieur ou sur/près de la limite.
- [ ] Calculer l'intersection entre le polygone de retenue et celui du site Ramsar; consigner les surfaces d'intersection et de retenue dans le CRS projeté retenu.
- [ ] Mesurer la distance minimale à la limite du site lorsque l'ouvrage ou la retenue est à l'extérieur ou proche de la limite.
- [ ] Évaluer la sensibilité du résultat à la précision des coordonnées, à la résolution de l'imagerie et à l'incertitude de la limite. Une proximité inférieure à l'incertitude ne doit pas être présentée comme une inclusion certaine.
- [ ] Examiner séparément la relation avec le lac Tshangalele; ne pas déduire une connexion hydrologique, une continuité de retenue ou une inclusion Ramsar du seul nom du bassin.
- [ ] Enregistrer les opérations, paramètres et versions des outils SIG afin qu'un tiers puisse reproduire les résultats.

## Critères de conclusion

- [ ] **Dans le périmètre** seulement si la couche officielle, les géométries contrôlées et l'analyse reproductible montrent l'inclusion au-delà des incertitudes pertinentes.
- [ ] **Hors du périmètre** seulement si l'analyse établit l'exclusion au-delà des incertitudes pertinentes.
- [ ] **Intersecte / résultat indéterminé** si une limite ou une géométrie est incertaine, si l'objet touche la limite, ou si les sources se contredisent.
- [ ] Faire relire la carte et la méthode par une personne qualifiée en SIG; joindre la carte signée ou le rapport de contrôle.
- [ ] Consigner les sources, dates, CRS, résultats, incertitudes, limites méthodologiques, analyste et réviseur dans le rapport final.
- [ ] Tant que ces critères ne sont pas remplis, garder l'affirmation « inclusion exacte de Mwadingusha dans le périmètre Ramsar 2318 » marquée **non vérifiée**.

## Livrables de la vérification

1. Données sources et métadonnées conservées sans modification.
2. Projet SIG et scripts/opérations permettant de reproduire les mesures.
3. Carte de situation lisible avec limites, ouvrages, retenue, lac Tshangalele, CRS, échelle, date des données et sources.
4. Rapport signé concluant sur le point de l'ouvrage et la retenue séparément, ou expliquant pourquoi la conclusion reste indéterminée.
