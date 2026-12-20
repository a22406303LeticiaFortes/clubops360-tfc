# Semana 11 – 14/12 a 20/12/2026

## Feito
- Preparação da demo ao clube Os Belenenses (janeiro de 2027), a pedido do orientador:
  - página do Belenenses no Notion, com plano semanal até 14/01, comparação entre a maquete do clube e o protótipo (11 funcionalidades: 6 parciais e 5 por fazer) e proposta de casos para executar de A a Z
  - criação no protótipo do clube de demonstração "Os Belenenses", com os dados reais do clube (9 modalidades, 10 locais e 11 espaços) e atletas fictícias (equipa Seniores Femininos de Voleibol, 12 atletas)
  - início do caso 1 (da atleta ao treino): equipa, treinos no Pavilhão Belém e presenças
  - proposta de casos enviada ao orientador a 20/12 e validada no mesmo dia: casos 1 e 2 para a demo; as 5 funcionalidades que não existem não são críticas para já
  - caso 2 (do jogo à classificação) percorrido de A a Z: competição, jogo, convocatória, resultado e classificação
- Correção de 38 falhas no Lovable (1 Alta, 6 Médias, 31 Baixas), sobretudo do Plantel, Treinos, Presenças, Calendário e traduções nos 5 idiomas – ver docs/correcoes/semana-11.md
- Registo de 99 falhas novas na auditoria (30 já corrigidas), encontradas ao percorrer os casos 1 e 2 ou indicadas pelo Lovable durante as correções
- Ligação das falhas novas às user stories: 15 user stories novas (de 115 para 130) e 13 user stories técnicas do planeamento inicial acrescentadas ao repositório (18 no total); matriz de rastreio e Trello atualizados – ver docs/requisitos/
- Método de correção comum documentado, para os dois elementos do grupo corrigirem falhas da mesma forma

## Quem fez o quê
- Letícia: página do Belenenses no Notion (plano semanal, maquete vs protótipo e proposta de casos); criação do clube de demonstração "Os Belenenses" (modalidades, locais, espaços, equipa e importação das 12 atletas fictícias); correção de 7 falhas (Triatlo, posições na importação de jogadores, dois campos de posição e 4 falhas da janela Importar Jogadores); registo de 29 falhas novas (18 do caso 1 e das correções e 11 do caso 2); envio da proposta de casos ao orientador; caso 2 no clube de demonstração (competição, jogo, convocatória, resultado e classificação); documentação do método de correção para o grupo; teste da falha "Outras consultas com relação ambígua entre equipas e modalidades"; ligação das falhas novas às user stories (15 user stories novas) e atualização do Trello e do repositório
- Daniel: caso 1 no clube de demonstração (treinos no Pavilhão Belém e presenças); correção de 31 falhas (incluindo a falha Alta do Calendário sem treinos, jogos nem eventos, os jogadores "Sem nome", o motivo das faltas justificadas e as traduções do Plantel, Treinos, Presenças e Calendário); registo de 70 falhas novas, com evidências; início da correção do Plano de Treino

## Dificuldades
- Os créditos do Lovable acabaram a 19/12, a meio da correção do Plano de Treino, o que parou as correções até serem recarregados

## Próxima semana
- Terminar a correção do Plano de Treino quando houver créditos
- Corrigir Mover Jogador e a ficha de membro em Roles do Clube (falha "Outras consultas com relação ambígua entre equipas e modalidades")
- Terminar o caso 1 de A a Z (falta a adesão pela página pública)
- Corrigir o resultado e a classificação do voleibol (sets e pontuação), a falha principal do caso 2
- Corrigir as falhas que mais afetam a demo (escalões, Novo Local, adesão e presenças)
