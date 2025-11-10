# NLP with spaCy

A collection of Natural Language Processing exercises and experiments using the spaCy library. This repository contains practical implementations of core NLP concepts including word embeddings, named entity recognition, part-of-speech tagging, and sentence similarity analysis.

## Project Overview

This project demonstrates fundamental NLP techniques through hands-on Jupyter notebook exercises. Each notebook focuses on a specific NLP concept and provides practical implementations using spaCy's pre-trained models.

## Contents

- **embedding.ipynb** - Word embeddings and vector representations
- **name_entity_recognition(NER).ipynb** - Named Entity Recognition for extracting entities like persons, organizations, and locations
- **parts_of_speech(POS)_tagging.ipynb** - Part-of-speech tagging for grammatical analysis
- **sentence_similarity.ipynb** - Measuring semantic similarity between sentences
- **requirements.txt** - Project dependencies

## Key Features

### Word Embeddings
- Vector representations of words and documents
- Cosine similarity calculations
- Visualization using matplotlib and seaborn

### Named Entity Recognition (NER)
- Identification of entities: PERSON, ORG, GPE, DATE, MONEY
- Information extraction from text
- Entity disambiguation in context

### Part-of-Speech Tagging
- Grammatical role identification
- Proper noun detection (NNP)
- Text analysis and information extraction

### Sentence Similarity
- Semantic similarity measurement
- Vector-based comparison
- Numerical similarity scoring

## Requirements

```
pandas
scikit-learn
matplotlib
spacy
seaborn
numpy
```

## Installation

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Download spaCy language model:
   ```bash
   python -m spacy download en_core_web_sm
   ```

## Usage

Launch Jupyter Notebook and open any of the exercise files:

```bash
jupyter notebook
```

Each notebook contains:
- Clear explanations of NLP concepts
- Step-by-step code implementations
- Practical examples and outputs
- Key learning objectives

## Technologies Used

- **spaCy** - Industrial-strength NLP library
- **NumPy** - Numerical computing
- **Pandas** - Data manipulation and analysis
- **Matplotlib/Seaborn** - Data visualization
- **Scikit-learn** - Machine learning utilities

## Learning Objectives

- Understand fundamental NLP concepts
- Implement text processing pipelines
- Extract meaningful information from text
- Measure text similarity and relationships
- Visualize linguistic data

## Repository Structure

```
nlp-spacy/
├── embedding.ipynb
├── name_entity_recognition(NER).ipynb
├── parts_of_speech(POS)_tagging.ipynb
├── sentence_similarity.ipynb
├── requirements.txt
└── README.md
```

## Getting Started

1. Start with `embedding.ipynb` to understand word vectors
2. Progress through `sentence_similarity.ipynb` for semantic analysis
3. Explore `name_entity_recognition(NER).ipynb` for entity extraction
4. Complete with `parts_of_speech(POS)_tagging.ipynb` for grammatical analysis

Each exercise builds upon previous concepts and provides practical experience with real-world NLP applications.
