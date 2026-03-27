# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno: *João Vitor Toledo da Silva*  
RA: *24000550*  
Data: *26/03/2026*  

---

# 1. Definição do MVP

- O que está **dentro** do MVP 
    - cadastro e consulta de produtos
    - cadastro de clientes
    - realização de vendas
    - verificação e atualização de estoque
    - vendas a prazo com registro em contas a receber
    - compras com registro em contas a pagar
    - controle de usuarios por perfil

- O que está **fora** do MVP  
    - integração com sistemas externos
    - aplicativos mobile
    - programas de fidelidade
    - relatorios avançados e dashboards
    - funcionalidades de delivery ou e-commerce

- Por que você fez essas escolhas  
    - Essas escolhas foram feitas para priorizar as funções essenciais, garantindo que o sistema atenda o básico da operação antes da inclusão de recursos mais avançados

Exemplo de início:  
> “O MVP foca nas funcionalidades basicas necessarias para o funcionamento da farmacia, incluindo cadastro de produtos e clientes, realização de vendas, controle de estoque e registro financeiro simples”

---

# 2. Regras de Negócio (mínimo: 5)
Liste e descreva **cada RN** de forma clara.

**RN01 —** Um produto só pode ser vendido se houver quantidade disponível em estoque na unidade.

**RN02 —** Após a finalização de uma venda, a quantidade vendida deve ser baixada automaticamente do estoque.

**RN03 —** Se o cliente optar por compra a prazo, o sistema deve gerar um lançamento em contas a receber com vencimento definido.

**RN04 —** Toda compra registrada de fornecedor deve atualizar o estoque da unidade que recebeu os produtos.

**RN05 —** O sistema deve manter o histórico de clientes para permitir o vínculo das vendas realizadas.

(Adicione mais se quiser.)

---

# 3. Requisitos Funcionais

**RF01 —** O sistema deve permitir o cadastro e a consulta de produtos.
**RF02 —** O sistema deve permitir o cadastro e a consulta de clientes.
**RF03 —** O sistema deve permitir a realização de vendas informando produto e quantidade.
**RF04 —** O sistema deve verificar automaticamente a disponibilidade do produto no estoque antes de concluir a venda.
**RF05 —** O sistema deve atualizar o estoque automaticamente após a realização de uma venda.
**RF06 —** O sistema deve permitir registrar vendas a prazo, gerando automaticamente um lançamento em contas a receber.
**RF07 —** O sistema deve permitir o registro de compras de produtos com fornecedores.
**RF08 —** O sistema deve atualizar o estoque automaticamente após o registro de uma compra.

(Adicione mais se quiser.)

---

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

**RNF01 —** O sistema deve responder às operações principais (como consulta de produtos e realização de vendas) em até 2 segundos.

**RNF02 —** O sistema deve garantir a segurança dos dados, permitindo acesso apenas a usuários autenticados conforme seu perfil.

**RNF03 —** O sistema deve estar disponível durante o horário de funcionamento da farmácia, com mínima ocorrência de falhas.

**RNF04 —** O sistema deve possuir uma interface simples e fácil de usar, permitindo que atendentes realizem vendas sem dificuldade.

(Adicione mais se quiser.)

---

# 5. Casos de Uso (mínimo: 10)
### Inserir **diagrama de casos de uso geral**, demonstrando claramente:
**UC01 — Cadastrar Produto**  
Ator: Gerente  

**UC02 — Consultar Produto**  
Ator: Atendente  

**UC03 — Cadastrar Cliente**  
Ator: Atendente  

**UC04 — Consultar Cliente**  
Ator: Atendente  

**UC05 — Realizar Venda**  
Ator: Atendente  

**UC06 — Verificar Estoque**  
Ator: Sistema  

**UC07 — Atualizar Estoque**  
Ator: Sistema  

**UC08 — Registrar Venda a Prazo**  
Ator: Atendente  

**UC09 — Registrar Compra**  
Ator: Gerente  

**UC10 — Gerar Conta a Receber**  
Ator: Sistema  

![alt text](images/image.png)

---

# 6. Documentação dos Casos de Uso
Para **cada caso de uso**, utilize o template abaixo:
---

## **UCXX — Nome do Caso de Uso**
**Ator(es):**  
**Descrição:**  
**Pré-condições:**  
**Pós-condições:**  

### Fluxo Principal
1.  
2.  
3.  
4.  

### Fluxos Alternativos / Exceções
- FA01 —  
- FA02 —  

### Relacionamentos
- **Include:** (listar quando aplicável)  
- **Extend:** (listar quando aplicável)  

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.

## **UC01 — Cadastrar Produto**
**Ator(es):** Gerente  
**Descrição:** Permite ao gerente cadastrar um novo produto no sistema informando seus dados principais.  
**Pré-condições:** O gerente deve estar autenticado no sistema.  
**Pós-condições:** O produto é armazenado no sistema e fica disponível para consulta e venda.

