
# Dados tratados (Processed)

## 1. Objetivo

Esta pasta contém as bases de dados tratadas e consolidadas utilizadas no MVP da Sprint de Análise de Dados e Boas Práticas da Pós-graduação em Ciência de Dados e Analytics da PUC-Rio.

Os arquivos são provenientes do processamento dos snapshots armazenados na camada [Raw](../raw/) e da construção da série histórica do percentual de mistura de biodiesel ao óleo diesel.

O processamento teve como objetivos:

- Delimitar o período de análise entre 2005 e 2025;
- Selecionar os atributos relevantes para o estudo;
- Padronizar os atributos temporais e geográficos;
- Adequar as granularidades das bases;
- Verificar a qualidade e a integridade dos dados;
- Preparar as bases para posterior integração.

## 2. Inventário dos arquivos

| Arquivo | Registros | Atributos | Granularidade |
| --- | ---: | ---: | --- |
| `producao_biodiesel_anp_2005_2025.csv` | 1.260 | 4 | Mensal e regional |
| `producao_soja_ibge_2005_2025.csv` | 105 | 3 | Anual e regional |
| `mistura_biodiesel_2005_2025.csv` | 252 | 4 | Mensal e nacional |
| `precos_diesel_anp_2005_2025.csv` | 1.255 | 6 | Mensal e regional |
| `vendas_diesel_anp_2005_2025.csv` | 1.260 | 4 | Mensal e regional |

As bases possuem granularidades distintas e serão integradas considerando suas respectivas chaves temporais e geográficas.

## 3. Caracterização das bases

### 3.1. Produção de biodiesel — ANP

Base principal do MVP, contendo o volume mensal de produção de biodiesel, em metros cúbicos (m³), para as cinco grandes regiões brasileiras.

O processamento contemplou:

- Seleção do período de 2005 a 2025;
- Compatibilização das granularidades dos snapshots históricos e recentes;
- Agregação mensal e regional;
- Preservação dos registros com produção igual a zero;
- Validação da integridade dos volumes após a agregação.

A base possui 1.260 registros, correspondentes a 21 anos, 12 meses e cinco regiões.

Foram preservados 65 registros com produção igual a zero.

### 3.2. Produção de soja — IBGE

Base contendo a produção anual de soja, em toneladas (t), agregada por grande região brasileira.

O processamento contemplou:

- Seleção dos atributos relevantes;
- Tratamento dos caracteres especiais retornados pela API SIDRA;
- Mapeamento das unidades da Federação para suas respectivas regiões;
- Agregação anual e regional;
- Validação da integridade dos volumes produzidos.

A base possui 105 registros, correspondentes a 21 anos e cinco regiões.

A produção anual será utilizada como informação contextual na integração com as bases mensais, sem divisão artificial do volume anual entre os meses.

### 3.3. Percentual de mistura de biodiesel

Base construída a partir dos marcos históricos do percentual de mistura de biodiesel ao óleo diesel, disponibilizados pela ANP.

Foram identificados 21 marcos históricos, utilizados para a construção de uma série mensal de janeiro de 2005 a dezembro de 2025.

A base possui 252 registros, distribuídos em:

- 36 registros de regime facultativo;
- 216 registros de regime obrigatório.

O percentual possui abrangência nacional e será associado igualmente às cinco regiões brasileiras em cada mês.

Os valores representam referências regulatórias e não medições da mistura efetivamente praticada.

Fonte:

- [ANP — Especificação do biodiesel e histórico da mistura](https://www.gov.br/anp/pt-br/assuntos/producao-e-fornecimento-de-biocombustiveis/biodiesel/especificacao-do-biodiesel)

### 3.4. Preços de diesel — ANP

Base contendo informações mensais e regionais sobre os preços de revenda do óleo diesel.

Foram selecionados os seguintes indicadores:

- Preço médio de revenda (R$/litro);
- Desvio padrão dos preços de revenda;
- Número de postos pesquisados.

A base possui 1.255 registros, correspondentes a 99,60% das combinações mensais e regionais esperadas.

Os cinco registros ausentes correspondem a setembro de 2020, período afetado pela interrupção da pesquisa de preços da ANP entre 18/08/2020 e 17/10/2020.

Essa ausência foi preservada, sem imputação de valores nesta etapa.

Os preços estão expressos em valores nominais, sem correção inflacionária.

### 3.5. Vendas de diesel — ANP

Base contendo o volume mensal de óleo diesel comercializado, em metros cúbicos (m³), por grande região brasileira.

O processamento contemplou:

- Seleção do produto óleo diesel;
- Delimitação do período de 2005 a 2025;
- Padronização dos atributos temporais e geográficos;
- Agregação mensal e regional;
- Validação da integridade dos volumes comercializados.

A base possui 1.260 registros, com cobertura completa das combinações mensais e regionais esperadas.

## 4. Validação da qualidade dos dados

| Base | Valores nulos | Duplicidades | Registros esperados | Registros disponíveis |
| --- | ---: | ---: | ---: | ---: |
| Produção de biodiesel | 0 | 0 | 1.260 | 1.260 |
| Produção de soja | 0 | 0 | 105 | 105 |
| Percentual de mistura | 0 | 0 | 252 | 252 |
| Preços de diesel | 0 | 0 | 1.260 | 1.255 |
| Vendas de diesel | 0 | 0 | 1.260 | 1.260 |

A ausência de valores nulos na base de preços não significa cobertura temporal completa, uma vez que os registros de setembro de 2020 não estão presentes no arquivo.

As verificações contemplaram dimensões, tipos de dados, unicidade das chaves, cobertura temporal e geográfica e integridade dos valores.

Nas comparações de volumes envolvendo números de ponto flutuante, foi considerada uma tolerância absoluta de 0,000001 m³, quando aplicável.

## 5. Estratégia de integração

A base de produção de biodiesel será utilizada como referência para a integração das demais fontes.

| Base complementar | Chave de integração |
| --- | --- |
| Produção de soja | ano, regiao |
| Percentual de mistura | ano, mes |
| Preços de diesel | ano, mes, regiao |
| Vendas de diesel | ano, mes, regiao |

A integração será realizada por meio de junções à esquerda (LEFT JOIN), preservando os registros da base principal.

Antes da integração, será necessária a compatibilização da nomenclatura da região Centro-Oeste, considerando a diferença entre os valores `CENTRO OESTE` e `CENTRO-OESTE`.

A dimensão esperada do dataset integrado é de 1.260 registros e 11 atributos.

Essa dimensão será confirmada após a execução e validação das operações de integração.

## 6. Rastreabilidade e reprodutibilidade

Os arquivos desta pasta representam os resultados das etapas individuais de preparação das bases.

Os snapshots originais permanecem preservados na camada [Raw](../raw/), permitindo a reprodução dos procedimentos de tratamento e consolidação.

- Período de referência: 2005–2025.
- Data de publicação dos arquivos: 08/12/2026.
- Commit dos snapshots originais: `61e5cfd`.
- Commit inicial das bases tratadas: `5e1bdcf`.

As etapas de integração, análise exploratória e pré-processamento analítico serão desenvolvidas no notebook oficial do MVP.
