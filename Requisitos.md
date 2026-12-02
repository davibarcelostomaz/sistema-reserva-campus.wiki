# Requisitos

## Histórias do projeto

Todas as histórias foram escritas no formato *"Como [perfil], eu quero [ação] para [objetivo]"* e cadastradas no backlog do Jira.

| Código | História | Sprint | Entregue? |
|---|---|---|---|
| — | **Ajustes iniciais do projeto** (repositório, tecnologias, definição do sistema e backlog) | 1 | ✅ Sim |
| SCRUM-16 | Como usuário, quero me cadastrar e fazer login com um perfil (aluno, professor ou administrador), para acessar as funções permitidas ao meu perfil | 2 | ✅ Sim |
| SCRUM-13 | Como administrador, quero cadastrar e gerenciar os espaços do campus (nome, tipo, capacidade, recursos e localização), para que possam ser reservados | 2 | ✅ Sim |
| SCRUM-11 | Como aluno ou professor, quero solicitar a reserva de um espaço em uma data e horário, para garantir o uso do local | 3 | ✅ Sim |
| SCRUM-12 | Como usuário, quero acompanhar e cancelar minhas solicitações, para saber a situação de cada reserva e liberar horários que não vou usar | 3 | ✅ Sim |
| SCRUM-14 | Como administrador, quero aprovar ou recusar reservas pendentes, para controlar o uso dos espaços | 3 | ✅ Sim |
| SCRUM-10 | Como usuário, quero consultar a disponibilidade de um espaço em um calendário semanal, para escolher um horário livre | 4 | ✅ Sim |
| SCRUM-15 | Como administrador, quero bloquear horários indisponíveis (manutenção, eventos, provas), para que ninguém os reserve | 4 | ✅ Sim |
| SCRUM-17 | Como usuário, quero receber notificações sobre minhas reservas, para saber quando forem aprovadas, recusadas ou canceladas | 4 | ✅ Sim |

**Resultado:** 8 histórias do sistema planejadas e **8 entregues**, além da história de ajustes iniciais do sprint 1.

### Regras de negócio definidas durante o projeto

- **RN01:** reservas de **professores** são aprovadas automaticamente; reservas de **alunos** ficam pendentes até a análise do administrador.
- **RN02:** um espaço não pode ter duas reservas pendentes ou aprovadas com horários sobrepostos.
- **RN03:** não é possível reservar datas passadas nem horários de hoje que já começaram.
- **RN04:** horários bloqueados pela administração não podem ser reservados, e reservas pendentes nesses horários não podem ser aprovadas.
- **RN05:** reservas canceladas ou recusadas não são apagadas: permanecem no histórico e liberam o horário.
- **RN06:** o cadastro público só permite os perfis aluno e professor. Administradores são criados pelo painel administrativo.

## Requisitos não funcionais

| Código | Categoria | Requisito |
|---|---|---|
| RNF01 | Plataforma | Aplicação web, acessada pelo navegador, sem instalação para o usuário final |
| RNF02 | Tecnologia | Backend em Python com o framework Django 6.1, orientado a objetos; frontend em HTML, CSS e JavaScript |
| RNF03 | Compatibilidade | Executa com Python entre 3.12 e 3.14 |
| RNF04 | Armazenamento | Banco de dados SQLite, padrão do Django, sem necessidade de servidor de banco |
| RNF05 | Segurança | Senhas armazenadas com hash; proteção CSRF nos formulários; páginas restritas por login e por perfil |
| RNF06 | Usabilidade | Interface em português, com mensagens claras de sucesso e erro e o mesmo padrão visual em todas as telas |
| RNF07 | Manutenibilidade | Código organizado em apps independentes (usuários, espaços e reservas) e coberto por testes automatizados |
| RNF08 | Confiabilidade | Validações de conflito e de horário feitas no servidor, e não apenas na interface |