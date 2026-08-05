# Fix: custo de compute Neon disparado por scheduled function

## Contexto
O projeto Neon "virtual-teams" esta consumindo ~49 CU-hrs/mes porque uma funcao agendada do Netlify nunca deixa o banco suspender (o Neon suspende apos 5 min de inatividade, mas a funcao roda a cada 2 min).

## Onde esta o problema
Arquivo: netlify/functions/sweeper-scheduled.ts

Linha final: export const config = { schedule: "*/2 * * * *" };

## O que fazer
1. Aumentar o intervalo do schedule de 2 minutos para algo como 20 ou 30 minutos, considerando que este e um ambiente de demonstracao/POC sem trafego real de producao.

2. Se possivel, adicionar uma checagem no inicio da funcao para encerrar rapido, sem tocar o banco, quando nao houver runs em_andamento ha mais tempo que o limite. Hoje a funcao ja faz um select sempre, o que mantem a conexao ativa.

3. Documentar no README que esse intervalo foi ajustado propositalmente para reduzir custo de compute no Neon, que faz autosuspend em 5 minutos de inatividade.

4. Opcional: se este projeto nao estiver em uso ativo, considerar desativar a funcao agendada por completo ate haver necessidade real.

## Criterio de aceite
O schedule do sweeper nao e mais menor que 5 minutos.

Compute hours do projeto no Neon caem de forma visivel no dashboard de billing apos alguns dias.
