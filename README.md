# TP NLP : données ouvertes du Maroc (data.gov.ma)



## Objectif
Extraire, prétraiter et vectoriser des données textuelles issues de https://data.gov.ma/

## Contenu

| Notebook | Sujet |
|---|---|
| `Tuto_1_Data_Extraction.ipynb` | API, PDF, Word, JSON, HTML, regex, chaînes, web scraping |
| `Tuto_2_Data_Exploring.ipynb` | Nettoyage, tokenisation, stemming, lemmatisation, analyse exploratoire |
| `Tuto_3_Converting_Features.ipynb` | One-Hot, Count, N-grams, co-occurrence, Hashing, TF-IDF, Word2Vec, FastText |

## Adaptations par rapport au livre
- L'API CKAN de data.gov.ma remplace l'API Twitter.
- La liste des jeux de données du portail remplace le site IMDB.
- Les outils de prétraitement sont adaptés au français.
- GloVe (anglais) sert uniquement à illustrer les similarités et les analogies.

## Exécution
Ouvrir chaque notebook dans Google Colab, puis *Exécution > Tout exécuter*, dans l'ordre.

Pour une installation locale :
```
pip install -r requirements.txt
python -m spacy download fr_core_news_sm
```

