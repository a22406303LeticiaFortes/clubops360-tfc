# Correções no Lovable – 23/11 a 29/11/2026

Primeira semana de correção das falhas da auditoria no Lovable. Em cada correção, o Lovable foi instruído a listar os ecrãs com o mesmo problema sem os corrigir. Essas falhas novas foram verificadas no Notion, para não duplicar, e registadas na "Auditoria – Falhas".

A ficha de cada falha no Notion tem a prompt enviada ao Lovable, a resposta do Lovable e o teste feito depois da correção.

## Resumo

| | Total |
|---|---|
| Falhas corrigidas | **51** |
| Falhas em curso | 1 |
| Falhas novas detetadas pelo Lovable | 40 (6 já corrigidas) |
| Falhas novas registadas nos testes | 2 |

## Falhas corrigidas (51)

| # | Falha | Gravidade | Data |
|---|---|---|---|
| 1 | Altura média apresentada com a unidade errada | Baixa | 27/11 |
| 2 | Utilizador bloqueado continua a conseguir fazer login e aceder à plataforma | Alta | 27/11 |
| 3 | Ações sobre faturas, pagamentos e cupões não ficam registadas na auditoria | Alta | 27/11 |
| 4 | Um pagamento de qualquer valor marca a fatura como totalmente paga | Alta | 27/11 |
| 5 | Pagamentos aceitam valores negativos e ficam logo "Concluídos" | Alta | 27/11 |
| 6 | Valor do pagamento não é verificado contra o total da fatura | Alta | 27/11 |
| 7 | Página de Equipas não carrega (erro na base de dados) | Alta | 27/11 |
| 8 | Login na conta demo falha | Alta | 27/11 |
| 9 | Editar um treino altera o horário em +1 hora sem o utilizador mexer | Alta | 27/11 |
| 10 | Exercícios adicionados a um treino não ficam guardados | Alta | 27/11 |
| 11 | Plano de Treino guardado não pode ser consultado nem editado | Alta | 27/11 |
| 12 | Presenças mostram o jogador como "Sem nome" e não podem ser guardadas | Alta | 27/11 |
| 13 | Uma regra com horário inválido bloqueia a geração de todos os treinos | Alta | 27/11 |
| 14 | Faturas aceitam valores e datas impossíveis (total negativo) | Alta | 27/11 |
| 15 | Plano Free permite mais modalidades do que o limite | Alta | 27/11 |
| 16 | Não é possível adicionar ao plantel um utilizador que já é membro do clube | Alta | 27/11 |
| 17 | Página de Administração do clube acessível a qualquer membro através do link direto | Média | 27/11 |
| 18 | Ações feitas pelo Assistente IA ficam registadas com o utilizador "00000000" | Média | 27/11 |
| 19 | Páginas internas do manual visíveis ao público | Média | 27/11 |
| 20 | Exportar PDF do manual gera documento em branco | Média | 27/11 |
| 21 | Utilizador desativado em "Utilizadores Clubes" continua a conseguir fazer login (falha nova) | Alta | 27/11 |
| 22 | Ecrã "Pagar fatura pendente" do clube não valida o valor nem sugere o valor em dívida (falha nova) | Média | 27/11 |
| 23 | Plano de Treino, importação de jogos e reservas gravam a hora sem fuso horário (+1 hora na hora de verão) (falha nova) | Alta | 27/11 |
| 24 | PDF do manual corta imagens entre páginas e a numeração não bate certo (falha nova) | Baixa | 28–29/11 |
| 25 | Faturas anuladas continuam a contar no "Total emitido" | Média | 28–29/11 |
| 26 | Marcar uma fatura como paga não cria o pagamento correspondente | Média | 28–29/11 |
| 27 | É possível criar dois clubes com o mesmo nome | Média | 28–29/11 |
| 28 | Época inicial aceita data de fim anterior à data de início | Média | 28–29/11 |
| 29 | Após mudar de clube, a página de Épocas mostra dados do clube anterior até atualizar | Média | 28–29/11 |
| 30 | Admin volta sempre a um clube de que não é membro ao atualizar a página e o seletor de clube pode ficar bloqueado | Média | 28–29/11 |
| 31 | Consentimento parental aceita email inválido | Média | 28–29/11 |
| 32 | Consentimento parental "Válido" com email inválido | Média | 28–29/11 |
| 33 | Ficha do jogador aceita dados físicos e data de nascimento impossíveis | Média | 28–29/11 |
| 34 | Subscrição cancelada continua a indicar "Próxima renovação" | Média | 28–29/11 |
| 35 | Impossível mudar para o plano Free | Média | 28–29/11 |
| 36 | Reservas não respeitam a disponibilidade do espaço | Média | 28–29/11 |
| 37 | Clubes podem existir sem plano atribuído | Média | 28–29/11 |
| 38 | Clubes podem ficar sem link de acesso | Baixa | 28–29/11 |
| 39 | Jogador vê o mesmo menu que o Dirigente | Média | 28–29/11 |
| 40 | Locais, Regras de Calendários e Scouting abrem para qualquer membro através do link direto (falha nova) | Média | 28–29/11 |
| 41 | Jogador vê todas as modalidades do clube no seletor | Média | 28–29/11 |
| 42 | Planos aceitam preços e limites negativos (falha nova) | Média | 28–29/11 |
| 43 | Cupões aceitam valores impossíveis e cupões expirados aparecem como "Ativo" | Média | 28–29/11 |
| 44 | Remover um papel de um utilizador não pede confirmação | Média | 28–29/11 |
| 45 | Ações das faturas não pedem confirmação e uma fatura "Falhada" ou "Paga" não pode ser corrigida nem anulada | Média | 28–29/11 |
| 46 | Jogador deixou de ter acesso à sua ficha de jogador (falha nova) | Média | 28–29/11 |
| 47 | Registar um pagamento parcial no clube tenta marcar a fatura como "Paga" (falha nova) | Média | 28–29/11 |
| 48 | Nova fatura pode ser criada já como "Paga" sem nenhum pagamento (falha nova) | Média | 28–29/11 |
| 49 | Não é possível voltar a adicionar à equipa um membro que saiu, e aparece um erro técnico (falha nova) | Média | 28–29/11 |
| 50 | Pesquisa de utilizador em "Adicionar Membro à Equipa" só mostra o nome, sem forma de distinguir pessoas com o mesmo nome (falha nova) | Média | 28–29/11 |
| 51 | Pesquisa de utilizador em "Atribuir Role" só mostra o nome, sem forma de distinguir pessoas com o mesmo nome (falha nova) | Média | 28–29/11 |

