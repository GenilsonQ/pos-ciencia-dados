# Notebooks auxiliares

Esta pasta reúne os notebooks desenvolvidos durante as etapas de investigação, preparação e validação individual das bases de dados utilizadas no MVP da Sprint de Análise de Dados e Boas Práticas da Pós-graduação em Ciência de Dados e Analytics da PUC-Rio.

## 1. Objetivo

Os notebooks auxiliares têm como objetivos:

- Documentar o processo de aquisição e investigação das bases de dados;
- Registrar os diagnósticos de qualidade dos dados;
- Demonstrar os procedimentos de seleção, tratamento, padronização e agregação;
- Registrar as decisões e justificativas metodológicas adotadas;
- Validar a integridade dos dados após as transformações;
- Contribuir para a rastreabilidade e a reprodutibilidade do projeto.

## 2. Inventário dos notebooks

| Notebook | Finalidade | Fonte |
|---|---|---|
| [teste_api_ibge.ipynb](teste_api_ibge.ipynb) | Investigação e agregação regional da produção anual de soja | IBGE/SIDRA |
| [teste_mistura_biodiesel.ipynb](teste_mistura_biodiesel.ipynb) | Construção da série histórica mensal dos percentuais de mistura de biodiesel | ANP |
| [teste_precos_diesel_anp.ipynb](teste_precos_diesel_anp.ipynb) | Investigação, seleção e padronização dos dados de preços de óleo diesel | ANP |
| [teste_producao_biodiesel_anp.ipynb](teste_producao_biodiesel_anp.ipynb) | Investigação e consolidação da produção mensal de biodiesel por região | ANP |
| [teste_vendas_diesel_anp.ipynb](teste_vendas_diesel_anp.ipynb) | Investigação e agregação regional das vendas mensais de óleo diesel | ANP |

## 3. Arquivos gerados

Os procedimentos documentados nos notebooks deram origem aos seguintes arquivos disponibilizados na camada Processed:

| Arquivo | Registros | Atributos | Granularidade |
|---|---:|---:|---|
| [producao_soja_ibge_2005_2025.csv](../data/processed/producao_soja_ibge_2005_2025.csv) | 105 | 3 | Anual por região |
| [mistura_biodiesel_2005_2025.csv](../data/processed/mistura_biodiesel_2005_2025.csv) | 252 | 4 | Mensal nacional |
| [precos_diesel_anp_2005_2025.csv](../data/processed/precos_diesel_anp_2005_2025.csv) | 1.255 | 6 | Mensal por região |
| [producao_biodiesel_anp_2005_2025.csv](../data/processed/producao_biodiesel_anp_2005_2025.csv) | 1.260 | 4 | Mensal por região |
| [vendas_diesel_anp_2005_2025.csv](../data/processed/vendas_diesel_anp_2005_2025.csv) | 1.260 | 4 | Mensal por região |

Todas as bases tratadas contemplam o recorte temporal de 2005 a 2025, respeitando suas respectivas granularidades e limitações de cobertura.

## 4. Validação e revisão dos notebooks

Antes da publicação no repositório, os notebooks auxiliares passaram por uma etapa de revisão documental e estrutural.

Foram realizadas as seguintes verificações:

- Preservação da lógica de processamento;
- Preservação dos resultados das células executadas;
- Preservação das interpretações e justificativas metodológicas;
- Remoção de capturas de tela utilizadas durante as etapas de investigação;
- Verificação das saídas armazenadas quanto à presença de erros;
- Padronização dos nomes dos arquivos.

A revisão comparativa não envolveu uma nova execução integral dos notebooks.

As versões originais foram mantidas como arquivos de apoio local, enquanto as versões revisadas foram disponibilizadas neste repositório.

## 5. Reprodutibilidade e rastreabilidade

Os notebooks auxiliares documentam os procedimentos utilizados na investigação e preparação individual das bases de dados.

Alguns procedimentos podem depender do carregamento manual dos arquivos originais ou de consultas às fontes externas, refletindo o ambiente utilizado durante as etapas de investigação.

Para garantir maior estabilidade e consistência das análises, o notebook oficial do MVP utiliza os arquivos estáticos e versionados disponibilizados no GitHub.

Dessa forma, eventuais atualizações nas fontes oficiais não modificarão automaticamente os dados utilizados no estudo.

Os notebooks auxiliares possuem caráter complementar e não substituem o [notebook principal do MVP](../MVP_Analise_de_Dados_e_Boas_Praticas_Biodiesel.ipynb), que concentra a integração das bases, a análise exploratória dos dados e as decisões de pré-processamento, conforme o template oficial da disciplina.

## 6. Diretórios relacionados

- [Dados originais (Raw)](../data/raw/)
- [Dados tratados (Processed)](../data/processed/)
- [Documentação (Docs)](../docs/)
- [Diretório principal do MVP](../)

## 7. Versionamento

- **Data de publicação dos notebooks:** 08/12/2026.
- **Commit de publicação:** `101df17`.
- **Branch:** `main`.
