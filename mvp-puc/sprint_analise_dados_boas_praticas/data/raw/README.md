
# Dados originais (Raw)

## 1. Objetivo

Esta pasta contém as cópias estáticas (snapshots) das fontes de dados utilizadas no MVP da Sprint de Análise de Dados e Boas Práticas da Pós-graduação em Ciência de Dados e Analytics da PUC-Rio.

A utilização de snapshots tem como objetivos:

- Garantir a reprodutibilidade das análises;
- Preservar a rastreabilidade dos dados;
- Evitar inconsistências decorrentes de atualizações nas fontes;
- Reduzir a dependência da disponibilidade dos serviços externos durante a execução do notebook.

## 2. Inventário dos arquivos

| Arquivo | Fonte | Período | Registros |
| --- | --- | --- | ---: |
| `anp_biodiesel_2005_2023_snapshot.csv` | ANP | 2005–2023 | 23.864 |
| `anp_biodiesel_2024_2026_snapshot.csv` | ANP | 2024–2026 | 170 |
| `anp_precos_combustiveis_2001_2012_snapshot.xlsx` | ANP | 2001–2012 | 3.375 |
| `anp_precos_combustiveis_2013_2026_snapshot.xlsx` | ANP | 2013–2026 | 5.317 |
| `anp_vendas_combustiveis_1990_2026_snapshot.csv` | ANP | 1990–2026 | 95.472 |
| `ibge_soja_2005_2025_snapshot.csv` | IBGE | 2005–2025 | 567 |

As quantidades de registros das planilhas XLSX desconsideram as linhas introdutórias e os cabeçalhos.

## 3. Fontes oficiais

### Agência Nacional do Petróleo, Gás Natural e Biocombustíveis (ANP)

- [Produção de biocombustíveis](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/producao-de-biocombustiveis)
- [Série histórica do levantamento de preços de combustíveis](https://www.gov.br/anp/pt-br/assuntos/precos-e-defesa-da-concorrencia/precos/precos-revenda-e-de-distribuicao-combustiveis/serie-historica-do-levantamento-de-precos)
- [Vendas de derivados de petróleo e biocombustíveis](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/vendas-de-derivados-de-petroleo-e-biocombustiveis)

### Instituto Brasileiro de Geografia e Estatística (IBGE)

- [Sistema IBGE de Recuperação Automática (SIDRA)](https://sidra.ibge.gov.br/)
- [API SIDRA](https://apisidra.ibge.gov.br/)
- Pesquisa: Produção Agrícola Municipal (PAM).

## 4. Aquisição e preservação dos dados

Os snapshots da ANP foram obtidos por meio dos arquivos disponibilizados em seu portal oficial, preservando os formatos CSV e XLSX.

Os arquivos foram renomeados para facilitar sua identificação, sem a realização de tratamentos em seus conteúdos.

O snapshot do IBGE foi obtido por meio de uma consulta à API SIDRA realizada em 08/12/2026. Os registros retornados foram armazenados em CSV, preservando os 13 atributos e os 567 registros anteriores às etapas de tratamento e agregação regional.

A base consolidada obtida a partir dessa nova consulta apresentou correspondência integral com os 105 registros regionais produzidos anteriormente.

Entretanto, como a resposta original da primeira consulta não foi armazenada, não é possível comprovar a igualdade integral dos registros estaduais entre as duas consultas.

### Datas de aquisição dos snapshots

| Fonte | Base de dados | Data de aquisição |
| --- | --- | --- |
| ANP | Preços de combustíveis (2001–2012) | 01/12/2026 |
| ANP | Preços de combustíveis (2013–2026) | 01/12/2026 |
| ANP | Produção de biodiesel (2005–2023) | 04/12/2026 |
| ANP | Produção de biodiesel (2024–2026) | 04/12/2026 |
| ANP | Vendas de combustíveis (1990–2026) | 04/12/2026 |
| IBGE | Produção de soja (2005–2025) | 08/12/2026 |

## 5. Delimitação temporal

O período definido para o MVP compreende janeiro de 2005 a dezembro de 2025.

Os snapshots preservam os períodos originalmente disponibilizados pelas fontes, incluindo registros que não pertencem ao recorte temporal do estudo.

As operações de seleção, filtragem, padronização e agregação são realizadas posteriormente, sem modificar os arquivos desta pasta.

## 6. Condições de uso e atribuição

Os dados são provenientes de fontes públicas oficiais brasileiras e são utilizados neste projeto exclusivamente para fins acadêmicos e não comerciais.

A ANP permite a reprodução de suas informações sem fins lucrativos, desde que a fonte seja devidamente identificada.

Os dados do IBGE utilizados neste projeto correspondem a estatísticas públicas agregadas, disponibilizadas por meio da API SIDRA, no contexto da Política de Dados Abertos do Poder Executivo Federal, instituída pelo Decreto nº 8.777/2016.

A utilização e a redistribuição desses dados fundamentam-se nas diretrizes de livre utilização e reutilização de dados abertos, preservando a atribuição da fonte original.

Não são utilizados microdados sigilosos ou de acesso controlado. Não foi identificada uma licença nominal específica para a consulta realizada.

Referências:

- [Plano de Dados Abertos do IBGE](https://www.ibge.gov.br/acesso-informacao/dados-abertos.html)
- [Decreto nº 8.777/2016 — Política de Dados Abertos](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2016/decreto/d8777.htm)

A autoria institucional dos dados permanece atribuída à ANP e ao IBGE, respectivamente.

A disponibilização dos snapshots neste repositório não implica atribuição de uma nova licença aos dados originais.

## 7. Rastreabilidade e reprodutibilidade

Os arquivos desta pasta constituem a camada de dados originais (Raw) do projeto.

A utilização de versões estáticas e versionadas no GitHub permite reproduzir as análises sem a necessidade de realizar novas consultas às fontes oficiais durante a execução do MVP.

- Data de publicação dos snapshots no repositório: 08/12/2026.
- Commit inicial dos snapshots: `61e5cfd`.

Os arquivos tratados e consolidados encontram-se disponíveis separadamente na pasta [data/processed/](../processed/).
