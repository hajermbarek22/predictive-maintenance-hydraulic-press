# Maintenance prédictive : diagnostic d'une presse hydraulique

Projet de Data Mining / apprentissage automatique (IIT, Sfax).

## Objectif
Classer l'état d'une presse hydraulique à partir de mesures de capteurs, pour détecter un défaut avant la panne. Trois états : **Normal**, **Colmatage du filtre** et **Fuite interne**.

## Données
Données **simulées** (1 500 cycles : 900 normaux, 300 colmatage, 300 fuite), reproductibles avec `random_state=42`. Sept variables : pression, température d'huile, débit, vibration, courant, temps de cycle et heures de service (volontairement peu informative, pour vérifier que les modèles l'ignorent).

## Méthode
Séparation apprentissage/test stratifiée (75/25), arbre de décision (libre et limité à 4 niveaux), forêt aléatoire (200 arbres), validation croisée à 5 plis, importance des variables (MDI et par permutation), effet du nombre d'arbres.

## Résultats
| Modèle | Précision (test) | F1 macro (test) |
|---|---|---|
| Arbre libre | 0,805 | 0,742 |
| Arbre limité (profondeur 4) | 0,816 | 0,739 |
| Forêt aléatoire | 0,869 | 0,814 |

- Validation croisée (5 plis) : arbre 0,819 ± 0,018 ; forêt 0,889 ± 0,017.
- L'arbre libre surapprend (1,000 à l'apprentissage, 0,805 au test).
- Variables les plus importantes (permutation) : pression, débit, courant. `heures_service` a une importance nulle, comme prévu.
- La classe « Colmatage filtre » est la plus difficile à détecter (rappel de 0,65).

## Limites et pistes
Les données sont simulées : les résultats ne reflètent pas une vraie presse. Pistes : réglage des hyperparamètres (`GridSearchCV`), gestion du déséquilibre des classes, vraies données de capteurs, puis intégration dans un tableau de bord.

## Utilisation
Python 3, numpy, pandas, matplotlib, scikit-learn. Ouvrir le notebook et l'exécuter (aucun fichier de données à télécharger).
