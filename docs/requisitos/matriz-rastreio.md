# Matriz de Rastreio

Liga cada falha da auditoria (e cada requisito de outras fontes) à user story que a resolve. Serve para garantir que nenhuma falha ficou sem resposta e que todas as user stories têm uma origem.

## Resumo

| | Total |
|---|---|
| Falhas da auditoria registadas | 257 (20 Alta · 79 Média · 158 Baixa) |
| Falhas ligadas a user stories | 252 |
| Melhorias propostas | 6 |
| Requisitos de outras fontes (enunciado, concorrência, decisões do grupo) | ver secção 2 |
| Falhas sem user story (por definir) | 5 |
| Falhas excluídas por decisão do grupo | 1 (ver secção 3) |

Notas:
- Uma falha pode dar origem a mais do que uma user story, e uma user story pode resolver várias falhas.
- *(13/10)* – falha encontrada nos testes de 13/10/2026.
- *(22/11)* – falha encontrada na revisão das fichas de 22/11/2026.
- *(por definir)* – falha ainda sem user story associada; a user story será definida pelo grupo.
- *(correções)* – falha detetada durante as correções no Lovable (27 a 29/11/2026), registada e testada no Notion.
- *(demo)* – falha registada durante a preparação da demo ao Belenenses (14 a 20/12/2026), ao percorrer os casos 1 e 2 ou indicada pelo Lovable durante as correções – ver `docs/auditoria/2026-12-15-belenenses-demo.md`.
- A user story técnica **E8TU1** (validação na interface e na base de dados) cobre de forma transversal todas as falhas de validação de dados (ex.: n.º 1, 2, 11, 13, 35, 41, 48, 52, 54–57, 81, 82 e 89).
- A descrição completa de cada falha (passos, evidências, o que devia acontecer) está no Notion ("Auditoria – Falhas") e em `docs/auditoria/`.

---

## 1. Falhas da auditoria → User stories

### E1 – Estrutura do Clube

