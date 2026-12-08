# Documentação (Docs)

Esta pasta reúne os documentos de referência utilizados no MVP da Sprint de Análise de Dados e Boas Práticas da Pós-graduação em Ciência de Dados e Analytics da PUC-Rio.

## 1. Objetivo

A documentação tem como objetivos:

- Preservar as referências oficiais das fontes de dados;
- Apoiar a interpretação dos atributos e unidades de medida;
- Fundamentar as decisões metodológicas adotadas;
- Documentar as limitações e particularidades das bases;
- Contribuir para a rastreabilidade e a reprodutibilidade das análises.

## 2. Inventário dos documentos

| Documento | Fonte | Finalidade |
|---|---|---|
| [metadados-biodiesel.pdf](./metadados-biodiesel.pdf) | ANP | Documentação da produção histórica de biodiesel |
| [metadados-prod-biodiesel-grande-regiao.pdf](./metadados-prod-biodiesel-grande-regiao.pdf) | ANP | Documentação da produção regional de biodiesel |
| [metadados-vendas-derivados-petroleo-etanol.pdf](./metadados-vendas-derivados-petroleo-etanol.pdf) | ANP | Documentação da comercialização de combustíveis |

## 3. Documentos de metadados

### Produção histórica de biodiesel

- Instituição: Agência Nacional do Petróleo, Gás Natural e Biocombustíveis (ANP).
- Data de aquisição: 04/12/2026.
- Finalidade: compreender a estrutura, os atributos, a periodicidade e as unidades de medida da base histórica de produção de biodiesel.
- Fonte: [Produção de biocombustíveis](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/producao-de-biocombustiveis).

### Produção regional de biodiesel

- Instituição: ANP.
- Data de aquisição: 04/12/2026.
- Finalidade: compreender a mudança na granularidade geográfica da divulgação dos dados e fundamentar a padronização das bases de produção de biodiesel por grande região.
- Fonte: [Produção de biocombustíveis](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/producao-de-biocombustiveis).

### Vendas de derivados de petróleo e etanol

- Instituição: ANP.
- Data de aquisição: 30/11/2026.
- Finalidade: compreender os atributos, as unidades de medida e as particularidades metodológicas da série histórica de comercialização de óleo diesel.
- Fonte: [Vendas de derivados de petróleo e biocombustíveis](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/vendas-de-derivados-de-petroleo-e-biocombustiveis).

## 4. Referências complementares

### Especificação do biodiesel — ANP

- Instituição: Agência Nacional do Petróleo, Gás Natural e Biocombustíveis (ANP).
- Data de publicação: 13/07/2020.
- Última atualização da versão consultada: 14/10/2026.
- Data de aquisição: 01/12/2026.
- Finalidade: construção da série histórica mensal do percentual de mistura de biodiesel ao óleo diesel, entre 2005 e 2025.
- Fonte: [Especificação do biodiesel](https://www.gov.br/anp/pt-br/assuntos/producao-e-fornecimento-de-biocombustiveis/biodiesel/especificacao-do-biodiesel).

### Anuário Estatístico 2022 — ANP

- Instituição: ANP.
- Edição: 2022.
- Data de aquisição: 01/12/2026.
- Finalidade: referência complementar para a conferência da evolução histórica dos percentuais de mistura de biodiesel ao óleo diesel.
- Fonte: [Anuário Estatístico 2022 — ANP](https://www.gov.br/anp/pt-br/centrais-de-conteudo/publicacoes/anuario-estatistico/anuario-estatistico-2022).

As cópias consultadas dessas referências complementares são mantidas localmente, não sendo reproduzidas neste repositório.

## 5. Condições de uso e reprodução

Os documentos disponibilizados nesta pasta são provenientes do portal oficial da ANP e utilizados exclusivamente para fins acadêmicos e não comerciais.

Os termos de uso do portal da ANP permitem a reprodução total ou parcial de seu conteúdo, sem fins lucrativos, mediante a identificação da fonte.

Os arquivos foram renomeados para facilitar sua identificação, preservando integralmente seus conteúdos originais.

A autoria institucional permanece atribuída à ANP. A disponibilização dos documentos neste repositório não implica atribuição de uma nova licença aos materiais originais.

- Referência: [Termos de uso do portal da ANP](https://www.gov.br/anp/pt-br/acesso-a-informacao/termos-de-uso-privacidade-e-seguranca-1).
- Data de consulta: 08/12/2026.

## 6. Rastreabilidade e reprodutibilidade

Os documentos desta pasta complementam as informações apresentadas nas camadas de dados originais e tratados, nos notebooks auxiliares e no notebook principal do MVP.

A documentação permite identificar as fontes utilizadas e compreender os critérios adotados durante as etapas de seleção, padronização, agregação e integração dos dados.

Diretórios relacionados:

- [Dados originais (Raw)](../data/raw/)
- [Dados tratados (Processed)](../data/processed/)

Data de disponibilização dos documentos no repositório: 08/12/2026.
