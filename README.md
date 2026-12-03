# Atividade Semana #10 — Explorando o HuggingFace (RAG)

Implementação de um pipeline de **RAG (Retrieval-Augmented Generation)** em Python utilizando modelos open-source do ecossistema **HuggingFace** (`sentence-transformers` e `transformers`) integrados à busca vetorial com **FAISS**.

## Estrutura do Repositório
* `rag_huggingface.ipynb`: Notebook Jupyter/Colab com o código completo e saídas executadas.
* `apresentacao_rag.pdf`: Slides explicando o problema, a arquitetura da solução e os resultados.

## Integrantes do Grupo
* Vinicius Mendes Huak.

## Tecnologias Utilizadas
* Python 3
* [HuggingFace Transformers](https://huggingface.co/docs/transformers) (`Qwen/Qwen2.5-1.5B-Instruct`)
* [Sentence-Transformers](https://huggingface.co/sentence-transformers) (`paraphrase-multilingual-MiniLM-L12-v2`)
* [FAISS (Facebook AI Similarity Search)](https://github.com/facebookresearch/faiss)

## Referências
* HuggingFace Documentation — *Transformers & Pipelines*: https://huggingface.co/docs/transformers
* HuggingFace Cookbook — *Retrieval-Augmented Generation (RAG)*: https://huggingface.co/learn/cookbook
* Lewis, P. et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS.