| # | Falha | Gravidade | User story |
|---|---|---|---|
| 1 | Wizard aceita email e website inválidos | Baixa | E1F1U1 |
| 2 | Criação de clube aceita telefone, NIF, morada inválidos | Baixa | E1F1U1 |
| 3 | Validação dos dados do clube só acontece no último passo da criação | Baixa | E1F1U2 |
| 4 | Campo Website só existe no wizard de criação *(13/10)* | Baixa | E1F1U3 |
| 5 | Criação de clube tem dois assistentes que repetem os mesmos dados | Baixa | E1F1U4 |
| 6 | Assistente IA e wizard manual não pedem os mesmos dados na criação de clube | Baixa | E1F1U5 |
| 7 | Wizard manual e Assistente IA tratam de forma diferente o criador do clube | Média | E1F1U5 |
| 8 | É possível criar dois clubes com o mesmo nome | Média | E1F1U6 |
| 9 | Botão "Gerar a partir do nome" gera o subdomínio a partir da sigla | Baixa | E1F1U7 |
| 10 | Época inicial por defeito no "Novo Clube" está desatualizada | Baixa | E1F2U1 |
| 11 | Época inicial aceita data de fim anterior à data de início | Média | E1F2U1 |
| 12 | Página de Equipas não carrega | Alta | E1F3U1, E8TU2 |
| 13 | Escalão aceita ano mínimo maior que o máximo | Baixa | E1F3U1 |
| 14 | Escalões listados por ordem alfabética e não por idade | Baixa | E1F3U2 |
| 15 | Escalões sugeridos pelo Assistente IA sobrepõem-se | Baixa | E1F3U3 |
| 16 | Encarregados referidos como membros, mas sem papel na plataforma | Média | E1F4U1, E2F2U1, E2F2U6 |
| 17 | Dirigente não pode atribuir-se o papel de Treinador *(13/10)* | Média | E1F4U2 |
| 18 | Regra que impede atribuir papéis a si próprio pode ser contornada pelo pedido de adesão | Média | E1F4U2 |
| 19 | Qualquer dirigente pode remover ou despromover o dirigente que criou o clube | Média | E1F4U3 |
| 20 | Lista de utilizadores mostra uma linha por papel, parecendo pessoas duplicadas | Baixa | E1F4U4 |
| 21 | Remover um papel de um utilizador não pede confirmação | Média | E1F4U5 |
| 22 | Atribuir um papel que o utilizador já tem mostra mensagem de sucesso | Baixa | E1F4U6 |
| 23 | Não é possível atribuir ou convidar o papel de Dirigente | Média | E1F5U1 |
| 24 | Convites expirados aparecem no filtro "Pendente" e não no filtro "Expirado" | Baixa | E1F5U2 |
| 25 | Título "Convites pendentes" não muda com o filtro de estado | Baixa | E1F5U2 |
| 26 | Aviso de validação aparece antes de submeter *(13/10)* | Baixa | E1F5U3 |
| 27 | Importação de roles não explica porque é que as linhas foram ignoradas | Baixa | E1F5U4 |
| 28 | Pedido de adesão sem sessão iniciada falha em silêncio | Alta | E1F6U1 |
| 29 | Utilizador já membro de um clube consegue pedir adesão ao mesmo clube | Baixa | E1F6U2 |
| 30 | Aprovar pedido de adesão não permite escolher a equipa | Média | E1F6U3 |
| 31 | Botão "Entrar" na página pública de um clube abre outro clube | Média | E1F6U4 |
| 32 | "Entrar" na página de um clube não propõe adesão a quem não é membro *(melhoria)* | Baixa | E1F6U5 |
| 33 | Utilizador sem clube aprovado só tem acesso ao ecrã de espera *(melhoria)* | Baixa | E1F6U6 |
| 34 | Pedido de adesão não pede modalidade nem escalão *(melhoria)* | Média | E1F6U7 |
| 121 | Cor primária do clube aceita um valor inválido *(22/11)* | Baixa | E1F1U1, E8TU1 |
| 126 | Outras consultas com relação ambígua entre equipas e modalidades (listas de equipas vazias e Calendário sem treinos) *(correções)* | Média | E1F3U1 |
| 141 | Convites aparecem como enviados, mas o email não é enviado *(correções)* | Média | E1F5U2, E6F1U1 |
| 142 | Editar os papéis do criador do clube em Membros da Equipa não mostra que está protegido *(correções)* | Baixa | E1F4U3 |
| 148 | Épocas, Clube e configuração inicial não avisam junto ao campo sobre datas da época inválidas ou nome de clube repetido *(correções)* | Baixa | E1F1U2, E1F2U1 |
| 159 | Não é possível voltar a adicionar à equipa um membro que saiu, e aparece um erro técnico *(correções)* | Média | E1F3U1, E8TU2 |
| 161 | Pesquisa de utilizador em "Adicionar Membro à Equipa" só mostra o nome, sem forma de distinguir pessoas com o mesmo nome *(correções)* | Média | *(por definir)* |
| 162 | Pesquisa de utilizador em "Atribuir Role" só mostra o nome, sem forma de distinguir pessoas com o mesmo nome *(correções)* | Média | *(por definir)* |
| 165 | Catálogo de modalidades não inclui o Triatlo *(demo, melhoria)* | Média | E1F1U8 |
| 167 | Administração → Clube não lista todas as modalidades do catálogo *(demo)* | Média | E1F1U8 |
| 171 | Escalões não podem ser editados nem apagados depois de criados *(demo)* | Média | E1F3U4 |
| 173 | Lista de escalões em Criar Equipa aparece vazia sem mensagem *(demo)* | Baixa | E1F3U1 |
| 201 | Calendário não mostra nenhum treino, jogo ou evento *(demo)* | Alta | E1F3U1, E8TU2 |
| 239 | Filtro de equipa do Calendário não mostra nenhuma equipa *(demo)* | Média | E1F3U1 |

### E2 – Atletas e Plantel

