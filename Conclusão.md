# Conclusão

## Sobre o sistema

O **Reserva Campus** cumpriu o objetivo definido no início do projeto: organizar a reserva de salas, laboratórios e auditórios do campus num único lugar, substituindo planilhas, e-mails e pedidos presenciais. Ao final dos 4 sprints, as **8 histórias do backlog foram entregues** e o sistema funciona de ponta a ponta:

- **Alunos e professores** consultam os espaços, veem a disponibilidade num calendário semanal, solicitam reservas, acompanham a situação de cada uma e cancelam quando não precisam mais do horário.
- **Professores** têm as reservas aprovadas automaticamente, enquanto as de **alunos** passam pela análise do administrador.
- **O administrador** cadastra e gerencia os espaços, aprova ou recusa as solicitações e bloqueia horários indisponíveis, como manutenções e eventos.
- **Notificações** avisam o usuário sempre que a situação de uma reserva muda.

O sistema também protege os dados por conta própria: impede reservas em datas ou horários que já passaram, em horários que conflitam com outra reserva e em horários bloqueados, e cada perfil só acessa as telas que lhe cabem. Essas regras são verificadas por **37 testes automatizados**.

Na parte técnica, o backend foi construído **orientado a objetos** em Python com Django, seguindo o padrão MVC (MVT no Django) e dividido em três módulos independentes: usuários, espaços e reservas. Essa divisão permitiu que os cinco integrantes desenvolvessem partes diferentes ao mesmo tempo e facilita a manutenção e a evolução do sistema.

### Possíveis melhorias futuras

- Avisar o administrador quando um aluno faz uma nova solicitação de reserva.
- Enviar as notificações também por e-mail.
- Permitir reservas recorrentes, como toda segunda-feira durante o semestre.
- Usar um banco de dados compartilhado (PostgreSQL) e publicar o sistema num servidor, para uso real no campus.

## Dificuldades encontradas

- **Banco de dados:** o plano inicial era usar PostgreSQL, mas a equipe não tinha um servidor disponível. Mudamos para SQLite, e cada integrante passou a ter o seu banco local, o que exigiu combinar que o arquivo do banco não iria para o GitHub e que todos rodariam `migrate` depois de cada atualização.
- **Ambiente de execução:** o Python 3.15 não é compatível com o Django 6.1, e alguns integrantes precisaram instalar o Python 3.13.
- **Modelo de usuário personalizado:** no Django, ele precisa existir antes da primeira migração, o que exigiu coordenar a ordem das tarefas entre quem configurou o projeto e quem criou o modelo.
- **Testes com vários perfis:** testar aluno, professor e administrador em abas do mesmo navegador misturava os logins. Passamos a usar um navegador diferente para cada perfil.
