# Keyword Extraction System

[![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A comprehensive NLP-based keyword extraction system that supports multiple extraction methods including TF-IDF, RAKE, KeyBERT, and spaCy. Perfect for document analysis, content summarization, and semantic understanding.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage Examples](#usage-examples)
- [API Reference](#api-reference)
- [Extraction Methods](#extraction-methods)
- [Web Interface](#web-interface)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project provides a unified interface for keyword extraction using four different NLP approaches. Each method has its strengths:

- **TF-IDF**: Fast, statistical approach - ideal for single documents
- **RAKE**: Unsupervised keyword extraction - great for domain-specific text
- **KeyBERT**: Transformer-based semantic understanding - most accurate for modern NLP tasks
- **spaCy**: Linguistic structure analysis - excellent for syntactic patterns

Whether you need to quickly extract keywords or require semantic understanding, this system has you covered.

## ✨ Features

- **Multiple Extraction Methods**: TF-IDF, RAKE, KeyBERT, and spaCy
- **Flexible API**: Simple functions or full-featured class interface
- **Text Preprocessing**: Automatic lowercase conversion, stopword removal, punctuation filtering
- **Multi-word Keyphrases**: Support for unigrams, bigrams, trigrams, or custom n-gram ranges
- **Edge Case Handling**: Gracefully handles empty input, short text, non-English text
- **Visualization**: Generate word clouds from extracted keywords
- **Web Interface**: Flask-based web application for interactive use
- **Comprehensive Testing**: Included test files for all extraction methods

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/keyword-extraction.git
   cd keyword-extraction
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv env
   source env/bin/activate  # On Windows: env\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Download spaCy model**
   ```bash
   python -m spacy download en_core_web_sm
   ```

## 🚀 Quick Start

### CLI Usage

```python
from keyword_extractor import extract_keywords

text = """
Machine learning is a subset of artificial intelligence that enables 
systems to learn and improve from experience without being explicitly 
programmed. Deep learning uses neural networks with multiple layers.
"""

# Extract keywords using KeyBERT (default)
keywords = extract_keywords(text, method='keybert', top_n=5)
print(keywords)
# Output: [('machine learning', 0.89), ('neural networks', 0.87), ...]
```

### Run Example

```bash
python example.py
```

This demonstrates all features including method comparison, multi-word extraction, word cloud generation, and edge case handling.

## 📚 Usage Examples

### Using Different Methods

```python
from keyword_extractor import KeywordExtractor

extractor = KeywordExtractor()
text = "Your text here..."

# TF-IDF - Fast statistical method
keywords_tfidf = extractor.extract(text, method='tfidf', top_n=5)

# RAKE - Unsupervised approach
keywords_rake = extractor.extract(text, method='rake', top_n=5)

# KeyBERT - Transformer-based (most accurate)
keywords_keybert = extractor.extract(text, method='keybert', top_n=5)

# spaCy - Linguistic structure
keywords_spacy = extractor.extract(text, method='spacy', top_n=5)
```

### Extract with Multiple N-gram Ranges

```python
# Single words only
unigrams = extractor.extract(text, method='keybert', top_n=5, ngram_range=(1, 1))

# Multi-word phrases
phrases = extractor.extract(text, method='keybert', top_n=5, ngram_range=(2, 3))

# All combinations
all_ngrams = extractor.extract(text, method='keybert', top_n=5, ngram_range=(1, 3))
```

### Compare All Methods at Once

```python
all_results = extractor.extract_all(text, top_n=5)

for method, keywords in all_results.items():
    print(f"\n{method.upper()}:")
    for keyword, score in keywords:
        print(f"  • {keyword}: {score:.4f}")
```

### Generate Word Cloud Visualization

```python
from keyword_extractor import create_wordcloud

keywords = extractor.extract(text, method='keybert', top_n=20)
create_wordcloud(keywords, output_path='wordcloud.png', width=1200, height=600)
```

## 🔌 API Reference

### `KeywordExtractor` Class

Main interface for keyword extraction.

**Constructor:**
```python
extractor = KeywordExtractor(method='keybert')
```

**Methods:**
- `extract(text, method='keybert', top_n=10, ngram_range=(1, 2))` - Extract keywords using specified method
- `extract_all(text, top_n=10)` - Extract using all four methods simultaneously
- `validate_input(text)` - Validate text before extraction

### Convenience Functions

```python
# Quick extraction
extract_keywords(text, method='keybert', top_n=10)

# Word cloud generation
create_wordcloud(keywords, output_path='wordcloud.png', width=800, height=400)
```

### Output Format

All methods return a list of tuples:
```python
[
    ("keyword1", 0.92),
    ("keyword2", 0.87),
    ("keyword3", 0.81)
]
```

## 🎓 Extraction Methods

| Method | Approach | Speed | Accuracy | Best For |
|--------|----------|-------|----------|----------|
| **TF-IDF** | Statistical frequency | Very Fast | Good | Single document analysis |
| **RAKE** | Unsupervised pattern-based | Fast | Good | Domain-specific texts |
| **KeyBERT** | Transformer-based embeddings | Medium | Excellent | Semantic understanding |
| **spaCy** | Linguistic POS tagging | Fast | Good | Syntactic patterns |

## 🌐 Web Interface

A Flask-based web application is included for interactive use.

### Starting the Web App

```bash
python app.py
```

Then open your browser to `http://localhost:5000`

### Features
- Real-time keyword extraction
- Method selection
- Adjustable top_n parameter
- Visual output with scores

## 📁 Project Structure

```
keyword-extraction/
├── README.md                      # This file
├── requirements.txt               # Python dependencies
├── keyword_extractor.py           # Main extraction interface
├── preprocessing.py               # Text preprocessing utilities
├── tfidf_extraction.py            # TF-IDF implementation
├── rake_extraction.py             # RAKE implementation
├── keybert_extraction.py          # KeyBERT implementation
├── example.py                     # Usage examples
├── app.py                         # Flask web application
├── app_cli.py                     # CLI application
├── test_*.py                      # Unit tests
├── static/                        # Web app styles and scripts
│   ├── style.css
│   └── script.js
├── templates/                     # Web app HTML templates
│   └── index.html
└── env/                           # Virtual environment (not in repo)
```

## ⚙️ Requirements

- scikit-learn >= 1.3.0
- spacy >= 3.7.0
- rake-nltk >= 1.0.6
- keybert >= 0.8.3
- transformers >= 4.30.0
- sentence-transformers >= 2.2.2
- wordcloud >= 1.9.3
- matplotlib >= 3.7.0
- numpy >= 1.24.0
- nltk >= 3.8.1
- flask >= 2.3.0
- flask-cors >= 4.0.0

## 🛡️ Edge Case Handling

The system gracefully handles:
- Empty or whitespace-only strings
- Very short text (< 10 characters)
- Non-English text detection
- Invalid method names
- Missing or malformed input

## 🔧 Troubleshooting

### spaCy Model Not Found
```bash
python -m spacy download en_core_web_sm
```

### ImportError for Packages
```bash
pip install --upgrade -r requirements.txt
```

### Slow Performance on First Run
KeyBERT downloads transformer models on first use (~100MB). This is cached for subsequent runs.

### Memory Issues
When processing very large texts:
- Reduce `top_n` parameter
- Use faster methods (TF-IDF, RAKE) instead of KeyBERT
- Split text into smaller chunks

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📧 Support

If you encounter any issues or have questions:
1. Check the Troubleshooting section
2. Review existing issues on GitHub
3. Open a new issue with detailed information

---

**Made with ❤️ for the NLP community**