| # | Falha | Gravidade | User story |
|---|---|---|---|
| 35 | Ficha do jogador aceita dados físicos e data de nascimento impossíveis | Média | E2F1U1, E2F2U5 |
| 36 | Altura média apresentada com a unidade errada | Baixa | E2F1U1 |
| 37 | Estatísticas com idade negativa *(13/10)* | Baixa | E2F1U1 |
| 38 | Não é possível adicionar ao plantel um utilizador que já é membro do clube | Alta | E2F1U2 |
| 39 | Dois campos de posição diferentes geram dados incoerentes | Média | E2F1U3 |
| 40 | Importação de jogadores sem modelo de ficheiro | Baixa | E2F1U4 |
| 41 | Consentimento parental aceita email inválido | Média | E2F3U1, E2F3U2 |
| 42 | Consentimento parental "Válido" com email inválido *(13/10)* | Média | E2F3U2 |
| 122 | "Importar Jogadores" abre com "Todas as equipas", apesar do aviso para escolher uma equipa *(22/11)* | Baixa | E2F1U4 |
| 128 | Importação de jogadores aceita alturas impossíveis *(correções)* | Baixa | E2F1U1 |
| 136 | Importar Jogadores não avisa quando o email já é de um jogador do clube ou de alguém que não é membro *(correções)* | Baixa | E2F1U4 |
| 137 | Associar conta a um jogador sem conta não liga a ficha à conta, mesmo depois de o convite ser aceite *(correções)* | Média | E2F1U5 |
| 138 | Adicionar um membro à equipa com a função jogador não cria a ficha de jogador *(correções)* | Média | E2F1U5 |
| 150 | Editar membro e Perfil não validam a data de nascimento nem os dados físicos como a ficha do jogador *(correções)* | Baixa | E2F1U1, E8TU1 |
| 158 | Dashboard do Jogador sem equipa na época mostra cartões vazios e ignora inscrições com data de saída futura *(correções)* | Baixa | *(por definir)* |
| 160 | Importar membros da equipa ignora sem aviso quem já saiu da equipa *(correções)* | Baixa | *(por definir)* |
| 168 | Natação, Atletismo, Hóquei em Patins e Ténis de Mesa mostram posições de futebol na ficha do jogador *(demo)* | Média | E2F1U6 |
| 172 | Importação de jogadores aceita posições que a plataforma não reconhece, sem avisar *(demo)* | Média | E2F1U3, E2F1U4 |
| 174 | Ficha do jogador mostra "Pé Dominante" mas a edição pede "Mão Dominante" *(demo)* | Baixa | E2F1U6 |
| 175 | Campo de voleibol no Mapa do plantel tem balizas e marcações de andebol *(demo)* | Baixa | E2F1U6 |
| 177 | Evolução por posição nas Estatísticas põe sempre Central em C1 e Ponta em P1 *(demo)* | Baixa | E2F1U3 |
| 178 | Outras formas de gravar a posição do jogador não a validam *(demo)* | Média | E2F1U3 |
| 179 | Etiquetas DC e DCD sobrepostas no mapa do plantel de Futebol *(demo)* | Baixa | E2F1U6 |
| 180 | Ficha do jogador mostra "Posição Preferida" por escolher quando o valor gravado não está na lista *(demo)* | Baixa | E2F1U3 |
| 184 | Perfil do Jogador (1-10) mostra 0 em todos os critérios quando a atleta não foi avaliada *(demo)* | Baixa | E2F1U7 |
| 194 | Editar a ficha da atleta mostra 0 nos critérios do Perfil do Jogador que não foram avaliados *(demo)* | Baixa | E2F1U7 |
| 195 | Guardar a ficha da atleta sem alterar os dados físicos muda a data da medição para o dia de hoje *(demo)* | Baixa | E2F1U1 |
| 197 | Ficha de Membro de atleta de voleibol mostra "Pé Dominante" com o valor em inglês *(demo)* | Baixa | E2F1U6, E8F3U1 |
| 231 | Mapa do plantel de Futsal mistura linhas de futsal com linhas de basquetebol *(demo)* | Baixa | E2F1U6 |

### E3 – Treinos

