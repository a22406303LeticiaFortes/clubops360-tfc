# User Stories Técnicas

User stories que não são vistas diretamente pelos utilizadores, mas que são necessárias para a plataforma ser segura, fiável e testável.

**18 user stories técnicas**

| Código | Feature | Resumo |
|---|---|---|
| E1TU1 | E1F1 – Configuração inicial do clube | Dados de cada clube isolados (multi-tenant) |
| E1TU2 | E1F4 – Papéis dos utilizadores | Modelo de papéis e permissões centralizado |
| E2TU1 | E2F4 – Documentos do atleta (exame médico, seguro, licença da federação) com validades | Armazenamento seguro dos documentos dos atletas |
| E2TU2 | E2F4 – Documentos do atleta (exame médico, seguro, licença da federação) com validades | Verificação diária das validades dos documentos |
| E3TU1 | E3F3 – Calendário e regras de geração de treinos | Serviço de geração de treinos a partir das regras |
| E3TU2 | E3F4 – Locais, espaços e reservas | Conflitos de horário validados na base de dados |
| E4TU1 | E4F3 – Resultados e estatísticas de jogo | Modelo de dados para jogos, convocatórias e estatísticas |
| E4TU2 | E4F1 – Competições e calendário de jogos | Ocupação dos locais verificada ao criar um jogo |
| E5TU1 | E5F3 – Pagamentos ao clube (MB Way, Multibanco, cartão) | Integração com um fornecedor de pagamentos |
| E5TU2 | E5F3 – Pagamentos ao clube (MB Way, Multibanco, cartão) | Recibos em PDF gerados automaticamente |
| E6TU1 | E6F1 – Notificações na plataforma e por email | Envio de emails com fila e tentativas automáticas |
| E6TU2 | E6F2 – Avisos e mensagens para equipas ou para todo o clube | Notificações em tempo real |
| E7TU1 | E7F10 – Site público, demo e manual | Páginas internas do manual não públicas |
| E7TU2 | E7F4 – Ligação à Stripe | Webhooks da Stripe processados de forma segura |
| E7TU3 | E7F10 – Site público, demo e manual | "Últimas alterações" públicas do manual sem ferramentas internas |
| E8TU1 | E8F1 – Validação de dados em todos os formulários e na base de dados | Validação na interface e na base de dados |
| E8TU2 | E8F2 – Registo de erros e mensagens claras ao utilizador | Registo de erros e mensagens claras |
| E8TU3 | E8F4 – Ambiente de testes separado (incluindo Stripe em modo de teste) | Ambiente de testes com a Stripe em modo de teste |

---

### E1TU1 – Como plataforma, preciso que os dados de cada clube fiquem isolados dos outros clubes (multi-tenant), para que nenhum clube veja dados de outro.

**Feature:** E1F1 – Configuração inicial do clube

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- Todas as consultas à base de dados filtram pelo clube ativo
- Um utilizador não consegue abrir dados de outro clube mesmo pelo link direto

---

### E1TU2 – Como plataforma, preciso de um modelo de papéis e permissões centralizado, para que as regras de acesso sejam iguais em todo o sistema.

**Feature:** E1F4 – Papéis dos utilizadores

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- As permissões de cada papel estão definidas num só sítio
- A interface e a base de dados usam as mesmas regras de acesso

---

### E2TU1 – Como plataforma, preciso de guardar os documentos dos atletas num armazenamento seguro, para que só quem tem permissão os possa abrir.

**Feature:** E2F4 – Documentos do atleta (exame médico, seguro, licença da federação) com validades

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- Os ficheiros não ficam acessíveis por link público
- Só o dirigente e o encarregado do atleta conseguem descarregá-los

---

### E2TU2 – Como plataforma, preciso de uma tarefa automática diária que verifique as validades dos documentos, para que os avisos sejam enviados a tempo.

**Feature:** E2F4 – Documentos do atleta (exame médico, seguro, licença da federação) com validades

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- A tarefa corre uma vez por dia
- Os documentos que expiram nos próximos 30 dias geram um aviso

---

### E3TU1 – Como plataforma, preciso de um serviço que gere os treinos a partir das regras de calendário, para que a geração seja rápida e sem duplicados.

**Feature:** E3F3 – Calendário e regras de geração de treinos

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- Gerar a mesma regra duas vezes não cria treinos repetidos
- Uma regra inválida é ignorada sem bloquear as outras

---

### E3TU2 – Como plataforma, preciso de validar conflitos de horário nas reservas ao nível da base de dados, para que duas reservas nunca se sobreponham.

**Feature:** E3F4 – Locais, espaços e reservas

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- A base de dados rejeita reservas sobrepostas no mesmo espaço
- O utilizador recebe uma mensagem clara quando há conflito

---

### E4TU1 – Como plataforma, preciso de um modelo de dados para jogos, convocatórias e estatísticas, para que os resultados fiquem ligados aos jogadores.

**Feature:** E4F3 – Resultados e estatísticas de jogo

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- Cada estatística fica associada a um jogo e a um jogador
- Apagar um jogo não deixa estatísticas soltas

---

### E4TU2 – Como plataforma, preciso de verificar a ocupação dos locais ao criar um jogo, reutilizando a lógica das reservas, para que jogos e treinos não colidam.

