# LAB10_IA_06AN — Notebook

Notebook Jupyter que demonstra, passo a passo, um **banco de dados vetorial local** em Python com embeddings do **HuggingFace** (`sentence-transformers`).

O notebook está salvo com as saídas, então dá para ler direto no GitHub: [LAB10_IA_06AN.ipynb](LAB10_IA_06AN.ipynb).

## Conteúdo

1. Embeddings com HuggingFace (`paraphrase-multilingual-MiniLM-L12-v2`, 384 dimensões)
2. Mapa de similaridade de cosseno entre frases
3. Divisão de textos em *chunks* com sobreposição
4. Criação de coleções, indexação e busca semântica (inclusive multilíngue)
5. Filtros por metadados (`$in`, `$gte`, `$ne` etc.)
6. Comparação das métricas `cosine`, `dot` e `l2`
7. Persistência em disco
8. Visualização dos vetores em 2D com PCA
9. Recuperação para RAG (montagem de prompt)
10. Uso da API REST com `TestClient` do FastAPI
11. Benchmark da busca exata

## Importante: dependência do projeto completo

Este repositório contém **apenas o notebook**. As células importam o pacote `app` (`app.chunking`, `app.embeddings`, `app.vector_store`, `app.main` etc.) e leem documentos da pasta `examples/`, que ficam no projeto completo. Para executar o notebook, use o projeto completo:

```bash
git clone https://github.com/KaueRCx/LAB10_IA_06AN.git
cd LAB10_IA_06AN
python -m venv .venv
# ative o ambiente virtual e depois:
pip install -r requirements-dev.txt
jupyter notebook notebooks/LAB10_IA_06AN.ipynb
```

Na primeira execução o modelo (~470 MB) é baixado do HuggingFace Hub; depois disso tudo roda offline.

## Requisitos

Python 3.10+, `sentence-transformers`, `numpy`, `pandas`, `matplotlib`, `fastapi` e `jupyter`.