| # | Falha | Gravidade | User story |
|---|---|---|---|
| 43 | Dirigente vê a opção de criar exercícios mas recebe um erro técnico *(13/10)* | Baixa | E3F1U1 |
| 44 | Exercícios adicionados a um treino não ficam guardados | Alta | E3F2U1 |
| 45 | Plano de Treino guardado não pode ser consultado nem editado | Alta | E3F2U2 |
| 46 | Plano de Treino não usa a biblioteca de exercícios | Média | E3F2U3 |
| 47 | Plano de Treino e Treino funcionam em separado, com informação duplicada | Média | E3F2U4, E3F3U4 |
| 48 | Plano de Treino aceita duração negativa nos exercícios | Baixa | E3F2U5 |
| 49 | "Volume (min)" do Plano de Treino não é calculado *(13/10)* | Baixa | E3F2U5 |
| 50 | Editar um treino altera o horário em +1 hora | Alta | E3F3U1 |
| 51 | Uma regra com horário inválido bloqueia a geração de todos os treinos | Alta | E3F3U2 |
| 52 | Regras de calendário sem validação de horários, disponibilidade e duplicados | Média | E3F3U3 |
| 53 | Criar Treino pede equipa mas o formulário não tem esse campo | Baixa | E3F3U5 |
| 54 | Disponibilidades e reservas aceitam horários impossíveis e duplicados | Baixa | E3F4U1 |
| 55 | Reservas não respeitam a disponibilidade do espaço *(13/10)* | Média | E3F4U1 |
| 56 | Local aceita email e telefone inválidos | Baixa | E3F4U2 |
| 57 | Espaço aceita capacidade negativa ou zero | Baixa | E3F4U2 |
| 58 | Gestão de slots de disponibilidade pouco prática | Baixa | E3F4U3 |
| 59 | Presenças mostram o jogador como "Sem nome" e não podem ser guardadas | Alta | E3F5U1 |
| 60 | Botões de presenças incoerentes *(13/10)* | Baixa | E3F5U2 |
| 127 | Plano de Treino, importação de jogos e reservas gravam a hora sem fuso horário (+1 hora na hora de verão) *(correções)* | Alta | E3F3U1 |
| 130 | Microciclo do Plano de Treino aceita números negativos *(correções)* | Baixa | E3F2U5 |
| 132 | Treinos, Plano de Treino e Calendário não validam a hora de fim e mostram um erro técnico *(correções)* | Baixa | E3F3U6 |
| 153 | Slots de disponibilidade aceitam hora de fim anterior ou igual à hora de início *(correções)* | Baixa | E3F4U1 |
| 154 | Novo Treino, Novo Jogo e criação rápida no Calendário deixam gravar fora da disponibilidade do espaço *(correções)* | Média | E3F4U1 |
| 170 | Novo Local conclui sem guardar o espaço preenchido *(demo)* | Média | E3F4U4 |
| 182 | Presenças guardadas não aparecem no Dashboard nem na ficha da atleta *(demo)* | Baixa | E3F5U1 |
| 183 | Criar Treino de Voleibol mostra exercícios de futebol *(demo)* | Média | E3F1U2 |
| 185 | Presença "Justificado" não permite indicar o motivo da falta *(demo)* | Média | E3F5U5 |
| 186 | Lista de atletas nas Presenças aparece sem ordem *(demo)* | Baixa | E3F5U6 |
| 188 | Coluna "Presenças" da lista de treinos só mostra um ícone, sem resumo *(demo)* | Baixa | E3F5U6 |
| 191 | Formulário de Novo Exercício mostra exemplos de futebol em qualquer modalidade *(demo)* | Baixa | E3F1U2 |
| 199 | Novo Treino mostra a data só como exemplo e o erro não indica o campo em falta *(demo)* | Baixa | E3F3U7 |
| 202 | Biblioteca de Exercícios mostra o botão "Defaults (Futebol)" noutras modalidades *(demo)* | Baixa | E3F1U2 |
| 205 | Janela "Criar" do Calendário abre sem a equipa escolhida e não distingue equipas com o mesmo nome *(demo)* | Baixa | E3F3U5 |
| 207 | Plano de Treino mostra a data só como exemplo *(demo)* | Baixa | E3F3U7 |
| 210 | Lista de treinos mostra o resumo das presenças desalinhado *(demo)* | Baixa | E3F5U6 |
| 217 | Analítica mostra uma percentagem de presenças diferente da sessão do treino *(demo)* | Média | E3F5U1 |
| 218 | Treino que já terminou continua com o estado "Agendado" *(demo)* | Baixa | E3F3U9 |
| 220 | Abrir sessão → Presenças não mostra nem deixa indicar o motivo da falta justificada *(demo)* | Média | E3F5U5 |
| 221 | Abrir sessão mostra as atletas por ordem alfabética e não pelo número da camisola *(demo)* | Baixa | E3F5U6 |
| 233 | Novo Jogo mostra a data e a hora só como exemplo *(demo)* | Baixa | E3F3U7 |
| 243 | Editar treino com a data vazia só avisa no canto do ecrã *(demo)* | Baixa | E3F3U7 |
| 245 | Calendário → Criar → Evento grava um evento com o fim antes do início *(demo)* | Média | E3F3U6, E8TU1 |
| 246 | Eventos do Calendário não podem ser editados nem apagados *(demo)* | Média | E3F3U8 |
| 247 | Presenças de um treino abrem sem atletas quando não há equipa escolhida no topo *(demo)* | Média | E3F5U1 |
| 251 | Atletas e Presenças do treino não mostra a atleta com conta e, ao Jogador, não mostra nenhuma atleta *(demo)* | Média | E3F5U1 |

### E4 – Jogos e Competições

| # | Falha | Gravidade | User story |
|---|---|---|---|
| 61 | Criar Jogo pede equipa mas o formulário não tem esse campo | Baixa | E4F1U1 |
| 123 | Altura fora do limite no Scouting dá um erro técnico em vez de uma mensagem clara *(correções)* | Baixa | E4F4U1 |
| 129 | Aviso de disponibilidade do local em Novo Jogo usa a hora sem fuso horário *(correções)* | Baixa | E4F1U2 |
| 131 | Jogadores sem conta aparecem como "Sem nome" ou não aparecem na Convocatória, na Assiduidade e nos Membros da Equipa *(correções)* | Média | E4F2U1 |
| 214 | Analítica de Voleibol mostra golos e melhores marcadores *(demo)* | Baixa | E4F3U1 |
| 224 | Scouting mostra "Pé preferencial" em qualquer modalidade, com opções em inglês e português *(demo)* | Baixa | E4F4U1, E2F1U6 |
| 226 | Matriz de avaliação do Scouting mostra 0.0 nos critérios ainda não avaliados *(demo)* | Baixa | E4F4U1, E2F1U7 |
| 253 | Resultado e classificação não seguem as regras do voleibol (sem sets, com empates e pontos de futebol) *(demo)* | Média | E4F3U2 |
| 254 | Nova Competição abre com Época, Modalidade e Equipa por escolher, apesar de estarem escolhidas no topo *(demo)* | Baixa | E4F1U3 |
| 255 | Nova Competição mostra um exemplo de futebol no Organizador ("AF Lisboa") *(demo)* | Baixa | E4F1U3 |
| 256 | Tipologia do jogo não vem preenchida pela competição *(demo)* | Baixa | E4F1U3 |
| 258 | Lista de jogos tem dois botões de editar iguais e sem explicação *(demo)* | Baixa | E4F1U3 |
| 259 | Convocatória não tem opção para selecionar todas as atletas *(demo, melhoria)* | Baixa | E4F2U2 |
| 261 | Jogo de voleibol mostra o separador "Onze" e o texto "defina o onze" *(demo)* | Baixa | E4F3U1 |
| 262 | Classificação mostra a equipa como "Seniores Femininos (nós)" em vez do nome do clube *(demo)* | Baixa | E4F3U2 |
| 263 | É possível registar o resultado de um jogo que ainda não aconteceu *(demo)* | Baixa | E4F3U2, E8TU1 |

