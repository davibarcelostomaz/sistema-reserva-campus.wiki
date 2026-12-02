# Gestão do Projeto

## Metodologia

O sistema foi desenvolvido com **Scrum**, em **4 sprints de cerca de uma semana**. Ferramentas usadas:

- **Jira**: backlog do produto, sprints, scrum board e relatórios (burndown).
- **GitHub**: repositório único de código, com commits identificados pelo código da tarefa (ex.: `SCRUM-20: cria modelo Usuario com perfis`) e Pull Requests para integrar as funcionalidades.

Regras seguidas na gestão:
- Toda história foi quebrada em **subtarefas**.
- Cada subtarefa foi estimada em **story points na escala de Fibonacci** (1, 2, 3, 5, 8) e teve um responsável.
- O scrum board teve as colunas **Itens pendentes**, **Em andamento** e **Concluído**, e foi atualizado durante cada sprint.
- Ao fim de cada sprint fizemos o **review** e, em seguida, o **planning** do próximo, ambos registrados em vídeo.

## Papéis da equipe

| Integrante | Papel | Principais contribuições |
|---|---|---|
| Arthur Marques Franco | **Product Owner (PO)** | Priorização do backlog e definição das histórias de cada sprint |
| Arthur Marques Franco | Desenvolvedor | [PREENCHER, ex.: configuração do projeto Django, modelo Espaço, modelo Reserva] |
| Davi Barcelos Tomaz | Desenvolvedor | [PREENCHER, ex.: repositório no GitHub, integração dos Pull Requests] |
| Guilherme de Sousa França | Desenvolvedor | [PREENCHER, ex.: testes de autenticação e de espaços] |
| João Pedro Otoni Fornel | Desenvolvedor | [PREENCHER, ex.: restrição por perfil, listagem de espaços] |
| Otávio Luiz Nogueira Pacheco | Desenvolvedor | Modelo de usuário com perfis, tela de cadastro de espaço, aprovação automática de professores, cancelamento de reservas, testes do calendário e revisão geral do sistema |

## Números do projeto

| Item | Valor |
|---|---|
| Kick-off | 26/10/2026 |
| Total de sprints | 4 |
| Histórias planejadas no backlog inicial | 8 (+ 1 história de ajustes iniciais) |
| Histórias entregues | 8 (+ 1) |
| Story points por sprint | Sprint 2: 31 · Sprint 3: 30 · Sprint 4: 37 |
| Testes automatizados | 37 |
| Cerimônias registradas | 4 plannings e 4 reviews, cada um com um vídeo de até 3 minutos |

### Sprints

| Sprint | Período | Histórias | Objetivo |
|---|---|---|---|
| 1 | 28/10 a 02/11 | Ajustes iniciais do projeto | Repositório, escolha das tecnologias, definição do sistema e backlog inicial |
| 2 | 04/11 a 12/11 | SCRUM-16 e SCRUM-13 | Base do sistema: autenticação por perfil e cadastro de espaços |
| 3 | 14/11 a 22/11 | SCRUM-11, SCRUM-12 e SCRUM-14 | Fluxo principal: solicitar, acompanhar, cancelar, aprovar e recusar reservas |
| 4 | 24/11 a 29/11 | SCRUM-10, SCRUM-15 e SCRUM-17 | Calendário, bloqueio de horários, notificações e revisão geral do sistema |
