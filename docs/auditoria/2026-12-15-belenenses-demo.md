# Auditoria de falhas – 14/12 a 20/12/2026 (demo Belenenses)

Falhas encontradas durante a **preparação da demo ao clube Os Belenenses** (caso 1: da atleta ao treino; caso 2: do jogo à classificação; ambos em Voleibol F), no clube de demonstração "Os Belenenses" e no TFC Test Club.
Umas foram encontradas ao percorrer os casos 1 e 2 e nos testes feitos depois de cada correção; outras foram indicadas pelo Lovable durante as correções, como ecrãs com o mesmo problema. Cada falha foi verificada no Notion, para não duplicar, antes de ser registada.
O estado de cada falha (corrigida ou não) está em [`docs/correcoes/`](../correcoes/). A descrição completa está no Notion.

## 15/12 – criação do clube de demonstração e correções (17)

| # | Falha | Perfil | Tipo | Gravidade |
|---|---|---|---|---|
| 1 | Catálogo de modalidades não inclui o Triatlo | Admin | Melhoria | Média |
| 2 | Categorias dos Templates de campo aparecem sempre em português | Dirigente, Admin | Usabilidade | Baixa |
| 3 | Administração → Clube não lista todas as modalidades do catálogo | Dirigente, Admin | Bug | Média |
| 4 | Natação, Atletismo, Hóquei em Patins e Ténis de Mesa mostram posições de futebol na ficha do jogador | Dirigente, Treinador | Bug | Média |
| 5 | Nomes das modalidades em Nova Competição aparecem sempre em português | Dirigente, Treinador | Usabilidade | Baixa |
| 6 | Novo Local conclui sem guardar o espaço preenchido | Dirigente | Usabilidade | Média |
| 7 | Escalões não podem ser editados nem apagados depois de criados | Dirigente | Usabilidade | Média |
| 8 | Importação de jogadores aceita posições que a plataforma não reconhece, sem avisar | Dirigente | Bug | Média |
| 9 | Lista de escalões em Criar Equipa aparece vazia sem mensagem | Dirigente | Usabilidade | Baixa |
| 10 | Ficha do jogador mostra "Pé Dominante" mas a edição pede "Mão Dominante" | Dirigente, Treinador | Usabilidade | Baixa |
| 11 | Campo de voleibol no Mapa do plantel tem balizas e marcações de andebol | Dirigente, Treinador | Usabilidade | Baixa |
| 12 | Textos da janela de importação de jogadores aparecem sempre em português | Dirigente | Bug | Baixa |
| 13 | Evolução por posição nas Estatísticas põe sempre Central em C1 e Ponta em P1 | Dirigente | Bug | Baixa |
| 14 | Outras formas de gravar a posição do jogador não a validam | Dirigente | Bug | Média |
| 15 | Etiquetas DC e DCD sobrepostas no mapa do plantel de Futebol | Dirigente, Treinador | Usabilidade | Baixa |
| 16 | Ficha do jogador mostra "Posição Preferida" por escolher quando o valor gravado não está na lista | Dirigente, Treinador | Usabilidade | Baixa |
| 17 | Separador Estatísticas do Plantel aparece sempre em português | Dirigente, Treinador | Bug | Baixa |

## 17 e 18/12 – caso 1 e correções (24)

