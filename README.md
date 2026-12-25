# 🇹🇷 Turkish spaCy Models (`tr_core_news_trf`, `tr_core_news_lg`, `tr_core_news_md`)

Welcome to the official repository of **Turkish spaCy Models** by [Turkish NLP Suite](https://turkish-nlp-suite.com). You can explore all models under our [official spaCy Turkish Models Hugging Face Collection](https://huggingface.co/collections/turkish-nlp-suite/turkish-spacy-models) or visit the main [Turkish NLP Suite Hugging Face Organization](https://huggingface.co/turkish-nlp-suite).

This repository contains configuration files and training pipelines for:
* **`tr_core_news_trf`** (Transformer-based pipeline)
* **`tr_core_news_lg`** (Large CNN-based pipeline + Floret vectors)
* **`tr_core_news_md`** (Medium CNN-based pipeline + Floret vectors)

All pipelines include a **tokenizer**, **trainable lemmatizer**, **POS tagger**, **dependency parser**, **morphologizer**, and **Named Entity Recognition (NER)** components.

---

## 📊 Available Models & Benchmark Performance

| Model Package | Architecture | Vectors | NER (F1) | POS (UPOS) | TAG (XPOS) | Hugging Face Repo |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **`tr_core_news_trf`** | Transformer (`dbmdz/bert-base-turkish-cased`) | - | **91.3%** | **90.9%** | **91.7%** | [turkish-nlp-suite/tr_core_news_trf](https://huggingface.co/turkish-nlp-suite/tr_core_news_trf) |
| **`tr_core_news_lg`** | CNN (`tok2vec`) | 200K Floret (300d) | 88.9% | 90.7% | 91.2% | [turkish-nlp-suite/tr_core_news_lg](https://huggingface.co/turkish-nlp-suite/tr_core_news_lg) |
| **`tr_core_news_md`** | CNN (`tok2vec`) | 50K Floret (300d) | 88.9% | 90.5% | 91.4% | [turkish-nlp-suite/tr_core_news_md](https://huggingface.co/turkish-nlp-suite/tr_core_news_md) |

* **`tr_core_news_trf`**: Offers the highest accuracy across all tasks; recommended if you have GPU resources.
* **`tr_core_news_lg`**: Offers strong accuracy with fast CPU inference, packaged with large Turkish Floret word vectors.
* **`tr_core_news_md`**: Lightweight model ideal for speed-critical production applications.

---

## ⚙️ Installation

You can install the models directly via `pip` from Hugging Face:

```bash
# Transformer-based model (Highest Accuracy)
pip install https://huggingface.co/turkish-nlp-suite/tr_core_news_trf/resolve/main/tr_core_news_trf-1.0-py3-none-any.whl

# Large CNN model
pip install https://huggingface.co/turkish-nlp-suite/tr_core_news_lg/resolve/main/tr_core_news_lg-1.0-py3-none-any.whl

# Medium CNN model (Fastest)
pip install https://huggingface.co/turkish-nlp-suite/tr_core_news_md/resolve/main/tr_core_news_md-1.0-py3-none-any.whl
```

---

## 🚀 Usage at a Glance & Google Colab Quickstart

After installing via `pip`, load the model directly into `spaCy`:

```python
import spacy

nlp = spacy.load("tr_core_news_trf")
doc = nlp("Dün ben de İstanbul'a gittim.")

for ent in doc.ents:
    print(ent.text, ent.label_)
```

Run ready-to-use interactive notebooks on Google Colab:
* [Colab Quickstart for `tr_core_news_trf`](https://colab.research.google.com/drive/1pe9uZ9YFCmQn342XytYCFBzZq0s8if4a?usp=sharing)
* [Colab Quickstart for `tr_core_news_lg`](https://colab.research.google.com/drive/1mJIb4DBo83uZXIf9tFtcLC23rDWGRMey?usp=sharing)
* [Colab Quickstart for `tr_core_news_md`](https://colab.research.google.com/drive/1pf1uJcs83y8rd8nkOfcvTuSv3bPAS9_t?usp=sharing)

---

## 🎥 Türkçe spaCy Eğitimleri (Tutorials)

Türkçe spaCy modellerini kullanarak metin işleme, varlık ismi tanıma (NER) ve sıfırdan kendi Türkçe spaCy modelinizi eğitme adımları için YouTube eğitim serilerimizi inceleyebilirsiniz:
* [Hızlı spaCy Türkçe Tarifleri](https://www.youtube.com/playlist?list=PLJTHlIwB8VcoWxYHnsZOQCxWOraW42NBj) — Türkçe NLP uygulamaları için pratik kod tarifleri.
* [spaCy Modeli Nasıl Yapılır?](https://www.youtube.com/playlist?list=PLJTHlIwB8Vcp_1b1eFwKcKKmzfs16EFtH) — Yeni bir dil için sıfırdan spaCy pipeline eğitimi ve paketleme.

## 📝 Blog Tutorials & Deep Dives

- **[Introducing spaCy Turkish Models: A Friendly Hello, Then Straight into the Tags](https://turkish-nlp-suite.github.io/2025/09/15/introducing-spacy-tr/)** — Overview of the Turkish spaCy pipelines and tagset.
- **[Turkish Morphology: No NER, No Parsing, No Problem](https://turkish-nlp-suite.github.io/2025/09/21/spacy-morpho/)** — Quantifying and analyzing Turkish morphological features in news text.
- **[Exploring Turkish Syntax in Fairy Tales: A Linguistic Journey with spaCy Turkish](https://turkish-nlp-suite.github.io/2025/09/28/spacy-syntax/)** — Dependency parsing and syntactic analysis on Turkish fairy tales.
---

## 📚 Citation

This work is supported by the **Google Developer Experts Program**. Part of Duygu's 2022 Fall-Winter collection, *"Turkish NLP with Duygu" / "Duygu'yla Türkçe NLP"*. If you use these models in your research or product, please cite our ACL 2023 paper [A Diverse Set of Freely Available Linguistic Resources for Turkish](https://aclanthology.org/2023.acl-long.768/):

```bibtex
@inproceedings{altinok-2023-diverse,
    title = "A Diverse Set of Freely Available Linguistic Resources for {T}urkish",
    author = "Altinok, Duygu",
    booktitle = "Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)",
    month = jul,
    year = "2023",
    address = "Toronto, Canada",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2023.acl-long.768",
    pages = "13739--13750",
    abstract = "This study presents a diverse set of freely available linguistic resources for Turkish natural language processing, including corpora, pretrained models and education material. Although Turkish is spoken by a sizeable population of over 80 million people, Turkish linguistic resources for natural language processing remain scarce. In this study, we provide corpora to allow practitioners to build their own applications and pretrained models that would assist industry researchers in creating quick prototypes. The provided corpora include named entity recognition datasets of diverse genres, including Wikipedia articles and supplement products customer reviews. In addition, crawling e-commerce and movie reviews websites, we compiled several sentiment analysis datasets of different genres. Our linguistic resources for Turkish also include pretrained spaCy language models. To the best of our knowledge, our models are the first spaCy models trained for the Turkish language. Finally, we provide various types of education material, such as video tutorials and code examples, that can support the interested audience on practicing Turkish NLP. The advantages of our linguistic resources are three-fold: they are freely available, they are first of their kind, and they are easy to use in a broad range of implementations. Along with a thorough description of the resource creation process, we also explain the position of our resources in the Turkish NLP world.",
}
```
