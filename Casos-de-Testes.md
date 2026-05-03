# Especificação de Teste - PizzaFlow API

Bem-vindo à Especificação de Casos de Teste da **PizzaFlow API**. Este documento segue as diretrizes da norma **ISO/IEC 29119-3** (Especificação de Design e Caso de Teste).

---

## 1. Escopo do Teste

Este documento especifica os casos de teste automatizados para a API. Ele cobre as seguintes funcionalidades:
- **Autenticação de Usuários:** Login e Validação de Token JWT.
- **Gerenciamento de Pedidos:** Criação, Consulta, Atualização e Exclusão (CRUD completo).
- **Máquina de Estados:** Transição rigorosa de status de pedidos (Regras de negócio).

---

## 2. Especificação de Design de Teste

### 🎯 Funcionalidades a Serem Testadas
- `POST /api/login`: Geração de token JWT mediante credenciais válidas.
- **Rotas protegidas `/api/pedidos`**: Validação da obrigatoriedade e validade do token Bearer.
- `POST /api/pedidos`: Criação de pedido com cálculo dinâmico do valor total baseado no cardápio.
- `GET /api/pedidos` e `GET /api/pedidos/:id`: Listagem geral e busca específica de pedidos.
- `PUT /api/pedidos/:id`: Atualização de clientes e itens do pedido, com recálculo total.
- `PATCH /api/pedidos/:id/status`: Regras rigorosas de transição de status (`recebido` -> `preparando` -> `pronto` -> `entregue`).
- `DELETE /api/pedidos/:id`: Cancelamento restrito a pedidos com status "recebido".

### ⚙️ Condições de Teste (Pré-requisitos globais)
- O banco de dados em memória deve ser limpo/resetado antes de cada cenário de teste para garantir total isolamento.
- Para testes de rotas protegidas, um token de autenticação válido deve ser injetado nos *headers* das requisições.

---

## 3. Especificação de Casos de Teste (ISO 29119-3)

Abaixo estão detalhados os casos de teste mapeados na suíte de automação atual.

### 3.1. Autenticação e Login

| ID | Objetivo | Entradas / Passos | Resultados Esperados |
| :--- | :--- | :--- | :--- |
| **CT-LOGIN-001** | Validar login com sucesso. | POST `/api/login` com email e senha válidos. | Status 200, Retorna `token` JWT válido. |
| **CT-LOGIN-002** | Validar login sem email. | POST `/api/login` informando apenas a senha. | Status 400, Erro: "Email e senha sao obrigatorios." |
| **CT-LOGIN-003** | Validar login sem senha. | POST `/api/login` informando apenas o email. | Status 400, Erro: "Email e senha sao obrigatorios." |
| **CT-LOGIN-004** | Validar credenciais inválidas. | POST `/api/login` com senha incorreta. | Status 401, Erro: "Email ou senha invalidos." |
| **CT-AUTH-001** | Acessar rota protegida sem token. | GET `/api/pedidos` sem header `Authorization`. | Status 401, Erro: "Token nao informado." |
| **CT-AUTH-002** | Acessar rota protegida token inválido. | Header `Authorization: Bearer token_invalido`. | Status 401, Erro: "Token invalido ou expirado." |
| **CT-AUTH-003** | Acessar com formatação errada. | Header sem prefixo "Bearer". | Status 401, Erro: "Token nao informado." |
| **CT-AUTH-004** | Acessar com token expirado. | Enviar um token expirado forjado. | Status 401, Erro: "Token invalido ou expirado." |

---

### 3.2. Gerenciamento de Pedidos - Criação

| ID | Objetivo | Entradas / Passos | Resultados Esperados |
| :--- | :--- | :--- | :--- |
| **CT-ORD-001** | Criar pedido válido e recalcular. | POST `/api/pedidos` com cliente e array de itens válidos. | Status 201. Retorna Pedido com ID, status "recebido", e `total` calculado. |
| **CT-ORD-002** | Criar pedido sem informar cliente. | Payload omitindo campo `cliente`. | Status 400, Erro: "Campo cliente e obrigatorio." |
| **CT-ORD-003** | Criar pedido sem informar itens. | Payload omitindo campo `itens`. | Status 400, Erro: "Campo itens e obrigatorio e deve ser um array." |
| **CT-ORD-004** | Criar pedido com lista de itens vazia. | Payload com `itens: []`. | Status 400, Erro: "O pedido deve ter pelo menos 1 item." |
| **CT-ORD-005** | Criar pedido com quantidade zero. | Item no payload com `quantidade: 0`. | Status 400, Erro: "Cada item deve ter quantidade maior que zero." |
| **CT-ORD-006** | Impedir fraude de preço no payload. | Enviar `preco: 1` no corpo da requisição. | Status 201. A API deve ignorar o preço enviado e usar o oficial do cardápio. |
| **CT-ORD-007** | Pedido sem enviar body. | POST sem corpo de requisição. | Status 400, Erro: "Body não enviado." |