| # | Falha | Perfil | Tipo | Gravidade |
|---|---|---|---|---|
| 18 | Presenças guardadas não aparecem no Dashboard nem na ficha da atleta | Dirigente | Bug | Baixa |
| 19 | Criar Treino de Voleibol mostra exercícios de futebol | Dirigente, Treinador | Usabilidade | Média |
| 20 | Perfil do Jogador (1-10) mostra 0 em todos os critérios quando a atleta não foi avaliada | Dirigente, Treinador | Usabilidade | Baixa |
| 21 | Presença "Justificado" não permite indicar o motivo da falta | Dirigente, Treinador | Usabilidade | Média |
| 22 | Lista de atletas nas Presenças aparece sem ordem | Dirigente, Treinador | Usabilidade | Baixa |
| 23 | Janela de presenças com textos fixos em português noutros idiomas | Dirigente, Treinador | Usabilidade | Baixa |
| 24 | Coluna "Presenças" da lista de treinos só mostra um ícone, sem resumo | Dirigente, Treinador | Usabilidade | Baixa |
| 25 | Novo Treino em inglês mostra o nome da modalidade e o botão "Plano de Treino" em português | Dirigente, Treinador | Usabilidade | Baixa |
| 26 | Dashboard com textos errados: "jogadores activos" e "1 concluídos" | Dirigente, Treinador | Usabilidade | Baixa |
| 27 | Formulário de Novo Exercício mostra exemplos de futebol em qualquer modalidade | Dirigente, Treinador | Usabilidade | Baixa |
| 28 | Novo Exercício em inglês mostra o nome da modalidade em português na frase do Tipo | Dirigente, Treinador | Usabilidade | Baixa |
| 29 | Plantel e ficha da atleta aparecem quase todos em português quando o idioma é inglês | Dirigente, Treinador | Usabilidade | Baixa |
| 30 | Editar a ficha da atleta mostra 0 nos critérios do Perfil do Jogador que não foram avaliados | Dirigente, Treinador | Usabilidade | Baixa |
| 31 | Guardar a ficha da atleta sem alterar os dados físicos muda a data da medição para o dia de hoje | Dirigente, Treinador | Bug | Baixa |
| 32 | Exportar o plantel para Excel ignora o idioma escolhido e mostra as datas noutro formato | Dirigente, Treinador | Usabilidade | Baixa |
| 33 | Ficha de Membro de atleta de voleibol mostra "Pé Dominante" com o valor em inglês | Dirigente | Usabilidade | Baixa |
| 34 | Ficha de Membro mostra a posição em português noutros idiomas | Dirigente | Usabilidade | Baixa |
| 35 | Novo Treino mostra a data só como exemplo e o erro não indica o campo em falta | Dirigente, Treinador | Usabilidade | Baixa |
| 36 | Tipologias de treino da plataforma aparecem em português noutros idiomas | Dirigente, Treinador | Usabilidade | Baixa |
| 37 | Calendário não mostra nenhum treino, jogo ou evento | Dirigente, Treinador, Atleta | Bug | Alta |
| 38 | Biblioteca de Exercícios mostra o botão "Defaults (Futebol)" noutras modalidades | Dirigente, Treinador | Usabilidade | Baixa |
| 39 | Janela do treino (Ver, Editar, Clonar) aparece em português noutros idiomas | Dirigente, Treinador | Usabilidade | Baixa |
| 40 | Janela "Criar" do Calendário aparece em português noutros idiomas e com exemplo de futebol | Dirigente, Treinador | Usabilidade | Baixa |
| 41 | Janela "Criar" do Calendário abre sem a equipa escolhida e não distingue equipas com o mesmo nome | Dirigente, Treinador | Usabilidade | Baixa |

## 19 e 20/12 – revisão do caso 1 noutros idiomas e ecrãs (47)