### E6 – Comunicação

| # | Falha | Gravidade | User story |
|---|---|---|---|
| 62 | Notificações por email ativas, mas não funcionam | Média | E6F1U1, E6F1U2 |

### E7 – Gestão da Plataforma

| # | Falha | Gravidade | User story |
|---|---|---|---|
| 63 | Clubes podem existir sem plano atribuído | Média | E7F1U1 |
| 64 | Clubes podem ficar sem link de acesso | Baixa | E7F1U1 |
| 65 | Sigla do clube aceita valores inválidos ou vazios | Baixa | E7F1U2 |
| 66 | Admin volta sempre a um clube de que não é membro ao atualizar a página e o seletor de clube pode ficar bloqueado | Média | E7F1U3 |
| 67 | Planos na Subscrição não mostram os limites | Média | E7F2U1 |
| 68 | Plano Free permite mais modalidades do que o limite | Alta | E7F2U2 |
| 69 | Funcionalidades dos planos não são aplicadas (são apenas texto descritivo) | Média | E7F2U3 |
| 70 | Lista de planos confusa *(13/10)* | Baixa | E7F2U4 |
| 71 | Secções de pagamento duplicadas | Baixa | E7F3U1 |
| 72 | Plano Free com renovação e cancelamento | Baixa | E7F3U2 |
| 73 | Ferramenta interna de testes de notificações visível ao dirigente | Baixa | E7F3U2 |
| 75 | Subscrição cancelada continua a indicar "Próxima renovação" | Média | E7F3U3 |
| 76 | Impossível mudar para o plano Free *(13/10)* | Média | E7F3U3 |
| 77 | Histórico da subscrição vazio *(13/10)* | Baixa | E7F3U4 |
| 78 | Preços dos planos Pro e Enterprise na plataforma não coincidem com os preços na Stripe | Alta | E7F4U1 |
| 79 | Teste da conta Stripe indica "Problema" sem explicar a causa | Média | E7F4U2 |
| 80 | Subscrições pagas não geram faturas | Média | E7F5U1 |
| 81 | Faturas aceitam valores e datas impossíveis (total negativo) | Alta | E7F5U2 |
| 82 | Pagamentos aceitam valores negativos e ficam logo "Concluídos" | Alta | E7F5U2 |
| 83 | Um pagamento de qualquer valor marca a fatura como totalmente paga | Alta | E7F5U2 |
| 84 | Valor do pagamento não é verificado contra o total da fatura | Alta | E7F5U2 |
| 85 | Marcar uma fatura como paga não cria o pagamento correspondente | Média | E7F5U3 |
| 86 | Faturas anuladas continuam a contar no "Total emitido" | Média | E7F5U3 |
| 87 | Ações das faturas não pedem confirmação e uma fatura "Falhada" ou "Paga" não pode ser corrigida nem anulada | Média | E7F5U4 |
| 88 | Faturas não têm PDF nem dados fiscais do cliente e do emitente | Média | E7F5U5 |
| 89 | Cupões aceitam valores impossíveis e cupões expirados aparecem como "Ativo" | Média | E7F6U1 |
| 90 | Utilizador bloqueado continua a conseguir fazer login e aceder à plataforma | Alta | E7F7U1 |
| 91 | Papel de plataforma atribuído em duplicado ao mesmo utilizador | Baixa | E7F7U2 |
| 92 | Página de Administração do clube acessível a qualquer membro através do link direto | Média | E7F7U3 |
| 93 | Jogador vê e pode preencher formulários de criação que não tem permissão para submeter | Baixa | E7F7U3 |
| 94 | Jogador vê o mesmo menu que o Dirigente | Média | E7F7U3 |
| 95 | Jogador vê todas as modalidades do clube no seletor | Média | E7F7U3 |
| 96 | Ações sobre faturas, pagamentos e cupões não ficam registadas na auditoria | Alta | E7F8U1 |
| 97 | Auditoria regista a mesma ação duas vezes com nomes diferentes | Baixa | E7F8U2 |
| 98 | Detalhes da auditoria mostram "[object Object]" em vez da informação | Baixa | E7F8U2 |
| 99 | Ações feitas pelo Assistente IA ficam registadas com o utilizador "00000000" | Média | E7F8U3 |
| 100 | Não é possível atribuir tickets a nenhum responsável | Média | E7F9U1 |
| 101 | Autor dos tickets aparece como ID técnico ou vazio em vez do nome | Baixa | E7F9U2 |
| 102 | Mudanças de estado dos tickets não ficam no histórico | Baixa | E7F9U3 |
| 103 | Utilizador não consegue consultar os seus tickets nem ler as respostas | Média | E7F9U4 |
| 104 | Botão "Reportar / Pedir" tapa a navegação entre páginas das listas | Baixa | E7F9U5 |
| 105 | Login na conta demo falha | Alta | E7F10U1, E8TU2 |
| 106 | Erro técnico mostrado ao utilizador | Baixa | E7F10U1, E8TU2 |
| 107 | Exportar PDF do manual gera documento em branco | Média | E7F10U2 |
| 108 | Páginas internas do manual visíveis ao público | Média | E7TU1 |
| 124 | Utilizador desativado em "Utilizadores Clubes" continua a conseguir fazer login *(correções)* | Alta | E7F7U1 |
| 125 | Ecrã "Pagar fatura pendente" do clube não valida o valor nem sugere o valor em dívida *(correções)* | Média | E7F5U2 |
| 133 | Planos aceitam preços e limites negativos *(correções)* | Média | E7F2U5 |
| 135 | Mudar de plano e enviar convites não verificam os limites do plano *(correções)* | Média | E7F2U2 |
| 139 | Menu lateral mostra opções de gestão com base nos papéis noutro clube e não no clube selecionado *(correções)* | Média | E7F7U3 |
| 140 | Locais, Regras de Calendários e Scouting abrem para qualquer membro através do link direto *(correções)* | Média | E7F7U3 |
| 143 | Históricos de auditoria do jogo, dos documentos legais e da subscrição não mostram o autor corretamente *(correções)* | Baixa | E7F8U2 |
| 144 | Novidades do manual anunciam uma ferramenta interna ao público *(correções)* | Baixa | E7TU3 |
| 145 | PDF do manual corta imagens entre páginas e a numeração não bate certo *(correções)* | Baixa | E7F10U2 |
| 146 | Nova fatura pode ser criada já como "Paga" sem nenhum pagamento *(correções)* | Média | E7F5U3 |
| 147 | Registar um pagamento parcial no clube tenta marcar a fatura como "Paga" *(correções)* | Média | E7F5U2 |
| 151 | Ecrã de regresso do checkout continua a mostrar "Próxima renovação" numa subscrição cancelada, com textos só em português *(correções)* | Baixa | E7F3U3, E8F3U1 |
| 155 | Gestão da Plataforma, Ficha de Atleta e pesquisa global continuam acessíveis a quem não tem permissão *(correções)* | Média | E7F7U3 |
| 156 | Jogador deixou de ter acesso à sua ficha de jogador *(correções)* | Média | E7F7U3 |
| 163 | Campo "Ordem" dos planos aceita números negativos *(correções)* | Baixa | *(por definir)* |
| 219 | Recarregar a página muda sozinha a modalidade e a equipa escolhidas no topo *(demo)* | Média | E7F1U3 |
| 242 | Página pública do clube só aparece em português e não tem seletor de idioma *(demo, melhoria)* | Baixa | E7F10U3 |
| 260 | Página do jogo mostra a Auditoria com códigos técnicos, em separador e em secção *(demo)* | Baixa | E7F8U2 |

