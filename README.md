<p align="center">
  <img src="app/static/images/cocrialogo.png" alt="CoCrIA" width="320">
</p>

<h1 align="center">CoCrIA</h1>

<p align="center">
  Motor de busca especializado em <b>Inteligência Artificial</b> e <b>Ciência de Dados</b>, construído do zero:
  coleta de links, scraping, tokenização, indexação e ranking — tudo em Python.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Flask-web-000000?logo=flask">
  <img src="https://img.shields.io/badge/pandas-dados-150458?logo=pandas">
  <img src="https://img.shields.io/badge/licen%C3%A7a-GPL--3.0-blue">
</p>

---

## Sobre

O CoCrIA nasceu no **Projeto Integrador III** (2023). Em vez de buscar na web inteira,
ele trabalha só com um índice próprio de páginas sobre IA e dados, montado a partir de uma
lista de palavras-chave da área, em português e em inglês.

| | |
|---|---|
| Palavras-chave de origem | 95 (`data/key_words.txt`) |
| Links coletados | 6.789 |
| Páginas indexadas | 3.143 |
| Tokens distintos no índice | ~89 mil |
| Registros (página × token) | ~1,17 milhão |

## Como funciona

```mermaid
flowchart LR
    K[key_words.txt] -->|01 link_extractor| L[links.csv]
    L -->|02 coletor<br/>requests + BeautifulSoup| T[tokens.xlsx<br/>título + texto bruto]
    T -->|03 tokenizer| I[web_tokens.csv<br/>web_links.csv]
    I -->|app Flask| U((usuário))
```

1. **Coleta de links** (`pipeline/01_link_extractor.ipynb`): para cada palavra-chave, pesquisa
   no Google (`googlesearch-python`) e guarda até 100 resultados sem repetir. Usa checkpoints
   para retomar se a execução parar e pausas para evitar bloqueio de IP.
2. **Scraping** (`pipeline/02_coletor.ipynb`): baixa cada página e extrai o título e o texto
   com BeautifulSoup. O resultado bruto fica em `data/raw/tokens.xlsx`.
3. **Tokenização** (`pipeline/03_tokenizer.ipynb`):
   - extrai as palavras do texto por regex;
   - separa palavras grudadas em CamelCase (`InteligenciaArtificial` → `Inteligencia`, `Artificial`);
   - mantém só tokens de 3 a 15 caracteres;
   - remove acentos e converte para minúsculas (`unidecode`);
   - conta as repetições de cada token por página e descarta os tokens sem vogais.
4. **Busca** (`app/main.py`): a consulta passa pela mesma normalização. O app filtra os tokens
   do índice que batem com os termos e ordena as páginas por:
   - **`qtd_token`** (decrescente): quantos termos da busca aparecem na página;
   - **`taxa_pesquisa`** (crescente): a proporção entre as ocorrências dos termos encontrados.
     Quanto menor, mais equilibrada é a presença dos termos e melhor é o resultado.

`pipeline/04_searchengine.ipynb` é o protótipo do algoritmo de busca, que depois foi levado para o Flask.

## Estrutura

```
cocriaia/
├── app/                    # aplicação web (Flask)
│   ├── main.py
│   ├── templates/          # index (apresentação), search (busca), results
│   └── static/             # css, fontes (LEMON MILK) e imagens
├── data/
│   ├── web_links.csv       # id, título e URL de cada página indexada
│   ├── web_tokens.csv      # índice: id da página, token, nº de repetições
│   ├── key_words.txt       # palavras-chave usadas na coleta
│   └── raw/
│       ├── links.csv       # links brutos vindos da coleta
│       └── tokens.xlsx     # título e texto bruto de cada página (saída do coletor)
├── pipeline/               # notebooks que geraram o índice (01 → 04)
├── legacy/                 # versões antigas, guardadas para histórico
│   ├── prototipo-front/    # primeiro protótipo estático do site (HTML/CSS)
│   ├── main_v1.py          # 1ª versão do app Flask
│   └── view_dataframe.html
├── requirements.txt
└── LICENSE
```

## Como rodar

Requisitos: Python 3.9+.

```bash
git clone https://github.com/douglasr2ai/cocriaia.git
cd cocriaia
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python app/main.py
```

Abra <http://127.0.0.1:5000>. A página inicial apresenta o projeto, e o botão
**INICIE SUA JORNADA** leva à busca. Exemplos: `machine learning`, `redes neurais`,
`visao computacional`.

> O índice (~23 MB) é carregado na memória quando o app sobe, então a primeira
> inicialização demora alguns segundos.

### Rotas

| Rota | Descrição |
|---|---|
| `/` | Página de apresentação |
| `/search-page` | Caixa de busca |
| `/search?q=termos` | Executa a busca e devolve o HTML dos resultados |

## Recriar o índice

```bash
pip install -r pipeline/requirements.txt
jupyter notebook pipeline/
```

Rode os notebooks em ordem, de 01 a 03. Eles leem e gravam arquivos no diretório de trabalho
(`key_words.txt`, `links.csv`, `tokens.xlsx`...), então copie os arquivos de entrada de `data/`
para lá antes de começar. A coleta depende do Google e dos sites de origem, então o resultado
vai ser diferente do índice de 2023 guardado aqui.

## Limitações conhecidas

- A coleta usa scraping direto do Google, que bloqueia por IP se as requisições forem rápidas demais.
- Algumas páginas foram indexadas com títulos de erro ou de bloqueio (ex.: "Just a moment...", "Página não encontrada").
- O ranking é heurístico, sem TF-IDF nem BM25, e a busca percorre o DataFrame inteiro a cada consulta.

## Licença

Distribuído sob a [GNU GPL v3.0](LICENSE).

---

<p align="center">Feito por <a href="https://github.com/douglasr2ai">Douglas Rios Ramos</a> · <a href="https://www.instagram.com/cocriaia/">@cocriaia</a></p>
