# Détection de la fraude à l’affranchissement par l’IA — La Poste

**Étude de cas académique réalisée à l’EDHEC Business School**  
Transformation digitale, intelligence artificielle et méthodes agiles

> Ce projet explore la conception d’une solution d’intelligence artificielle pour détecter les fraudes à l’affranchissement de colis internationaux et aider les équipes opérationnelles dans leurs contrôles.

## Sommaire

- [Présentation du projet](#présentation-du-projet)
- [Problématique métier](#problématique-métier)
- [Solution envisagée](#solution-envisagée)
- [Démarche produit et choix étudiés](#démarche-produit-et-choix-étudiés)
- [Feuille de route proposée](#feuille-de-route-proposée)
- [Indicateurs et risques](#indicateurs-et-risques)
- [Conduite du changement](#conduite-du-changement)
- [Mon rôle et le travail collectif](#mon-rôle-et-le-travail-collectif)
- [Périmètre et limites](#périmètre-et-limites)
- [Contexte académique](#contexte-académique)

## Présentation du projet

Cette étude porte sur la conception d’une solution de détection des fraudes à l’affranchissement de colis internationaux traités par La Poste. La plateforme industrielle courrier (PIC) de Roissy-Charles-de-Gaulle est envisagée comme site pilote potentiel.

L’objectif proposé est de compléter les contrôles manuels par un dispositif d’aide à la détection. Les colis signalés seraient orientés vers un contrôle humain : l’IA aiderait à repérer les situations à examiner, tandis que les opérateurs conserveraient la responsabilité de la décision finale.

L’étude examine trois enjeux :

- Réduire les fraudes à l’affranchissement non détectées.
- Améliorer l’efficacité des contrôles.
- Accompagner les équipes opérationnelles avec des outils d’aide à la décision.

## Problématique métier

La fraude à l’affranchissement est étudiée comme une source potentielle de pertes financières et de charge de contrôle.

L’analyse initiale mentionne une estimation pouvant atteindre 20 % de perte de revenus dans le secteur étudié. **Cette estimation est une hypothèse utilisée dans le cadre du travail académique ; elle ne constitue pas une mesure vérifiée des pertes de La Poste.**

Le périmètre envisagé se concentre sur les colis internationaux expédiés par des professionnels et traités par la plateforme de Roissy.

## Solution envisagée

La solution étudiée repose sur l’utilisation de modèles de Deep Learning pour signaler des étiquettes d’affranchissement potentiellement frauduleuses.

Le processus cible envisagé comprend cinq étapes :

1. **Acquisition** — Collecter les images des étiquettes et les informations associées aux colis.
2. **Analyse** — Comparer les éléments visuels et textuels aux données de référence disponibles.
3. **Évaluation du risque** — Attribuer un niveau de risque afin de prioriser les contrôles.
4. **Contrôle humain** — Orienter les colis signalés vers un circuit de vérification.
5. **Résolution** — Laisser les équipes déterminer la suite à donner après vérification.

Cette solution est une proposition de conception. Elle n’a pas été développée ni testée en conditions opérationnelles dans le cadre de l’étude.

## Démarche produit et choix étudiés

Trois pistes ont été examinées :

- Remplacer les étiquettes actuelles par des étiquettes sécurisées intégrant un QR Code.
- Renforcer les contrôles de validité de l’affranchissement dès le dépôt du colis.
- Utiliser des modèles prédictifs pour compléter les contrôles et audits manuels.

La troisième piste a été retenue dans l’étude à l’issue d’une analyse qualitative de la valeur attendue, des risques et de la faisabilité.

L’approche proposée suppose de mobiliser les données et compétences internes disponibles et d’associer les équipes opérationnelles dès la conception.

## Feuille de route proposée

La feuille de route ci-dessous décrit les étapes envisagées pour un pilote. **Il s’agit d’un scénario de déploiement proposé, et non d’un projet effectivement réalisé.**

| Étape | Objectif |
|---|---|
| 1. Audit des données | Identifier les sources disponibles et évaluer leur qualité |
| 2. Collecte et labellisation | Organiser la collecte et l’annotation des données nécessaires |
| 3. Conception des modèles | Étudier des modèles de détection adaptés au contexte opérationnel |
| 4. Intégration et tests pilotes | Évaluer la solution dans un périmètre pilote |
| 5. Préparation de l’industrialisation | Définir les conditions d’un déploiement progressif et la formation des équipes |
| 6. Amélioration continue | Suivre les indicateurs et intégrer les retours d’expérience |

## Indicateurs et risques

Les indicateurs proposés pour évaluer un éventuel pilote comprennent :

- Le taux de détection des fraudes.
- Le taux de faux positifs.
- Le temps de traitement et l’impact sur les opérations.
- La fiabilité des modèles.
- L’adoption et la satisfaction des utilisateurs.
- Les bénéfices financiers et le retour sur investissement.

L’étude mentionne notamment un objectif de taux de faux positifs inférieur à 5 % et un F1-score supérieur ou égal à 0,90 pour les cas complexes. **Ce sont des objectifs prévisionnels, pas des performances mesurées.**

Les principaux risques identifiés sont :

- L’engorgement opérationnel si trop de colis sont signalés.
- L’augmentation de la charge de travail des équipes de contrôle ou du service client.
- Une qualité ou une labellisation insuffisante des données.
- Les biais algorithmiques et les enjeux de conformité.
- Une adoption limitée par les équipes opérationnelles.

## Conduite du changement

La proposition repose sur l’idée que l’IA doit aider les équipes, sans se substituer à leur expertise ni à leur décision.

Les leviers d’accompagnement envisagés sont :

1. Informer les équipes sur les objectifs et le fonctionnement du dispositif.
2. Former les utilisateurs à l’utilisation et aux limites de l’outil.
3. Associer les équipes opérationnelles à la conception et aux tests.
4. Recueillir leurs retours pour ajuster progressivement le processus.

## Mon rôle et le travail collectif

Dans le cadre de ce travail académique collectif réalisé par une équipe de cinq personnes, **j’ai rédigé la partie 3 consacrée aux méthodes agiles**.

Après la rédaction des différentes parties, l’ensemble du travail a été relu et revu collectivement par les membres de l’équipe. Le contenu présenté ici est donc le résultat d’un travail d’équipe, et non d’une production individuelle.

## Périmètre et limites

Ce dépôt présente une étude de cas académique et une solution envisagée. Il ne décrit pas une mise en production chez La Poste.

Aucun modèle d’intelligence artificielle n’a été entraîné ou déployé dans le cadre de ce travail. Les objectifs de performance et les estimations financières cités sont des hypothèses ou des objectifs proposés, et non des résultats mesurés.

## Contexte académique

- **Établissement :** EDHEC Business School
- **Programme :** Transformation digitale, intelligence artificielle et méthodes agiles
- **Étude de cas :** Fraude à l’affranchissement
- **Organisation étudiée :** La Poste
- **Format :** Travail académique collectif réalisé par une équipe de cinq personnes
- **Contribution personnelle :** Rédaction de la partie 3 sur les méthodes agiles, puis relecture collective de l’ensemble du travail

---

Ce dépôt synthétise la problématique étudiée, la solution envisagée et la démarche produit proposée dans le cadre du travail académique.