**Feature:** E4F1 – Competições e calendário de jogos

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- Criar um jogo num espaço ocupado devolve um aviso
- A verificação usa a mesma regra das reservas de treinos

---

### E5TU1 – Como plataforma, preciso de integrar um fornecedor de pagamentos (MB Way, Multibanco, cartão), para que os sócios possam pagar online.

**Feature:** E5F3 – Pagamentos ao clube (MB Way, Multibanco, cartão)

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- Os pagamentos são confirmados por webhook do fornecedor
- Um pagamento falhado não marca a quota como paga

---

### E5TU2 – Como plataforma, preciso de gerar recibos em PDF automaticamente, para que cada pagamento tenha comprovativo.

**Feature:** E5F3 – Pagamentos ao clube (MB Way, Multibanco, cartão)

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- O recibo é gerado logo após a confirmação do pagamento
- O recibo inclui os dados do clube, do sócio e o valor pago

---

### E6TU1 – Como plataforma, preciso de um serviço de envio de emails com fila e tentativas automáticas, para que nenhuma notificação se perca.

**Feature:** E6F1 – Notificações na plataforma e por email

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- Os emails falhados são tentados de novo
- Cada envio fica registado com o seu estado

---

### E6TU2 – Como plataforma, preciso de notificações em tempo real na plataforma, para que os utilizadores vejam os avisos sem recarregar a página.

**Feature:** E6F2 – Avisos e mensagens para equipas ou para todo o clube

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- Um aviso novo aparece sem refresh
- O contador de notificações por ler atualiza-se sozinho

---

### E7TU1 – Como plataforma, preciso que as páginas internas do manual não sejam públicas, para que ferramentas internas não fiquem expostas.

**Feature:** E7F10 – Site público, demo e manual

**Origem:** Auditoria – Páginas internas do manual visíveis ao público (Média)

**Critérios de aceitação:**
- As páginas "Validação" e "Imagens pendentes" só abrem para administradores
- Um visitante sem sessão que abra estes links não vê o conteúdo

---

### E7TU2 – Como plataforma, preciso de processar os webhooks da Stripe de forma segura, para que o estado das subscrições esteja sempre sincronizado.

**Feature:** E7F4 – Ligação à Stripe

**Origem:** Decisão do grupo (planeamento técnico da feature)

**Critérios de aceitação:**
- A assinatura de cada webhook é validada
- Receber o mesmo evento duas vezes não o processa duas vezes

---

### E7TU3 – Como plataforma, preciso que as "Últimas alterações" públicas do manual não anunciem ferramentas internas, para que não fique exposto o que só a equipa usa.

**Feature:** E7F10 – Site público, demo e manual

**Origem:** Auditoria – Novidades do manual anunciam uma ferramenta interna ao público (Baixa)

**Critérios de aceitação:**
- As "Últimas alterações" públicas não mostram entradas sobre ferramentas internas (Validação, Imagens pendentes)
- As entradas internas só aparecem a Super Admin e Admin de Plataforma

---

### E8TU1 – Como plataforma, preciso que todos os formulários validem os dados na interface e na base de dados, para que nunca sejam guardados dados inválidos.

**Feature:** E8F1 – Validação de dados em todos os formulários e na base de dados

**Origem:** Auditoria – falhas de validação em vários formulários (Wizard, Local, Espaço, Escalão, Ficha do jogador, Consentimento, duração negativa, disponibilidades, regras de calendário, faturas, pagamentos, cupões); Calendário → Criar → Evento grava um evento com o fim antes do início (Média) (demo); É possível registar o resultado de um jogo que ainda não aconteceu (Baixa) (demo)

**Critérios de aceitação:**
- Cada formulário valida os dados antes de enviar
- A base de dados recusa dados inválidos, mesmo que a interface falhe
- O utilizador vê qual é o campo errado e porquê

---

### E8TU2 – Como plataforma, preciso que os erros do servidor fiquem registados e sejam mostrados ao utilizador com mensagens claras, para que as falhas sejam detetadas rapidamente.

**Feature:** E8F2 – Registo de erros e mensagens claras ao utilizador

**Origem:** Auditoria – Login na conta demo falha (Alta); Erro técnico mostrado ao utilizador (Baixa); Página de Equipas não carrega (Alta); Erro na edição de um clube diz "Não foi possível criar o clube" (Baixa); Calendário não mostra nenhum treino, jogo ou evento (Alta) (demo); Abrir sessão → Resumo mostra uma mensagem técnica em inglês quando o fim é antes do início (Baixa) (demo)

**Critérios de aceitação:**
- Nenhum erro técnico (códigos, mensagens da base de dados) aparece ao utilizador
- As mensagens de erro dizem o que aconteceu e o que fazer
- Os erros ficam registados para a equipa os analisar

---

### E8TU3 – Como equipa de desenvolvimento, precisamos de um ambiente de testes separado, com a Stripe em modo de teste, para que os testes não afetem clubes nem pagamentos reais.

**Feature:** E8F4 – Ambiente de testes separado (incluindo Stripe em modo de teste)

**Origem:** Auditoria – Stripe em modo real (live) e sandbox nunca sincronizado (nota da área de administração); dados de teste não apagáveis (faturas e pagamentos)

**Critérios de aceitação:**
- Existe um ambiente de testes separado do ambiente real
- No ambiente de testes, a Stripe está em modo de teste
- Os dados criados nos testes não aparecem no ambiente real
