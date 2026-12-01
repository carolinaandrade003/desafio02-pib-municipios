# Desafio 02 — Investigue uma pergunta com Python

## Concentração econômica e diferenças regionais do PIB municipal brasileiro

**Trilhas Inova 3 — Ciência de Dados**  
**Participante:** Carolina Santos de Andrade  
**Execução:** individual

## Fonte e objetivo

Base oficial do IBGE, **PIB dos Municípios 2010–2023**, edição 2022–2023. O arquivo original está em `dados/base_original.xlsx`, sem alterações em seu conteúdo. [Diretório de origem](https://ftp.ibge.gov.br/Pib_Municipios/2022_2023/base/).

A análise investiga concentração econômica e diferenças regionais, com aplicação ao planejamento territorial. A base contém 77.965 registros e 43 colunas; o recorte de 2019–2023 contém 27.850 registros, dos quais 5.570 correspondem a 2023.

## Perguntas e principais resultados

1. **Como evoluiu a participação dos dez municípios de maior PIB no PIB total municipal de 2019 a 2023?** A participação passou de 26,63% para 24,53% (redução de aproximadamente 2,09 pontos percentuais, calculada antes do arredondamento).
2. **Como o PIB per capita municipal se distribui entre as cinco grandes regiões em 2023?** A maior mediana foi registrada no Centro-Oeste (R$ 49.552,66), e a menor no Nordeste (R$ 15.178,56). No Sudeste, a mediana foi de aproximadamente R$ 33.018,21. As estatísticas completas e os gráficos estão no notebook.
3. **Há diferença na distribuição do PIB per capita entre os municípios do Nordeste e do Sudeste em 2023?** O teste bilateral de Mann–Whitney (α = 5%) apresentou U = 440.338 e p ≈ 1,029 × 10⁻²⁸². Rejeitamos a hipótese nula de distribuições iguais sob as premissas do teste. O resultado não demonstra causalidade.

## Preparação e limitações

Foram verificadas dimensões, tipos, ausências, duplicidades e valores não positivos. As sete variáveis selecionadas não apresentaram ausências ou duplicidades na chave ano/município. Padronizou-se o nome da região Centro-Oeste. Um registro negativo de 2012, fora do recorte, foi preservado. Não foram imputados valores setoriais indisponíveis em 2022–2023.

O PIB per capita não equivale à renda individual. A análise não controla fatores econômicos e demográficos. O teste inferencial é um exercício sob hipótese de independência, limitada pela possível dependência espacial e pela cobertura do universo municipal divulgado. Os resultados de 2022–2023 estão sujeitos a revisão pelo IBGE.

## Estrutura e execução

- `dados/base_original.xlsx`: base original do IBGE.
- `analise.ipynb`: notebook comentado, executado, com tabelas, gráficos e teste de hipótese.
- `requirements.txt`: dependências.

No terminal, a partir da raiz do projeto:

```bash
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Abra `analise.ipynb`, selecione o kernel Python e reinicie e execute todas as células. O arquivo de dados é carregado por caminho relativo.

## Reflexão

Python facilita a reprodução de filtros, agrupamentos, estatísticas e gráficos com milhares de registros. Desenvolvimento individual, com apoio de IA para elaboração e revisão do código.
