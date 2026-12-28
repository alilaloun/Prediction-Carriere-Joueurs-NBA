# NBA Career Longevity Prediction

## 1. Présentation du projet

Réalisé en 2025, ce projet porte sur l'analyse et la prédiction de la longévité des carrières des joueurs NBA à l'aide du Machine Learning.

Dans un championnat aussi compétitif que la NBA, tous les joueurs ne parviennent pas à s'imposer sur le long terme. L'objectif de ce projet est donc d'étudier leurs statistiques afin de déterminer dans quelle mesure celles-ci peuvent aider à prédire si un joueur atteindra au moins cinq années de carrière dans la ligue.

Pour répondre à cette problématique, plusieurs modèles de classification ont été développés, comparés et optimisés afin d'identifier l'approche offrant les résultats les plus pertinents.

## 2. Objectifs du projet

Ce travail vise à :

- Explorer et analyser les statistiques individuelles des joueurs NBA.
- Identifier les variables les plus liées à la longévité d'une carrière.
- Nettoyer et préparer les données pour la modélisation.
- Construire plusieurs modèles de Machine Learning.
- Comparer leurs performances à l'aide de différentes métriques.
- Optimiser les modèles et identifier des pistes d'amélioration.

## 3. Présentation des données

Le projet repose sur un jeu de données contenant des statistiques individuelles de joueurs NBA.

Les principales variables utilisées sont :

| Variable | Description |
|:---|:---|
| GP | Nombre de matchs joués |
| MIN | Nombre de minutes jouées |
| PTS | Nombre de points marqués |
| FGM | Nombre de tirs réussis |
| FGA | Nombre de tirs tentés |
| FG% | Pourcentage de tirs réussis |
| 3P Made | Nombre de tirs à trois points réussis |
| 3PA | Nombre de tirs à trois points tentés |
| 3P% | Pourcentage de réussite à trois points |
| FTM | Nombre de lancers francs réussis |
| FT% | Pourcentage de réussite aux lancers francs |
| OREB | Rebonds offensifs |
| DREB | Rebonds défensifs |
| REB | Nombre total de rebonds |
| AST | Passes décisives |
| STL | Interceptions |
| BLK | Contres |
| TOV | Pertes de balle |

La variable cible est `TARGET_5Yrs` :

- `0` : carrière inférieure à 5 ans.
- `1` : carrière d'au moins 5 ans.

Le but est de prédire cette variable à partir des statistiques disponibles dans le jeu de données.

## 4. Méthodologie

Le projet suit plusieurs étapes complémentaires.

### Exploration et préparation des données

- Analyse de la structure et des caractéristiques du dataset.
- Identification et suppression des doublons exacts.
- Traitement des valeurs manquantes.
- Étude des distributions et des valeurs atypiques.
- Analyse des corrélations entre les variables.

### Prétraitement

- Séparation des données en ensembles d'entraînement et de test.
- Normalisation des variables avec MinMaxScaler.
- Réduction de dimension avec l'Analyse en Composantes Principales (PCA).
- Intégration du prétraitement et des modèles dans des pipelines afin de limiter les risques de fuite de données.

### Modélisation

Trois algorithmes de classification ont été étudiés :

- Support Vector Machine (SVC).
- Random Forest.
- Régression logistique.

### Optimisation et évaluation

Les hyperparamètres des modèles ont été optimisés avec GridSearchCV et une validation croisée.

Les performances ont ensuite été évaluées sur un jeu de test indépendant à l'aide des indicateurs suivants :

- Accuracy.
- Precision.
- Recall.
- F1-score.
- ROC-AUC.
- Average Precision.

Des matrices de confusion ainsi que des courbes ROC et Precision-Recall ont également été utilisées pour approfondir l'analyse des résultats.

## 5. Résultats obtenus

Après comparaison et optimisation des trois modèles, le SVC obtient les meilleurs résultats globaux sur le jeu de test.

| Modèle | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|:---|---:|---:|---:|---:|---:|
| SVC | 72,9 % | 73,6 % | 87,9 % | 80,1 % | 77,7 % |
| Random Forest | 72,2 % | 75,1 % | 82,4 % | 78,6 % | 73,7 % |
| Régression logistique | 72,2 % | 73,3 % | 86,7 % | 79,4 % | 77,7 % |

### Analyse des résultats

Le SVC présente le meilleur F1-score et le meilleur Recall parmi les modèles testés. Il identifie ainsi une grande partie des joueurs ayant atteint au moins cinq années de carrière.

La régression logistique obtient des résultats proches, ce qui en fait également une approche intéressante pour cette problématique.

Le Random Forest affiche des performances légèrement inférieures dans cette expérimentation.

Ces résultats restent toutefois perfectibles. Les modèles commettent encore certaines erreurs de classification, notamment des faux positifs. Il est donc important de ne pas considérer leurs prédictions comme des certitudes.

## 6. Technologies et outils utilisés

- **Python** : langage de programmation.
- **Pandas** : manipulation et préparation des données.
- **NumPy** : calcul numérique.
- **Matplotlib** et **Seaborn** : visualisation des données.
- **Scikit-learn** : prétraitement, modélisation et évaluation.
- **Jupyter Notebook** : environnement de développement et d'analyse.


## 7. Installation et utilisation

Pour exécuter ce projet en local, commencez par cloner le dépôt :

```bash
git clone https://github.com/alilaloun/Prediction-Carriere-Joueurs-NBA.git
```

Accédez ensuite au dossier du projet :

```bash
cd Prediction-Carriere-Joueurs-NBA
```

Installez les bibliothèques nécessaires :

```bash
pip install -r requirements.txt
```

Enfin, ouvrez le notebook avec Jupyter :

```bash
jupyter notebook
```

Vous pourrez alors ouvrir `NBA_Project.ipynb` et exécuter les différentes étapes de l'analyse.

## 8. Conclusion et perspectives

Ce projet m'a permis de mettre en pratique différentes techniques d'analyse de données et de Machine Learning sur une problématique liée au sport professionnel.

Les résultats obtenus constituent une première base de travail intéressante. Ils montrent qu'il est possible d'exploiter les statistiques des joueurs pour étudier leur longévité en NBA, même si les performances des modèles peuvent encore être améliorées.

La prochaine étape sera de poursuivre les expérimentations en testant de nouveaux algorithmes, en explorant différentes méthodes de prétraitement et en approfondissant l'optimisation des hyperparamètres. L'objectif sera de déterminer si ces nouvelles approches permettent d'obtenir de meilleurs résultats et des prédictions plus fiables.

Ce projet a vocation à évoluer progressivement au fil des expérimentations et des améliorations apportées aux modèles.
