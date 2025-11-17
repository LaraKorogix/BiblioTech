
BiblioTech - Catálogo de Livros

Um sistema completo de gerenciamento de catálogo de livros desenvolvido em Django, com API em Django REST Framework e interface dinâmica usando DataTables.js.
Inclui cadastro via admin, API somente leitura e uma página inicial moderna e funcional.

🚀 Funcionalidades

Dashboard com estatísticas em tempo real:

Total de livros

Autores únicos

Editoras cadastradas

Gêneros distintos

Tabela dinâmica (DataTables.js) com:

Busca instantânea

Paginação automática

Ordenação nas colunas

Carregamento via AJAX

Painel administrativo completo

API REST para consulta de livros

Interface moderna com design aprimorado

Dados cadastrados pelo admin

🛠️ Tecnologias Utilizadas

Backend: Django 5+, Django REST Framework

Banco de Dados: SQLite3

Frontend: HTML5, CSS3, jQuery, DataTables.js

Linguagem: Python 3.x

📋 Pré-requisitos

Python 3.10 ou superior

pip (gerenciador de pacotes Python)

Ambiente virtual (opcional, porém recomendado)

🔧 Instalação

Acesse a pasta do projeto:

cd bibliotech


Crie seu ambiente virtual (opcional, mas recomendado):

python -m venv minha_venv
minha_venv\Scripts\activate  # Windows


Instale as dependências:

pip install django djangorestframework


Execute as migrações:

python manage.py makemigrations
python manage.py migrate


Crie um superusuário (ou use o padrão já configurado):

python manage.py createsuperuser


Execute o servidor:

python manage.py runserver


Acesse o sistema:

Página principal: http://127.0.0.1:8000/

Painel admin: http://127.0.0.1:8000/admin/

🔐 Acesso ao Admin

Você pode usar o superusuário padrão:

Usuário: admin

Senha: 1

🔌 API REST

Endpoint principal:

/api/livros/


A API retorna:

Título

Autor (nome)

Editora (nome)

Gênero

ISBN

Data de publicação

Exemplo:

{
  "titulo": "Dom Casmurro",
  "autor": { "nome": "Machado de Assis" },
  "editora": { "nome": "Editora Exemplo" },
  "genero": "Romance",
  "isbn": "1234567890123",
  "data_publicacao": "1899-01-01"
}

📁 Estrutura do Projeto
bibliotech/
├── bibliotech/          # Configurações do projeto
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── catalog/             # Aplicação principal
│   ├── models.py        # Modelos de Autor, Editora, Livro
│   ├── views.py         # Home com DataTables
│   ├── admin.py         # Registro do admin
│   ├── templates/
│   │   └── home.html    # Tela inicial
│   └── urls.py
│
├── api/                 # API REST
│   ├── serializers.py   # Serializers dos modelos
│   ├── views.py         # ViewSet da API
│   └── urls.py
│
└── manage.py            # Utilitário Django

🎯 Como Usar
1. Página Inicial (Dashboard + Tabela)

Visualize estatísticas automaticamente carregadas

Consulte todos os livros pela tabela dinâmica

Use o campo de pesquisa para filtrar dados

Ordene por título, autor, editora, gênero ou ISBN

2. Painel Administrativo

Acesse: /admin/

Gerencie:

Autores

Editoras

Livros

3. API

Consulte os dados em: /api/livros/

Resposta em JSON pronta para integração

🚨 Solução de Problemas
✔ Tabela não carrega:

Certifique-se de que o servidor está rodando

Verifique se o endpoint /api/livros/ funciona

✔ Erro de migração:
python manage.py makemigrations
python manage.py migrate

✔ Não consegue entrar no admin:

Use:

Usuário: admin

Senha: 1

👨‍💻 Desenvolvimento

Para modificar o projeto:

Alterar templates: catalog/templates/

Alterar lógica da API: api/views.py

Alterar modelos: catalog/models.py

Criar novas rotas: editar bibliotech/urls.py

Desenvolvido com ❤️ usando Django – Projeto acadêmico BiblioTech
