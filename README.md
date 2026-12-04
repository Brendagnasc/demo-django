# demo-django: Parte 5

**Disciplina:** BCC481 - Programação Web

**Aluna:** Brenda Gabrielle Alves Nascimento

**Matrícula:** 24.1.4011

Site em Django 5.1, estilizado com Tailwind CSS (CDN), banco SQLite e executado com Docker Compose.

## Página inicial

![Página inicial](docs/inicial-parte5.png)

## Formulário de nova mensagem

![Formulário de nova mensagem](docs/formulario-parte5.png)

## Validação do formulário

![Validação do formulário](docs/formulario-erro.png)

## O que mudou nesta parte

- Formulário `MensagemForm` (`ModelForm`) em `home/forms.py`, com campo extra de tags em texto livre separado por vírgula
- View `nova_mensagem`: mostra o formulário no GET e valida e salva no POST
- Tags digitadas convertidas com `slugify` e criadas ou reaproveitadas com `get_or_create`
- Proteção com `{% csrf_token %}` e padrão Post/Redirect/Get após salvar
- Aviso de sucesso com o framework de *messages* do Django
- Nova rota `/nova/` e botão **+ Nova mensagem** na página inicial
- Com isso, o **C** (Create) do CRUD passa a funcionar pela página pública

## Tecnologias

- Django 5.1
- Tailwind CSS via CDN
- SQLite
- Docker e Docker Compose

## Como rodar

~~~bash
docker compose up --build
~~~

Acesse http://localhost:8000, o formulário em http://localhost:8000/nova/, a página sobre em http://localhost:8000/sobre/ e o painel administrativo em http://localhost:8000/admin/.

Para criar o usuário admin, com o servidor rodando, em outro terminal:

~~~bash
docker compose exec web python manage.py createsuperuser
~~~

## Estrutura

- `core/`: configurações e rotas principais do projeto
- `home/`: app com os models `Categoria`, `Tag` e `Mensagem`, o formulário `MensagemForm`, as views `index`, `sobre` e `nova_mensagem` e as rotas
- `templates/home/index.html`: página inicial com Tailwind
- `templates/home/sobre.html`: página sobre
- `templates/home/nova.html`: formulário de nova mensagem
- `docs/`: imagens do README

## Partes do trabalho

Cada parte está em uma branch separada:

- `bcc481-django-parte1`: estrutura do projeto, modelo `Mensagem`, admin, view, rotas e template
- `bcc481-django-parte2`: campo `autor`, página `/sobre/`, link no menu e novo visual
- `bcc481-django-parte3`: model `Categoria` e relacionamento um-para-muitos com `Mensagem`
- `bcc481-django-parte4`: model `Tag`, relacionamento muitos-para-muitos com `Mensagem` e inserção de dados pelo shell
- `bcc481-django-parte5`: formulário HTML com `ModelForm`, criação de mensagens com tags pela página e CSRF
