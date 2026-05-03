# PizzaFlow API

## Visão de Projeto
O PizzaFlow API é um sistema backend desenvolvido para gerenciar pedidos de uma pizzaria, permitindo o controle completo do ciclo de vida dos pedidos, desde a criação até a entrega.
O sistema foi projetado com foco em simplicidade, validação de regras de negócio e qualidade de software, sendo ideal para demonstrar práticas de testes em APIs REST.

---
### Problema a ser resolvido

O projeto resolve a falta de um backend leve e testável para gerenciar pedidos em tempo real, autenticar usuários e controlar o fluxo de preparo até entrega, permitindo um ambiente confiável para validar regras de negócio antes de integrar com sistemas de front-end ou plataformas de delivery.
--

### Valor para o negócio
- Reduz risco de falhas em processos críticos de pedido e entrega.
- Garante consistência nos cálculos de total e status do pedido.
- Permite validação rápida de regras de autenticação e autorização.
- Facilita a elaboração de pipelines de QA e testes de integração.
---

### Público-alvo
- Profissionais de QA
- Desenvolvedores backend
- Recrutadores técnicos
- Estudantes de testes de software
---

### Escopo do Produto

Inclui:
- Autenticação via JWT
- Criação, edição, consulta e exclusão de pedidos
- Atualização de status de pedido com regras de transição
- Validação de payload JSON e formatos esperados
- Retorno de erros claros com códigos HTTP adequados

Não inclui:
- Persistência em banco de dados real
- Interface de usuário
- Processamento de pagamento
- Integrações com serviços externos de entrega
---

### Critérios de sucesso
- Fluxos de criação, atualização e exclusão de pedidos executam sem erros críticos.
- API retorna respostas consistentes ao contrato esperado.
- Cenários negativos são tratados com mensagens e códigos HTTP corretos.
- A documentação de QA permite replicação de testes por outros profissionais.
---

### Contexto de uso

O sistema é utilizado via requisições HTTP (API REST), podendo ser integrado a sistemas frontend, aplicativos mobile ou ferramentas de teste como Postman e Supertest.
---

### Evolução futura do projeto

O projeto poderá evoluir para um sistema completo, incluindo:

- Interface frontend para gestão de pedidos
- Persistência em banco de dados
- Integração com sistemas de pagamento