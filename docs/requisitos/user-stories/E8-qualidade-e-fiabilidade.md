# E8 – Qualidade e Fiabilidade da Plataforma – User Stories

Validação de dados, mensagens de erro, traduções, ambiente de testes e atualização dos dados.

**5 features · 4 user stories** (+ 3 técnicas: E8TU1, E8TU2, E8TU3, ver `tech-user-stories.md`)

> Falhas marcadas com "(13/10)" foram encontradas nos testes de 13/10/2026.
> Falhas marcadas com "(demo)" foram registadas na preparação da demo ao Belenenses (14 a 20/12/2026).

---

## E8F1 – Validação de dados em todos os formulários e na base de dados

> Esta feature só tem uma user story técnica: **E8TU1** (ver `tech-user-stories.md`).

---

## E8F2 – Registo de erros e mensagens claras ao utilizador

> A user story técnica desta feature (**E8TU2** – erros do servidor registados e mensagens claras) está em `tech-user-stories.md`.

### E8F2U1 – Como utilizador, quero que a mensagem de sucesso só apareça quando a alteração foi mesmo guardada, para que saiba se o que fiz ficou registado.

**Origem:** Auditoria – Mensagem de sucesso aparece mesmo quando a alteração é bloqueada (Média)

**Critérios de aceitação:**
- A mensagem de sucesso só aparece depois de confirmar que a alteração foi guardada
- Se a alteração for bloqueada, aparece uma mensagem de erro

### E8F2U2 – Como utilizador, quero que as mensagens do assistente de IA apareçam formatadas, sem asteriscos nem símbolos, para que sejam fáceis de ler.

**Origem:** Auditoria – Mensagens do Assistente IA mostram a formatação em bruto (asteriscos) (Baixa)

**Critérios de aceitação:**
- Os negritos, listas e tabelas das respostas da IA aparecem formatados
- Não aparecem asteriscos nem símbolos de tabela no texto

---

## E8F3 – Traduções completas (sem textos técnicos ou em inglês)

### E8F3U1 – Como utilizador, quero que todos os textos, estados e erros apareçam no idioma escolhido e sem nomes técnicos, para que perceba o que a plataforma me diz.

