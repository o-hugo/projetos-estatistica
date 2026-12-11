# Projetos de estatística e ciência de dados

Índice dos meus projetos públicos de estatística, séries temporais, inferência bayesiana e engenharia de dados.
Cada projeto tem o próprio repositório; aqui ficam a visão geral, o status e as regras que valem para todos.

Hugo Matheus, graduando em Estatística (UFAM). Site: [o-hugo.github.io/portfolio](https://o-hugo.github.io/portfolio)

## Como ler este índice

- **Publicado:** repositório público, pronto para consulta.
- **Em preparação:** a versão pública ainda está sendo montada, com dados sintéticos quando o original é sensível.
- Os projetos que nasceram de trabalho institucional ou de assessoria a pesquisas usam apenas dados sintéticos ou públicos. Veja [DADOS.md](DADOS.md) e [AUTORIA.md](AUTORIA.md).

## Monitoramento de séries temporais e controle estatístico de processos

| Projeto | Métodos | Status |
| --- | --- | --- |
| [Monitoramento de indicadores com BSTS + CUSUM](https://github.com/o-hugo/bsts_bayesian_cusum_monitoring_censored) | Séries temporais estruturais bayesianas, CUSUM sobre erros de previsão, calibração por Monte Carlo | Publicado |
| SARIMA e cartas de controle para indicadores mensais | SARIMA, comparação R e Python, limites de controle ajustados para autocorrelação AR(1), T² de Hotelling | Em preparação |
| CEP bayesiano em controle de qualidade de embalagens | Controle estatístico de processos com abordagem bayesiana, dados públicos do Kaggle | Em preparação |

## Engenharia e qualidade de dados

| Projeto | Métodos | Status |
| --- | --- | --- |
| [Pipeline ETL de dados de saúde e análise exploratória](https://github.com/o-hugo/portfolio) | Python, DuckDB, SQL, Parquet, notebooks 01 e 03 do portfólio | Publicado |
| Padronização de bases administrativas com DuckDB e Parquet | Pipeline ETL, testes de consistência, gerador de base sintética com o mesmo esquema | Em preparação |
| Extração de microdados do DATASUS com PySUS | SIH e SIM, tratamento e construção de bases para pesquisa | Em preparação |

## Assessoria estatística em pesquisa

| Projeto | Métodos | Status |
| --- | --- | --- |
| Planejamento amostral e análise de poder | Correção para população finita, poder com alocação desigual, sensibilidade, ajuste para não resposta | Em preparação |
| Testes exatos e de permutação para tabelas de contingência | Teste exato de Fisher, qui-quadrado por permutação, V de Cramér corrigido com intervalo bootstrap | Em preparação |
| ANCOVA bayesiana | Regressão e análise de covariância bayesiana, diagnósticos e interpretação | Em preparação |

## Modelagem e inferência

| Projeto | Métodos | Status |
| --- | --- | --- |
| [Modelos não lineares de efeitos mistos robustos](https://github.com/o-hugo/robust_nlme_analysis) | Inferência aproximada com distribuições t de Student, slash e normal contaminada (Gomes et al., 2022) | Publicado |

## Dados espaciais e educação

| Projeto | Métodos | Status |
| --- | --- | --- |
| [Painel do IDEB em R](https://github.com/o-hugo/painel_ideb_em_R) | Visualização interativa com dados públicos do INEP | Publicado |
| [Regressão linear espacial](https://github.com/o-hugo/dashboard_regressao_espacial) | Painel interativo com código e literatura de regressão espacial | Publicado |
| [Introdução à geoestatística](https://github.com/o-hugo/introduction_to_geo_statistics) | Estudos em Python com base no livro *Geographic Data Science* | Publicado |

## Ensino

| Projeto | Métodos | Status |
| --- | --- | --- |
| [App de monitoria de Probabilidade B](https://github.com/o-hugo/app_probabilidade_b_monitoria) | Listas resolvidas e material de estudo em um site estático | Publicado |

## Referências

- Gomes et al. (2022). Fast inference for robust nonlinear mixed-effects models.
- Drechsler, J. (2011). *Synthetic Datasets for Statistical Disclosure Control*. Springer.
- Nowok, B.; Raab, G. M.; Dibben, C. (2016). synthpop: Bespoke creation of synthetic data in R. *Journal of Statistical Software*, 74(11).
