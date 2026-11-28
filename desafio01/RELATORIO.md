# Desafio 1: relatório

**Aluno(a):**

## 1. Versões dos dados

Rode o comando abaixo e complete a tabela com os 8 primeiros caracteres de cada md5:

```bash
for tag in dados-v1 dados-v2 dados-v3; do
  echo "$tag $(git show $tag:data/raw/bike.csv.dvc | awk '/md5/{print $3}')"
done
```

| Tag | md5 (8 primeiros caracteres) | Período |
|---|---|---|
| `dados-v1` | `fc7d423a` | 01/01/2011 a 31/12/2011 |fc7d423a
| `dados-v2` | `11e40c60` | 01/01/2011 a 30/06/2012 |
| `dados-v3` | `7747b2ef` | 01/01/2011 a 31/12/2012 |

## 2. Comparação no mesmo teste

Copie os números de `reports/comparacao.json`.

**Período do teste:** 2012-12-04 a 2012-12-31 (670 linhas)

| Alias | Versão | RMSE | MAE | R² |
|---|---|---|---|---|
| `@champion` | 10 | 145.45 | 96.78 | 0.18 |
| `@challenger` | 12 | 64.60 | 43.84 |0.84 |

## 3. Decisão

**Promovido ou rejeitado?**

Promovido

**Justificativa (2 a 3 frases):**

Com os dados atualizados até o final de 2012, o modelo @challenger (versão 12) cortou o erro das previsões praticamente pela metade em relação ao @champion (versão 10), baixando o erro médio de 96.78 para 43.84 bicicletas e o RMSE de 145.45 para 64.60. Sua precisão em acompanhar a variação real da demanda também saltou de 19% para 84% (R²), o que justifica promovê-lo a novo @champion.

## 4. O que cada ferramenta fez nesse projeto?

**Pergunta 01:**
Com suas palavras, quais os dois usos do DVC nesse projeto?

O primeiro foi para versionar o dataset (data/raw/bike.csv) por meio do arquivo .dvc e do remote, ligando cada versão de dados a uma tag do Git (dados-v1, dados-v2, dados-v3). 
O segundo uso foi definir e reproduzir o pipeline de dados.


**Pergunta 02:**
Com suas palavras, para que serve o MLflow nesse projeto?

O MLflow funciona como um "histórico" e um "catálogo" do modelos. Ele guarda os testes, organiza cada nova versão do modelo que treinamos e ajuda a comparar o modelo atual (@champion) com o novo candidato (@challenger), deixando registrado com etiquetas (tags) se o modelo novo foi aprovado ou não e o porquê.
Além de ser muitos mais visual, facilitando na análise das runs e métricas das mesmas.

