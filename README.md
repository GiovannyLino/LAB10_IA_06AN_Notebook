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

## Estrutura

```
LAB10_IA_06AN.ipynb   # o notebook
app/                  # código do banco vetorial importado pelo notebook
├── embeddings.py     # HuggingFaceEmbedder
├── vector_store.py   # VectorDB e Collection
├── chunking.py       # divisão de textos
├── loaders.py        # extração de texto (txt, md, csv, json, html, pdf)
├── main.py           # API REST FastAPI (usada na seção da API)
└── ...
examples/             # documentos indexados no notebook
requirements.txt      # dependências
```

## Como executar

Requisitos: **Python 3.10+**.

```bash
git clone https://github.com/KaueRCx/LAB10_IA_06AN_Notebook.git
cd LAB10_IA_06AN_Notebook
python -m venv .venv
```

Ative o ambiente virtual:

- Windows (PowerShell): `.\.venv\Scripts\Activate.ps1`
- Linux / macOS: `source .venv/bin/activate`

Instale as dependências e abra o notebook:

```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu   # opcional: PyTorch só CPU (~200 MB)
pip install -r requirements.txt
jupyter notebook LAB10_IA_06AN.ipynb
```

Na primeira execução o modelo (~470 MB) é baixado do HuggingFace Hub e fica em cache. Depois disso tudo roda offline.

O notebook grava os dados em `data/notebook_*`, pasta ignorada pelo git.

## Projeto completo

A versão completa, com interface web, CLI, testes e Docker, está em [KaueRCx/LAB10_IA_06AN](https://github.com/KaueRCx/LAB10_IA_06AN).

## Autores

- Bruno Machado
- Kauê Righetti
- Giovanny Lino
- Guilherme Carmo
- Henrique Lucila
- Henzo Braga

Projeto desenvolvido com auxílio do [Claude](https://claude.com/claude-code), da Anthropic.
