# Política de dados

Nenhum repositório deste índice contém dados reais de instituições onde trabalhei ou de pesquisas que assessorei.

## Regras

1. **Dados públicos** (por exemplo, INEP, IBGE, DATASUS, Kaggle) podem ser usados como estão, citando a fonte e respeitando a licença.
2. **Dados sensíveis ou institucionais** são substituídos por dados sintéticos. A versão pública reproduz a estrutura (colunas, tipos, cardinalidades) e as propriedades estatísticas necessárias para demonstrar o método, nunca registros reais.
3. **Séries temporais** sintéticas são simuladas a partir de um modelo com parâmetros arredondados, com mudanças de patamar injetadas em datas conhecidas, para que a detecção possa ser verificada.
4. **Tabelas** sintéticas seguem a síntese sequencial por modelos condicionais, como no synthpop (Nowok, Raab e Dibben, 2016) ou no Synthetic Data Vault (Patki, Wedge e Veeramachaneni, 2016).
5. **Antes de publicar**, o risco de revelação é verificado. Dado sintético reduz esse risco, mas não o elimina (Drechsler, 2011).
6. Cada repositório traz o script que gerou os dados sintéticos, para que a geração seja reprodutível.

## Referências

- Drechsler, J. (2011). *Synthetic Datasets for Statistical Disclosure Control: Theory and Implementation*. Springer.
- Nowok, B.; Raab, G. M.; Dibben, C. (2016). synthpop: Bespoke creation of synthetic data in R. *Journal of Statistical Software*, 74(11), 1-26.
- Patki, N.; Wedge, R.; Veeramachaneni, K. (2016). The Synthetic Data Vault. *IEEE International Conference on Data Science and Advanced Analytics (DSAA)*, 399-410.