| # | Falha | Perfil | Tipo | Gravidade |
|---|---|---|---|---|
| 42 | Plano de Treino aparece em português noutros idiomas e com exemplos de futebol | Dirigente, Treinador | Usabilidade | Baixa |
| 43 | Plano de Treino mostra a data só como exemplo | Dirigente, Treinador | Usabilidade | Baixa |
| 44 | Dashboard em inglês mostra a modalidade em português no subtítulo | Dirigente, Treinador | Usabilidade | Baixa |
| 45 | Dashboard mostra "Presenças (top jogadores)" numa equipa feminina | Dirigente, Treinador | Usabilidade | Baixa |
| 46 | Lista de treinos mostra o resumo das presenças desalinhado | Dirigente, Treinador | Usabilidade | Baixa |
| 47 | Abrir sessão do treino mostra a hora com segundos | Dirigente, Treinador | Usabilidade | Baixa |
| 48 | Campo de futebol do plantel mostra as siglas das posições em português noutros idiomas | Dirigente, Treinador | Usabilidade | Baixa |
| 49 | Aviso "Pagamentos em modo de teste" aparece em português noutros idiomas | Dirigente | Usabilidade | Baixa |
| 50 | Analítica de Voleibol mostra golos e melhores marcadores | Dirigente, Treinador | Usabilidade | Baixa |
| 51 | Datas e horas em inglês aparecem em formatos diferentes de ecrã para ecrã | Dirigente, Treinador | Usabilidade | Baixa |
| 52 | Filtro de modalidade do Calendário aparece cortado em português | Dirigente, Treinador | Usabilidade | Baixa |
| 53 | Analítica mostra uma percentagem de presenças diferente da sessão do treino | Dirigente, Treinador | Bug | Média |
| 54 | Treino que já terminou continua com o estado "Agendado" | Dirigente, Treinador | Bug | Baixa |
| 55 | Recarregar a página muda sozinha a modalidade e a equipa escolhidas no topo | Dirigente, Treinador | Bug | Média |
| 56 | Abrir sessão → Presenças não mostra nem deixa indicar o motivo da falta justificada | Dirigente, Treinador | Usabilidade | Média |
| 57 | Abrir sessão mostra as atletas por ordem alfabética e não pelo número da camisola | Dirigente, Treinador | Usabilidade | Baixa |
| 58 | Vários textos com número usam o plural mesmo quando o número é 1 («1 sessões») | Dirigente, Treinador | Usabilidade | Baixa |
| 59 | Tipos de exercício da plataforma aparecem em português noutros idiomas | Dirigente, Treinador | Usabilidade | Baixa |
| 60 | Scouting mostra "Pé preferencial" em qualquer modalidade, com opções em inglês e português | Dirigente | Usabilidade | Baixa |
| 61 | Scouting usa a grafia antiga ("Clube actual", "actualizado", "Selecciona") | Dirigente | Usabilidade | Baixa |
| 62 | Matriz de avaliação do Scouting mostra 0.0 nos critérios ainda não avaliados | Dirigente | Usabilidade | Baixa |
| 63 | Ficha completa do atleta mostra a posição em português noutros idiomas | Dirigente, Treinador, Atleta | Usabilidade | Baixa |
| 64 | Aviso de cookies aparece sempre em português, em qualquer idioma | Geral | Usabilidade | Baixa |
| 65 | Importar Jogadores → Outro Clube mostra a posição em português noutros idiomas | Dirigente, Treinador | Usabilidade | Baixa |
| 66 | Exportações da Administração e da Plataforma ignoram o idioma escolhido | Admin, Dirigente | Usabilidade | Baixa |
| 67 | Mapa do plantel de Futsal mistura linhas de futsal com linhas de basquetebol | Dirigente, Treinador | Usabilidade | Baixa |
| 68 | Novo Jogo → Tipo mostra os tipos de jogo e a modalidade em português noutros idiomas | Dirigente, Treinador | Usabilidade | Baixa |
| 69 | Novo Jogo mostra a data e a hora só como exemplo | Dirigente, Treinador | Usabilidade | Baixa |
| 70 | Janela "Importar Jogos por Excel" aparece sempre em português | Dirigente, Treinador | Usabilidade | Baixa |
| 71 | Janela "Enviar" do Calendário aparece em português e não distingue equipas com o mesmo nome | Dirigente, Treinador | Usabilidade | Baixa |
| 72 | Exportar do Calendário em PDF mistura português e inglês | Dirigente, Treinador | Usabilidade | Baixa |
| 73 | Análises aparece em português noutros idiomas e com exemplos de futebol | Dirigente, Treinador | Usabilidade | Baixa |
| 74 | Seletor de período das reservas dos Locais aparece em português noutros idiomas | Dirigente | Usabilidade | Baixa |
| 75 | Filtro de equipa do Calendário não mostra nenhuma equipa | Dirigente, Treinador | Bug | Média |
| 76 | Calendário mostra "Treino" em português nos treinos sem tipologia | Dirigente, Treinador, Atleta | Usabilidade | Baixa |
| 77 | Plano & Pagamentos do clube aparece em grande parte em português noutros idiomas | Dirigente | Usabilidade | Baixa |
| 78 | Página pública do clube só aparece em português e não tem seletor de idioma | Visitante | Melhoria | Baixa |
| 79 | Editar treino com a data vazia só avisa no canto do ecrã | Dirigente, Treinador | Usabilidade | Baixa |
| 80 | Abrir sessão → Resumo mostra uma mensagem técnica em inglês quando o fim é antes do início | Dirigente, Treinador | Bug | Baixa |
| 81 | Calendário → Criar → Evento grava um evento com o fim antes do início | Dirigente, Treinador | Bug | Média |
| 82 | Eventos do Calendário não podem ser editados nem apagados | Dirigente, Treinador | Bug | Média |
| 83 | Presenças de um treino abrem sem atletas quando não há equipa escolhida no topo | Dirigente, Treinador | Bug | Média |
| 84 | Convocatória de um jogo mostra a posição dos jogadores em português noutros idiomas | Dirigente, Treinador | Usabilidade | Baixa |
| 85 | Página Perfil do jogador mostra a posição e a secção RGPD em português noutros idiomas | Atleta | Usabilidade | Baixa |
| 86 | Histórico da ficha completa do atleta mostra códigos técnicos em vez de texto legível | Dirigente, Treinador | Usabilidade | Baixa |
| 87 | Atletas e Presenças do treino não mostra a atleta com conta e, ao Jogador, não mostra nenhuma atleta | Dirigente, Treinador, Atleta | Bug | Média |
| 88 | Importar exercícios no Plano de Treino acrescenta "(cópia)" em português em qualquer idioma | Dirigente, Treinador | Bug | Baixa |

