# Análise e Projeto do Software

## Projeto arquitetural

O sistema é uma **aplicação web monolítica** feita em Django, que segue o padrão **MVT (Model-View-Template)**, a variação do **MVC** usada pelo framework:

| MVC | Django (MVT) | No sistema |
|---|---|---|
| **Modelo** | Models | Classes `Usuario`, `Espaco`, `Reserva`, `BloqueioHorario` e `Notificacao`, com os dados e as regras de negócio |
| **Visão** | Templates | Páginas HTML (login, solicitar reserva, calendário etc.) |
| **Controlador** | Views + URLs | Funções que recebem a requisição, validam com os formulários e escolhem o template |

```mermaid
flowchart LR
    U[Usuário no navegador] -->|requisição HTTP| URL[URLs<br/>reserva_campus/urls.py]
    URL --> V[Views<br/>controladores]
    V --> F[Forms<br/>validação]
    V --> M[Models<br/>regras e dados]
    M --> ORM[ORM do Django]
    ORM --> DB[(SQLite<br/>db.sqlite3)]
    V --> T[Templates HTML]
    T -->|resposta HTML| U
```

O sistema é dividido em **três apps Django**, cada um com uma responsabilidade:

```mermaid
flowchart TB
    subgraph Projeto[reserva_campus - configurações e URLs principais]
        US[usuarios<br/>cadastro, login, perfis,<br/>página inicial]
        ES[espacos<br/>cadastro, listagem,<br/>edição e exclusão de espaços]
        RE[reservas<br/>solicitação, aprovação, cancelamento,<br/>calendário, bloqueios, notificações]
    end
    RE --> US
    RE --> ES
    ES --> US
```

O app `reservas` depende dos outros dois, porque toda reserva liga um usuário a um espaço. `espacos` usa o controle de acesso por perfil definido em `usuarios`.

## Projeto de componentes

### Diagrama de classes

```mermaid
classDiagram
    class AbstractUser {
        username
        first_name
        last_name
        email
        password
    }
    class Usuario {
        perfil: ALUNO | PROFESSOR | ADMINISTRADOR
        is_aluno()
        is_professor()
        is_administrador()
    }
    class Espaco {
        nome
        tipo
        capacidade
        recursos
        localizacao
    }
    class Reserva {
        data
        hora_inicio
        hora_fim
        status: PENDENTE | APROVADA | RECUSADA | CANCELADA
    }
    class BloqueioHorario {
        data
        hora_inicio
        hora_fim
        motivo
        criado_em
        reservas_afetadas()
    }
    class Notificacao {
        mensagem
        lida
        data
    }
    AbstractUser <|-- Usuario
    Usuario "1" --> "*" Reserva : solicita
    Espaco "1" --> "*" Reserva : é reservado em
    Espaco "1" --> "*" BloqueioHorario : possui
    Usuario "1" --> "*" BloqueioHorario : cria
    Usuario "1" --> "*" Notificacao : recebe
```

### Componentes de cada app

| App | Componente | Responsabilidade |
|---|---|---|
| `usuarios` | `models.Usuario` | Usuário com perfil, herdando o `AbstractUser` do Django |
| | `forms.CadastroUsuarioForm` | Cadastro público (só aluno ou professor), com e-mail único |
| | `views.perfis_permitidos` | Decorator reutilizado para restringir páginas por perfil |
| `espacos` | `models.Espaco` | Dados do espaço físico |
| | `views` | Cadastrar, listar, editar e excluir (as escritas só para administrador) |
| `reservas` | `models.Reserva` | Reserva e seus status |
| | `models.BloqueioHorario` | Horários indisponíveis, com consulta de sobreposição reutilizável |
| | `models.Notificacao` | Avisos ao usuário |
| | `forms.SolicitacaoReservaForm` | Valida data passada, horário passado, conflito e bloqueio |
| | `signals.py` | Aprova automaticamente as reservas novas de professores |
| | `views` | Solicitar, minhas reservas, pendentes, aprovar, recusar, cancelar, calendário, bloqueios e notificações |

### Diagrama de implantação

```mermaid
flowchart LR
    subgraph Cliente[Computador do usuário]
        B[Navegador web]
    end
    subgraph Servidor[Servidor da aplicação]
        D[Django 6.1<br/>Python 3.12 a 3.14]
        S[(SQLite)]
        D --- S
    end
    B -- HTTP --> D
```

## Propriedades de projeto

**Coesão e Responsabilidade Única.** Cada app cuida de um assunto (usuários, espaços, reservas), e as validações ficam nos formulários, separadas das views. A regra de aprovação automática de professores ficou num arquivo próprio (`reservas/signals.py`), separada do modelo:

```python
@receiver(pre_save, sender=Reserva)
def aprovar_reserva_de_professor(sender, instance, **kwargs):
    """SCRUM-32: reservas feitas por professores já entram confirmadas."""
    eh_nova = instance._state.adding
    if eh_nova and instance.status == Reserva.Status.PENDENTE and instance.usuario.is_professor():
        instance.status = Reserva.Status.APROVADA
```

**Reúso por herança.** O `Usuario` herda o `AbstractUser` do Django e só acrescenta o perfil. Login, senha com hash e sessões vêm prontos do framework.

**Reúso e baixo acoplamento.** O decorator `perfis_permitidos` é escrito uma vez em `usuarios` e reutilizado nas views de espaços e reservas:

```python
@perfis_permitidos('ADMINISTRADOR')
def cadastrar_espaco(request):
    ...
```

**Ocultamento de informação.** A consulta de horários sobrepostos fica encapsulada no método `no_intervalo` do `BloqueioHorarioQuerySet`. Quem usa não precisa saber como a sobreposição é calculada:

```python
bloqueio = BloqueioHorario.objects.no_intervalo(espaco, data, hora_inicio, hora_fim).first()
```