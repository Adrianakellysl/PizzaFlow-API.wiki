## Autenticação

| ID     | Objetivo            | Pré-condição       | Entrada                | Passos               | Resultado Esperado |
|--------|---------------------|--------------------|------------------------|----------------------|-------------------|
| CT-001 | Login válido        | Usuário cadastrado | Email + senha válidos  | POST /api/login      | 200 + token JWT   |
| CT-002 | Sem email           | API online         | Apenas senha           | POST /api/login      | 400 + erro        |
| CT-003 | Sem senha           | API online         | Apenas email           | POST /api/login      | 400 + erro        |
| CT-004 | Credenciais inválidas | API online       | Dados incorretos       | POST /api/login      | 401 + erro        |
---
## Autorização

| ID     | Objetivo            | Pré-condição | Entrada           | Passos                  | Resultado Esperado |
|--------|---------------------|--------------|-------------------|--------------------------|-------------------|
| CT-005 | Sem token           | API online   | Sem Authorization | GET /api/pedidos        | 401               |
| CT-006 | Token inválido      | API online   | Token inválido    | GET /api/pedidos        | 401               |
---
## Criação de Pedidos

| ID     | Objetivo                  | Pré-condição | Entrada                     | Passos               | Resultado Esperado      |
|--------|---------------------------|--------------|-----------------------------|----------------------|------------------------|
| CT-007 | Pedido válido             | Token válido | Cliente + itens válidos     | POST /api/pedidos    | 201 + pedido criado    |
| CT-008 | Sem cliente               | Token válido | Campo cliente ausente       | POST /api/pedidos    | 400                    |
| CT-009 | Sem itens                 | Token válido | Campo itens ausente         | POST /api/pedidos    | 400                    |
| CT-010 | Itens vazio               | Token válido | itens = []                  | POST /api/pedidos    | 400                    |
| CT-011 | Quantidade inválida       | Token válido | quantidade <= 0             | POST /api/pedidos    | 400                    |
| CT-012 | Item inexistente          | Token válido | Item fora do cardápio       | POST /api/pedidos    | 400                    |
| CT-013 | Ignorar preço do cliente  | Token válido | Preço no payload            | POST /api/pedidos    | 201 + preço correto    |
---
## Consulta de Pedidos

| ID     | Objetivo              | Pré-condição | Entrada     | Passos                   | Resultado Esperado |
|--------|----------------------|--------------|-------------|---------------------------|-------------------|
| CT-014 | Buscar por ID        | Token válido | ID válido   | GET /api/pedidos/:id     | 200 + dados       |
| CT-015 | Pedido inexistente   | Token válido | ID inválido | GET /api/pedidos/:id     | 404               |
| CT-016 | Listar pedidos       | Token válido | -           | GET /api/pedidos         | 200 + lista       |
---

## Edição e Exclusão

| ID     | Objetivo                  | Pré-condição      | Entrada     | Passos                    | Resultado Esperado |
|--------|---------------------------|-------------------|-------------|---------------------------|-------------------|
| CT-017 | Editar válido             | Token válido      | Dados válidos | PUT /api/pedidos/:id     | 200               |
| CT-018 | Editar entregue           | Pedido entregue   | -           | PUT /api/pedidos/:id      | 400               |
| CT-019 | Editar inexistente        | Token válido      | ID inválido | PUT /api/pedidos/:id      | 404               |
| CT-020 | Excluir válido            | Token válido      | ID válido   | DELETE /api/pedidos/:id   | 204               |
| CT-021 | Excluir em preparo        | Pedido preparando | -           | DELETE /api/pedidos/:id   | 400               |
| CT-022 | Excluir entregue          | Pedido entregue   | -           | DELETE /api/pedidos/:id   | 400               |
| CT-023 | Excluir inexistente       | Token válido      | ID inválido | DELETE /api/pedidos/:id   | 404               |
---
## Status do Pedido

| ID     | Objetivo                  | Pré-condição     | Entrada          | Passos                  | Resultado Esperado |
|--------|---------------------------|------------------|------------------|--------------------------|-------------------|
| CT-024 | Fluxo correto             | Pedido válido    | Sequência correta| PUT /status              | 200               |
| CT-025 | Pular etapa               | Pedido válido    | Etapa inválida   | PUT /status              | 400               |
| CT-026 | Voltar etapa              | Pedido válido    | Etapa anterior   | PUT /status              | 400               |
| CT-027 | Alterar entregue          | Pedido entregue  | -                | PUT /status              | 400               |
| CT-028 | Status inválido           | Pedido válido    | Status inválido  | PUT /status              | 400               |
| CT-029 | Pedido inexistente        | -                | ID inválido      | PUT /status              | 404               |
---