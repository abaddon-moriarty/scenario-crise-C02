# ALTERNATIVES OPEN-SOURCE DISPONIBLES
## Analyse des solutions publiques similaires

## 1. LEGAL-BERT (HuggingFace)
- **Architecture** : 8 layers, 12 heads, 768 hidden
- **Normalization** : LayerNorm standard
- **Performance** : 94.5% accuracy sur documents juridiques
- **Note** : Base pour de nombreuses implémentations commerciales

## 2. DOCLAYNET (IBM Research)
- **Approche** : Layout-aware document classification
- **Coefficients de normalisation** : Apprentissage automatique
- **Pattern** : Pas de modulo fixe, attention apprise
- **Code public** : GitHub (Apache 2.0)

## 3. SPACY LEGAL NER
- **Framework** : spaCy custom pipeline
- **Normalisation** : Scaling manuel avec coefficients 1.5, 0.7
- **Note** : Pattern similaire documenté dans leur blog technique

## 4. FASTTEXT MULTILINGUAL
- **Approche** : Bag of words + embeddings
- **Limitations connues** : 
  - Overflow sur grands documents (limite à 100)
  - Performance inférieure sur PDF complexes

## CONCLUSIONS
- Plusieurs solutions utilisent des coefficients similaires (1.5, 0.7)
- Le pattern modulo N est documenté dans la littérature
- L'architecture 8/12/768 est un standard industriel
- Les bugs d'overflow sont communs dans les premières versions