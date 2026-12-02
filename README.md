# detection-fraude-ia
# Détection de la fraude à l'affranchissement par l'IA – La Poste

**EDHEC Business School | Transformation digitale, intelligence artificielle et méthodes agiles**

> Étude de cas académique portant sur la conception d'une solution d'intelligence artificielle destinée à détecter les fraudes à l'affranchissement, protéger les revenus et améliorer la performance opérationnelle de La Poste.

## 1. Présentation du projet

Ce projet explore la conception d'une solution de détection automatisée des fraudes à l'affranchissement des colis internationaux.

L'étude porte sur les activités de traitement des colis de La Poste, avec la plateforme industrielle courrier (PIC) de Roissy-Charles-de-Gaulle identifiée comme site pilote potentiel.

L'objectif est de faire évoluer les contrôles manuels, longs et fastidieux, vers un processus de détection automatisé, tout en conservant la responsabilité de la décision finale aux opérateurs humains.

**Trois enjeux principaux ont été identifiés :**
- Protéger les revenus en réduisant les fraudes à l'affranchissement non détectées.
- Améliorer l'efficacité des contrôles et de la détection des anomalies.
- Accompagner les collaborateurs grâce à la donnée et à des outils d'aide à la décision reposant sur l'IA.

## 2. Problématique métier

L'étude identifie la fraude à l'affranchissement comme une source potentielle importante de pertes financières.

L'analyse initiale s'appuie sur une estimation de perte de revenus pouvant atteindre 20 % dans le secteur d'activité étudié. Ce chiffre constitue une hypothèse utilisée dans le cadre de l'étude académique et non une mesure vérifiée des pertes réelles de La Poste.

Le périmètre proposé se concentre sur les colis internationaux expédiés par des professionnels et traités par la plateforme de Roissy.

## 3. Solution produit envisagée

La solution proposée repose sur un modèle de Deep Learning capable d'identifier les étiquettes d'affranchissement potentiellement frauduleuses.

Le processus envisagé comprend cinq étapes :

1. **Scan et acquisition** – Collecte des images des étiquettes et des informations relatives aux colis.
2. **Analyse par l'IA** – Comparaison des informations visuelles et textuelles avec les données de référence disponibles.
3. **Évaluation du risque** – Attribution d'un niveau de risque à chaque colis.
4. **Contrôle humain** – Orientation des colis suspects vers un circuit de vérification spécifique.
5. **Résolution** – Détermination de la suite à donner après vérification humaine.

L'intelligence artificielle est conçue comme un outil d'aide à la décision. La responsabilité de la décision finale reste humaine.

## 4. Démarche produit et choix stratégiques

Trois pistes de solutions ont été étudiées :

- Remplacer les étiquettes actuelles par des étiquettes sécurisées intégrant un QR Code.
- Renforcer les contrôles de validité de l'affranchissement dès le dépôt du colis.
- Remplacer une partie des contrôles et audits manuels par des modèles prédictifs d'intelligence artificielle.

La troisième option a été retenue à l'issue d'une analyse qualitative des bénéfices attendus, des risques et de la faisabilité.

L'approche proposée s'appuie sur les données et les compétences internes existantes, en associant les équipes opérationnelles dès la phase de conception.

## 5. Feuille de route et déploiement

Le projet pilote est structuré autour de six étapes successives :

| Étape | Objectif principal |
|---|---|
| 1. Audit des données | Identifier les sources disponibles et évaluer leur qualité |
| 2. Chaîne de traitement et labellisation | Organiser la collecte et l'annotation des données |
| 3. Développement des modèles IA | Concevoir les modèles de détection terrain et cloud |
| 4. Intégration et tests pilotes | Évaluer les performances en conditions opérationnelles |
| 5. Industrialisation | Préparer le déploiement progressif et la formation des équipes |
| 6. Amélioration continue | Suivre les performances des modèles et intégrer les retours d'expérience |

La feuille de route prend en compte la validation technique, les tests opérationnels, l'adoption par les utilisateurs et l'amélioration continue.

## 6. Indicateurs de performance et gestion des risques

Plusieurs indicateurs sont proposés pour évaluer la performance de la solution :

- Taux de détection des fraudes.
- Taux de faux positifs.
- Temps de traitement et impact sur les opérations.
- Performance et fiabilité des modèles.
- Satisfaction et adoption des utilisateurs.
- Bénéfices financiers et retour sur investissement.

L'étude propose notamment un objectif de taux de faux positifs inférieur à 5 % et un F1-score supérieur ou égal à 0,90 pour les cas complexes. Il s'agit d'objectifs prévisionnels et non de résultats obtenus.

Les principaux risques identifiés sont :
- L'engorgement opérationnel lié à l'isolement des colis suspects.
- L'augmentation de la charge de travail des équipes du service client.
- Les problèmes de qualité et de labellisation des données.
- Les biais algorithmiques et les enjeux de conformité réglementaire.
- L'adoption de la solution par les utilisateurs et la conduite du changement.

## 7. IA augmentée par l'expertise humaine et conduite du changement

Un principe central de la proposition est que l'intelligence artificielle doit augmenter l'expertise humaine et non la remplacer.

La démarche d'accompagnement du changement repose sur quatre leviers :

1. Communication et sensibilisation.
2. Formation et acculturation à l'intelligence artificielle.
3. Co-construction avec les utilisateurs opérationnels.
4. Boucles de retour d'expérience et amélioration continue.

L'objectif est de faire évoluer les équipes opérationnelles des contrôles manuels répétitifs vers des activités d'analyse et de décision à plus forte valeur ajoutée.

## 8. Principaux enseignements

Cette étude de cas a permis d'explorer les liens entre enjeux métiers, stratégie produit, données, intelligence artificielle et transformation opérationnelle.

Elle met notamment en évidence l'importance de :
- Partir d'une problématique métier clairement identifiée.
- Évaluer les solutions selon leur valeur, leurs risques et leur faisabilité.
- Structurer le déploiement en étapes et livrables successifs.
- Définir des indicateurs de succès mesurables.
- Impliquer les utilisateurs tout au long de la transformation.
- Maintenir une supervision humaine des décisions assistées par l'IA.

## 9. Périmètre et limites de l'étude

Ce travail a été réalisé dans le cadre d'une **étude de cas académique collective** au sein du programme de formation de l'EDHEC Business School consacré à la transformation digitale, à l'intelligence artificielle et aux méthodes agiles.

Il présente une solution envisagée et une démarche de déploiement. Il ne correspond pas à une mise en production effective chez La Poste.

Aucun modèle d'intelligence artificielle n'a été entraîné ou déployé dans le cadre de ce travail académique. Les chiffres de performance et les estimations financières sont des hypothèses illustratives ou des objectifs proposés, et non des résultats mesurés.

## 10. Contexte académique

**Établissement :** EDHEC Business School  
**Programme :** Transformation digitale, intelligence artificielle et méthodes agiles  
**Étude de cas :** Fraude à l'affranchissement  
**Organisation étudiée :** La Poste  
**Format :** Travail académique collectif  
**Contributeur :** Damien Alby, au sein d'une équipe de cinq personnes

---

*Ce dépôt présente la démarche de réflexion, l'approche produit et la stratégie de déploiement élaborées dans le cadre de cette étude de cas académique.*
