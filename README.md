# Pipeline de Prétraitement de Texte NLP sur des Tweets

Ce projet présente un pipeline complet de nettoyage et de préparation de données textuelles (tweets) en utilisant Python et des bibliothèques NLP populaires comme NLTK et Spacy. L'objectif est de transformer du texte brut et bruyant en un corpus propre et normalisé, prêt pour des analyses plus poussées (analyse de sentiments, modélisation de sujets, etc.).

##  Description du Pipeline

Le pipeline applique séquentiellement plusieurs étapes de prétraitement pour normaliser le corpus. Chaque étape est encapsulée dans une fonction modulaire.

### Les 10 Étapes de Normalisation :

1.  **Suppression des balises HTML :** Nettoie le texte en retirant tout code HTML résiduel.
2.  **Suppression des caractères accentués :** Convertit les caractères comme "é" ou "à" en leurs équivalents non accentués ("e", "a") pour standardiser le vocabulaire.
3.  **Expansion des contractions :** Transforme les formes contractées de l'anglais en leur forme complète (ex: `didn't` → `did not`).
4.  **Lemmatisation avec spaCy :** Réduit les mots à leur forme de base (lemme). Par exemple, "running" et "ran" deviennent "run".
5.  **Stemming avec NLTK :** Alternative à la lemmatisation, réduit les mots à leur racine (ex: `studies`, `studying` → `studi`).
6.  **Suppression des caractères spéciaux :** Élimine la ponctuation et les symboles non alphabétiques qui pourraient bruiter l'analyse.
7.  **Suppression des stopwords :** Retire les mots très fréquents mais peu porteurs de sens (ex: "the", "a", "is" en anglais).
8.  **Gestion des emojis et émoticônes :** Propose des fonctions pour convertir les emojis en leur signification textuelle (ex: `:)` → `happy`) ou pour les supprimer.
9.  **Traduction des abréviations et de l'argot :** Utilise un dictionnaire pour remplacer l'argot internet (slang) par sa signification complète.
10. **Normalisation finale du corpus :** Applique l'ensemble de ces étapes sur un corpus de textes pour générer un fichier de sortie normalisé.

##  Technologies et Bibliothèques

*   **Langage :** Python 3
*   **Manipulation de Données :** Pandas
*   **NLP :** NLTK, Spacy
*   **Utilitaires :** `re` (expressions régulières), `unidecode`, `contractions`, `emoji`

##  Comment l'utiliser ?

####  Prérequis

Clonez ce dépôt. Ensuite, installez les bibliothèques nécessaires :
```bash
pip install pandas nltk spacy contractions emoji unidecode

# À exécuter une fois dans un interpréteur Python ou un notebook
import nltk
nltk.download('punkt')
nltk.download('stopwords')

# À exécuter dans votre terminal
# python -m spacy download en_core_web_sm