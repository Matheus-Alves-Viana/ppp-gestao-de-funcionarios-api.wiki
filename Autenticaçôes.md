🧩 ## Gerente
POST /gerente/registrar

Descrição: Registra um novo gerente.

Request Body:

{
  "nome": "string",
  "email": "string",
  "senha": "string"
}

Responses:

* 201 — Gerente criado.

* 400 — Erro de validação.

### POST /gerente/login# POST /gerente/login

Descrição: Realiza login do gerente e retorna um token JWT.

Request Body:

{
  "email": "string",
  "senha": "string"
}

Responses:

* 200 — Retorna token JWT.

* 401 — Credenciais inválidas.

## 👥 Funcionário
POST /funcionario/registrar

Descrição: Cadastra um novo funcionário (acesso restrito a gerentes).

Request Body:

{
  "nome": "string",
  "email": "string",
  "senha": "string"
}

Responses:

* 201 — Funcionário criado.

* 400 — Erro de validação.

* 401 — Token não fornecido.

* 403 — Acesso restrito a gerentes.

### POST /funcionario/login

Descrição: Realiza login de funcionário.

Request Body:

{
  "email": "string",
  "senha": "string"
}

Responses:

* 200 — Token JWT.

* 401 — Credenciais inválidas.

### GET /funcionarios

Descrição: Lista todos os funcionários (gerente apenas).

Responses:

* 200 — Lista de funcionários.

* 401 / 403 — Acesso negado.

### GET /funcionario/{id}

Descrição: Retorna os dados e tarefas do funcionário.

Responses:

* 200 — Dados completos do funcionário.

* 401 / 403 / 404 — Erros possíveis.

### PUT /funcionario/{id}

Descrição: Edita dados do funcionário.

Responses:

* 200 — Funcionário editado.

* 404 — Funcionário não encontrado.

### DELETE /funcionario/{id}

Descrição: Remove um funcionário.

Responses:

* 204 — Excluído com sucesso.

* 404 — Não encontrado.