## 20/12 – caso 2: do jogo à classificação (11)

Encontradas ao percorrer o caso 2 no clube de demonstração (competição, jogo no Pavilhão, convocatória, resultado e classificação), sem créditos do Lovable para corrigir.

| # | Falha | Perfil | Tipo | Gravidade |
|---|---|---|---|---|
| 89 | Resultado e classificação não seguem as regras do voleibol (sem sets, com empates e pontos de futebol) | Dirigente, Treinador | Bug | Média |
| 90 | Nova Competição abre com Época, Modalidade e Equipa por escolher, apesar de estarem escolhidas no topo | Dirigente, Treinador | Usabilidade | Baixa |
| 91 | Nova Competição mostra um exemplo de futebol no Organizador ("AF Lisboa") | Dirigente, Treinador | Usabilidade | Baixa |
| 92 | Tipologia do jogo não vem preenchida pela competição | Dirigente, Treinador | Usabilidade | Baixa |
| 93 | Criar Jogo mostra "Sem slots recorrentes para Ter" | Dirigente, Treinador | Usabilidade | Baixa |
| 94 | Lista de jogos tem dois botões de editar iguais e sem explicação | Dirigente, Treinador | Usabilidade | Baixa |
| 95 | Convocatória não tem opção para selecionar todas as atletas | Dirigente, Treinador | Melhoria | Baixa |
| 96 | Página do jogo mostra a Auditoria com códigos técnicos, em separador e em secção | Dirigente, Treinador | Usabilidade | Baixa |
| 97 | Jogo de voleibol mostra o separador "Onze" e o texto "defina o onze" | Dirigente, Treinador | Usabilidade | Baixa |
| 98 | Classificação mostra a equipa como "Seniores Femininos (nós)" em vez do nome do clube | Dirigente, Treinador | Usabilidade | Baixa |
| 99 | É possível registar o resultado de um jogo que ainda não aconteceu | Dirigente, Treinador | Bug | Baixa |

Três das entradas são melhorias e não falhas: "Catálogo de modalidades não inclui o Triatlo" (n.º 1), "Página pública do clube só aparece em português e não tem seletor de idioma" (n.º 78) e "Convocatória não tem opção para selecionar todas as atletas" (n.º 95).