### Fluxo Principal
1. O gerente acessa a opção de cadastro de produto.  
2. O sistema solicita as informações do produto.  
3. O gerente informa os dados (nome, preço, fabricante, etc.).  
4. O sistema valida os dados e realiza o cadastro.  

### Fluxos Alternativos / Exceções
- **FA01 — Dados inválidos:** O sistema informa erro e solicita correção dos dados.  
- **FA02 — Produto já cadastrado:** O sistema informa que o produto já existe e impede duplicidade.  

### Relacionamentos
- **Include:** Nenhum  
- **Extend:** Nenhum  

### Diagrama de Atividade
![alt text](images/image2.png)

## **UC02 — Consultar Produto**
**Ator(es):** Atendente  
**Descrição:** Permite ao atendente buscar e visualizar informações de um produto no sistema.  
**Pré-condições:** O atendente deve estar autenticado no sistema.  
**Pós-condições:** As informações do produto são exibidas na tela.

### Fluxo Principal
1. O atendente acessa a opção de consulta de produto.  
2. O sistema solicita um critério de busca (nome, código ou fabricante).  
3. O atendente informa o critério desejado.  
4. O sistema exibe os produtos encontrados.  

### Fluxos Alternativos / Exceções
- **FA01 — Produto não encontrado:** O sistema informa que não há resultados para a busca.  
- **FA02 — Campo de busca vazio:** O sistema solicita que um critério seja informado.  

### Relacionamentos
- **Include:** Nenhum  
- **Extend:** Nenhum  

### Diagrama de Atividade
![alt text](images/image3.png)

## **UC03 — Cadastrar Cliente**
**Ator(es):** Atendente  
**Descrição:** Permite ao atendente cadastrar um novo cliente no sistema para vincular futuras compras.  
**Pré-condições:** O atendente deve estar autenticado no sistema.  
**Pós-condições:** O cliente é registrado no sistema e pode ser utilizado em vendas.

### Fluxo Principal
1. O atendente acessa a opção de cadastro de cliente.  
2. O sistema solicita os dados do cliente.  
3. O atendente informa os dados (nome, CPF, contato, etc.).  
4. O sistema valida e realiza o cadastro.  

### Fluxos Alternativos / Exceções
- **FA01 — Dados inválidos:** O sistema informa erro e solicita correção.  
- **FA02 — Cliente já cadastrado:** O sistema informa que o cliente já existe e impede duplicidade.  

### Relacionamentos
- **Include:** Nenhum  
- **Extend:** UC05 — Realizar Venda  

### Diagrama de Atividade
![alt text](images/image4.png)

## **UC04 — Consultar Cliente**
**Ator(es):** Atendente  
**Descrição:** Permite ao atendente buscar e visualizar informações de um cliente no sistema.  
**Pré-condições:** O atendente deve estar autenticado no sistema.  
**Pós-condições:** Os dados do cliente são exibidos na tela.

### Fluxo Principal
1. O atendente acessa a opção de consulta de cliente.  
2. O sistema solicita um critério de busca (nome, CPF ou telefone).  
3. O atendente informa o critério desejado.  
4. O sistema exibe os clientes encontrados.  

### Fluxos Alternativos / Exceções
- **FA01 — Cliente não encontrado:** O sistema informa que não há resultados para a busca.  
- **FA02 — Campo de busca vazio:** O sistema solicita que um critério seja informado.  

### Relacionamentos
- **Include:** Nenhum  
- **Extend:** Nenhum  

### Diagrama de Atividade
![alt text](images/image.png)

## **UC05 — Realizar Venda**
**Ator(es):** Atendente  
**Descrição:** Permite ao atendente registrar a venda de produtos para um cliente.  
**Pré-condições:** O atendente deve estar autenticado no sistema.  
**Pós-condições:** A venda é registrada e o estoque é atualizado.

### Fluxo Principal
1. O atendente inicia o processo de venda.  
2. O sistema solicita a identificação do cliente.  
3. O atendente informa o cliente ou realiza o cadastro.  
4. O atendente informa os produtos e quantidades.  
5. O sistema verifica a disponibilidade em estoque.  
6. O sistema calcula o valor total da venda.  
7. O atendente confirma a venda.  
8. O sistema registra a venda e atualiza o estoque.  

### Fluxos Alternativos / Exceções
- **FA01 — Cliente não cadastrado:** O sistema permite realizar o cadastro antes de continuar.  
- **FA02 — Estoque insuficiente:** O sistema informa a indisponibilidade e impede a venda.  
- **FA03 — Produto não encontrado:** O sistema informa erro e solicita nova busca.  

### Relacionamentos
- **Include:** UC06 — Verificar Estoque, UC07 — Atualizar Estoque  
- **Extend:** UC08 — Registrar Venda a Prazo, UC03 — Cadastrar Cliente  

### Diagrama de Atividade
![alt text](images/image6.png)

## **UC06 — Verificar Estoque**
**Ator(es):** Sistema  
**Descrição:** Verifica automaticamente se há quantidade suficiente de um produto no estoque antes de permitir a venda.  
**Pré-condições:** Um produto e uma quantidade devem ter sido informados durante o processo de venda.  
**Pós-condições:** O sistema informa se há ou não estoque disponível para o produto.

