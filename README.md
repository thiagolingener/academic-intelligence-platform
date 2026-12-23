# Academic Intelligence Platform

A small offline calculator for exploring how attrition changes class size, teaching hours and monthly operating balance. Independent prototype with invented inputs. No external services, tracking, storage or student records.

Open index.html in a browser. The interface is in Brazilian Portuguese. With 70 seats and 10% attrition, 63 students remain. Try changing the group limit from 24 to 20. The weekly workload increases from 18 to 24 hours. Fixed costs stay constant by design.

## Model

The initial class is full. Round the remaining headcount to the nearest integer. Multiply it by tuition minus variable cost and subtract monthly fixed costs, including teaching. Divide fixed costs by positive unit margin and round up for break-even enrollment. Nonpositive margins cannot cover fixed costs. Round group counts up before multiplying by weekly hours. This single-month example excludes taxes, discounts and changes in staffing costs.

## Em português

Abra index.html no navegador e ajuste os controles. Com 70 vagas e evasão de 10%, restam 63 alunos. Reduza o limite de 24 para 20 alunos por grupo. A carga passa de 18 para 24 horas semanais. O custo fixo permanece constante. Use Restaurar exemplo para recomeçar.

O simulador considera apenas um mês, sem impostos, descontos ou variação do custo docente. Use somente exemplos fictícios. Não inclua planilhas, credenciais ou dados de terceiros nas contribuições.

## Tests / Testes

Run / execute `node test.cjs` with Node.js 18+. No installation of packages required.
