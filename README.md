# API de Automação Comercial — Django REST + JWT

> API REST para um sistema de automação comercial (estilo PDV), feita em **Django** e **Django REST Framework** como resposta a um desafio técnico. Tem cadastros de usuários, empresas, marcas, coleções, produtos e formas de pagamento, além de pedidos de venda, tudo protegido por autenticação **JWT**.

O enunciado completo do desafio está em [`desafio.md`](desafio.md).

```mermaid
flowchart LR
    C[Cliente HTTP<br/>Postman / front] -->|POST email + senha| L["/auth/login/"]
    L -->|access + refresh| C
    C -->|Authorization: Bearer token| API["/api/v1/..."]
    API --> P{DjangoModelPermissions}
    P -->|permitido| V[Views genéricas DRF]
    V --> S[Serializers]
    S --> M[(SQLite<br/>db.sqlite3)]
    A["/admin/"] --> M
```

---

## Sobre o projeto

O projeto tem um app Django, `store`, que concentra modelos, serializers, views e rotas. Todas as rotas em `/api/v1/` exigem autenticação: sem token, a resposta é `401`. Além de estar autenticado, o usuário precisa ter a permissão do Django para o modelo (`DjangoModelPermissions`). Um superusuário tem todas.

Todos os modelos herdam de um `BaseModel` com `created_at`, `updated_at`, `is_active`, `deleted_at` e `deleted_by`.

