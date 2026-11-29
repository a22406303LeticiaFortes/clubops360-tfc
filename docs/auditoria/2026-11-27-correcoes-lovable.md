# Auditoria de falhas – 27/11 a 29/11/2026

Falhas encontradas durante a **correção das falhas no Lovable**.
Em cada correção, o Lovable foi instruído a listar os ecrãs com o mesmo problema sem os corrigir. Cada falha indicada foi verificada no Notion, para não duplicar, e registada. Outras foram encontradas nos testes feitos depois de cada correção.
O estado de cada falha (corrigida ou não) está em [`docs/correcoes/`](../correcoes/). A descrição completa está no Notion.

## Detetadas pelo Lovable – 27/11 (21)

| # | Falha | Perfil | Tipo | Gravidade |
|---|---|---|---|---|
| 1 | Altura fora do limite no Scouting dá um erro técnico em vez de uma mensagem clara | Dirigente, Treinador | Bug | Baixa |
| 2 | Utilizador desativado em "Utilizadores Clubes" continua a conseguir fazer login | Admin | Segurança | Alta |
| 3 | Ecrã "Pagar fatura pendente" do clube não valida o valor nem sugere o valor em dívida | Admin, Dirigente | Bug | Média |
| 4 | Outras consultas com relação ambígua entre equipas e modalidades (listas de equipas vazias e Calendário sem treinos) | Dirigente | Bug | Média |
| 5 | Plano de Treino, importação de jogos e reservas gravam a hora sem fuso horário (+1 hora na hora de verão) | Dirigente, Treinador | Bug | Alta |
| 6 | Aviso de disponibilidade do local em Novo Jogo usa a hora sem fuso horário | Dirigente, Treinador | Bug | Baixa |
| 7 | Microciclo do Plano de Treino aceita números negativos | Dirigente, Treinador | Bug | Baixa |
| 8 | Jogadores sem conta aparecem como "Sem nome" ou não aparecem na Convocatória, na Assiduidade e nos Membros da Equipa | Dirigente, Treinador | Bug | Média |
| 9 | Treinos, Plano de Treino e Calendário não validam a hora de fim e mostram um erro técnico | Dirigente, Treinador | Bug | Baixa |
| 10 | Planos aceitam preços e limites negativos | Admin | Bug | Média |
| 11 | Ecrãs de faturação da plataforma não são traduzidos quando se muda de idioma | Admin | Usabilidade | Baixa |
| 12 | Mudar de plano e enviar convites não verificam os limites do plano | Admin, Dirigente | Bug | Média |
| 13 | Adicionar um membro à equipa com a função jogador não cria a ficha de jogador | Dirigente, Admin | Bug | Média |
| 14 | Associar conta a um jogador sem conta não liga a ficha à conta, mesmo depois de o convite ser aceite | Dirigente, Treinador, Admin | Bug | Média |
| 15 | Importar Jogadores não avisa quando o email já é de um jogador do clube ou de alguém que não é membro | Dirigente, Treinador, Admin | Usabilidade | Baixa |
| 16 | Locais, Regras de Calendários e Scouting abrem para qualquer membro através do link direto | Atleta | Segurança | Média |
| 17 | Menu lateral mostra opções de gestão com base nos papéis noutro clube e não no clube selecionado | Geral | Bug | Média |
| 18 | Editar os papéis do criador do clube em Membros da Equipa não mostra que está protegido | Dirigente | Usabilidade | Baixa |
| 19 | Históricos de auditoria do jogo, dos documentos legais e da subscrição não mostram o autor corretamente | Dirigente, Treinador, Admin | Usabilidade | Baixa |
| 20 | Novidades do manual anunciam uma ferramenta interna ao público | Visitante | Segurança | Baixa |
| 21 | PDF do manual corta imagens entre páginas e a numeração não bate certo | Visitante | Usabilidade | Baixa |

## Detetadas pelo Lovable – 28 e 29/11 (19)

