# 🚀 Plano de Testes e Rastreabilidade: TechNova Lab

Este documento centraliza a estratégia de testes para o e-commerce lab (DummyJSON).

## 📋 Status da Execução
> **Legenda:** 🟢 OK | 🟡 Em Progresso | 🔴 Falha | ⚪ Não iniciado

| ID | Cenário | Status | Responsável |
|:---|:---|:---:|:---:|
| **CT-001** | Listagem de produtos (Contract Test) | 🟢 | Andre |
| **CT-002** | Buscar produto por ID (Sucesso) | 🟢 | Andre |
| **CT-002.1**| Buscar produto inexistente (404) | 🟢 | Andre |
| **CT-003** | Criar novo produto (POST) | 🟢 | Andre |
| **CT-004** | Atualizar um produto (PATCH) | 🟢 | Andre |
| **CT-005** | Deletar um produto (DELETE) | 🟢 | Andre |

---

## 🔍 Detalhamento dos Casos de Teste

### CT-002: Buscar produto específico por ID
* **Objetivo:** Validar o retorno dos dados de um produto único.
* **Critérios de Aceite:**
    * `Status Code`: 200.
    * `ID`: Deve corresponder ao solicitado na query.
    * `Integridade`: Campos `title` (não nulo) e `price` (não nulo).
    * `Tipagem`: `title` (string/não vazia) e `price` (number/maior que 0).

### CT-002.1: Buscar produto inexistente (Negativo)
* **Objetivo:** Validar o tratamento de erro da API.
* **Critérios de Aceite:**
    * `Status Code`: 404.
    * `Mensagem`: Deve conter o texto "not found" e referenciar o ID enviado.

### CT-003: Criar novo produto (POST)
* **Objetivo:** Validar o endpoint de criação.
* **Critérios de Aceite:**
    * `Status Code`: 201 (Created).
    * `Payload`: Deve retornar a estrutura do objeto criado.

### CT-004: Atualizar informações de produto (PATCH)
* **Objetivo:** Validar o envio de alteração parcial para um produto.
* **Critério de Aceite:**
    * `Status Code`: 200 (OK).
    * `Comportamento`: A API deve processar a requisição e retornar o objeto (nota: a persistência é simulada).

    ### CT-005: Deletar um produto (DELETE)
* **Objetivo:** Validar o envio de delete para um produto.
* **Critério de Aceite:**
    * `Status Code`: 200 (OK).
    * `Comportamento`: A API deve processar a requisição e retornar o objeto (nota: a persistência é simulada).

---

## 🛠 Observações Técnicas (Log de Aprendizado)
* **Nota sobre persistência (POST):** A API `DummyJSON` é *stateless*. O método POST retorna `201 Created` para validar a sintaxe, mas **não persiste** o dado no banco real. Testes de integração entre POST/GET não são possíveis neste ambiente.