### E8 – Qualidade e Fiabilidade da Plataforma

| # | Falha | Gravidade | User story |
|---|---|---|---|
| 74 | Mudança de plano só aparece depois de atualizar a página | Baixa | E8F5U1 |
| 109 | Erro na edição de um clube diz "Não foi possível criar o clube" | Baixa | E8TU2 |
| 110 | Mensagem de sucesso aparece mesmo quando a alteração é bloqueada | Média | E8F2U1 |
| 111 | Mensagens do Assistente IA mostram a formatação em bruto (asteriscos) | Baixa | E8F2U2 |
| 112 | Estado das reservas aparece em inglês | Baixa | E8F3U1 |
| 113 | Textos da área de administração em inglês | Baixa | E8F3U1 |
| 114 | Funções no "Aprovar pedido" aparecem com o nome técnico | Baixa | E8F3U1 |
| 115 | Botão de cancelar no "Aprovar pedido" tem o texto "Todos" | Baixa | E8F3U1 |
| 116 | Traduções incompletas na demo *(13/10)* | Baixa | E8F3U1 |
| 117 | Texto em inglês na ficha do jogador *(13/10)* | Baixa | E8F3U1 |
| 118 | Listas não atualizam após alterações, só depois de atualizar a página | Baixa | E8F5U1 |
| 119 | Após mudar de clube, a página de Épocas mostra dados do clube anterior até atualizar | Média | E8F5U1 |
| 120 | Estados e valores aparecem em inglês nas Subscrições e em Plano & Pagamentos *(22/11)* | Baixa | E8F3U1 |
| 134 | Ecrãs de faturação da plataforma não são traduzidos quando se muda de idioma *(correções)* | Baixa | E8F3U1 |
| 149 | Outros separadores da Administração e as Regras de Calendários podem mostrar dados do clube anterior depois de mudar de clube *(correções)* | Média | E8F5U1 |
| 152 | Plano & Pagamentos mostra erro da aplicação ao carregar os cartões do Stripe em modo protótipo *(correções)* | Baixa | E8TU2, E8TU3 |
| 157 | Pedidos de Adesão mostram os papéis com o código interno, sem tradução *(correções)* | Baixa | E8F3U1 |
| 164 | Remover papéis em massa e eliminar equipa usam a janela do browser com texto fixo em português *(correções)* | Baixa | E8F3U1, E1F4U5 |
| 166 | Categorias dos Templates de campo aparecem sempre em português *(demo)* | Baixa | E8F3U1 |
| 169 | Nomes das modalidades em Nova Competição aparecem sempre em português *(demo)* | Baixa | E8F3U1 |
| 176 | Textos da janela de importação de jogadores aparecem sempre em português *(demo)* | Baixa | E8F3U1 |
| 181 | Separador Estatísticas do Plantel aparece sempre em português *(demo)* | Baixa | E8F3U1 |
| 187 | Janela de presenças com textos fixos em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 189 | Novo Treino em inglês mostra o nome da modalidade e o botão "Plano de Treino" em português *(demo)* | Baixa | E8F3U1 |
| 190 | Dashboard com textos errados: "jogadores activos" e "1 concluídos" *(demo)* | Baixa | E8F3U1 |
| 192 | Novo Exercício em inglês mostra o nome da modalidade em português na frase do Tipo *(demo)* | Baixa | E8F3U1 |
| 193 | Plantel e ficha da atleta aparecem quase todos em português quando o idioma é inglês *(demo)* | Baixa | E8F3U1 |
| 196 | Exportar o plantel para Excel ignora o idioma escolhido e mostra as datas noutro formato *(demo)* | Baixa | E8F3U1 |
| 198 | Ficha de Membro mostra a posição em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 200 | Tipologias de treino da plataforma aparecem em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 203 | Janela do treino (Ver, Editar, Clonar) aparece em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 204 | Janela "Criar" do Calendário aparece em português noutros idiomas e com exemplo de futebol *(demo)* | Baixa | E8F3U1, E3F1U2 |
| 206 | Plano de Treino aparece em português noutros idiomas e com exemplos de futebol *(demo)* | Baixa | E8F3U1, E3F1U2 |
| 208 | Dashboard em inglês mostra a modalidade em português no subtítulo *(demo)* | Baixa | E8F3U1 |
| 209 | Dashboard mostra "Presenças (top jogadores)" numa equipa feminina *(demo)* | Baixa | E8F3U1 |
| 211 | Abrir sessão do treino mostra a hora com segundos *(demo)* | Baixa | E8F3U1 |
| 212 | Campo de futebol do plantel mostra as siglas das posições em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 213 | Aviso "Pagamentos em modo de teste" aparece em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 215 | Datas e horas em inglês aparecem em formatos diferentes de ecrã para ecrã *(demo)* | Baixa | E8F3U1 |
| 216 | Filtro de modalidade do Calendário aparece cortado em português *(demo)* | Baixa | E8F3U1 |
| 222 | Vários textos com número usam o plural mesmo quando o número é 1 («1 sessões») *(demo)* | Baixa | E8F3U1 |
| 223 | Tipos de exercício da plataforma aparecem em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 225 | Scouting usa a grafia antiga ("Clube actual", "actualizado", "Selecciona") *(demo)* | Baixa | E8F3U1 |
| 227 | Ficha completa do atleta mostra a posição em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 228 | Aviso de cookies aparece sempre em português, em qualquer idioma *(demo)* | Baixa | E8F3U1 |
| 229 | Importar Jogadores → Outro Clube mostra a posição em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 230 | Exportações da Administração e da Plataforma ignoram o idioma escolhido *(demo)* | Baixa | E8F3U1 |
| 232 | Novo Jogo → Tipo mostra os tipos de jogo e a modalidade em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 234 | Janela "Importar Jogos por Excel" aparece sempre em português *(demo)* | Baixa | E8F3U1 |
| 235 | Janela "Enviar" do Calendário aparece em português e não distingue equipas com o mesmo nome *(demo)* | Baixa | E8F3U1, E3F3U5 |
| 236 | Exportar do Calendário em PDF mistura português e inglês *(demo)* | Baixa | E8F3U1 |
| 237 | Análises aparece em português noutros idiomas e com exemplos de futebol *(demo)* | Baixa | E8F3U1, E3F1U2 |
| 238 | Seletor de período das reservas dos Locais aparece em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 240 | Calendário mostra "Treino" em português nos treinos sem tipologia *(demo)* | Baixa | E8F3U1 |
| 241 | Plano & Pagamentos do clube aparece em grande parte em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 244 | Abrir sessão → Resumo mostra uma mensagem técnica em inglês quando o fim é antes do início *(demo)* | Baixa | E8TU2, E3F3U6 |
| 248 | Convocatória de um jogo mostra a posição dos jogadores em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 249 | Página Perfil do jogador mostra a posição e a secção RGPD em português noutros idiomas *(demo)* | Baixa | E8F3U1 |
| 250 | Histórico da ficha completa do atleta mostra códigos técnicos em vez de texto legível *(demo)* | Baixa | E8F3U1 |
| 252 | Importar exercícios no Plano de Treino acrescenta "(cópia)" em português em qualquer idioma *(demo)* | Baixa | E8F3U1 |
| 257 | Criar Jogo mostra "Sem slots recorrentes para Ter" *(demo)* | Baixa | E8F3U1 |

