## 2. Regras de Negócio

### Autenticação e Autorização
- `POST /api/login` aceita `email` e `senha` em JSON.
- Requisições sem `Content-Type: application/json` devem ser rejeitadas.
- `email` e `senha` são obrigatórios; ausência retorna `400`.
- Token JWT válido é exigido para todos os endpoints de pedido.
- Token ausente ou inválido retorna `401`.
- Token expirado também deve resultar em `401`.

### Criação de pedido
- `cliente` é obrigatório e deve ser string não vazia.
- `itens` é obrigatório e precisa ser um array não vazio.
- Cada item deve conter `nome` (string) e `quantidade` (número inteiro > 0).
- Tipos inválidos no body devem retornar `400`.
- Body vazio ou JSON malformado deve retornar `400`.
- Item não cadastrado no cardápio retorna `400`.
- Preço enviado no payload é ignorado; o total é calculado a partir do cardápio.
- Pedido criado inicia com status `recebido`.

### Edição de pedido
- `PUT /api/pedidos/:id` aceita `cliente` e `itens`.
- Pedido com status `entregue` não pode ser alterado.
- Tipos incorretos em `itens` ou `quantidade` retornam `400`.
- `id` inválido retorna `400`; pedido inexistente retorna `404`.

### Atualização de status
- Status seguem o fluxo: `recebido -> preparando -> pronto -> entregue`.
- Avanço de etapa deve obedecer ordem sequencial.
- Tentativa de pular etapa retorna `400`.
- Retorno para etapa anterior retorna `400`.
- Status desconhecido retorna `400`.
- Alteração de pedido `entregue` retorna `400`.

### Exclusão de pedido
- `DELETE /api/pedidos/:id` só aceita pedidos com status `recebido`.
- Pedido em `preparando`, `pronto` ou `entregue` retorna `400`.
- Pedido inexistente retorna `404`.
- `id` inválido retorna `400`.
---

