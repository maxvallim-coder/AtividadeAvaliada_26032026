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

# 5. Casos de Uso (mínimo: 10)
### Inserir **diagrama de casos de uso geral**, demonstrando claramente:
- os 10 casos
- relação entre eles e atores
- pelo menos 3 includes
- pelo menos 3 extends

<img width="1840" height="645" alt="image" src="https://github.com/user-attachments/assets/556b661e-908e-413f-b8ca-9792b7ec8d68" />

---

## **UC01 — Realizar Venda**

**Ator(es):**
Atendente

**Descrição:**
Este caso de uso descreve o processo de realização de uma venda no balcão da farmácia, desde a consulta de produtos até a finalização da transação.

**Pré-condições:**

* O sistema deve estar em funcionamento
* O atendente deve estar autenticado no sistema
* Deve existir pelo menos um produto cadastrado no sistema

**Pós-condições:**

* A venda é registrada no sistema
* O estoque dos produtos vendidos é atualizado
* Um comprovante da venda é emitido
* Caso aplicável, a venda pode estar vinculada a um cliente

### **Fluxo Principal**

1. O atendente inicia uma nova venda
2. O atendente consulta um produto
3. O sistema exibe as informações do produto
4. O atendente informa a quantidade desejada
5. O sistema verifica a disponibilidade em estoque
6. O atendente adiciona o produto à venda
7. O atendente repete os passos 2 a 6 para todos os produtos desejados
8. O atendente finaliza a venda
9. O sistema registra a venda
10. O sistema atualiza o estoque dos produtos
11. O sistema emite o comprovante da venda

### **Fluxos Alternativos / Exceções**

**FA01 — Produto não encontrado**

* No passo 2, caso o produto não seja localizado:

  * O sistema informa que o produto não foi encontrado
  * O atendente pode realizar uma nova busca

**FA02 — Estoque insuficiente**

* No passo 5, caso não haja quantidade suficiente:

  * O sistema informa indisponibilidade
  * O produto não pode ser adicionado à venda

**FA03 — Cliente não cadastrado**

* Durante a venda, caso o atendente deseje vincular um cliente:

  * O sistema verifica que o cliente não está cadastrado
  * O atendente realiza o cadastro do cliente
  * O fluxo principal continua normalmente

**FA04 — Associação de cliente à venda**

* Durante a venda:

  * O atendente associa um cliente previamente cadastrado à venda

### **Relacionamentos**

* **Include:**

  * UC02 — Consultar Produto
  * UC05 — Adicionar Produto à Venda
  * UC08 — Finalizar Venda

* **Extend:**

  * UC06 — Cadastrar Cliente
  * UC07 — Associar Cliente à Venda

### **Diagrama de Atividades**

<img width="545" height="912" alt="image" src="https://github.com/user-attachments/assets/33a21e48-f529-4da2-b80d-b4771365a0e4" />


## **UC02 — Consultar Produto**

**Ator(es):**
Atendente

**Descrição:**
Permite ao atendente buscar produtos por nome, código de barras ou fabricante.

**Pré-condições:**

* O sistema deve estar em funcionamento
* O atendente deve estar autenticado

**Pós-condições:**

* Lista de produtos compatíveis com a busca é exibida

### **Fluxo Principal**

1. O atendente informa um critério de busca
2. O sistema realiza a busca no cadastro de produtos
3. O sistema exibe os produtos encontrados

### **Fluxos Alternativos / Exceções**

**FA01 — Nenhum produto encontrado**

* No passo 2, caso não existam resultados:

  * O sistema informa que nenhum produto foi encontrado

### **Relacionamentos**

* **Include:**

  * UC03 — Visualizar Informações do Produto

* **Extend:**

  * Não se aplica

### **Diagrama de Atividades**

<img width="412" height="312" alt="image" src="https://github.com/user-attachments/assets/4cb7ba43-5e67-484d-80b3-0619bfe7db61" />


## **UC03 — Visualizar Informações do Produto**

**Ator(es):**
Atendente

**Descrição:**
Exibe as informações detalhadas de um produto selecionado.

**Pré-condições:**

* Um produto deve ter sido selecionado

**Pós-condições:**

* As informações do produto são exibidas

### **Fluxo Principal**

1. O atendente seleciona um produto
2. O sistema exibe descrição, preço e fabricante

### **Fluxos Alternativos / Exceções**

* Não se aplica

### **Relacionamentos**

* **Include:**

  * Não se aplica

* **Extend:**

  * Não se aplica

### **Diagrama de Atividades**

<img width="233" height="193" alt="image" src="https://github.com/user-attachments/assets/6c9fd71f-a6ca-486f-9e4d-8b247a430c8a" />

## **UC04 — Verificar Disponibilidade em Estoque**

**Ator(es):**
Atendente

**Descrição:**
Verifica se há quantidade suficiente de um produto em estoque.

**Pré-condições:**

* Um produto deve ter sido selecionado
* A quantidade deve ter sido informada

**Pós-condições:**

* O sistema informa se há disponibilidade ou não

### **Fluxo Principal**

1. O sistema recebe o produto e a quantidade informada
2. O sistema consulta o estoque da unidade
3. O sistema informa que há quantidade suficiente

### **Fluxos Alternativos / Exceções**

**FA01 — Estoque insuficiente**

* No passo 2, caso não haja quantidade suficiente:

  * O sistema informa indisponibilidade

### **Relacionamentos**

* **Include:**

  * Não se aplica

* **Extend:**

  * Não se aplica

### **Diagrama de Atividades**

<img width="369" height="312" alt="image" src="https://github.com/user-attachments/assets/0a20f40a-f10d-4b80-a031-f41e859121de" />