**Origem:** Auditoria – Estado das reservas aparece em inglês (Baixa); Textos da área de administração em inglês (Baixa); Funções no "Aprovar pedido" aparecem com o nome técnico (Baixa); Botão de cancelar no "Aprovar pedido" tem o texto "Todos" (Baixa); Traduções incompletas na demo (Baixa) (13/10); Texto em inglês na ficha do jogador (Baixa) (13/10); Estados e valores aparecem em inglês nas Subscrições e em Plano & Pagamentos (Baixa); Ecrãs de faturação da plataforma não são traduzidos quando se muda de idioma (Baixa); Categorias dos Templates de campo aparecem sempre em português (Baixa) (demo); Nomes das modalidades em Nova Competição aparecem sempre em português (Baixa) (demo); Textos da janela de importação de jogadores aparecem sempre em português (Baixa) (demo); Separador Estatísticas do Plantel aparece sempre em português (Baixa) (demo); Janela de presenças com textos fixos em português noutros idiomas (Baixa) (demo); Novo Treino em inglês mostra o nome da modalidade e o botão "Plano de Treino" em português (Baixa) (demo); Dashboard com textos errados: "jogadores activos" e "1 concluídos" (Baixa) (demo); Novo Exercício em inglês mostra o nome da modalidade em português na frase do Tipo (Baixa) (demo); Plantel e ficha da atleta aparecem quase todos em português quando o idioma é inglês (Baixa) (demo); Exportar o plantel para Excel ignora o idioma escolhido e mostra as datas noutro formato (Baixa) (demo); Ficha de Membro de atleta de voleibol mostra "Pé Dominante" com o valor em inglês (Baixa) (demo); Ficha de Membro mostra a posição em português noutros idiomas (Baixa) (demo); Tipologias de treino da plataforma aparecem em português noutros idiomas (Baixa) (demo); Janela do treino (Ver, Editar, Clonar) aparece em português noutros idiomas (Baixa) (demo); Janela "Criar" do Calendário aparece em português noutros idiomas e com exemplo de futebol (Baixa) (demo); Plano de Treino aparece em português noutros idiomas e com exemplos de futebol (Baixa) (demo); Dashboard em inglês mostra a modalidade em português no subtítulo (Baixa) (demo); Dashboard mostra "Presenças (top jogadores)" numa equipa feminina (Baixa) (demo); Abrir sessão do treino mostra a hora com segundos (Baixa) (demo); Campo de futebol do plantel mostra as siglas das posições em português noutros idiomas (Baixa) (demo); Aviso "Pagamentos em modo de teste" aparece em português noutros idiomas (Baixa) (demo); Datas e horas em inglês aparecem em formatos diferentes de ecrã para ecrã (Baixa) (demo); Filtro de modalidade do Calendário aparece cortado em português (Baixa) (demo); Vários textos com número usam o plural mesmo quando o número é 1 («1 sessões») (Baixa) (demo); Tipos de exercício da plataforma aparecem em português noutros idiomas (Baixa) (demo); Scouting usa a grafia antiga ("Clube actual", "actualizado", "Selecciona") (Baixa) (demo); Ficha completa do atleta mostra a posição em português noutros idiomas (Baixa) (demo); Aviso de cookies aparece sempre em português, em qualquer idioma (Baixa) (demo); Importar Jogadores → Outro Clube mostra a posição em português noutros idiomas (Baixa) (demo); Exportações da Administração e da Plataforma ignoram o idioma escolhido (Baixa) (demo); Novo Jogo → Tipo mostra os tipos de jogo e a modalidade em português noutros idiomas (Baixa) (demo); Janela "Importar Jogos por Excel" aparece sempre em português (Baixa) (demo); Janela "Enviar" do Calendário aparece em português e não distingue equipas com o mesmo nome (Baixa) (demo); Exportar do Calendário em PDF mistura português e inglês (Baixa) (demo); Análises aparece em português noutros idiomas e com exemplos de futebol (Baixa) (demo); Seletor de período das reservas dos Locais aparece em português noutros idiomas (Baixa) (demo); Calendário mostra "Treino" em português nos treinos sem tipologia (Baixa) (demo); Plano & Pagamentos do clube aparece em grande parte em português noutros idiomas (Baixa) (demo); Convocatória de um jogo mostra a posição dos jogadores em português noutros idiomas (Baixa) (demo); Página Perfil do jogador mostra a posição e a secção RGPD em português noutros idiomas (Baixa) (demo); Histórico da ficha completa do atleta mostra códigos técnicos em vez de texto legível (Baixa) (demo); Importar exercícios no Plano de Treino acrescenta "(cópia)" em português em qualquer idioma (Baixa) (demo); Criar Jogo mostra "Sem slots recorrentes para Ter" (Baixa) (demo)

**Critérios de aceitação:**
- Todos os textos, estados e mensagens aparecem no idioma escolhido
- Os papéis e estados aparecem com nomes legíveis (ex.: "Treinador Principal", e não "treinador_principal")
- Os botões têm o texto certo (ex.: "Cancelar", e não "Todos")

---

## E8F4 – Ambiente de testes separado (incluindo Stripe em modo de teste)

> Esta feature só tem uma user story técnica: **E8TU3** (ver `tech-user-stories.md`).

---

## E8F5 – Atualização das listas sem precisar de refresh

### E8F5U1 – Como utilizador, quero que as listas e os indicadores se atualizem depois de uma alteração e ao mudar de clube, para que não precise de recarregar a página nem veja dados de outro clube.

**Origem:** Auditoria – Listas não atualizam após alterações, só depois de atualizar a página (Baixa); Após mudar de clube, a página de Épocas mostra dados do clube anterior até atualizar (Média); Mudança de plano só aparece depois de atualizar a página (Baixa)

**Critérios de aceitação:**
- Depois de criar, editar ou aprovar algo, a lista mostra a alteração sem recarregar a página
- Os indicadores do Dashboard atualizam depois de mudar de papel
- Ao mudar de clube, todas as páginas mostram logo os dados do clube novo
- Depois de mudar o plano de um clube, o plano novo aparece logo, sem recarregar a página
