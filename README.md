# Academic Intelligence Platform

**Seven offline tools for academic planning · Sete ferramentas para planejamento acadêmico**

Independent project by Thiago Lingener. MIT license. Portuguese interface, fictional examples, no external services. All calculations run locally.

## Quick start / Como começar

Download the ZIP from the GitHub Code menu, extract all files into one folder and open `index.html` in a browser. Select a tool in the navigation bar. No installation or account required.

No menu Code do GitHub, escolha Download ZIP. Extraia a pasta e abra `index.html` no navegador. Nos cinco simuladores temáticos, clique em **Guardar cenário**, altere uma premissa e compare os resultados. **Restaurar exemplo** limpa a comparação.

| Tool / Arquivo | Example / Exemplo |
| --- | --- |
| [Class planning · Turmas](index.html) | With 63 students, reducing the group limit from 24 to 20 raises teaching time from 18 to 24 h/week. Compare a variação com o cenário inicial. |
| [Retention · Permanência](retention.html) | Two successive 10% losses leave 162 of 200 students. Cada taxa se aplica ao saldo anterior, arredondado por período. |
| [Workload · Docentes](workload.html) | 60 hours of demand and 54 available leave a 6-hour gap. Desconte a reserva individual antes de somar a capacidade. |
| [Finance · Viabilidade](finance.html) | Fixed costs divided by positive unit margin, rounded up, give break-even enrollment. O saldo final desconta o investimento inicial uma vez. |
| [KPIs · Indicadores](indicators.html) | Compare occupancy, retention and pass rates with targets. Diferenças em pontos percentuais, excluindo taxas sem denominador. |
| [Risk · Riscos](risks.html) | Rank likelihood × impact after mitigation. A redução afeta a probabilidade, com piso de um. |
| [Local assistant · Assistente](assistant.html) | A small multinomial Naive Bayes classifier ranks tools using Portuguese vocabulary. Pergunte “Quantas horas docentes faltam?” para abrir a sugestão de carga horária. |

## Assumptions / Limites

Class planning assumes full initial enrollment, one month of constant costs and teaching included in fixed costs. The finance tool adds discounts and upfront investment. Neither models taxes, defaults or capacity-driven cost changes. Workload totals do not resolve timetable conflicts.

Os resultados são simulações agregadas. As escalas de risco são ilustrativas. O assistente usa vocabulário manual, pesos com suavização de Laplace e até duas sugestões. Não gera texto livre nem avalia pessoas. Não insira informações confidenciais.

## Development / Desenvolvimento

Run both commands with Node.js 18 or newer in the project folder. No packages required.

```sh
node test.cjs
node suite.cjs
```

The original seven tests cover the class model. Eighteen more check scenarios, invalid inputs and topic routing. The suite also checks script syntax and navigation links.

For contributions, include a fictional example, expected output and regression test. Keep pages usable offline. Report issues with reproduction steps, no private records.

Para contribuir, documente a premissa, o exemplo fictício e o resultado esperado. Execute os dois testes e confira a navegação com teclado antes de propor alterações.

## Changes / Histórico

- 0.2 · Scenario comparison, five focused calculators, local question routing and expanded tests.
- 0.1 · Initial class planning model and seven regression checks.
