# 📊 Scientific WordCloud Generator for Research Abstracts

A Python-based pipeline for generating **high-quality, semantically normalized word clouds** from scientific article abstracts.

This tool goes beyond simple frequency counting by applying **text normalization, lemmatization, semantic grouping, and n-gram extraction**, producing more meaningful and publication-ready visualizations.

---

## 🚀 Features

- ✅ Text cleaning and normalization
- ✅ English + academic stopword removal
- ✅ Domain-aware normalization (e.g., ALPR, IoT, ML)
- ✅ Lemmatization (WordNet)
- ✅ Semantic normalization (e.g., *detect*, *identify*, *recognition* → *detection*)
- ✅ Bigram and trigram extraction
- ✅ Frequency-based WordCloud generation
- ✅ Publication-ready output (high resolution)
- ✅ Underscore-free visualization (e.g., `license_plate` → `license plate`)

---

## 📁 Expected Input

A CSV file containing at least one column:

```csv
title,abstract
"Article 1","This paper proposes..."
"Article 2","Automatic license plate recognition..."
