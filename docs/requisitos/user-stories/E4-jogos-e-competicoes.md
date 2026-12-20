# E4 – Jogos e Competições – User Stories

Jogos, convocatórias, resultados e scouting.

**4 features · 5 user stories**

> A área de jogos ainda não foi testada por completo. As user stories de E4F1, E4F2 e E4F4 vêm de falhas detetadas durante as correções; a de E4F3 vem de uma falha registada na preparação da demo ao Belenenses; as restantes de E4F3 só vão ser levantadas depois dos testes.

> Falhas marcadas com "(demo)" foram registadas na preparação da demo ao Belenenses (14 a 20/12/2026).
---

## E4F1 – Competições e calendário de jogos

### E4F1U1 – Como treinador, quero escolher a equipa no formulário de criar jogo, para que perceba para que equipa estou a criar o jogo.

**Origem:** Auditoria – Criar Jogo pede equipa mas o formulário não tem esse campo (Baixa)

**Critérios de aceitação:**
- O formulário "Novo Jogo" tem um campo de equipa
- O erro "Selecione um clube e equipa" deixa de aparecer quando a equipa está escolhida no formulário

### E4F1U2 – Como treinador, quero ser avisado se o local já estiver ocupado quando crio um jogo, para que não marque dois jogos no mesmo espaço.

**Origem:** Auditoria – Aviso de disponibilidade do local em Novo Jogo usa a hora sem fuso horário (Baixa)

**Critérios de aceitação:**
- Ao escolher um local já ocupado à mesma hora, aparece um aviso de conflito
- O aviso usa a mesma hora do jogo, também na hora de verão
- Um horário livre mostra "Sem conflitos"

---

## E4F2 – Convocatórias

### E4F2U1 – Como treinador, quero ver todos os jogadores com o nome na convocatória, mesmo os que não têm conta, para que possa convocar o plantel completo.

**Origem:** Auditoria – Jogadores sem conta aparecem como "Sem nome" ou não aparecem na Convocatória, na Assiduidade e nos Membros da Equipa (Média)

**Critérios de aceitação:**
- A convocatória mostra todos os jogadores do plantel, com o nome, tenham ou não conta
- A Assiduidade e os Membros da Equipa também mostram os jogadores sem conta, com o nome

---

## E4F3 – Resultados e estatísticas de jogo

### E4F3U1 – Como treinador, quero que as estatísticas e a analítica de jogo sejam próprias da minha modalidade, para que não veja golos e marcadores no voleibol.

**Origem:** Auditoria – Analítica de Voleibol mostra golos e melhores marcadores (Baixa) (demo)

**Critérios de aceitação:**
- A analítica mostra os indicadores da modalidade da equipa

---

## E4F4 – Scouting de jogadores

### E4F4U1 – Como treinador, quero que a ficha de um alvo de scouting só aceite dados possíveis e mostre mensagens claras, para que a informação recolhida esteja correta.

**Origem:** Auditoria – Altura fora do limite no Scouting dá um erro técnico em vez de uma mensagem clara (Baixa); Scouting mostra "Pé preferencial" em qualquer modalidade, com opções em inglês e português (Baixa) (demo); Matriz de avaliação do Scouting mostra 0.0 nos critérios ainda não avaliados (Baixa) (demo)

**Critérios de aceitação:**
- A altura e o peso só aceitam valores realistas, em metros e quilos
- Um valor fora do limite mostra uma mensagem clara junto ao campo
- Não aparecem erros técnicos (ex.: "numeric field overflow")