### 🔐 Autenticação
- Login por **e-mail e senha** em `POST /auth/login/`, que devolve os tokens `access` e `refresh` ([Simple JWT](https://django-rest-framework-simplejwt.readthedocs.io/)).
- `POST /auth/refresh/` gera um novo `access` a partir do `refresh`.
- Também aceita sessão do Django, pela tela de login navegável do DRF (`/api-auth/login/`) ou pelo admin.

### 👥 Usuários
Usuário customizado (`AUTH_USER_MODEL = 'store.User'`) que usa o e-mail como login. O campo `type` define o papel: `SALES` (vendedor), `CUSTOMER` (cliente) ou `MANAGER` (gerente). Clientes e vendedores são usuários com o tipo correspondente, e há rotas que listam só cada grupo.

### 🗂️ Cadastros
CRUD (listar, criar, consultar, alterar e excluir) de **empresas**, **marcas**, **coleções**, **formas de pagamento** e **produtos**. O produto tem nome, preço, descrição, uma marca e uma ou mais coleções.

### 🧾 Pedidos (vendas)
Um pedido registra empresa, vendedor, cliente, data da venda, forma de pagamento, status (`PENDING` ou `COMPLETED`, começa como `PENDING`) e total. Os itens ficam em `OrderProduct` (produto, quantidade e preço) e aparecem aninhados, só leitura, no retorno do pedido.

### 🛠️ Painel administrativo
Todos os modelos estão registrados no admin do Django (`/admin/`), com o pedido separado em blocos de venda, pagamento e controle.

### Endpoints

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/auth/login/` | Obtém os tokens JWT (`email`, `password`) |
| `POST` | `/auth/refresh/` | Renova o token de acesso |
| `GET`, `POST` | `/api/v1/users/` | Lista e cria usuários |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/v1/user/<id>/` | Consulta, altera e exclui um usuário |
| `GET` | `/api/v1/sales/` | Lista os usuários do tipo `SALES` |
| `GET` | `/api/v1/customers/` | Lista os usuários do tipo `CUSTOMER` |
| `GET`, `POST` | `/api/v1/companies/` | Lista e cria empresas |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/v1/company/<id>/` | Consulta, altera e exclui uma empresa |
| `GET`, `POST` | `/api/v1/brands/` | Lista e cria marcas |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/v1/brand/<id>/` | Consulta, altera e exclui uma marca |
| `GET`, `POST` | `/api/v1/collections/` | Lista e cria coleções |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/v1/collection/<id>/` | Consulta, altera e exclui uma coleção |
| `GET`, `POST` | `/api/v1/products/` | Lista e cria produtos |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/v1/product/<id>/` | Consulta, altera e exclui um produto |
| `GET`, `POST` | `/api/v1/payment-methods/` | Lista e cria formas de pagamento |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/v1/payment-method/<id>/` | Consulta, altera e exclui uma forma de pagamento |
| `GET`, `POST` | `/api/v1/orders/` | Lista e cria pedidos |
| `GET`, `POST` | `/api/v1/order/<id>/` | Rota de detalhe do pedido (por enquanto usa a mesma view de lista/criação) |

### Status do desafio

O projeto ainda está em desenvolvimento. Comparando com o [`desafio.md`](desafio.md):

- **Feito:** autenticação JWT, rotas protegidas, cadastros e criação/listagem de pedidos.
- **Pendente:** atualizar pedido com a lista de itens, remover item, finalizar pedido e bloquear alterações depois de finalizado; criação de itens pela API (as rotas de `OrderProduct` estão comentadas em `store/urls.py`); relatórios de top 10 produtos e de vendas por período; collection do Postman; testes automatizados.
- No modelo atual a marca do produto é obrigatória, e o cliente é um `User` com `type = CUSTOMER` (não há um cadastro de cliente separado).

---

## Tecnologias utilizadas

| Categoria | Tecnologia |
| --- | --- |
| Linguagem | [Python 3](https://www.python.org/) (3.10 ou mais recente, exigido pelo Django 5.2) |
| Framework | [Django 5.2.17](https://www.djangoproject.com/) |
| API REST | [Django REST Framework 3.18.1](https://www.django-rest-framework.org/) |
| Autenticação | [Simple JWT 5.5.1](https://django-rest-framework-simplejwt.readthedocs.io/) ([PyJWT 2.15.1](https://pyjwt.readthedocs.io/)) |
| Filtros | [django-filter 26.1](https://django-filter.readthedocs.io/) (instalado, ainda não usado nas views) |
| Banco de dados | [SQLite](https://www.sqlite.org/) (`db.sqlite3` versionado no repositório) |

---

## Estrutura

```
central_perk_store/        # Projeto Django
├── settings.py            # Apps, DRF + JWT, banco SQLite, idioma pt-br e fuso de São Paulo
└── urls.py                # Rotas de autenticação, admin e prefixo /api/v1/

store/                     # App principal
├── models.py              # BaseModel, User, Company, Brand, Collection, PaymentMethod, Product, Order, OrderProduct
├── serializers.py         # Serializers dos modelos (pedido com itens aninhados)
├── views.py               # Views genéricas do DRF (lista/criação e detalhe)
├── urls.py                # Rotas da API
├── admin.py               # Registro dos modelos no admin
├── permissions.py         # Permissão customizada (ainda não usada)
└── migrations/            # Migração inicial

db.sqlite3                 # Banco SQLite
desafio.md                 # Enunciado do desafio técnico
manage.py
requirements.txt
```

---

## Como rodar localmente

Pré-requisitos: **Python 3.10+** e **pip**.

```bash
# Clonar o repositório
git clone https://github.com/Guilhermee19/api-automacao-comercial.git
cd api-automacao-comercial

# Criar e ativar um ambiente virtual
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Instalar as dependências
pip install -r requirements.txt

# Aplicar as migrações (o banco já vem com a migração inicial)
python manage.py migrate

# Criar um usuário administrador para fazer login
python manage.py createsuperuser

# Subir o servidor
python manage.py runserver
```

A API fica em `http://localhost:8000/api/v1/` e o admin em `http://localhost:8000/admin/`.

O projeto não lê variáveis de ambiente: a configuração (incluindo `SECRET_KEY` e `DEBUG = True`) está fixa em `central_perk_store/settings.py`, no padrão de desenvolvimento do Django. Para publicar a API, mova esses valores para variáveis de ambiente.

### Testando a API

```bash
# 1. Obter o token
curl -X POST http://localhost:8000/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"email": "seu-email", "password": "sua-senha"}'

# 2. Usar o token de acesso nas demais rotas
curl http://localhost:8000/api/v1/products/ \
  -H "Authorization: Bearer <access>"
```

### Outros comandos

| Comando | Descrição |
| --- | --- |
| `python manage.py check` | Verifica a configuração do projeto |
| `python manage.py makemigrations` | Gera migrações após alterar os modelos |
| `python manage.py test` | Roda os testes (ainda não há testes escritos) |

---

## Autor

Desenvolvido por **[Guilherme](https://github.com/Guilhermee19)** como resposta a um desafio técnico.
