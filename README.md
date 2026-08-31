# 🎬 RecomendAI — Inteligência Artificial e Recuperação de Informação

![Status](https://img.shields.io/badge/status-funcional-success)
![Python](https://img.shields.io/badge/python-3.11-blue)
![Machine Learning](https://img.shields.io/badge/ML-Híbrido-orange)
![SRI](https://img.shields.io/badge/SRI-BM25%20%2B%20Embeddings-blueviolet)

O **RecomendAI** é um ecossistema completo de recomendação de filmes que combina técnicas de **Recuperação de Informação (SRI)** e **Machine Learning (ML)** para entregar sugestões personalizadas — e para ajudar você a achar aquele filme que está na ponta da língua.

> 📄 **Quer entender os algoritmos a fundo?** Veja [`docs/METODOLOGIA.md`](docs/METODOLOGIA.md) — cada técnica do SRI e da recomendação explicada (o que faz e o que resolve), com diagramas e fórmulas.

---

## 🧠 Arquitetura Tecnológica

O sistema opera com um motor híbrido de duas camadas que trabalham de forma independente e complementar:

### 1. Sistema de Recuperação de Informação (SRI) — *achar um filme*
A camada de **busca** recupera filmes a partir do que o usuário descreve, mesmo sem lembrar o nome:
*   **Sinal lexical (BM25):** indexamos as sinopses com um `CountVectorizer` (stopwords em PT) e ranqueamos por BM25 — ótimo para casar termos exatos.
*   **Sinal semântico (Embeddings multilíngues):** as sinopses, gêneros e *keywords* são convertidos em vetores densos com `sentence-transformers`. A busca usa **similaridade de cosseno**, entendendo o tema mesmo quando as palavras não batem.
*   **Fusão de sinais:** os scores lexical e semântico são combinados, e o resultado é explicado no card (tema, sinopse, termos, nome).
*   **Busca facetada:** título *fuzzy* (`rapidfuzz`), filtros de diretor/ator, gênero, idioma e faixa de anos.

### 2. Machine Learning (ML) — *o que assistir a seguir*
A camada de **recomendação** prevê o que o usuário vai gostar:
*   **Filtragem Colaborativa (SVD):** o *Singular Value Decomposition* é treinado em **ratings reais** (≈2,9M de avaliações, ≈19,8k usuários, ≈15k filmes) e atinge **RMSE ≈ 0,80** em holdout. Os fatores latentes ficam serializados em `.npy` para inferência em milissegundos.
*   **Perfil de gosto:** a partir dos filmes que o usuário curte, montamos um vetor de conteúdo (embeddings) e cruzamos com o sinal colaborativo para re-rankear as sugestões.
*   **Fallback item-item:** quando não há sinal colaborativo suficiente, usamos os vizinhos mais próximos pré-computados.

---

## ⚙️ Funcionalidades Principais

*   **Três modos de uso:** achar um filme pela busca, escolher filmes favoritos (quantos quiser) ou importar suas notas do **Letterboxd** (`ratings.csv`).
*   **Explicabilidade:** cada recomendação mostra *por que* apareceu — sinais de match, confiança e o seu perfil de gosto (diretores, gêneros, atores, temas, décadas).
*   **Autocomplete inteligente:** diretor, ator e títulos sugeridos diretamente do catálogo.
*   **Pôsteres via TMDB:** imagens carregadas da TMDB com cache local (degradam graciosamente para placeholder).
*   **Persistência de Dados:** catálogo e ratings em SQLite via SQLAlchemy.
*   **Motor pronto para rodar:** índices de busca e pesos do recomendador já versionados — a aplicação sobe sem treino prévio.

---

## 📂 Estrutura do Projeto

```
RecomendaAI/
├── app.py                  # Backend Flask (rotas de busca e recomendação)
├── core/                   # Catálogo, conexão com dados, pôsteres, TMDB
│   ├── catalog.py
│   ├── db.py
│   └── posters.py
├── retrieval/              # SRI — busca por sinopse/nome/pessoa
│   ├── search_engine.py    # Motor de busca (BM25 + embeddings + fuzzy)
│   ├── index_builder.py    # Constrói o índice → retrieval/index/
│   └── index/              # Índices serializados (BM25, embeddings, meta)
├── recommender/            # ML — recomendação personalizada
│   ├── profile.py          # Perfil de gosto (conteúdo + colaborativo)
│   ├── collaborative.py    # Inferência do SVD
│   ├── letterboxd.py       # Importação do ratings.csv
│   ├── train.py            # Treina o SVD → recommender/weights/
│   └── weights/            # Fatores latentes (.npy) + meta.json
├── database/
│   └── models.py           # Esquema do banco (SQLAlchemy)
├── research/
│   ├── train_model.ipynb   # Notebook didático de treino/experimentos
│   └── evaluate_sri.ipynb  # Avaliação do SRI (Precision@K e latência)
├── data/
│   └── tmdb_movies_large.json  # Dataset de metadados da TMDB
└── frontend/               # UI/UX (index.html + style.css)
```

---

## 🚀 Como Executar

### 1. Instalação
```bash
pip install -r requirements.txt
```

### 2. (Opcional) Credenciais da TMDB para pôsteres
Copie `.env.example` para `.env` e preencha com seu token da TMDB. Sem isso, o sistema funciona normalmente, exibindo placeholders no lugar das imagens.

### 3. Execução do Servidor
```bash
python app.py
```
Acesse: `http://localhost:5001`

> [!NOTE]
> Os índices de busca (`retrieval/index/`) e os pesos do recomendador (`recommender/weights/`) já estão versionados, então a aplicação sobe direto. Na **primeira busca por sinopse**, o modelo de embeddings do `sentence-transformers` é baixado uma vez (pode levar alguns segundos).

### 4. (Opcional) Reconstruir os modelos
Para regenerar o índice de busca ou retreinar o recomendador a partir dos dados:
```bash
python -m retrieval.index_builder   # reconstrói retrieval/index/
python -m recommender.train         # retreina o SVD em recommender/weights/
```

### 5. Avaliação de Métricas
Para mensurar a qualidade e a performance do SRI, abra `research/evaluate_sri.ipynb` e execute as células para calcular a **Precisão em K (Precision@K)** e o **Tempo Médio de Resposta** por consulta (latência em milissegundos).

---

## 📈 Pipeline de Dados

1.  **Coleta:** metadados dos filmes (sinopses, gêneros, elenco) vêm da TMDB; os ratings reais alimentam o modelo colaborativo.
2.  **Indexação:** `retrieval/index_builder.py` gera os índices de busca (BM25 + embeddings).
3.  **Treino:** `recommender/train.py` ajusta o SVD nos ratings reais e serializa os fatores latentes.
4.  **Entrega:** o motor híbrido combina busca e recomendação para responder em tempo real na interface.

---

## 🤝 Contribuições e Contato

Desenvolvido por **Miguel Castellani**  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/miguel-mantoan-castellani-744304324)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/miguelcastell)
