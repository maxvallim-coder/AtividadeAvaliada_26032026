# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno: Pedro de Freitas da Silva  
RA: 24000809
Data: 26/03/2026  

---

# 1. Definição do MVP
O MVP do sistema contempla o processo essencial de operação da farmácia, cobrindo o fluxo principal de vendas integrado ao controle básico de estoque e ao registro financeiro associado.

Está dentro do MVP:
 - Registro de vendas no balcão, incluindo:
 - busca de produtos por nome, código de barras ou fabricante
 - seleção de quantidade
 - verificação de disponibilidade em estoque da unidade
 - Cadastro rápido de clientes no momento da venda
 - Finalização da venda com emissão de comprovante
 - Atualização automática do estoque após vendas
 - Registro de vendas a prazo com geração automática em contas a receber, incluindo:
      - valor
      - data de vencimento
      - status da conta
 - Consulta básica de produtos e informações (descrição, preço, fabricante)

Está fora do MVP:
 - Processo completo de compras com fornecedores
 - Gestão de contas a pagar
 - Relatórios e indicadores gerenciais
 - Controle avançado de estoque (transferências, perdas, alertas de nível mínimo)
 - Perfis de usuários e controle de permissões
 - Validação de receitas por farmacêutico
 - Integração completa entre todas as unidades da rede

Optou-se por esse recorte a fim de priorizar o fluxo mais importante do sistema, que é o atendimento ao cliente e efetivação de vendas, assegurando o funcionamento básico da operação da farmácia.
Ademais, foram incorporadas funcionalidades diretamente relacionadas a esse fluxo (estoque básico e contas a receber), pois são essenciais para garantir a consistência das vendas.
As demais funcionalidades foram excluídas do MVP por serem mais complexas, exigirem integrações adicionais e terem um foco mais gerencial, não sendo indispensáveis para a entrega inicial funcional do sistema.

---

# 2. Regras de Negócio (mínimo: 5)

**RN01 — Venda condicionada à disponibilidade em estoque**:
Uma venda só pode ser realizada se houver quantidade suficiente do produto no estoque da unidade. Caso contrário, a venda não deve ser concluída.

**RN02 — Atualização automática de estoque após venda**:
Toda venda realizada deve atualizar automaticamente a quantidade do produto no estoque da unidade correspondente.

**RN03 — Cadastro obrigatório de cliente para vendas vinculadas**:
Para que uma venda seja associada a um cliente, este deve estar previamente cadastrado no sistema. Caso não esteja, o atendente poderá realizar um cadastro no momento da venda.

**RN04 — Geração de contas a receber em vendas a prazo**:
Toda venda realizada a prazo deve gerar automaticamente um registro em contas a receber, contendo valor, data de vencimento e status inicial como “Aberta”.

**RN05 — Emissão obrigatória de comprovante de venda**:
Ao finalizar uma venda, o sistema deve obrigatoriamente emitir um comprovante contendo os dados da transação.

---

# 3. Requisitos Funcionais (mínimo: 8)

**RF01 — Consultar produtos**:
O sistema deve permitir ao atendente consultar produtos por nome, código de barras ou fabricante.

**RF02 — Exibir informações do produto**:
O sistema deve apresentar, ao consultar um produto, sua descrição, preço de venda e fabricante.

**RF03 — Registrar itens na venda**:
O sistema deve permitir ao atendente adicionar produtos à venda, informando a quantidade desejada.

**RF04 — Verificar disponibilidade em estoque**:
O sistema deve verificar automaticamente se há quantidade suficiente do produto em estoque antes de permitir sua inclusão na venda.

**RF05 — Cadastrar cliente**:
O sistema deve permitir o cadastro rápido de clientes durante o processo de venda.

**RF06 — Associar cliente à venda**:
O sistema deve permitir vincular um cliente previamente cadastrado à venda em andamento.

**RF07 — Finalizar venda**:
O sistema deve permitir a finalização da venda, consolidando os itens e valores da transação.

**RF08 — Atualizar estoque automaticamente**:
O sistema deve atualizar automaticamente o estoque dos produtos após a conclusão da venda.

---

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)

**RNF01 — Desempenho na operação de vendas**:
O sistema deve responder às operações de consulta de produtos e registro de vendas em no máximo 2 segundos, garantindo agilidade no atendimento ao cliente.7

**RNF02 — Disponibilidade do sistema**:
O sistema deve estar disponível durante todo o horário de funcionamento da farmácia, evitando interrupções no processo de vendas.

**RNF03 — Segurança de acesso básico**:
O sistema deve garantir que apenas usuários autenticados possam acessar as funcionalidades de registro de vendas e consulta de produtos.

**RNF04 — Usabilidade no atendimento**:
O sistema deve possuir interface simples e intuitiva, permitindo que atendentes realizem uma venda completa com o menor número possível de interações.

---

