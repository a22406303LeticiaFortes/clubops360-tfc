# E4 – Jogos e Competições – User Stories

Jogos, convocatórias, resultados e scouting.

**4 features · 8 user stories**

> A área de jogos ainda não foi testada por completo. As primeiras user stories de E4F1, E4F2 e E4F4 vêm de falhas detetadas durante as correções; as restantes vêm de falhas registadas na preparação da demo ao Belenenses, incluindo o caso 2 (do jogo à classificação), percorrido a 20/12/2026.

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

### E4F1U3 – Como treinador, quero que os formulários de competições e jogos venham preenchidos com o que já escolhi e tenham botões e exemplos claros, para que crie competições e jogos sem repetir dados nem me enganar.

**Origem:** Auditoria – Nova Competição abre com Época, Modalidade e Equipa por escolher, apesar de estarem escolhidas no topo (Baixa) (demo); Nova Competição mostra um exemplo de futebol no Organizador ("AF Lisboa") (Baixa) (demo); Tipologia do jogo não vem preenchida pela competição (Baixa) (demo); Lista de jogos tem dois botões de editar iguais e sem explicação (Baixa) (demo)

**Critérios de aceitação:**
- Nova Competição vem com a época, a modalidade e a equipa escolhidas no topo
- Num jogo criado a partir de uma competição, a tipologia vem preenchida de acordo com o tipo da competição
- Os exemplos dos campos servem para qualquer modalidade
- Cada botão da lista de jogos tem um ícone diferente e uma explicação ao passar o rato

---

## E4F2 – Convocatórias

### E4F2U1 – Como treinador, quero ver todos os jogadores com o nome na convocatória, mesmo os que não têm conta, para que possa convocar o plantel completo.

**Origem:** Auditoria – Jogadores sem conta aparecem como "Sem nome" ou não aparecem na Convocatória, na Assiduidade e nos Membros da Equipa (Média)

**Critérios de aceitação:**
- A convocatória mostra todos os jogadores do plantel, com o nome, tenham ou não conta
- A Assiduidade e os Membros da Equipa também mostram os jogadores sem conta, com o nome

### E4F2U2 – Como treinador, quero selecionar todas as atletas de uma vez na convocatória, para que só tenha de tirar quem não vai.

**Origem:** Auditoria – Convocatória não tem opção para selecionar todas as atletas (Baixa, melhoria) (demo)

**Critérios de aceitação:**
- A convocatória tem as opções "Selecionar todas" e "Limpar seleção"
- O contador de convocadas atualiza-se ao usar estas opções

---

## E4F3 – Resultados e estatísticas de jogo

### E4F3U1 – Como treinador, quero que as estatísticas e a analítica de jogo sejam próprias da minha modalidade, para que não veja golos e marcadores no voleibol.

**Origem:** Auditoria – Analítica de Voleibol mostra golos e melhores marcadores (Baixa) (demo); Jogo de voleibol mostra o separador "Onze" e o texto "defina o onze" (Baixa) (demo)

**Critérios de aceitação:**
- A analítica mostra os indicadores da modalidade da equipa
- A página do jogo usa termos que servem para qualquer modalidade (ex.: "Equipa inicial" em vez de "Onze")

### E4F3U2 – Como treinador, quero registar o resultado em sets e ver a classificação com as regras da minha modalidade, para que a classificação do voleibol esteja certa.

**Origem:** Auditoria – Resultado e classificação não seguem as regras do voleibol (sem sets, com empates e pontos de futebol) (Média) (demo); Classificação mostra a equipa como "Seniores Femininos (nós)" em vez do nome do clube (Baixa) (demo); É possível registar o resultado de um jogo que ainda não aconteceu (Baixa) (demo)

**Critérios de aceitação:**
- No voleibol, o resultado é registado em sets, com os parciais de cada set, e não há empates
- A classificação do voleibol dá 3 pontos por 3–0 ou 3–1, 2 e 1 por 3–2, e mostra sets ganhos, sets perdidos e a diferença de sets
- A equipa do clube aparece na classificação com o nome do clube
- Só é possível registar o resultado depois da hora de início do jogo

---

## E4F4 – Scouting de jogadores

### E4F4U1 – Como treinador, quero que a ficha de um alvo de scouting só aceite dados possíveis e mostre mensagens claras, para que a informação recolhida esteja correta.

**Origem:** Auditoria – Altura fora do limite no Scouting dá um erro técnico em vez de uma mensagem clara (Baixa); Scouting mostra "Pé preferencial" em qualquer modalidade, com opções em inglês e português (Baixa) (demo); Matriz de avaliação do Scouting mostra 0.0 nos critérios ainda não avaliados (Baixa) (demo)

**Critérios de aceitação:**
- A altura e o peso só aceitam valores realistas, em metros e quilos
- Um valor fora do limite mostra uma mensagem clara junto ao campo
- Não aparecem erros técnicos (ex.: "numeric field overflow")
