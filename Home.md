# Reserva Campus

> Sistema web para reserva de salas, laboratórios e auditórios do campus.


## O que é o sistema

O **Reserva Campus** é uma aplicação web que organiza o uso dos espaços físicos da universidade. Em vez de planilhas, e-mails ou pedidos presenciais na secretaria, alunos e professores consultam a disponibilidade de cada espaço em um calendário e fazem a solicitação pelo sistema. O administrador cadastra os espaços, analisa as solicitações e bloqueia horários indisponíveis.

## O que ele faz

| Perfil | Funcionalidades |
|---|---|
| **Aluno** | Cadastro e login · consultar espaços e o calendário semanal de disponibilidade · solicitar reserva (fica pendente) · acompanhar e cancelar suas reservas · receber notificações |
| **Professor** | Tudo o que o aluno faz · suas reservas são **aprovadas automaticamente** |
| **Administrador** | Cadastrar, editar e excluir espaços · aprovar ou recusar reservas pendentes · bloquear horários (manutenção, eventos, provas) |

Regras importantes:
- Não é possível reservar datas ou horários que já passaram.
- Não é possível reservar um horário que conflite com outra reserva pendente ou aprovada do mesmo espaço.
- Não é possível reservar um horário bloqueado pela administração.
- Toda mudança de situação da reserva (aprovada, recusada ou cancelada) gera uma notificação para quem a solicitou.

## Motivação

No campus, a reserva de laboratórios e salas para estudos, reuniões de grupo, monitorias e eventos costuma depender de contato direto com a secretaria ou de planilhas compartilhadas. Isso gera conflitos de horário, pouca visibilidade sobre o que está livre e retrabalho para quem administra os espaços. Escolhemos esse tema porque é um problema que vivemos como alunos da UFU, com um domínio fácil de entender e que permitia dividir o desenvolvimento em histórias independentes, ideal para praticar o Scrum.

## Telas do sistema

**Login**

<img width="717" height="473" alt="Captura de tela 2026-12-02 155135" src="https://github.com/user-attachments/assets/870f30f7-796d-493d-954c-c70eba7b3cb8" />

**Página inicial com notificações**

<img width="730" height="682" alt="Captura de tela 2026-12-02 155600" src="https://github.com/user-attachments/assets/394c996e-407e-4c91-82ec-1f49fa6b673d" />

**Solicitação de reserva**

<img width="706" height="595" alt="Captura de tela 2026-12-02 155716" src="https://github.com/user-attachments/assets/caa8c38e-f49a-4c7a-92ac-f9da3e6a2e74" />

**Calendário semanal de disponibilidade**

<img width="1665" height="284" alt="Captura de tela 2026-12-02 155836" src="https://github.com/user-attachments/assets/03f710a8-b445-44f1-a2d1-ea6ecaa376ec" />

**Reservas pendentes (administrador)**

<img width="1050" height="480" alt="Captura de tela 2026-12-02 155929" src="https://github.com/user-attachments/assets/7d0aa6bb-8034-4bec-869a-23c4c13e3940" />

## Navegação da Wiki

- [Requisitos](Requisitos)
- [Gestão do Projeto](Gestão-do-Projeto)
- [Análise e Projeto do Software](Análise-e-Projeto-do-Software)
- [Conclusão](Conclusão)

## Equipe (Grupo 6)

Arthur Marques Franco · Davi Barcelos Tomaz · Guilherme de Sousa França · João Pedro Otoni Fornel · Otávio Luiz Nogueira Pacheco

Disciplina Processo de Desenvolvimento de Software, Sistemas de Informação, UFU, 2026/2.