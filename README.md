# Julius — Quanto você pagou nisso?

Monitoramento de preços a partir de notas fiscais de compras.

O Julius tem como objetivo reunir preços efetivamente pagos em uma base relacional. Cada observação de preço fica vinculada ao item e à nota fiscal de origem para que seja possível comparar compras por produto, estabelecimento e período.

## Escopo

- Preservar os dados originais da compra e identificar duplicidades, lacunas e divergências no reprocessamento das notas.
- Comparar produtos e embalagens equivalentes por unidades comuns, como R$/kg e R$/L, com regras documentadas de conversão e desconto.
- Explorar tendências, dispersão e valores atípicos em Jupyter, com pandas e NumPy.
- Demonstrar tratamento de dados com Python, modelagem relacional e SQL avançado, com um recorte em Oracle e PL/SQL e medições de desempenho de uma consulta representativa.
- Conciliar documentos fiscais com uma fonte independente de controle de compras quando ela estiver disponível.

## Desenvolvimento

O trabalho é organizado em issues no [quadro do Julius](https://github.com/users/felipedpgabriel/projects/1/views/1). Uma branch de tarefa sai de `main`, passa pela validação em `test` e é integrada a `main` em um segundo pull request.

- [Processo de desenvolvimento](docs/processo-de-desenvolvimento.md) — etapas do quadro, branches, revisão, validação e releases.
- [Changelog](CHANGELOG.md) — mudanças relevantes por versão.
