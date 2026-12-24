# <img src="img/velo-icone.svg" width="36" alt=""> Velo · Gestão de frota

Painéis de **gestão de frota** que desenvolvi em **Power BI** como Jovem Aprendiz (2024–2026), recriados em HTML para mostrar a lógica e o layout dos indicadores. Os **dados são 100% fictícios**.

[![Abrir demonstração](img/abrir.svg)](https://heb-ert.github.io/frota-bi-vitrine/)

[![Tela Início da demonstração, com os indicadores de diesel, checklist, pneus, multas e documentos](og-image.png)](https://heb-ert.github.io/frota-bi-vitrine/)

## Telas

| Tela | O que responde |
|---|---|
| **Início** | Como estão diesel, checklist, pneus, multas e documentos no mês, o consumo por região e o que precisa de atenção hoje. |
| **Pendências** | Lista única do que precisa de ação, do mais crítico para o menos, com atalho para a tela de origem. |
| **Diesel** | Média de km/l x meta da região e do tipo de veículo, economia ou prejuízo por motorista, custo realizado x orçado, litros por caixa e conferência dos lançamentos. |
| **Pneus: Sulco e Aferições** | As 4 medidas de cada pneu, o que retirar e o que programar, consumo e desgaste por centro de custo e o prazo de 30 dias entre aferições. |
| **Multas: Resumo e Registros** | Valor por motorista e placa, cidade, gravidade, medida aplicada e dias sem multa. |
| **Checklist: Realização e Pontuação** | Saída e retorno x meta do mês, itens NOK por prioridade, tempo de realização e banco de pontos com as faixas de medida. |
| **Frota** | Ficha de cada veículo com cadastro, vencimento de documentos, extintor e cronotacógrafo e os indicadores do ano. |

## Lógica dos indicadores

- **Atingimento do diesel** = litros esperados ÷ litros reais, com litros esperados = km rodado ÷ meta de km/l da região e do tipo de veículo.
- **Resultado do diesel** = custo esperado − custo real (litro esperado × preço do litro).
- **Litros por caixa** = litros ÷ caixas transportadas, meta 0,45.
- **Checklist realizado** = realizados ÷ previstos; meta de 90% no 1º trimestre e 100% a partir de abril.
- **Banco de pontuação**: 100 pontos no início do ano; faixas 100 / 95–99 / 90–94 / 85–89 = OK, advertência verbal, advertência escrita, suspensão.
- **Pneus**: aferição a cada 30 dias; sulco abaixo de 3 mm = retirar, de 3 a 5 mm = programar troca.
- **Documentos em dia** = itens em dia ÷ itens aplicáveis.

## Decisões de layout

- Menu lateral por assunto, filtros no topo de cada tela e a data dos dados sempre visível.
- Primeiro os números do mês, depois onde está o desvio e por fim os registros, na linha da regra 3-30-300 ([SQLBI](https://www.sqlbi.com/articles/introducing-the-3-30-300-rule-for-better-reports/)).
- Clicar num veículo abre a ficha dele, e clicar num mês do gráfico filtra a tela.
- Barras para rankings, no lugar de pizzas. Situação sempre com texto, além da cor.
- Tema escuro e claro.

## Tecnologia

- Original: Power BI, Power Query e Excel (planilhas de lançamento diário).
- Vitrine: um único `index.html` com HTML, CSS e JavaScript puro e gráficos em SVG, sem bibliotecas. Fonte Plus Jakarta Sans, sob a [SIL Open Font License](LICENCA-FONTE.txt).

## Aviso

Motoristas, placas, matrículas, valores e metas exibidos são inventados e não representam nenhuma empresa.

---

Hebert Souza Santos · [LinkedIn](https://www.linkedin.com/in/hebertsouzasantos) · [GitHub](https://github.com/Heb-ert)