---

### 3.3. Gerenciamento de Pedidos - Consulta

| ID | Objetivo | Entradas / Passos | Resultados Esperados |
| :--- | :--- | :--- | :--- |
| **CT-ORD-008** | Listar todos os pedidos existentes. | GET `/api/pedidos` | Status 200, Retorna Array de objetos de pedidos. |
| **CT-ORD-010** | Listar pedidos com base vazia. | GET `/api/pedidos` (com 0 pedidos registrados). | Status 200, Retorna Array vazio `[]`. |
| **CT-ORD-011** | Buscar pedido válido por ID. | GET `/api/pedidos/{id}` | Status 200, Retorna os dados completos do pedido. |
| **CT-ORD-012** | Buscar ID inexistente. | GET `/api/pedidos/9999` | Status 404, Erro: "Pedido nao encontrado." |
| **CT-ORD-013** | Buscar com formato de ID inválido. | GET `/api/pedidos/abc` | Status 400, Erro: "ID do pedido invalido." |

---

### 3.4. Gerenciamento de Pedidos - Atualização e Exclusão

| ID | Objetivo | Entradas / Passos | Resultados Esperados |
| :--- | :--- | :--- | :--- |
| **CT-ORD-014** | Atualizar pedido antes da entrega. | PUT `/api/pedidos/{id}` com novos itens. | Status 200, Pedido modificado, itens salvos e total recalculado. |
| **CT-ORD-015** | Bloquear edição em pedido entregue. | PUT `/api/pedidos/{id}` em pedido `entregue`. | Status 400, Erro: "Pedido entregue nao pode ser editado." |
| **CT-ORD-016** | Atualizar omitindo cliente. | PUT sem cliente. | Status 400, Erro: "Campo cliente e obrigatorio." |
| **CT-ORD-017** | Atualizar com quantia inválida. | PUT com `quantidade: 0`. | Status 400, Erro: "Cada item deve ter quantidade maior que zero." |
| **CT-ORD-018** | Atualizar pedido inexistente. | PUT em ID 9999. | Status 404, Erro: "Pedido nao encontrado." |
| **CT-ORD-024** | Excluir pedido em status "recebido". | DELETE `/api/pedidos/{id}` em pedido recém criado. | Status 204. Confirma exclusão com posterior GET resultando 404. |
| **CT-ORD-025** | Bloquear exclusão em "preparando". | DELETE em pedido com status "preparando". | Status 400, Erro indicando que só "recebido" pode ser excluído. |
| **CT-ORD-026** | Bloquear exclusão em "entregue". | DELETE em pedido com status "entregue". | Status 400. |

---

### 3.5. Máquina de Estados de Pedidos

| ID | Objetivo | Entradas / Passos | Resultados Esperados |
| :--- | :--- | :--- | :--- |
| **CT-STATUS-001** | Evolução de status correta. | PATCH progressivo: `preparando` -> `pronto` -> `entregue`. | Status 200 em todas as transições com o status correspondente alterado. |
| **CT-STATUS-002** | Bloquear pulo de etapa. | PATCH direto `recebido` para `pronto`. | Status 400, Erro de transição inválida (ordem obrigatória exigida). |
| **CT-STATUS-003** | Bloquear retrocesso de etapa. | PATCH de `pronto` voltando para `preparando`. | Status 400, Erro de transição inválida. |
| **CT-STATUS-004** | Bloquear alterar pedido entregue. | PATCH após chegar em `entregue`. | Status 400, Erro indicando que pedido já foi entregue. |
| **CT-STATUS-005** | Recusar status desconhecido. | PATCH com status "cancelado" / "finalizado". | Status 400, Erro: "Status informado e invalido." |
