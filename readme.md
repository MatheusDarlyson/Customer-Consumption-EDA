# 📈 Análise Exploratória de Dados (EDA) de Consumo de Clientes

Este projeto consiste em uma Análise Exploratória de Dados (EDA) realizada sobre um dataset de consumo de clientes. O objetivo é entender o perfil do consumidor, seus hábitos de compra e a distribuição dos valores gastos.

O notebook executa etapas de ETL (Extração, Transformação e Carga) e diversas visualizações para gerar *insights* sobre o comportamento da clientela.

## 💾 Dataset e ETL

O projeto inicia com a leitura do arquivo `consumo_clientes.csv`.

### **Transformações Aplicadas:**

1.  **Exclusão de Colunas:** As colunas `Ocupacao` e `Cidade_anos` foram removidas por serem consideradas pouco úteis ou com conteúdo ambíguo para o contexto da análise.
2.  **Tratamento de Valores Nulos:** As linhas com valores nulos na variável `Prod_Cat_2` foram removidas (`dropna()`) para simplificar o dataset.
3.  **Renomeação:** A coluna `Idade` foi renomeada para `Faixa_Etaria` para refletir melhor o formato dos dados.

O dataset resultante foi salvo como `arquivo_filtrado.csv`.

### **Colunas Finais:**

| Coluna | Descrição | Tipo |
| :--- | :--- | :--- |
| `Cliente_ID` | Identificador único do cliente. | `int64` |
| `Prod_ID` | Identificador único do produto. | `object` |
| `Genero` | Gênero do cliente. | `object` |
| `Faixa_Etaria` | Faixa etária (ex: "26-35"). | `object` |
| `Categoria_Cidade` | Categoria da cidade (A, B, C). | `object` |
| `Estado_Civil` | Estado civil (0 ou 1). | `int64` |
| `Prod_Cat_1` | Categoria principal do produto. | `int64` |
| `Prod_Cat_2` | Categoria secundária do produto. | `float64` |
| `Valor_Compra` | Valor da transação. | `int64` |

## 📊 Análises e Visualizações

### 1. Análise Estatística de `Valor_Compra`

| Métrica | Resultado |
| :--- | :--- |
| **Média** | 10069.02 |
| **Mediana** | 8775.0 |
| **Desvio Padrão**| 5186.63 |
| **1º Quartil (Q1)** | 6105.0 |
| **3º Quartil (Q3)** | 15190.0 |

**Insight:** A distribuição do valor de compra é concentrada em valores mais baixos (mediana < média), com uma pequena parcela de compras de valores muito altos, sugerindo uma clientela diversificada.

### 2. Distribuição por Gênero

* O **sexo masculino (`M`)** apresenta uma frequência de compra significativamente maior que o **sexo feminino (`F`)**.
* **Frequências:** M: 284.900 | F: 91.530

### 3. Proporção por Categoria de Cidade

* A **Categoria B** é a mais predominante em termos de frequência de compras (42.5%), seguida pela **Categoria C** (32.5%) e **Categoria A** (25.0%).
* **Insight:** As classes/categorias com maior volume de consumo (B e C) parecem ser as de renda mais baixa (pela lógica de classes B e C serem mais pobres do que A), indicando que a loja é mais popular entre esses públicos.

### 4. Valor de Compra por Faixa Etária

* As faixas etárias de **26-35 anos** e **36-45 anos** são as que apresentam as **maiores medianas** de `Valor_Compra`, indicando que este é o principal grupo de consumidores em termos de gasto.
* As faixas **0-17** e **55+** possuem medianas menores, sugerindo um gasto médio inferior.

### 5. Análise do Gráfico de Dispersão (`Valor_Compra` vs `Prod_Cat_1`)

* O gráfico mostra que produtos na **Categoria 1** possuem uma ampla variação de preço.
* **Conclusão Sugerida:** O perfil de consumo predominante (homens, 26-45 anos) e a natureza dos produtos vendidos (alta variação de preço na Categoria 1) levam à **suposição** de que a loja possa ser especializada em **autopeças** ou **artigos de construção/ferramentas**.

---