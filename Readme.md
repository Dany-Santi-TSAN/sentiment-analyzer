# Sentiment Analysis Pipeline - Customer Reviews

Analyse automatisée d'avis clients avec extraction de pain points et classification de sentiment.

## 🎯 Objectif

Transformer des avis clients bruts en insights actionnables pour améliorer l'expérience produit.

## 📊 Méthodologie

**Classification de sentiment (Satisfait/Insatisfait)**
- Baseline : Régression Logistique + TF-IDF → 80% accuracy
- Deep Learning : RNN/LSTM → 80% accuracy
- NPS Mapping : 1-3 (Insatisfait) / 4-5 (Satisfait)

**Extraction de pain points**
- LLM (Llama 3.1) pour identifier automatiquement les problèmes récurrents
- Génération de recommandations actionnables

## 🚀 API

API FastAPI déployée et testée :
- `POST /predict` : Classification de sentiment d'un avis
- `POST /pain-points` : Extraction automatisée des pain points

## 📁 Structure
```
├── Sentiment_analyzer.ipynb  # Pipeline complet EDA → API
├── rnn_model.keras           # Modèle entraîné
└── tokenizer.pkl             # Tokenizer pour preprocessing
```

## ⚠️ Limitations

- Dataset : vocabulaire limité, généralisation faible sur reviews réelles.
- Prochaine étape : Re-entraînement sur un dataset plus réaliste avec vocabulaire riche et varié

## 🛠️ Stack

Python • NLP • Deep Learning • TensorFlow/Keras • FastAPI • OpenRouter (Llama 3) • ngrok
