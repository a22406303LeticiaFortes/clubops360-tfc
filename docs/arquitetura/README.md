# Arquitetura

Modelo de dados e diagramas de arquitetura do ClubOps360.

## Diagramas

| Versão | Diagrama | Ficheiro | Origem |
|---|---|---|---|
| v1 | ERD conceptual (notação de Chen) | [erd-conceptual-v1.png](erd-conceptual-v1.png) | Aulas de Engenharia de Software |
| v1 | Diagrama de classes | [diagrama-classes-v1.png](diagrama-classes-v1.png) | Aulas de Engenharia de Software |
| v2 | Diagrama de casos de uso | [casos-de-uso.png](casos-de-uso.png) | Relatório intercalar (Figura 1) |
| v2 | ERD – Estrutura do Clube e Plataforma | [erd-v2-estrutura-clube-plataforma.png](erd-v2-estrutura-clube-plataforma.png) | Relatório intercalar (Figura 2) |
| v2 | ERD – Atletas, Treinos e Jogos | [erd-v2-atletas-treinos-jogos.png](erd-v2-atletas-treinos-jogos.png) | Relatório intercalar (Figura 3) |
| v2 | ERD – Sócios, Finanças e Comunicação | [erd-v2-socios-financas-comunicacao.png](erd-v2-socios-financas-comunicacao.png) | Relatório intercalar (Figura 4) |
| v2 | Diagrama de classes (conceptual) | [diagrama-classes-v2.png](diagrama-classes-v2.png) | Relatório intercalar (secção 4.2.4) |

## Versão 1 (Engenharia de Software)

Primeira versão do modelo de dados, feita nas aulas de Engenharia de Software, quando o backlog estava organizado em 3 épicos: Treinos, Encarregado e Administração. As cores dos diagramas seguem esses 3 épicos.

Entidades principais:
- **Clube e administração:** Clube, Dirigente, Modalidade, Escalão, Época, Plano de Subscrição, Sócio, Tipo de Sócio e Quota
- **Treinos:** Equipa, Treinador, Treino, Regra de Calendário, Plano de Treino, Exercício, Local, Espaço, Reserva e Presença
- **Jogos:** Jogo e Convocatória
- **Encarregado:** Encarregado, Consentimento Parental e Notificação
- **Partilhadas:** Equipa e Jogador

## Versão 2

ERD atualizado para o capítulo de arquitetura do relatório intercalar, a partir da estrutura atual da plataforma, em notação Crow's Foot.
O modelo foi dividido em três partes para caber no relatório: estrutura do clube e plataforma (E1, E7), atletas, treinos e jogos (E2–E4) e sócios, finanças e comunicação (E5, E6).
O diagrama de classes v2 tem as mesmas entidades do ERD, com as cores dos épicos E1 a E7; as classes marcadas como «planeado» serão desenvolvidas no âmbito do TFC.
