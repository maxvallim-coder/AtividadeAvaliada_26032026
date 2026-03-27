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
![alt text](image.png)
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

---

> Repita essa estrutura para **todos os seus casos de uso** (mínimo 10).


