# Laravel Estudos

Estudos do Framework Laravel.

## Instalação do Composer

Antes de iniciar os estudos com Laravel, foi realizada a instalação do Composer, gerenciador de dependências utilizado pelo framework.

---

## Criação do Projeto Laravel

Foi criado um projeto Laravel e analisada sua estrutura de diretórios principais:

- `app/` → Código principal da aplicação.
- `routes/` → Definição das rotas.
- `resources/` → Views e arquivos de interface.
- `database/` → Banco de dados, migrations e seeders.
- `public/` → Arquivos públicos acessíveis pelo navegador.

---

## Migrations

Aprendizado sobre Migrations, ferramenta utilizada para criar e versionar a estrutura do banco de dados através de código.

### Criando uma Migration

```bash
php artisan make:migration task
```

### Estrutura da Tabela

```php
Schema::create('tasks', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->boolean('completed')->default(false);
    $table->timestamps();
});
```

### Campos Criados

| Campo | Tipo | Descrição |
|---------|---------|---------|
| id | bigint | Identificador único |
| title | string | Título da tarefa |
| completed | boolean | Status da tarefa |
| created_at | timestamp | Data de criação |
| updated_at | timestamp | Data de atualização |

### Conceitos Aprendidos

- Método `up()`
- Método `down()`
- Criação de tabelas
- Versionamento do banco de dados

---

## Models

Aprendizado sobre Models e Eloquent ORM.

O Model é responsável por representar uma tabela do banco de dados dentro da aplicação Laravel.

### Criando o Model

```bash
php artisan make:model Task
```

Arquivo criado:

```text
app/Models/Task.php
```

### Configuração do Fillable

```php
protected $fillable = [
    'title',
    'completed'
];
```

### Conceitos Aprendidos

- Eloquent ORM
- Mass Assignment
- Propriedade `$fillable`
- Relação entre Model e Tabela

---

## Controllers

Aprendizado sobre Controllers, responsáveis pela lógica da aplicação.

### Criando o Controller

```bash
php artisan make:controller TaskController
```

Arquivo criado:

```text
app/Http/Controllers/TaskController.php
```

### Métodos Implementados

#### index()

Responsável por listar todas as tarefas.

```php
$tasks = Task::all();
```

#### create()

Exibe o formulário de criação.

#### store()

Valida e salva uma nova tarefa.

```php
Task::create($request->all());
```

#### edit()

Exibe o formulário de edição.

#### update()

Atualiza uma tarefa existente.

#### destroy()

Remove uma tarefa.

### Conceitos Aprendidos

- CRUD
- Request
- Validation
- Redirect
- Views
- Eloquent

---

## Views Blade

Criação das páginas utilizando Blade Template Engine.

### Estrutura

```text
resources/
└── views/
    └── tasks/
        ├── create.blade.php
        ├── edit.blade.php
        └── index.blade.php
```

---

### create.blade.php

Formulário para criação de tarefas.

```html
<form action="{{ route('tasks.store') }}" method="POST">
    @csrf

    <label>Title</label>
    <input type="text" name="title" required>

    <button type="submit">
        Salvar
    </button>
</form>
```

---

### index.blade.php

Listagem das tarefas cadastradas.

Funcionalidades:

- Exibir tarefas
- Mostrar status da tarefa
- Link para edição
- Link para criação de nova tarefa

Exemplo:

```php
@foreach($tasks as $task)
    <li>
        {{ $task->completed ? 'Sim' : 'Não' }}
        {{ $task->title }}
    </li>
@endforeach
```

---

## Fluxo da Aplicação

```text
Usuário
   ↓
Rotas
   ↓
Controller
   ↓
Model
   ↓
Banco de Dados
   ↑
Views (Blade)
```

---

## Conceitos Aprendidos Até Agora

- Estrutura de um projeto Laravel
- Composer
- Migrations
- Models
- Eloquent ORM
- Controllers
- Requests
- Validation
- Blade Templates
- CRUD
- Banco de Dados
- Rotas
- Integração entre Model, View e Controller (MVC)

---

## Próximos Passos

- Configurar as rotas em `web.php`
- Finalizar a View de edição
- Executar as migrations
- Testar o CRUD completo
- Aprender relacionamentos entre Models
- Aprender Middleware
- Aprender Autenticação