## **UC05 — Adicionar Produto à Venda**

**Ator(es):**
Atendente

**Descrição:**
Permite adicionar um produto e sua quantidade à venda em andamento.

**Pré-condições:**

* A venda deve estar em andamento
* O produto deve ter sido consultado

**Pós-condições:**

* O produto é incluído na lista de itens da venda

### **Fluxo Principal**

1. O atendente informa a quantidade do produto
2. O sistema verifica a disponibilidade em estoque
3. O sistema adiciona o produto à venda

### **Fluxos Alternativos / Exceções**

**FA01 — Estoque insuficiente**

* No passo 2, caso não haja quantidade suficiente:

  * O sistema impede a inclusão do produto

### **Relacionamentos**

* **Include:**

  * UC04 — Verificar Disponibilidade em Estoque

* **Extend:**

  * Não se aplica

### **Diagrama de Atividades**

<img width="384" height="312" alt="image" src="https://github.com/user-attachments/assets/1f9c118d-5fd6-48ad-a1c0-88cfd63cca4d" />

## **UC06 — Cadastrar Cliente**

**Ator(es):**
Atendente

**Descrição:**
Permite o cadastro de um novo cliente durante o processo de venda.

**Pré-condições:**

* O sistema deve estar em funcionamento
* O atendente deve estar autenticado

**Pós-condições:**

* O cliente é registrado no sistema

### **Fluxo Principal**

1. O atendente informa os dados do cliente
2. O sistema valida as informações
3. O sistema registra o cliente

### **Fluxos Alternativos / Exceções**

**FA01 — Dados inválidos**

* No passo 2, caso haja inconsistência nos dados:

  * O sistema informa o erro
  * O atendente corrige as informações

### **Relacionamentos**

* **Include:**

  * Não se aplica

* **Extend:**

  * UC01 — Realizar Venda

### **Diagrama de Atividades**

<img width="251" height="367" alt="image" src="https://github.com/user-attachments/assets/1415ca95-06cd-4706-968e-c5d189b55c77" />

## **UC07 — Associar Cliente à Venda**

**Ator(es):**
Atendente

**Descrição:**
Permite vincular um cliente previamente cadastrado à venda em andamento.

**Pré-condições:**

* A venda deve estar em andamento
* O cliente deve estar cadastrado

**Pós-condições:**

* O cliente é associado à venda

### **Fluxo Principal**

1. O atendente informa ou seleciona o cliente
2. O sistema localiza o cliente
3. O sistema associa o cliente à venda

### **Fluxos Alternativos / Exceções**

**FA01 — Cliente não encontrado**

* No passo 2, caso o cliente não seja localizado:

  * O sistema informa que o cliente não foi encontrado

### **Relacionamentos**

* **Include:**

  * Não se aplica

* **Extend:**

  * UC01 — Realizar Venda

### **Diagrama de Atividades**

<img width="389" height="312" alt="image" src="https://github.com/user-attachments/assets/73b52973-26b0-4133-9296-d464be2e9921" />

## **UC08 — Finalizar Venda**

**Ator(es):**
Atendente

**Descrição:**
Conclui a venda e registra as informações no sistema.

**Pré-condições:**

* Deve haver pelo menos um item na venda

**Pós-condições:**

* A venda é registrada
* O estoque é atualizado
* O comprovante é emitido

### **Fluxo Principal**

1. O atendente solicita a finalização da venda
2. O sistema valida os dados da venda
3. O sistema registra a venda
4. O sistema atualiza o estoque
5. O sistema emite o comprovante

### **Fluxos Alternativos / Exceções**

**FA01 — Venda sem itens**

* No passo 2, caso não existam itens:

  * O sistema impede a finalização da venda

### **Relacionamentos**

* **Include:**

  * UC09 — Emitir Comprovante
  * UC10 — Atualizar Estoque

* **Extend:**

  * Não se aplica

### **Diagrama de Atividades**

<img width="351" height="422" alt="image" src="https://github.com/user-attachments/assets/7c6a4652-f851-4077-bcda-a9735e8ceea9" />

## **UC09 — Emitir Comprovante**

**Ator(es):**
Atendente

**Descrição:**
Gera o comprovante da venda contendo os dados da transação.

**Pré-condições:**

* A venda deve ter sido finalizada

**Pós-condições:**

* O comprovante é emitido

### **Fluxo Principal**

1. O sistema gera o comprovante da venda
2. O sistema disponibiliza o comprovante

### **Fluxos Alternativos / Exceções**

* Não se aplica

### **Relacionamentos**

* **Include:**

  * Não se aplica

* **Extend:**

  * UC08 — Finalizar Venda

### **Diagrama de Atividades**

<img width="191" height="193" alt="image" src="https://github.com/user-attachments/assets/2a813566-ca96-4d94-bd5b-e2740234f54f" />

## **UC10 — Atualizar Estoque**

**Ator(es):**
Atendente

**Descrição:**
Atualiza automaticamente o estoque após a conclusão de uma venda.

**Pré-condições:**

* A venda deve ter sido finalizada

**Pós-condições:**

* O estoque dos produtos é atualizado

### **Fluxo Principal**

1. O sistema identifica os produtos vendidos
2. O sistema calcula a nova quantidade em estoque
3. O sistema atualiza o estoque

### **Fluxos Alternativos / Exceções**

* Não se aplica

### **Relacionamentos**

* **Include:**

  * Não se aplica

* **Extend:**

  * Não se aplica

### **Diagrama de Atividades**

<img width="200" height="248" alt="image" src="https://github.com/user-attachments/assets/0cd0e27e-d7c1-4b47-94b5-563a1561693c" />