---

## 2. Requisitos de outras fontes → User stories

| Fonte | Requisito | User story |
|---|---|---|
| Enunciado do TFC | Perfis de dirigentes, atletas e pais (encarregados) | E1F4U1, E2F2U1, E2F2U2 |
| Enunciado do TFC | Gestão de sócios e quotas | E5F1U1, E5F2U1, E5F2U2, E5F2U3 |
| Enunciado do TFC | Informação e comunicação dispersas em grupos de chat | E2F2U4, E3F5U3 |
| Orientador | Cobrir 100% das necessidades de um clube de pequena/média dimensão | E5F1U1 |
| Concorrência (ClubePT, EMJOGO, Adjunto) | Documentos do atleta com validades | E2F4U1, E2F4U2 |
| Concorrência (ClubePT) | Uma ficha de sócio por pessoa, independente da modalidade | E5F1U2 |
| Concorrência (ClubePT, Adjunto, Spond, 360Player) | Pagamentos na app (MB Way, Multibanco, cartão) | E5F3U1 |
| Concorrência (Adjunto, ClubePT) | Recibos automáticos | E5F3U2 |
| Concorrência (EMJOGO, Adjunto, ClubePT) | Gestão financeira (receitas e despesas) | E5F4U1 |
| Concorrência (Spond, 360Player, ClubePT) | Avisos para equipas e para todo o clube | E6F2U1 |
| Decisão do grupo | O encarregado pode avisar e justificar faltas | E3F5U3, E3F5U4, E3F5U5 |
| Hipótese a validar com o orientador | Encarregado com vários educandos no mesmo clube | E2F2U3 |
| Regra da plataforma (menores de 16) | Consentimento parental obrigatório | E2F2U6 |
| Notas da área de administração | Stripe em modo real (live), sandbox nunca sincronizado e dados de teste que não se podem apagar | E8TU3 |

---

## 3. Falhas excluídas

| Falha | Motivo |
|---|---|
| Campos de data e hora parecem preenchidos mas estão vazios (placeholder) | Decisão do grupo: falha de aspeto sem impacto no funcionamento. Revista a 18/12/2026: no caso 1 da demo, o campo de data vazio levou a erros ao guardar, por isso os casos do Novo Treino, Plano de Treino e Novo Jogo foram registados como falhas (n.º 199, 207, 233 e 243) e ligados à E3F3U7 |

---

## 4. Áreas ainda por levantar

| Feature | Situação |
|---|---|
| E4F2 – Convocatórias | Testada no caso 2 da demo (20/12); 2 user stories (E4F2U1 e E4F2U2) |
| E4F3 – Resultados e estatísticas de jogo | Resultado e classificação testados no caso 2 da demo (20/12); estatísticas de jogo (Onze, Direto) ainda por testar; 2 user stories (E4F3U1 e E4F3U2) |
| E4F4 – Scouting de jogadores | Área ainda não testada por completo; 1 user story (E4F4U1), a partir de uma falha detetada nas correções |
