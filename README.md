# demo-django: Parte 6

**Disciplina:** BCC481 - Programação Web

**Aluna:** Brenda Gabrielle Alves Nascimento

**Matrícula:** 24.1.4011

Site em Django 5.1, estilizado com Tailwind CSS (CDN), banco SQLite e executado com Docker Compose.

## Página inicial

![Página inicial](docs/inicial-parte6.png)

## Editar mensagem

![Editar mensagem](docs/editar-parte6.png)

## Confirmação de remoção

![Confirmação de remoção](docs/remover-parte6.png)

## O que mudou nesta parte

- Lógica das tags extraída para a função `_aplicar_tags`, reaproveitada na criação e na edição (DRY)
- View `editar_mensagem`: reaproveita o `MensagemForm` com `instance` para abrir o formulário preenchido e salvar com `UPDATE`
- View `remover_mensagem`: mostra uma página de confirmação no GET e só apaga no POST, protegido por `{% csrf_token %}`
- Rotas com parâmetro `<int:id>`: `/mensagens/<id>/editar/` e `/mensagens/<id>/remover/`
- `get_object_or_404` para responder 404 quando a mensagem não existe
- Links **editar** e **remover** em cada mensagem da página inicial
- Com isso, o ciclo CRUD (Create, Read, Update e Delete) fica completo pela página pública

## Tecnologias

- Django 5.1
- Tailwind CSS via CDN
- SQLite
- Docker e Docker Compose

## Como rodar

~~~bash
docker compose up --build
~~~

Acesse http://localhost:8000, o formulário em http://localhost:8000/nova/ (editar e remover ficam nos links de cada mensagem), a página sobre em http://localhost:8000/sobre/ e o painel administrativo em http://localhost:8000/admin/.

Para criar o usuário admin, com o servidor rodando, em outro terminal:

~~~bash
docker compose exec web python manage.py createsuperuser
~~~

## Estrutura

- `core/`: configurações e rotas principais do projeto
- `home/`: app com os models `Categoria`, `Tag` e `Mensagem`, o formulário `MensagemForm`, as views `index`, `sobre`, `nova_mensagem`, `editar_mensagem` e `remover_mensagem` e as rotas
- `templates/home/index.html`: página inicial com Tailwind
- `templates/home/sobre.html`: página sobre
- `templates/home/nova.html`: formulário de nova mensagem
- `templates/home/editar.html`: formulário de edição
- `templates/home/remover.html`: confirmação de remoção
- `docs/`: imagens do README

## Partes do trabalho

Cada parte está em uma branch separada:

- `bcc481-django-parte1`: estrutura do projeto, modelo `Mensagem`, admin, view, rotas e template
- `bcc481-django-parte2`: campo `autor`, página `/sobre/`, link no menu e novo visual
- `bcc481-django-parte3`: model `Categoria` e relacionamento um-para-muitos com `Mensagem`
- `bcc481-django-parte4`: model `Tag`, relacionamento muitos-para-muitos com `Mensagem` e inserção de dados pelo shell
- `bcc481-django-parte5`: formulário HTML com `ModelForm`, criação de mensagens com tags pela página e CSRF
- `bcc481-django-parte6`: edição e remoção de mensagens com rotas `<int:id>`, completando o CRUD