### Fluxo Principal
1. O sistema recebe o produto e a quantidade solicitada.  
2. O sistema consulta o estoque da unidade.  
3. O sistema compara a quantidade disponível com a solicitada.  
4. O sistema retorna o resultado da verificação.  

### Fluxos Alternativos / Exceções
- **FA01 — Produto não encontrado no estoque:** O sistema informa indisponibilidade.  
- **FA02 — Quantidade insuficiente:** O sistema informa que não há estoque suficiente.  

### Relacionamentos
- **Include:** Nenhum  
- **Extend:** Nenhum  

### Diagrama de Atividade
![alt text](images/image7.png)

## **UC07 — Atualizar Estoque**
**Ator(es):** Sistema  
**Descrição:** Atualiza automaticamente a quantidade de produtos no estoque após uma venda ou uma compra.  
**Pré-condições:** Deve existir uma operação de venda ou compra registrada no sistema.  
**Pós-condições:** O estoque do produto é atualizado corretamente na unidade.

### Fluxo Principal
1. O sistema identifica a operação realizada (venda ou compra).  
2. O sistema localiza o produto no estoque.  
3. O sistema ajusta a quantidade (reduz na venda ou aumenta na compra).  
4. O sistema salva a atualização do estoque.  

### Fluxos Alternativos / Exceções
- **FA01 — Produto não encontrado:** O sistema informa erro e não realiza a atualização.  
- **FA02 — Falha na atualização:** O sistema informa erro ao salvar os dados.  

### Relacionamentos
- **Include:** Nenhum  
- **Extend:** Nenhum  

### Diagrama de Atividade
![alt text](images/image8.png)

## **UC08 — Registrar Venda a Prazo**
**Ator(es):** Atendente  
**Descrição:** Permite registrar uma venda a prazo, gerando automaticamente um lançamento em contas a receber.  
**Pré-condições:** A venda deve estar em andamento e o cliente deve estar cadastrado.  
**Pós-condições:** A venda é finalizada e registrada como a prazo, com conta a receber criada.

### Fluxo Principal
1. O atendente realiza uma venda.  
2. O atendente seleciona a opção de pagamento a prazo.  
3. O sistema solicita a data de vencimento.  
4. O atendente informa a data.  
5. O sistema registra a venda como a prazo.  
6. O sistema gera automaticamente a conta a receber.  

### Fluxos Alternativos / Exceções
- **FA01 — Cliente não cadastrado:** O sistema solicita o cadastro antes de continuar.  
- **FA02 — Data inválida:** O sistema solicita uma data de vencimento válida.  

### Relacionamentos
- **Include:** Nenhum  
- **Extend:** UC05 — Realizar Venda  

### Diagrama de Atividade
![alt text](images/image9.png)

## **UC09 — Registrar Compra**
**Ator(es):** Gerente  
**Descrição:** Permite ao gerente registrar a compra de produtos de um fornecedor, atualizando o estoque da unidade.  
**Pré-condições:** O gerente deve estar autenticado no sistema.  
**Pós-condições:** A compra é registrada e o estoque é atualizado.

### Fluxo Principal
1. O gerente acessa a opção de registrar compra.  
2. O sistema solicita os dados da compra (produto, quantidade, fornecedor, valor).  
3. O gerente informa os dados.  
4. O sistema valida as informações.  
5. O sistema registra a compra.  
6. O sistema atualiza o estoque.  

### Fluxos Alternativos / Exceções
- **FA01 — Dados inválidos:** O sistema informa erro e solicita correção.  
- **FA02 — Produto não cadastrado:** O sistema solicita cadastro do produto antes de continuar.  

### Relacionamentos
- **Include:** UC07 — Atualizar Estoque  
- **Extend:** Nenhum  

### Diagrama de Atividade
![alt text](images/image10.png)

## **UC10 — Gerar Conta a Receber**
**Ator(es):** Sistema  
**Descrição:** Gera automaticamente um registro em contas a receber a partir de uma venda a prazo.  
**Pré-condições:** Deve existir uma venda registrada como a prazo.  
**Pós-condições:** A conta a receber é criada com valor e data de vencimento definidos.

### Fluxo Principal
1. O sistema identifica uma venda a prazo.  
2. O sistema coleta os dados da venda (cliente, valor, vencimento).  
3. O sistema cria o registro em contas a receber.  
4. O sistema salva a conta a receber.  

### Fluxos Alternativos / Exceções
- **FA01 — Dados incompletos:** O sistema não gera a conta e registra erro.  
- **FA02 — Falha ao salvar:** O sistema informa erro no registro da conta.  

### Relacionamentos
- **Include:** Nenhum  
- **Extend:** UC08 — Registrar Venda a Prazo  

### Diagrama de Atividade
![alt text](images/image11.png)

---

> Repita essa estrutura para **todos os seus casos de uso** (mínimo 10).