| # | Falha | Perfil | Tipo | Gravidade |
|---|---|---|---|---|
| 22 | Editar membro e Perfil não validam a data de nascimento nem os dados físicos como a ficha do jogador | Dirigente, Admin, Geral | Bug | Baixa |
| 23 | Épocas, Clube e configuração inicial não avisam junto ao campo sobre datas da época inválidas ou nome de clube repetido | Dirigente, Admin, Geral | Usabilidade | Baixa |
| 24 | Outros separadores da Administração e as Regras de Calendários podem mostrar dados do clube anterior depois de mudar de clube | Dirigente, Admin, Treinador | Bug | Média |
| 25 | Registar um pagamento parcial no clube tenta marcar a fatura como "Paga" | Dirigente, Admin | Bug | Média |
| 26 | Nova fatura pode ser criada já como "Paga" sem nenhum pagamento | Admin | Bug | Média |
| 27 | Ecrã de regresso do checkout continua a mostrar "Próxima renovação" numa subscrição cancelada, com textos só em português | Admin | Usabilidade | Baixa |
| 28 | Plano & Pagamentos mostra erro da aplicação ao carregar os cartões do Stripe em modo protótipo | Admin | Bug | Baixa |
| 29 | Slots de disponibilidade aceitam hora de fim anterior ou igual à hora de início | Dirigente, Admin, Treinador | Bug | Baixa |
| 30 | Novo Treino, Novo Jogo e criação rápida no Calendário deixam gravar fora da disponibilidade do espaço | Treinador, Dirigente, Admin | Bug | Média |
| 31 | Gestão da Plataforma, Ficha de Atleta e pesquisa global continuam acessíveis a quem não tem permissão | Atleta, Geral | Segurança | Média |
| 32 | Jogador deixou de ter acesso à sua ficha de jogador | Atleta | Usabilidade | Média |
| 33 | Pedidos de Adesão mostram os papéis com o código interno, sem tradução | Dirigente, Admin | Usabilidade | Baixa |
| 34 | Dashboard do Jogador sem equipa na época mostra cartões vazios e ignora inscrições com data de saída futura | Atleta, Geral | Bug | Baixa |
| 35 | Não é possível voltar a adicionar à equipa um membro que saiu, e aparece um erro técnico | Dirigente, Admin | Bug | Média |
| 36 | Importar membros da equipa ignora sem aviso quem já saiu da equipa | Dirigente, Admin, Treinador | Bug | Baixa |
| 37 | Pesquisa de utilizador em "Adicionar Membro à Equipa" só mostra o nome, sem forma de distinguir pessoas com o mesmo nome | Dirigente, Admin | Usabilidade | Média |
| 38 | Campo "Ordem" dos planos aceita números negativos | Admin | Bug | Baixa |
| 39 | Pesquisa de utilizador em "Atribuir Role" só mostra o nome, sem forma de distinguir pessoas com o mesmo nome | Dirigente, Admin, Treinador | Usabilidade | Média |
| 40 | Remover papéis em massa e eliminar equipa usam a janela do browser com texto fixo em português | Dirigente, Admin | Usabilidade | Baixa |

## Encontradas nos testes às correções – 27/11 (2)

| # | Falha | Perfil | Tipo | Gravidade |
|---|---|---|---|---|
| 41 | Importação de jogadores aceita alturas impossíveis | Admin, Dirigente | Bug | Baixa |
| 42 | Convites aparecem como enviados, mas o email não é enviado | Dirigente | Bug | Média |

## Padrões identificados
- A mesma falha repete-se noutros ecrãs: corrigir um ecrã revela outros com o mesmo problema (validações, fuso horário, permissões pelo link direto)
- Horas gravadas sem fuso horário em várias partes da plataforma (treinos, jogos, reservas)
- Permissões ainda incoerentes entre o menu, o link direto e o clube selecionado
- Importações (jogadores e membros) sem avisos sobre linhas repetidas ou inválidas
