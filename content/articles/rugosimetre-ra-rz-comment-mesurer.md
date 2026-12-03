---
title: Rugosimètre : comment mesurer Ra et Rz, régler et étalonner
description: Comment utiliser un rugosimètre : principe, mesure de Ra et Rz, choix de la longueur de base (cut-off), ordres de grandeur par procédé et vérification avec un étalon de rugosité.
date: 2026-11-17
updated: 2026-12-03
category: Instruments
related: micrometre-guide-utilisation-et-etalonnage,cales-etalon-grades-et-utilisation,incertitude-de-mesure-guide
---

## Qu'est-ce que la rugosité ?

La **rugosité** décrit les micro-irrégularités d'une surface usinée, de l'ordre du micromètre. Elle influence le frottement, l'étanchéité, l'usure, l'adhérence d'un revêtement et l'aspect. Elle se mesure avec un **rugosimètre**, appelé aussi appareil de mesure d'état de surface.

## Principe du rugosimètre

Un **palpeur à pointe diamant** se déplace sur la surface, sur une longueur donnée. Les déplacements verticaux de la pointe sont convertis en signal électrique, filtrés pour séparer la rugosité de l'ondulation, puis calculés en paramètres.

Il existe des rugosimètres **portables** pour l'atelier et des systèmes **stationnaires** pour le laboratoire.

## Les paramètres à connaître

| Paramètre | Signification |
|---|---|
| **Ra** | Moyenne arithmétique des écarts du profil. Le plus utilisé, en µm |
| **Rz** | Hauteur maximale du profil : moyenne des hauteurs entre pics et creux sur plusieurs tronçons |
| **Rt** | Hauteur totale du profil sur la longueur d'évaluation |
| **Rmr / Rk** | Taux de portance, utile pour les surfaces qui glissent |

Deux surfaces peuvent avoir le même Ra et se comporter très différemment : choisissez le paramètre demandé par le plan.

## Ordres de grandeur de Ra selon le procédé

À titre indicatif, et sans valeur de tolérance (le plan de la pièce fait foi) :

| Procédé | Ra courant |
|---|---|
| Fraisage ou tournage d'ébauche | 3,2 à 12,5 µm |
| Tournage ou fraisage de finition | 0,8 à 3,2 µm |
| Rectification | 0,1 à 1,6 µm |
| Rodage, polissage | moins de 0,1 µm |

Un état de surface « Ra 1,6 » signifie donc que l'écart moyen du profil par rapport à la ligne moyenne est de 1,6 µm au maximum : c'est une surface de finition courante.

## Régler un rugosimètre : la longueur de base

La **longueur de base** (ou cut-off, λc) dépend de la rugosité attendue. Des valeurs normalisées courantes sont 0,08 ; 0,25 ; 0,8 ; 2,5 et 8 mm. Pour un Ra compris entre 0,1 et 2 µm, on utilise généralement 0,8 mm. La longueur d'évaluation est en général de cinq longueurs de base.

Les définitions et conditions de mesure relèvent de la série de normes ISO 21920 (qui remplace progressivement l'ISO 4287 et l'ISO 4288). Le plan de la pièce doit préciser le paramètre, la limite et le cut-off.

## Lire une indication de rugosité sur un plan

