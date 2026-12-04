# Regras de cálculo
## Variáveis
C = custo base em reais (materiais, embalagem, mão de obra e outros custos diretos).
r = soma das despesas rateadas, impostos, comissão e taxas proporcionais à venda, em fração decimal.
m = margem desejada; m_min = margem mínima; P = preço escolhido.

## Fórmulas
- Preço recomendado: C / (1 - r - m).
- Preço mínimo: C / (1 - r - m_min).
- Resultado escolhido: P - C - P*r.
- Margem efetiva: resultado / P.
- Desconto máximo sobre preço de referência P: max(0, P - preço mínimo); percentual = valor / P, se P > 0.
- Sempre mostrar resultado em reais após desconto; se P já estiver abaixo do mínimo, sinalizar o déficit.

## Validação
- Bloquear cálculo quando o denominador for menor ou igual a zero.
- Não dividir por preço zero; rejeitar valores não finitos ou negativos onde não fizerem sentido.
- Distinguir margem sobre venda de acréscimo sobre custo.
- Não presumir taxas; evitar duplicar despesas e DAS do MEI.
- Documentar rateio, tratamento do DAS e política de arredondamento antes de implementar; preservar o limite mínimo após arredondar.
- Comparar canais usando taxas e condições informadas.

## Exemplo sintético para teste
C = R$ 80, r = 10%, m = 20%, m_min = 10%.
Preço recomendado exato = 80/0,70; mínimo = R$ 100.
Para P = R$ 120: resultado = R$ 28; margem = 23,333...%; desconto máximo = R$ 20.
Exemplo ilustrativo, não taxa real nem recomendação tributária.
