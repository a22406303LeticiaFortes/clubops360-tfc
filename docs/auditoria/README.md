# Auditoria da plataforma ClubOps360

Antes de propor melhorias, a plataforma foi testada à mão para perceber o que funciona, o que falha e o que falta. Cada falha encontrada foi registada no Notion ("Auditoria – Falhas") com:

- **Falha** – título curto e geral
- **Perfil** – quem é afetado (Visitante, Atleta, Encarregado, Dirigente, Admin, Geral)
- **Tipo** – Bug, Usabilidade ou Segurança (as melhorias propostas têm o tipo Melhoria)
- **Gravidade** – Alta, Média ou Baixa
- **Onde** – ecrã ou caminho na plataforma
- **Evidência** – capturas de ecrã
- **Estado** – Por analisar, Em curso, Resolvido

Nesta pasta está o resumo de cada sessão. A descrição completa de cada falha (passos para reproduzir, o que acontece e o que devia acontecer) está no Notion.

## Sessões de testes

| Data | Ficheiro | Âmbito | Falhas | Alta | Média | Baixa |
|---|---|---|---|---|---|---|
| 08/10/2026 | [`2026-10-08-dirigente.md`](2026-10-08-dirigente.md) | Site público e plataforma com o perfil Dirigente | 34 | 8 | 12 | 14 |
| 13/10/2026 | [`2026-10-13-dirigente.md`](2026-10-13-dirigente.md) | Reprodução da sessão de 08/10 e falhas novas (Dirigente) | 15 | 0 | 5 | 10 |
| 23/10/2026 | [`2026-10-23-admin.md`](2026-10-23-admin.md) | Gestão de clubes, sessão, pedidos de adesão, utilizadores e permissões | 22 (+2 melhorias) | 2 | 8 | 12 |
| 05/11/2026 | [`2026-11-05-admin.md`](2026-11-05-admin.md) | Área de administração completa (clubes, IA, planos, faturação, Stripe, auditoria, tickets) | 43 | 7 | 17 | 19 |
| 06/11/2026 | [`2026-11-06-jogador.md`](2026-11-06-jogador.md) | Permissões do perfil Jogador | 2 (+1 melhoria) | 0 | 2 | 0 |
| 19/11/2026 | [`2026-11-19-dirigente.md`](2026-11-19-dirigente.md) | Re-teste das falhas de 13/10 antes do registo no Notion (Dirigente) | 1 | 0 | 0 | 1 |
| **Total** | | | **117** | **17** | **44** | **56** |

Uma falha aparece em duas sessões (subscrição cancelada que continua a indicar renovação: 13/10 n.º 3 e 05/11 n.º 16). Sem a repetição:

| | Total | Alta | Média | Baixa |
|---|---|---|---|---|
| **Falhas únicas** | **116** | **17** | **43** | **56** |
| Melhorias propostas | 3 | – | – | – |

### Por tipo (falhas únicas)

| Bug | Usabilidade | Segurança |
|---|---|---|
| 64 | 43 | 9 |

## Falhas registadas depois das sessões de testes

A partir de 22/11, a lista de falhas continuou a crescer fora das sessões de testes:

| Origem | Falhas |
|---|---|
| Sessões de testes (tabela acima) | 116 |
| Revisão das fichas no Notion (22/11) | 3 |
| Detetadas pelo Lovable durante as correções (27–29/11) | 40 |
| Registadas nos testes às correções (27/11) | 2 |
| **Total** | **161** |

## Estado das correções (29/11/2026)

As correções são feitas no Lovable, uma falha de cada vez. O detalhe de cada semana está em [`docs/correcoes/`](../correcoes/).

| Estado | Total | Alta | Média | Baixa |
|---|---|---|---|---|
| Resolvido | **52** | 17 | 31 | 4 |
| Em curso | 1 | 0 | 1 | 0 |
| Por analisar | 108 | 2 | 30 | 76 |
| **Total** | **161** | **19** | **62** | **80** |

## Padrões encontrados
- **Falta de validação de dados** – formulários aceitam emails, datas, valores e quantidades impossíveis (incluindo faturas e pagamentos)
- **Mensagens enganadoras** – mensagens de sucesso quando nada foi guardado e erros técnicos em inglês mostrados ao utilizador
- **Permissões incoerentes** – o servidor bloqueia, mas a interface mostra páginas e botões a quem não os pode usar; algumas regras de segurança podem ser contornadas
- **Funcionalidades separadas que deviam estar ligadas** – Plano de Treino e Treino, plataforma e Stripe, faturas e pagamentos
- **Dados que só atualizam depois de recarregar a página**
- **Ferramentas internas visíveis ao cliente**

## Áreas não testadas
- **Jogos, convocatórias, resultados e scouting** – por testar (features E4F2 a E4F4 por levantar)
- **Templates de Landing, Agente IA de Teste, Pedidos RGPD, Verificação DNS, Conteúdos e Identidade & Email** – por decisão do grupo, por exigirem perfil técnico ou autorização

## Ligação aos requisitos
Cada falha deu origem a pelo menos uma user story. A ligação entre falhas e user stories está na [matriz de rastreio](../requisitos/matriz-rastreio.md).
