# Arquitetura

Modelo de dados e diagramas de arquitetura do ClubOps360.

## Diagramas

| Versão | Diagrama | Ficheiro | Origem |
|---|---|---|---|
| v1 | ERD conceptual | [erd-conceptual-v1.png](erd-conceptual-v1.png) | Aulas de Engenharia de Software |
| v1 | Diagrama de classes | [diagrama-classes-v1.png](diagrama-classes-v1.png) | Aulas de Engenharia de Software |
| v2 | ERD atualizado | _(a adicionar)_ | Capítulo de arquitetura do relatório intercalar |

## Versão 1 (Engenharia de Software)

Primeira versão do modelo de dados, feita nas aulas de Engenharia de Software, quando o backlog estava organizado em 3 épicos: Treinos, Encarregado e Administração. As cores dos diagramas seguem esses 3 épicos.

Entidades principais:
- **Clube e administração:** Clube, Dirigente, Modalidade, Escalão, Época, Plano de Subscrição, Sócio, Tipo de Sócio e Quota
- **Treinos:** Equipa, Treinador, Treino, Regra de Calendário, Plano de Treino, Exercício, Local, Espaço, Reserva e Presença
- **Jogos:** Jogo e Convocatória
- **Encarregado:** Encarregado, Consentimento Parental e Notificação
- **Partilhadas:** Equipa e Jogador

## Versão 2

ERD atualizado para o capítulo de arquitetura do relatório intercalar, a partir da estrutura atual da plataforma.
