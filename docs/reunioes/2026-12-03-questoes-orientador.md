# Questões ao orientador e feedback ao relatório – 03/12 e 05/12/2026

Como não foi possível marcar reunião, as questões foram enviadas por escrito ao Prof. Rui Ribeiro.

## Questões (03/12) e respostas

| # | Questão | Resposta |
|---|---|---|
| 1 | O Super Admin deve poder gerir os dados de todos os clubes (como suporte) ou só gerir a plataforma? | Nesta fase tem acesso a tudo, mas quando entra num clube deve fazer *impersonate* de um utilizador |
| 2 | Os preços dos planos Pro e Enterprise não coincidem com os da Stripe e não temos acesso à conta. Quem trata disto? | A Stripe pode ficar para mais tarde, se não for bloqueante |
| 3 | Qual é a organização do DEISI no GitHub e quando fazemos o *fork*? | Não fazer: há propriedade intelectual, o código não pode ser exportado |
| 4 | Apreciação de terceiros (1.4) | Usar o feedback da reunião de 09/11 |
| 5 | Custos de operação (3.1) | Nesta fase cerca de 100 €/mês; em escala cerca de 2 000 €/mês |
| 6 | Podemos pôr os planos e preços no relatório? | Sim |
| 7 | Vídeo de 2 min no YouTube (não listado, com o TFC Test Club e sem dados reais)? | Sim |
| 8 | Questionário aos clubes no 2.º semestre? | Sim |
| 9 | Tipo de letra do relatório | Calibri |
| 10 | Faturação certificada pela AT | Faturação via Stripe, que permite *compliance* fiscal com a AT |
| 11 | Mercado inicial | Só Portugal; MB WAY e Multibanco não são prioridade para já |

## Demo ao Belenenses (janeiro)

O orientador pediu para investir na afinação das modalidades para uma demo ao Belenenses em janeiro (atletismo, natação, triatlo e, eventualmente, vólei feminino). Ficou o vólei como primeira opção e o atletismo como segunda; nenhuma das duas está implementada.

## Feedback ao relatório intercalar (05/12)

- Criar uma secção sobre "Metodologia de Engenharia de Software Assistida por Inteligência Artificial": arquitetura tecnológica, diagnóstico e análise das causas, engenharia de *prompts*, análise técnica das alterações propostas pela IA, validação do código, das políticas de segurança e do modelo de dados, testes de regressão e reversão de alterações
- Apresentar 3 a 5 casos concretos de intervenção técnica, com o ciclo completo: identificação do problema, análise da causa e do impacto, especificação da solução, geração da solução com IA, revisão e validação humana, testes funcionais e de regressão, documentação e aprovação
- Acrescentar uma componente de proteção de dados e segurança: dados de atletas menores, documentação dos atletas, acesso dos encarregados de educação, isolamento entre clubes, pagamentos e faturação, acesso do assistente de IA e alterações de código geradas automaticamente
- Definir três níveis de prioridade:
  - P1 – obrigatório para o TFC: estabilização, segurança, isolamento entre clubes, sócios e quotas, encarregados de educação, pagamentos essenciais e testes
  - P2 – evolução funcional: comunicação, gestão financeira complementar, usabilidade e automatização administrativa
  - P3 – evolução futura: IA avançada, analítica avançada, *scouting* e outras extensões comerciais
- Estruturar as questões de um inquérito a clubes (plataformas usadas e necessidades); o orientador revê e lança-o em janeiro
- Elogiou a estrutura e a escrita do relatório
