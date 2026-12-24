# Portfólio de BI · Gestão de Frota

Painéis de **gestão de frota** que desenvolvi em **Power BI** como Jovem Aprendiz (2024–2026), recriados em HTML para mostrar a lógica e o layout dos indicadores. Os **dados são 100% fictícios**.

[![Abrir demonstração](img/abrir.svg)](https://heb-ert.github.io/frota-bi-vitrine/)

[![Tela Visão geral da demonstração, com os indicadores de diesel, checklist, pneus, multas e documentos](og-image.png)](https://heb-ert.github.io/frota-bi-vitrine/)

## Páginas

| Página | O que responde |
|---|---|
| **Visão geral** | Como estão as cinco frentes no mês, contra a meta, e o que precisa de ação agora (alertas por exceção). |
| **Diesel** | Média de km/l x meta da região e do tipo de veículo, custo esperado x real (prejuízo x economia), orçado x realizado, litros por caixa e validação dos lançamentos. |
| **Pneus · Sulco** | Painel de sulco com as 4 medidas por pneu e posição, pneus abaixo de 3 mm e entre 3 e 5 mm, estado da aferição e consumo/desgaste x meta por centro de custo. |
| **Pneus · Aferições** | Cumprimento do prazo de 30 dias entre aferições, por mês e por placa. |
| **Multas · Gestão / Detalhe** | Valor por motorista e por placa, cidade, gravidade, modalidade, origem da informação, tratativa aplicada e dias sem multas. |
| **Checklist / Métricas** | Aderência de saída e retorno x meta mensal, tempo de realização, NOK por prioridade e banco de pontuação com faixas de medida. |
| **Frota · Documentos** | Ficha do veículo, conformidade documental por operação e agenda de vencimentos (documento, extintor, cronotacógrafo). |
| **Sobre o projeto** | Contexto, lógica dos indicadores e melhorias de layout. |

## Lógica dos indicadores

- **Performance diesel** = litros esperados ÷ litros reais, com litros esperados = km rodado ÷ meta de km/l da região e do tipo de veículo.
- **Prejuízo x economia** = custo real − custo esperado (litro esperado × preço do litro).
- **Litros por caixa** = litros ÷ caixas transportadas, meta 0,45.
- **Aderência do checklist** = realizados ÷ previstos; meta de 90% no 1º trimestre e 100% a partir de abril.
- **Banco de pontuação**: 100 pontos no início do ano; faixas 100 / 95–99 / 90–94 / 85–89 = OK, advertência verbal, advertência escrita, suspensão.
- **Pneus**: aferição a cada 30 dias; sulco abaixo de 3 mm = retirar, de 3 a 5 mm = programar troca.
- **Conformidade documental** = itens em dia ÷ itens aplicáveis.

## Decisões de layout

- **Regra 3-30-300** ([SQLBI](https://www.sqlbi.com/articles/introducing-the-3-30-300-rule-for-better-reports/)): KPIs com meta no topo, depois onde está o desvio, depois o detalhe.
- O mais importante no canto superior esquerdo e grade alinhada ([Microsoft Learn](https://learn.microsoft.com/en-us/training/modules/power-bi-effective-reports/2-design-layout)).
- Comparação com meta ou período anterior em todo número e alertas por exceção ([Geotab](https://www.geotab.com/blog/fleet-management-dashboard/)).
- Barras contra a meta para rankings, no lugar de pizzas e áreas.
- Os dois temas do projeto original: claro ("Aquamarine Melon") e escuro.

## Tecnologia

- Original: Power BI, Power Query e Excel (planilhas de lançamento diário).
- Vitrine: um único `index.html` com HTML, CSS e JavaScript puro e gráficos em SVG, sem bibliotecas.

## Aviso

Motoristas, placas, matrículas, valores e metas exibidos são inventados e não representam nenhuma empresa.

---

Hebert Souza Santos · [LinkedIn](https://www.linkedin.com/in/hebertsouzasantos) · [GitHub](https://github.com/Heb-ert)
