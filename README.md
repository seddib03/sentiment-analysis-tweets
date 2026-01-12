# 📊 Analyse des Sentiments des Tweets et Prédiction

## Description

Projet d'analyse et de classification automatique des sentiments exprimés dans des tweets en utilisant un modèle de **régression logistique**. Ce projet explore les relations entre les sentiments et diverses métadonnées démographiques (âge, pays, densité de population) pour identifier des tendances comportementales.

**Auteur** : EDDIB Salma  

---

## Objectifs du Projet

1. **Exploration des données** : Analyse exploratoire approfondie des tweets avec leurs métadonnées
2. **Analyse des tendances** : Réponse à 5 questions clés sur les patterns de sentiments
3. **Modélisation prédictive** : Classification des sentiments (positif, négatif, neutre) avec régression logistique

---

## Questions Exploratoires

Le projet répond aux questions suivantes :

1. **Q1** : Quelle est la distribution des sentiments (positif, négatif, neutre) ?
2. **Q2** : Comment les sentiments varient-ils selon l'âge des utilisateurs ?
3. **Q3** : Quelles sont les tendances des sentiments par pays (Top 10) ?
4. **Q4** : Comment les sentiments varient-ils selon la densité de population ?
5. **Q5** : Quels sont les pays les plus "heureux" (proportion de tweets positifs) ?

---

## Technologies Utilisées

- **Python 3.8+**
- **Pandas** & **NumPy** : Manipulation et analyse de données
- **Matplotlib** & **Seaborn** : Visualisation de données
- **NLTK** : Traitement du langage naturel (NLP)
- **Scikit-learn** : Machine Learning
  - TF-IDF Vectorization
  - Logistic Regression
  - Métriques d'évaluation
- **Jupyter Notebook** : Environnement de développement

---

## Installation

### Prérequis

- Python 3.8 ou supérieur
- pip (gestionnaire de paquets Python)

### Étapes d'installation

```bash
# 1. Cloner le repository
git clone https://github.com/VOTRE-USERNAME/sentiment-analysis-tweets.git
cd sentiment-analysis-tweets

# 2. Créer un environnement virtuel (recommandé)
python -m venv venv

# 3. Activer l'environnement virtuel
# Sur Windows :
venv\Scripts\activate
# Sur macOS/Linux :
source venv/bin/activate

# 4. Installer les dépendances
pip install -r requirements.txt

# 5. Télécharger les ressources NLTK (exécuté automatiquement dans le notebook)
python -c "import nltk; nltk.download('stopwords'); nltk.download('wordnet')"
```

---

## Utilisation

### Lancement du Notebook

```bash
# Démarrer Jupyter Notebook
jupyter notebook

# Ouvrir le fichier 'analyse_sentiments_tweets.ipynb'
```

### Données Requises

Le projet nécessite deux fichiers CSV (non inclus dans le repo) :
- `train.csv` : Données d'entraînement
- `test.csv` : Données de test

**Format des données** :
- `text` : Texte du tweet
- `sentiment` : Sentiment (positive, negative, neutral)
- `Age of User` : Tranche d'âge de l'utilisateur
- `Country` : Pays de l'utilisateur
- `Density (P/Km²)` : Densité de population

---

## Méthodologie

### 1. Prétraitement du Texte

Le pipeline de nettoyage comprend :
-  Conversion en minuscules
-  Suppression des URLs, mentions (@), hashtags (#)
-  Suppression de la ponctuation
-  Élimination des stop words (mots vides)
-  Lemmatisation des mots

### 2. Vectorisation

- **Technique** : TF-IDF (Term Frequency-Inverse Document Frequency)
- **Paramètres** : Maximum 5000 caractéristiques

### 3. Modèle de Classification

- **Algorithme** : Régression Logistique
- **Hyperparamètres** : `max_iter=1000`

### 4. Évaluation

Métriques utilisées :
- **Accuracy** : Précision globale
- **Classification Report** : Précision, Rappel, F1-Score par classe
- **Matrice de Confusion** : Visualisation des erreurs de prédiction

---

## Résultats Attendus

Le notebook génère :
- 📊 **5 visualisations** répondant aux questions exploratoires
- 🎯 **Matrice de confusion** pour évaluer les performances
- 📉 **Distribution des prédictions** du modèle
- 📋 **Rapport de classification** détaillé

---



## Améliorations Futures

- [ ] Tester d'autres algorithmes (SVM, Random Forest, XGBoost)
- [ ] Ajuster les hyperparamètres (`GridSearchCV`, `RandomizedSearchCV`)
- [ ] Augmenter le nombre de features TF-IDF (> 5000)
- [ ] Intégrer des modèles de Deep Learning (LSTM, BERT)
- [ ] Ajouter des données externes (World Happiness Index)
- [ ] Analyser les biais géographiques et démographiques
- [ ] Créer une API REST pour des prédictions en temps réel

---

## Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Forkez le projet
2. Créez une branche (`git checkout -b feature/amelioration`)
3. Committez vos changements (`git commit -m 'Ajout d'une fonctionnalité'`)
4. Poussez vers la branche (`git push origin feature/amelioration`)
5. Ouvrez une Pull Request

---

## Licence

Ce projet est sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

##  Auteur

**EDDIB Salma**  


Contact : s.eddibsalma@gmail.com  
  
GitHub :https://github.com/seddib03

---

## Remerciements

- Dataset fourni dans le cadre du projet académique
- Bibliothèques open-source Python (NLTK, Scikit-learn, Pandas)
- Communauté Data Science

---

## Références

- [NLTK Documentation](https://www.nltk.org/)
- [Scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)
- [TF-IDF Explained](https://en.wikipedia.org/wiki/Tf%E2%80%93idf)
- [Logistic Regression Theory](https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression)

---
