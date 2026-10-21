# Análise de Qualidade de Dados — Gastos do Ministério da Saúde

Diagnóstico estatístico dos gastos diretos do Governo Federal (Ministério da Saúde, dezembro/2023), avaliando se os dados, como são publicados, estão prontos para alimentar um modelo de IA.

Trabalho da disciplina **CEC1730 — Probabilidade e Estatística**, do curso de **Ciência de Dados e Inteligência Artificial da PUC**.

**Autor:** Ian Alves Sousa

## Objetivo

Aplicar os conceitos de **Análise Exploratória de Dados (AED)** vistos na disciplina (medidas de posição, medidas de dispersão e correlação linear) a uma base pública real. A ideia é identificar problemas de qualidade que afetariam o treino de um modelo de IA.

## Dataset

- **Fonte:** Portal da Transparência do Governo Federal (*Execução da Despesa*, dados abertos)
- **Recorte:** Ministério da Saúde, competência 2023/12
- **Arquivo:** `gastos_saude_2023_12.csv` (~4.800 lançamentos, 14 colunas)

Colunas principais:

| Tipo | Colunas |
|------|---------|
| Numéricas (R$) | `valor_empenhado`, `valor_liquidado`, `valor_pago` (as três fases da execução da despesa) |
| Categóricas | `orgao_superior`, `orgao_subordinado`, `unidade_gestora`, `funcao`, `subfuncao`, `acao`, `categoria_economica`, `grupo_despesa`, `elemento_despesa`, `modalidade_despesa` |

## Etapas da análise

O notebook `Projeto_AED_Gastos_Saude.ipynb` segue estas etapas:

1. **Carregamento e preparação:** leitura do CSV, inspeção de tipos e tratamento de valores ausentes (`dropna` nas colunas de valor).
2. **Análise descritiva automatizada:** função reutilizável que gera média, mediana, desvio padrão, mínimo, máximo e n.
3. **Histogramas + KDE (escala log):** forma das distribuições e cálculo de assimetria (skewness).
4. **Boxplots e regra de Tukey (1,5 × IQR):** identificação e contagem de outliers.
5. **Correlação de Pearson:** relação entre valor empenhado e valor pago, com diagrama de dispersão e p-valor.
6. **Conclusão:** os dados estão prontos para IA?

## Principais resultados

- **Assimetria extrema:** skewness acima de 20 em todas as variáveis de valor. A média chega a ser ~600× maior que a mediana, então a mediana é a medida de "gasto típico" mais confiável.
- **Muitos outliers:** cerca de 17–18% das observações são outliers pela regra de Tukey. Isso reflete poucos contratos gigantes (vacinas, medicamentos, repasses ao SUS) em meio a muitos pagamentos pequenos.
- **Valores negativos:** a base tem estornos e cancelamentos, que pedem uma decisão de modelagem explícita.
- **Correlação empenhado × pago:** r ≈ 0,61 (moderada a forte, estatisticamente significativa), com r² ≈ 0,37.

**Conclusão:** a base é oficial e quase não tem valores ausentes, mas **não está pronta para um modelo de IA** sem tratamento. Antes de treinar, seria preciso aplicar transformação log, winsorization ou modelos robustos (árvores, XGBoost, regressão quantílica), além de fazer engenharia de features. Também faltaria representatividade temporal: um único mês não captura a sazonalidade.

## Como executar

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook Projeto_AED_Gastos_Saude.ipynb
```

O notebook também roda no Google Colab. Basta enviar o CSV e ajustar a variável `CAMINHO`, se necessário.

## Tecnologias

Python · pandas · NumPy · Matplotlib · seaborn · SciPy