Sur un dessin technique, l'exigence d'état de surface est portée par un **symbole en forme de racine carrée** (ISO 1302, remplacée par l'ISO 21920-1). On y trouve au minimum :

- le **paramètre** et sa **valeur limite**, par exemple *Ra 1,6* ou *Rz 6,3* ;
- éventuellement le **procédé** imposé (rectifié, tourné…) et la **direction des stries**.

Par défaut, la valeur est une **limite supérieure** : *Ra 1,6* signifie que le Ra mesuré ne doit pas dépasser 1,6 µm. En l'absence d'indication, on applique la longueur de base normalisée correspondant à la valeur demandée.

## Bonnes pratiques de mesure

1. Poser l'appareil sur une surface stable, **perpendiculairement aux stries d'usinage**.
2. Nettoyer la surface : huile et poussières faussent le résultat.
3. Répéter la mesure à plusieurs endroits.
4. Contrôler l'état du **palpeur** (pointe diamant fragile, à protéger des chocs).

## Comment choisir un rugosimètre

Avant de comparer les modèles, partez des pièces à contrôler :

1. **Portable ou de laboratoire** : un rugosimètre portable se pose directement sur la pièce, en atelier ou sur machine ; un rugosimètre stationnaire sur colonne offre une meilleure résolution, des analyses plus complètes et une meilleure répétabilité.
2. **Paramètres disponibles** : Ra et Rz suffisent à la plupart des plans ; certains secteurs (automobile, hydraulique, aéronautique) demandent Rmr, Rk ou des paramètres d'ondulation.
3. **Étendue et résolution verticales** : vérifiez qu'elles couvrent la plage de rugosité de vos pièces, des surfaces rectifiées aux surfaces d'ébauche.
4. **Palpeur et accessibilité** : alésages, gorges, surfaces concaves ou petites pièces imposent un palpeur adapté (palpeur pour alésage, palpeur long, rallonge).
5. **Avec ou sans patin** : un palpeur à patin est simple et rapide, un palpeur sans patin mesure aussi l'ondulation et les profils, avec une table plus stable.
6. **Exploitation des résultats** : mémoire, imprimante, export vers un tableur ou un logiciel qualité.
7. **Étalonnage et service** : choisissez une marque dont l'étalonnage et la réparation sont faciles à obtenir.

Pour comparer les modèles disponibles, voir la catégorie [rugosimètres](https://b-metrology.com/categorie-produit/machines-et-appareils-de-mesure/rugosimetre/) de B METROLOGY.

## Vérification et étalonnage

Un **étalon de rugosité**, pièce dont le Ra est certifié, permet de vérifier l'appareil avant utilisation. Si l'écart dépasse la tolérance de l'étalon, il faut régler ou faire contrôler l'instrument. L'étalonnage complet inclut le palpeur, le déplacement et le calcul, avec un certificat et une [incertitude](/blog/incertitude-de-mesure-guide/). Pour l'étalonnage, la réparation ou un devis, voir les [services de B MESURE](https://bmesure.fr/services/).

## Rugosimètre ou profilomètre ?

Si vous devez aussi contrôler des formes, des rayons ou des contours, un profilomètre CNC mesure le profil et la rugosité sur la même pièce. Voir notre guide du [profilomètre](/blog/profilometre-mesure-de-profil-et-de-rugosite/) et la [gamme T4HD de B MESURE](https://bmesure.fr/profilometre/).

## Questions fréquentes

### Comment utiliser un rugosimètre ?

Nettoyez la surface, posez l'appareil perpendiculairement aux stries d'usinage, sélectionnez le paramètre (Ra, Rz) et la longueur de base demandés par le plan, lancez la mesure, puis répétez à plusieurs endroits. Vérifiez régulièrement l'appareil avec un étalon de rugosité.

### Quelle est l'unité de la rugosité ?

La rugosité s'exprime en micromètres (µm). Certains appareils affichent aussi des microinches (µin) : 1 µm vaut environ 39,4 µin.

### Qu'est-ce qu'un rugosimètre ?

C'est un appareil qui mesure l'état de surface d'une pièce : une pointe diamant parcourt la surface et l'appareil calcule des paramètres de rugosité comme Ra et Rz, exprimés en micromètres.

### Quelle différence entre Ra et Rz ?

Ra est une moyenne, peu sensible à un défaut isolé. Rz tient compte des pics et des creux les plus marqués.

### Quel rugosimètre choisir ?

Un portable suffit pour l'atelier. Pour les surfaces très fines ou les analyses complètes, on privilégie un système stationnaire. Retrouvez les modèles dans la catégorie [rugosimètres](https://b-metrology.com/categorie-produit/machines-et-appareils-de-mesure/rugosimetre/) de B METROLOGY.

### Faut-il étalonner un rugosimètre ?

Oui, pour garantir la traçabilité. Entre deux étalonnages, une vérification avec un étalon de rugosité détecte une dérive.
