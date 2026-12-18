
# MVP — Análise de Dados e Boas Práticas

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GenilsonQ/pos-ciencia-dados/blob/main/mvp-puc/sprint_analise_dados_boas_praticas/MVP_Analise_de_Dados_e_Boas_Praticas_Biodiesel.ipynb)

## Identificação do projeto

**Título:** Análise exploratória da produção de biodiesel no Brasil: uma abordagem regional e temporal (2005–2025)

**Autor:** Genilson do Nascimento Carvalho Júnior  
**Curso:** Pós-graduação em Ciência de Dados e Analytics — PUC-Rio  
**Sprint:** Análise de Dados e Boas Práticas  
**Versão:** v1.0 — 18/12/2026

## Contexto e objetivo

Este projeto investiga o comportamento temporal e regional da produção de biodiesel no Brasil entre 2005 e 2025, considerando suas associações com a produção de soja, os percentuais regulamentados de mistura de biodiesel e os preços e volumes de vendas de óleo diesel.

O trabalho dá continuidade à temática desenvolvida nos MVPs anteriores das Sprints de Machine Learning e Analytics e Engenharia de Dados, direcionando o estudo para a análise exploratória e a aplicação de boas práticas de preparação de dados.

O estudo possui caráter exploratório e descritivo, não contemplando o desenvolvimento de modelos preditivos ou o estabelecimento de relações de causalidade.

## Perguntas de investigação

- **H1 — Comportamento temporal e regional:** evolução, diferenças regionais e possíveis padrões sazonais da produção de biodiesel.
- **H2 — Produção agrícola:** associação entre os volumes de produção de soja e biodiesel.
- **H3 — Contexto regulatório:** comportamento da produção de biodiesel ao longo dos diferentes percentuais e regimes de mistura.
- **H4 — Mercado de combustíveis:** associações entre a produção de biodiesel, os preços de revenda e os volumes de comercialização de óleo diesel.

## Fontes e características dos dados

Foram utilizadas fontes públicas de dados disponibilizadas pelas seguintes instituições:

- Agência Nacional do Petróleo, Gás Natural e Biocombustíveis (ANP).
- Instituto Brasileiro de Geografia e Estatística (IBGE/SIDRA).

A integração das cinco bases tratadas resultou nas seguintes características:

| Característica | Resultado |
|---|---|
| Período | Janeiro de 2005 a dezembro de 2025 |
| Abrangência geográfica | Cinco grandes regiões brasileiras |
| Unidade de observação | Mês e região |
| Registros | 1.260 |
| Atributos | 11 |
| Granularidade da produção de soja | Anual e regional |

## Metodologia

O desenvolvimento do projeto contemplou:

- Aquisição e versionamento das fontes de dados.
- Preparação e integração das bases.
- Investigação da qualidade dos dados.
- Análise de estatísticas descritivas.
- Construção e interpretação de 18 figuras.
- Análises temporais, regionais e de associação entre variáveis.
- Comparação de alternativas de pré-processamento.
- Auditoria final da integridade dos dados.
- Consolidação das respostas às perguntas de investigação.

As principais ferramentas utilizadas foram Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Jinja2 e Google Colab.

## Principais resultados

- Tendência predominantemente crescente da produção nacional de biodiesel.
- Elevada concentração produtiva nas regiões Sul e Centro-Oeste.
- Predominância recorrente da produção nacional no segundo semestre.
- Associações positivas entre os volumes históricos de produção de soja e biodiesel, com redução expressiva da intensidade das correlações quando consideradas as variações percentuais anuais.
- Identificação de associações entre a produção de biodiesel, o contexto regulatório e as variáveis do mercado de combustíveis.
- Preservação integral do conteúdo da base integrada e dos volumes de produção de biodiesel, produção anual de soja e vendas de óleo diesel.

Os resultados devem ser interpretados considerando as limitações metodológicas, temporais e regionais discutidas no notebook principal.

## Estrutura do repositório

| Arquivo ou diretório | Descrição |
|---|---|
| [Notebook principal](MVP_Analise_de_Dados_e_Boas_Praticas_Biodiesel.ipynb) | Desenvolvimento completo do MVP |
| [data/raw/](data/raw/) | Snapshots das fontes de dados originais |
| [data/processed/](data/processed/) | Bases tratadas utilizadas no notebook principal |
| [docs/](docs/) | Metadados e documentação complementar |
| [notebooks/](notebooks/) | Notebooks auxiliares de aquisição e preparação dos dados |
| README.md | Apresentação geral do projeto |

## Execução e reprodutibilidade

Para executar o projeto:

1. Acesse o notebook principal pelo botão **Open in Colab**, disponível no início deste README.
2. Conecte-se a um ambiente de execução Python no Google Colab.
3. Execute todas as células na ordem apresentada, utilizando a opção **Executar tudo**.
4. Consulte os resultados, as visualizações e a auditoria final dos dados.

Caso o Google Colab apresente uma restrição de segurança à execução automática de múltiplas células, utilize a opção **Copiar para o Drive** e execute integralmente a cópia em uma nova sessão.

As bases tratadas são carregadas diretamente do GitHub por meio de endereços versionados, sem necessidade de download manual dos arquivos ou de novas consultas às fontes oficiais.

| Camada | Commit de referência |
|---|---|
| Raw | `61e5cfd` |
| Processed | `5e1bdcf` |

As versões das bibliotecas utilizadas, as referências, as decisões metodológicas e as verificações de integridade encontram-se documentadas no notebook principal.

## Situação do projeto

Projeto concluído e validado em 18/12/2026.

Versão final: **v1.0**.
