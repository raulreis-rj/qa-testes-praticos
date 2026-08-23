# CT-003 — Cadastro de Cliente com E-mail Duplicado

## Objetivo

Validar o comportamento da API ao tentar cadastrar um cliente utilizando um e-mail que já está cadastrado.

## Pré-condições

- API disponível para execução dos testes.
- Endpoint de cadastro disponível.
- O e-mail `teste@teste1.com.br` já deve estar cadastrado no sistema.

## Dados existentes

| Campo | Valor |
|---|---|
| ID | 102 |
| CPF | 52998224725 |
| E-mail | teste@teste1.com.br |

## Dados utilizados no teste

| Campo | Valor |
|---|---|
| Nome | Lopes |
| CPF | 12345678909 |
| E-mail | teste@teste1.com.br |

## Etapa 1 — Validação do e-mail existente

### Request

```http
GET /customers?email=teste@teste1.com.br
```

### Resultado obtido

```http
HTTP/1.1 200 OK
```

### Response

```json
{
  "id": 102,
  "name": "Cliente Existente",
  "cpf": "52998224725",
  "email": "teste@teste1.com.br"
}
```

A API retornou um cliente utilizando o e-mail informado, confirmando que o endereço já estava cadastrado.

## Etapa 2 — Tentativa de novo cadastro

### Request

```http
POST /customers
Content-Type: application/json
```

### Body

```json
{
  "name": "Lopes",
  "cpf": "12345678909",
  "email": "teste@teste1.com.br"
}
```

### Resultado obtido

```http
HTTP/1.1 409 Conflict
```

### Response

```json
{
  "code": "EMAIL_ALREADY_EXISTS",
  "message": "E-mail já cadastrado."
}
```

## Resultado esperado

A API deve impedir o cadastro quando o e-mail informado já estiver cadastrado, retornando:

- HTTP `409 Conflict`;
- código `EMAIL_ALREADY_EXISTS`;
- mensagem informando que o e-mail já está cadastrado.

## Resultado obtido x esperado

O resultado obtido corresponde ao comportamento definido no contrato da API.

## Status

**PASSOU**

## Tipo de teste

Teste funcional — cenário negativo.

## Evidência

O teste foi executado utilizando o Postman, com validação da existência prévia do e-mail por meio de uma requisição GET e posterior tentativa de cadastro utilizando o mesmo e-mail.

As Responses obtidas foram registradas neste caso de teste para demonstrar o comportamento observado durante a execução.









