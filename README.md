# Análise de Focos de Queimadas no Brasil em 2025

Projeto acadêmico individual desenvolvido na disciplina Projeto Aplicado I, do Curso Superior de Tecnologia em Banco de Dados da Universidade Presbiteriana Mackenzie.

## Objetivo

Analisar os focos de queimadas registrados no Brasil durante o ano de 2025, buscando identificar padrões temporais e territoriais e observar sua relação com variáveis ambientais disponíveis no conjunto de dados.

O estudo possui caráter exploratório e não busca estabelecer relações de causa e efeito entre as variáveis analisadas.

## Autor

Tiago Francisco de Paula

## Formação

Curso Superior de Tecnologia em Banco de Dados  
Universidade Presbiteriana Mackenzie

## Fonte dos dados

Instituto Nacional de Pesquisas Espaciais (INPE) - Programa Queimadas.

Dataset utilizado:

`focos_br_todos-sats_2025.csv`

Período analisado:

01/01/2025 a 31/12/2025

## Etapa A1 - Definição do Projeto e dos Dados

Nesta etapa foram definidos o contexto do projeto, o problema de estudo, os objetivos e o conjunto de dados utilizado na análise.

Também foram apresentados a fonte dos dados, os principais metadados do dataset, a organização inicial do repositório no GitHub e o cronograma de desenvolvimento do projeto.

## Etapa A2 - Definição do Produto Analítico e Análise Exploratória de Dados

Nesta etapa foi definida a proposta analítica do projeto e realizado o desenvolvimento da Análise Exploratória de Dados do conjunto de focos de queimadas no Brasil em 2025.

A análise foi desenvolvida em Python e contempla a verificação da qualidade dos dados, estatísticas descritivas, valores ausentes, registros duplicados, valores outliers, distribuição temporal e territorial dos registros e análise das variáveis ambientais presentes na base.

Também foi definido o pipeline de dados utilizado no projeto, desde a obtenção e preparação dos dados até a geração dos resultados analíticos.

Foram utilizadas as bibliotecas Pandas, NumPy e Matplotlib.

Notebook da análise:

[`01_analise_exploratoria_queimadas_brasil_2025.ipynb`](notebooks/01_analise_exploratoria_queimadas_brasil_2025.ipynb)

## Etapa A3 - Data Storytelling

Nesta etapa, os principais resultados obtidos na Análise Exploratória de Dados foram selecionados e organizados para a construção do Data Storytelling.

A narrativa foi estruturada considerando o público-alvo, a mensagem central, a sequência dos principais resultados e os elementos visuais utilizados na apresentação final.

O Data Storytelling foi organizado a partir de três eixos principais: quando ocorreu a maior concentração dos registros, onde essa concentração foi observada e quais condições ambientais estavam presentes nesses períodos.

Também foi elaborado o roteiro da apresentação, utilizando os principais resultados da análise temporal, territorial e ambiental, mantendo o caráter exploratório do projeto e sem estabelecer relações de causa e efeito.

O roteiro e o planejamento visual desenvolvidos nesta etapa serviram de base para a produção da apresentação final em vídeo.

## Etapa A4 - Consolidação e Apresentação Final

Na etapa final, o projeto foi consolidado por meio do documento final e da apresentação gravada.

A apresentação reúne os principais elementos desenvolvidos ao longo do Projeto Aplicado I, incluindo o problema de estudo, os dados utilizados, a preparação da base, a Análise Exploratória de Dados, os principais resultados e o Data Storytelling.

Entre os principais resultados apresentados estão:

- concentração de aproximadamente 64,93% dos registros entre agosto e outubro;
- setembro como o mês com maior quantidade de registros, com 833.039 ocorrências;
- maior participação do Cerrado, com 51,49% dos registros;
- Amazônia com 28,15%;
- Maranhão como o estado com maior quantidade de registros;
- Colniza, no Mato Grosso, como o município com maior quantidade de registros;
- associação temporal entre a concentração dos registros e alterações observadas nas variáveis de dias sem chuva, precipitação e risco de fogo.

Os resultados são interpretados dentro do caráter exploratório do estudo, sem estabelecer relações de causa e efeito.

## Apresentação final

A apresentação final do Projeto Aplicado I está disponível no YouTube:

https://youtu.be/8G8MZ5AaycE

## Estrutura do projeto

```text
analise-queimadas-brasil-2025/
├── README.md
├── data/
│   └── raw/
├── docs/
│   ├── etapa-1/
│   │   ├── README.md
│   │   └── A1_projeto_aplicado_I_tiago_francisco_de_paula_ra10764568.pdf
│   ├── etapa-2/
│   │   ├── README.md
│   │   └── A2_projeto_aplicado_I_tiago_francisco_de_paula_ra10764568.pdf
│   ├── etapa-3/
│   │   ├── README.md
│   │   └── A3_projeto_aplicado_I_tiago_francisco_de_paula_ra10764568.pdf
│   └── etapa-4/
│       ├── README.md
│       └── A4_projeto_aplicado_I_tiago_francisco_de_paula_ra10764568.pdf
├── figures/
├── notebooks/
│   ├── README.md
│   └── 01_analise_exploratoria_queimadas_brasil_2025.ipynb
├── presentation/
└── scripts/
```

## Principais resultados

A análise identificou uma forte concentração temporal dos registros entre agosto e outubro de 2025.

Esses três meses representam aproximadamente 64,93% dos registros analisados.

Setembro apresentou a maior quantidade, com 833.039 registros, correspondendo a 24,03% do total.

Na dimensão territorial, o Cerrado concentrou 51,49% dos registros e a Amazônia 28,15%.

O Maranhão apresentou a maior quantidade de registros entre os estados e Colniza, no Mato Grosso, apresentou a maior quantidade entre os municípios.

Também foram observadas mudanças nas variáveis relacionadas ao número de dias sem chuva, precipitação e risco de fogo em períodos próximos à maior concentração dos registros.

Esses resultados indicam padrões e associações presentes no conjunto de dados, sem permitir afirmar relações de causalidade.
