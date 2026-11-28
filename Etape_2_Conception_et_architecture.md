# Étape 2 : Conception et architecture du système

## 1. Introduction

Cette étape consiste à définir la conception et l’architecture du système automatisé de tri d’objets avant de passer à sa réalisation sous MATLAB.

Le projet porte sur la modélisation et la simulation d’un système automatisé capable de trier des objets selon deux critères : leur taille et leur forme.

La simulation sera réalisée sous MATLAB R2018a. Elle représentera virtuellement le fonctionnement d’un système composé d’un convoyeur, d’une zone de détection, d’une zone de tri et de trois bacs de réception.

## 2. Rappel des objectifs et des contraintes

L’objectif principal est de développer une simulation permettant de représenter les différentes étapes du tri automatique des objets.

Le système devra assurer les fonctions suivantes :

- Générer des objets de différentes tailles et formes.
- Déplacer les objets sur un convoyeur virtuel.
- Détecter les objets dans une zone définie.
- Analyser leurs caractéristiques.
- Déterminer leur catégorie.
- Orienter les objets vers les bacs de réception correspondants.
- Afficher le déroulement du tri et son résultat.

### Contraintes du projet

- Utilisation de MATLAB R2018a.
- Réalisation entièrement virtuelle.
- Absence de capteurs et d’actionneurs physiques.
- Simulation graphique en deux dimensions.
- Organisation du programme en plusieurs fonctions.

## 3. Décomposition fonctionnelle

Le système est décomposé en plusieurs fonctions principales.

| Référence | Fonction | Description |
|---|---|---|
| F1 | Génération des objets | Créer des objets de différentes tailles et formes. |
| F2 | Déplacement | Simuler le déplacement des objets sur le convoyeur. |
| F3 | Détection | Identifier l’arrivée d’un objet dans la zone de détection virtuelle. |
| F4 | Analyse et classification | Déterminer la taille et la forme de l’objet. |
| F5 | Tri | Orienter l’objet vers le bac correspondant. |
| F6 | Affichage et bilan | Visualiser le fonctionnement et afficher les résultats du tri. |

### Diagramme de décomposition fonctionnelle

mermaid flowchart TD     A[Système automatisé de tri]     A --> B[Génération des objets]     A --> C[Déplacement sur convoyeur]     A --> D[Détection virtuelle]     A --> E[Analyse et classification]     A --> F[Tri des objets]     A --> G[Affichage et bilan] 

## 4. Architecture générale du système

L’architecture générale représente les différents éléments virtuels du système et leurs interactions.

Elle comprend :

- Un convoyeur virtuel assurant le déplacement des objets.
- Une zone de détection permettant de repérer les objets.
- Une unité de traitement assurant l’analyse et la classification.
- Une zone de tri permettant de diriger les objets.
- Trois bacs destinés à recevoir les objets triés.

### Schéma de l’architecture générale

mermaid flowchart LR     A[Génération des objets] --> B[Convoyeur virtuel]     B --> C[Zone de détection]     C --> D[Analyse et classification]     D --> E[Zone de tri]     E --> F[Bac 1]     E --> G[Bac 2]     E --> H[Bac 3] 

## 5. Architecture logicielle

Le programme MATLAB sera organisé en plusieurs scripts et fonctions afin de faciliter son développement, sa compréhension et sa maintenance.

L’organisation logicielle proposée est la suivante :

| Fichier | Rôle |
|---|---|
| main.m | Programme principal et lancement de la simulation. |
| scene.m | Création et affichage de la scène graphique. |
| generation.m | Génération des objets à trier. |
| deplacement.m | Gestion du déplacement des objets. |
| detection.m | Détection virtuelle des objets. |
| analyse.m | Analyse des caractéristiques des objets. |
| classification.m | Détermination de la catégorie de chaque objet. |
| tri.m | Gestion de l’orientation des objets vers les bacs. |
| bilan.m | Affichage des résultats du tri. |

Cette organisation pourra être adaptée au cours de la réalisation.

## 6. Principe de classification

La classification repose sur deux caractéristiques principales :

La taille :
- Petite.
- Moyenne.
- Grande.

La forme :
- Ronde.
- Carrée.
- Rectangulaire.

Chaque objet sera caractérisé par sa taille et sa forme. Ces informations seront utilisées par le programme pour déterminer sa catégorie et son orientation vers un bac de réception.

Les seuils de taille et les règles précises d'affectation aux trois bacs seront définis pendant la phase de réalisation.

## 7. Séquence de fonctionnement

Le fonctionnement global du système suit les étapes suivantes :

1. Initialisation de la simulation.
2. Création des objets.
3. Déplacement des objets sur le convoyeur virtuel.
4. Détection de l’objet dans la zone prévue.
5. Analyse de sa taille et de sa forme.
6. Classification de l’objet.
7. Orientation vers le bac correspondant.
8. Mise à jour du bilan du tri.

### Diagramme de fonctionnement

mermaid flowchart TD     A[Début]     B[Initialisation]     C[Génération des objets]     D[Déplacement sur convoyeur]     E[Détection de l'objet]     F[Analyse de la taille et de la forme]     G[Classification]     H[Orientation vers le bac]     I[Mise à jour du bilan]     J[Fin de la simulation]      A --> B --> C --> D --> E --> F --> G --> H --> I --> J 

## 8. Interfaces et échanges de données

Les différents modules du programme échangeront des informations afin d'assurer le bon déroulement de la simulation.

Les principales données utilisées seront :

- La position de chaque objet sur le convoyeur.
- Les dimensions de l'objet.
- La forme de l'objet.
- La catégorie déterminée par le programme.
- Le numéro du bac de destination.
- Le nombre d'objets traités et triés.

Ces informations permettront de coordonner les différentes fonctions du système.

## 9. Vérification et validation de la conception

Afin de vérifier le bon fonctionnement de la future simulation, plusieurs tests seront prévus :

| Test | Objectif |
|---|---|
| Test 1 | Vérifier la génération des objets. |
| Test 2 | Vérifier leur déplacement sur le convoyeur. |
| Test 3 | Vérifier la détection dans la zone prévue. |
| Test 4 | Vérifier l'identification de la taille et de la forme. |
| Test 5 | Vérifier la classification des objets. |
| Test 6 | Vérifier leur orientation vers les bacs. |
| Test 7 | Vérifier l'affichage du bilan final. |

Ces tests permettront de détecter les éventuelles erreurs et de vérifier que les fonctions définies répondent aux objectifs du projet.

## 10. Conclusion

Cette deuxième étape a permis de définir la conception générale et l'architecture du système automatisé de tri d'objets.

La décomposition fonctionnelle, l'architecture générale, l'organisation logicielle et la séquence de fonctionnement ont été établies.

Cette conception constitue une base pour la prochaine étape, qui sera consacrée à la réalisation et à la simulation du système sous MATLAB R2018a.
