# Audit, Nettoyage et Préparation du Portefeuille de Transactions Bancaires

## Description du projet
Ce projet a pour objectif d'auditer, nettoyer et préparer un portefeuille de transactions bancaires afin de faciliter l'analyse des données et la détection des anomalies. 
Le jeu de données contient des informations sur les montants des transactions et les scores de crédit des clients. L'objectif principal est de rendre les données **propres, fiables et prêtes pour l'analyse**.

---

## Objectifs spécifiques
1. **Détection et gestion des valeurs aberrantes**  
   - Utilisation de la méthode **IQR** pour identifier les outliers robustes.  
   - Application de **règles métier** pour le score de crédit (entre 300 et 850) et les montants (positifs uniquement).

2. **Gestion des valeurs manquantes**  
   - Calcul du taux de valeurs manquantes par colonne.  
   - Décision d'imputation ou de conservation selon l'importance métier et statistique.

3. **Marquage des anomalies**  
   - Création d'une colonne booléenne `is_anomaly` pour identifier les transactions ou scores inhabituels.  
   - Les anomalies ne sont pas supprimées afin de préserver l’information pour des analyses futures.

4. **Visualisation des distributions**  
   - Histogrammes et courbes KDE pour comprendre la forme des distributions.  
   - Analyse de la **skewness** pour déterminer si les distributions sont normales ou asymétriques.  
   - Choix de la méthode de détection (Z-score ou IQR) basé sur la distribution.

---

## Méthodologie
1. **Chargement des données** avec Pandas.  
2. **Analyse exploratoire** pour comprendre les caractéristiques principales.  
3. **Détection des anomalies** :
   - Pour `montant` : IQR + règle métier (montants ≤ 0 considérés comme anomalies).  
   - Pour `score_credit_client` : IQR + règle métier (scores < 300 ou > 850 considérés comme anomalies).  
4. **Flagging des anomalies** via la colonne `is_anomaly`.  
5. **Documentation des décisions** pour chaque étape (suppression, correction, ou conservation avec flag).  

---

## Technologies utilisées
- Python 3.x  
- Pandas, NumPy pour la manipulation des données  
- Seaborn, Matplotlib pour la visualisation  
- Git & GitHub pour le versioning et la collaboration

---

## Instructions pour exécuter le projet
1. Cloner le repository :  
   ```bash
   git clone https://github.com/asiya597/Audit-Nettoyage-et-Pr-paration-du-Portefeuille-de-Transactions-Bancaires.git
