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

### Funcionalidades a Serem Testadas
- `POST /api/login`: Geração de token JWT mediante credenciais válidas.
- **Rotas protegidas `/api/pedidos`**: Validação da obrigatoriedade e validade do token Bearer.
- `POST /api/pedidos`: Criação de pedido com cálculo dinâmico do valor total baseado no cardápio.
- `GET /api/pedidos` e `GET /api/pedidos/:id`: Listagem geral e busca específica de pedidos.
- `PUT /api/pedidos/:id`: Atualização de clientes e itens do pedido, com recálculo total.
- `PATCH /api/pedidos/:id/status`: Regras rigorosas de transição de status (`recebido` -> `preparando` -> `pronto` -> `entregue`).
- `DELETE /api/pedidos/:id`: Cancelamento restrito a pedidos com status "recebido".

### Condições de Teste (Pré-requisitos globais)
- Para testes de rotas protegidas, um token de autenticação válido deve ser injetado nos *headers* das requisições.

---

## 3. Especificação de Casos de Teste

### 3.1 Autenticação e Login

| ID | Prioridade | Objetivo | Entradas / Passos | Resultado Esperado |
|---|---|---|---|---|
| CT-LOGIN-001 | Alta | Validar autenticação com credenciais válidas | Enviar `POST /api/login` com email e senha válidos | Status `200` e retorno de token JWT válido |
| CT-LOGIN-002 | Alta | Validar obrigatoriedade do campo email | Enviar `POST /api/login` apenas com senha | Status `400` e mensagem `"Email e senha sao obrigatorios."` |
| CT-LOGIN-003 | Alta | Validar obrigatoriedade do campo senha | Enviar `POST /api/login` apenas com email | Status `400` e mensagem `"Email e senha sao obrigatorios."` |
| CT-LOGIN-004 | Alta | Validar rejeição de credenciais inválidas | Enviar senha incorreta | Status `401` e mensagem `"Email ou senha invalidos."` |
| CT-AUTH-001 | Alta | Validar acesso sem token JWT | Acessar `GET /api/pedidos` sem Authorization | Status `401` e mensagem `"Token nao informado."` |
| CT-AUTH-002 | Alta | Validar rejeição de token inválido | Enviar `Bearer token_invalido` | Status `401` e mensagem `"Token invalido ou expirado."` |
| CT-AUTH-003 | Média | Validar formato incorreto do header Authorization | Enviar token sem prefixo `Bearer` | Status `401` |
| CT-AUTH-004 | Média | Validar rejeição de token expirado | Enviar token expirado | Status `401` |

---

## 3.2 Gerenciamento de Pedidos - Criação

| ID | Prioridade | Objetivo | Entradas / Passos | Resultado Esperado |
|---|---|---|---|---|
| CT-ORD-001 | Alta | Validar criação de pedido com cálculo automático do total | Enviar pedido válido com cliente e itens | Status `201`, pedido criado com status `recebido` e total recalculado |
| CT-ORD-002 | Alta | Validar obrigatoriedade do campo cliente | Omitir campo `cliente` | Status `400` |
| CT-ORD-003 | Alta | Validar obrigatoriedade do campo itens | Omitir campo `itens` | Status `400` |
| CT-ORD-004 | Alta | Validar rejeição de pedido sem itens | Enviar `itens: []` | Status `400` |
| CT-ORD-005 | Alta | Validar rejeição de quantidade inválida | Enviar item com `quantidade: 0` | Status `400` |
| CT-ORD-006 | Alta | Validar proteção contra manipulação de preço | Enviar preço diferente do cardápio | API deve ignorar valor enviado e recalcular corretamente |
| CT-ORD-007 | Média | Validar requisição sem body | Enviar POST sem payload | Status `400` |
| CT-ORD-008 | Média | Validar rejeição de tipo inválido | Enviar `itens` como string | Status `400` |

---

## 3.3 Gerenciamento de Pedidos - Consulta

| ID | Prioridade | Objetivo | Entradas / Passos | Resultado Esperado |
|---|---|---|---|---|
| CT-ORD-009 | Média | Validar listagem de pedidos cadastrados | Executar `GET /api/pedidos` | Status `200` e retorno de array |
| CT-ORD-010 | Média | Validar comportamento da listagem sem registros | Executar GET com base vazia | Status `200` e array vazio |
| CT-ORD-011 | Alta | Validar busca de pedido existente por ID | Buscar pedido válido | Status `200` e retorno do pedido |
| CT-ORD-012 | Alta | Validar busca de pedido inexistente | Buscar ID inexistente | Status `404` |
| CT-ORD-013 | Média | Validar formato inválido de ID | Buscar `/api/pedidos/abc` | Status `400` |

---

## 3.4 Atualização e Exclusão de Pedidos

| ID | Prioridade | Objetivo | Entradas / Passos | Resultado Esperado |
|---|---|---|---|---|
| CT-ORD-014 | Alta | Validar atualização de pedido com status recebido | Atualizar itens do pedido | Status `200` e total recalculado |
| CT-ORD-015 | Alta | Validar bloqueio de edição após entrega | Atualizar pedido entregue | Status `400` |
| CT-ORD-016 | Média | Validar obrigatoriedade do cliente na atualização | Atualizar sem cliente | Status `400` |
| CT-ORD-017 | Média | Validar rejeição de quantidade inválida na atualização | Atualizar item com quantidade zero | Status `400` |
| CT-ORD-018 | Média | Validar atualização de pedido inexistente | Atualizar ID inexistente | Status `404` |
| CT-ORD-024 | Alta | Validar exclusão de pedido em status recebido | Excluir pedido recém criado | Status `204` e remoção confirmada |
| CT-ORD-025 | Alta | Validar bloqueio de exclusão em preparação | Excluir pedido em `preparando` | Status `400` |
| CT-ORD-026 | Alta | Validar bloqueio de exclusão após entrega | Excluir pedido entregue | Status `400` |

---

## 3.5 Máquina de Estados de Pedidos

| ID | Prioridade | Objetivo | Entradas / Passos | Resultado Esperado |
|---|---|---|---|---|
| CT-STATUS-001 | Alta | Validar fluxo correto de transição de status | `recebido → preparando → pronto → entregue` | Status `200` em todas as transições |
| CT-STATUS-002 | Alta | Validar bloqueio de avanço indevido de status | Alterar diretamente de `recebido` para `pronto` | Status `400` |
| CT-STATUS-003 | Alta | Validar bloqueio de retrocesso de status | Alterar de `pronto` para `preparando` | Status `400` |
| CT-STATUS-004 | Alta | Validar bloqueio de alteração após entrega | Alterar pedido entregue | Status `400` |
| CT-STATUS-005 | Média | Validar rejeição de status inexistente | Enviar status inválido | Status `400` |