## Falha em curso (1)

| Falha | Gravidade |
|---|---|
| Qualquer dirigente pode remover ou despromover o dirigente que criou o clube | Média |

## Falhas novas detetadas pelo Lovable (40)

| # | Falha | Gravidade | Estado | Detetada |
|---|---|---|---|---|
| 1 | Altura fora do limite no Scouting dá um erro técnico em vez de uma mensagem clara | Baixa | Por analisar | 27/11 |
| 2 | Utilizador desativado em "Utilizadores Clubes" continua a conseguir fazer login | Alta | Resolvido | 27/11 |
| 3 | Ecrã "Pagar fatura pendente" do clube não valida o valor nem sugere o valor em dívida | Média | Resolvido | 27/11 |
| 4 | Outras consultas com relação ambígua entre equipas e modalidades (listas de equipas vazias e Calendário sem treinos) | Média | Por analisar | 27/11 |
| 5 | Plano de Treino, importação de jogos e reservas gravam a hora sem fuso horário (+1 hora na hora de verão) | Alta | Resolvido | 27/11 |
| 6 | Aviso de disponibilidade do local em Novo Jogo usa a hora sem fuso horário | Baixa | Por analisar | 27/11 |
| 7 | Microciclo do Plano de Treino aceita números negativos | Baixa | Por analisar | 27/11 |
| 8 | Jogadores sem conta aparecem como "Sem nome" ou não aparecem na Convocatória, na Assiduidade e nos Membros da Equipa | Média | Por analisar | 27/11 |
| 9 | Treinos, Plano de Treino e Calendário não validam a hora de fim e mostram um erro técnico | Baixa | Por analisar | 27/11 |
| 10 | Planos aceitam preços e limites negativos | Média | Por analisar | 27/11 |
| 11 | Ecrãs de faturação da plataforma não são traduzidos quando se muda de idioma | Baixa | Por analisar | 27/11 |
| 12 | Mudar de plano e enviar convites não verificam os limites do plano | Média | Por analisar | 27/11 |
| 13 | Adicionar um membro à equipa com a função jogador não cria a ficha de jogador | Média | Por analisar | 27/11 |
| 14 | Associar conta a um jogador sem conta não liga a ficha à conta, mesmo depois de o convite ser aceite | Média | Por analisar | 27/11 |
| 15 | Importar Jogadores não avisa quando o email já é de um jogador do clube ou de alguém que não é membro | Baixa | Por analisar | 27/11 |
| 16 | Locais, Regras de Calendários e Scouting abrem para qualquer membro através do link direto | Média | Por analisar | 27/11 |
| 17 | Menu lateral mostra opções de gestão com base nos papéis noutro clube e não no clube selecionado | Média | Por analisar | 27/11 |
| 18 | Editar os papéis do criador do clube em Membros da Equipa não mostra que está protegido | Baixa | Por analisar | 27/11 |
| 19 | Históricos de auditoria do jogo, dos documentos legais e da subscrição não mostram o autor corretamente | Baixa | Por analisar | 27/11 |
| 20 | Novidades do manual anunciam uma ferramenta interna ao público | Baixa | Por analisar | 27/11 |
| 21 | PDF do manual corta imagens entre páginas e a numeração não bate certo | Baixa | Em curso | 27/11 |
| 22 | Editar membro e Perfil não validam a data de nascimento nem os dados físicos como a ficha do jogador | Baixa | Por analisar | 28–29/11 |
| 23 | Épocas, Clube e configuração inicial não avisam junto ao campo sobre datas da época inválidas ou nome de clube repetido | Baixa | Por analisar | 28–29/11 |
| 24 | Outros separadores da Administração e as Regras de Calendários podem mostrar dados do clube anterior depois de mudar de clube | Média | Por analisar | 28–29/11 |
| 25 | Registar um pagamento parcial no clube tenta marcar a fatura como "Paga" | Média | Resolvido | 28–29/11 |
| 26 | Nova fatura pode ser criada já como "Paga" sem nenhum pagamento | Média | Resolvido | 28–29/11 |
| 27 | Ecrã de regresso do checkout continua a mostrar "Próxima renovação" numa subscrição cancelada, com textos só em português | Baixa | Por analisar | 28–29/11 |
| 28 | Plano & Pagamentos mostra erro da aplicação ao carregar os cartões do Stripe em modo protótipo | Baixa | Por analisar | 28–29/11 |
| 29 | Slots de disponibilidade aceitam hora de fim anterior ou igual à hora de início | Baixa | Por analisar | 28–29/11 |
| 30 | Novo Treino, Novo Jogo e criação rápida no Calendário deixam gravar fora da disponibilidade do espaço | Média | Por analisar | 28–29/11 |
| 31 | Gestão da Plataforma, Ficha de Atleta e pesquisa global continuam acessíveis a quem não tem permissão | Média | Por analisar | 28–29/11 |
| 32 | Jogador deixou de ter acesso à sua ficha de jogador | Média | Resolvido | 28–29/11 |
| 33 | Pedidos de Adesão mostram os papéis com o código interno, sem tradução | Baixa | Por analisar | 28–29/11 |
| 34 | Dashboard do Jogador sem equipa na época mostra cartões vazios e ignora inscrições com data de saída futura | Baixa | Por analisar | 28–29/11 |
| 35 | Não é possível voltar a adicionar à equipa um membro que saiu, e aparece um erro técnico | Média | Resolvido | 28–29/11 |
| 36 | Importar membros da equipa ignora sem aviso quem já saiu da equipa | Baixa | Por analisar | 28–29/11 |
| 37 | Pesquisa de utilizador em "Adicionar Membro à Equipa" só mostra o nome, sem forma de distinguir pessoas com o mesmo nome | Média | Resolvido | 28–29/11 |
| 38 | Campo "Ordem" dos planos aceita números negativos | Baixa | Por analisar | 28–29/11 |
| 39 | Pesquisa de utilizador em "Atribuir Role" só mostra o nome, sem forma de distinguir pessoas com o mesmo nome | Média | Resolvido | 28–29/11 |
| 40 | Remover papéis em massa e eliminar equipa usam a janela do browser com texto fixo em português | Baixa | Por analisar | 28–29/11 |

## Falhas novas registadas nos testes (2)

| Falha | Gravidade | Estado |
|---|---|---|
| Importação de jogadores aceita alturas impossíveis | Baixa | Por analisar |
| Convites aparecem como enviados, mas o email não é enviado | Média | Por analisar |
