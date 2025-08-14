# 📦 Módulo de Vendas – Requisitos

## ✅ Requisitos Funcionais

### 1. Cadastro e Gerenciamento de Pedidos
- Criar novo pedido (produto ou serviço)
- Seleção de cliente (com opção de cliente avulso)
- Adição de produtos/serviços ao pedido
- Inclusão de observações (ex: “sem cebola”, “corte degradê”)
- Cálculo automático de:
  - Subtotal
  - Descontos
  - Taxas
  - Total

### 2. Formas de Pagamento
- Suporte a:
  - Dinheiro
  - Cartão (crédito/débito)
  - Pix
  - Boleto
- Pagamento misto (ex: parte em dinheiro, parte em Pix)
- Parcelamento com ou sem juros
- Integração com maquininhas ou gateways de pagamento (opcional)

### 3. Controle de Entrega e Retirada (Pizzarias)
- Tipo de pedido:
  - Entrega
  - Retirada
  - Consumo no local
- Endereço de entrega
- Cálculo de taxa de entrega por região
- Estimativa de tempo de entrega

### 4. Agendamento de Serviços (Prestadores de Serviço)
- Data e hora do atendimento
- Profissional responsável
- Notificações automáticas para cliente e profissional

### 5. Status do Pedido
- Em aberto
- Em preparo
- Pronto
- Em entrega
- Finalizado
- Cancelado

### 6. Histórico de Vendas
- Listagem de pedidos por:
  - Data
  - Cliente
  - Status
- Filtros por:
  - Forma de pagamento
  - Profissional
  - Produto/serviço
- Reimpressão de comprovantes
### 7. Integração com Estoque e Financeiro
- Baixa automática de estoque ao finalizar venda
- Lançamento automático no contas a receber
- Relatórios financeiros

### 8. Emissão de Documentos
- Comprovante de venda
- Nota fiscal (opcional)

# Finalizar Venda
Suportar arredondamento para simplificar troco
Suportar a finalização da venda com o pagamento de outras duplicatas a receber

## ⚙️ Requisitos Não Funcionais

- Interface rápida e intuitiva
- Suporte a múltiplos usuários com permissões
- Operação offline com sincronização posterior (opcional)
- Segurança de dados e criptografia
- Tempo de resposta rápido mesmo com muitos pedidos simultâneos
