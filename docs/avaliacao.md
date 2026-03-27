# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno:   Caio Fernando Pereira Silva
RA:  24001365
Data:   26/03/2026

---

# 1. Definição do MVP
Descreva aqui **qual parte do sistema** foi incluída no seu MVP.  
Explique claramente:  O MPV deste projeto foca no núcleo operacional para evitar erros manuais.

- O que está **dentro** do MVP:  Cadastro de produtos/clientes, vendas, estoque, receitas e financeiro.
- O que está **fora** do MVP:  Fidelidade e BI avançado.
- Por que você fez essas escolhas:  Escolhi focar na junção Estoque, Venda e Financeiro para resolver o problema de confusão de dados dito pela diretoria. 

Exemplo de início:  
> “Meu MVP cobre o processo de venda desde a identificação/cadastro do cliente até a emissão do comprovante, incluindo tratamento de estoque insuficiente.”

---

# 2. Regras de Negócio (mínimo: 5)
Liste e descreva **cada RN** de forma clara.

**RN01 —**  Venda de Controlados:** Medicamentos controlados exigem obrigatoriamente a validação por senha do Farmacêutico.
**RN02 —**  Bloqueio de Estoque:** O sistema impede a venda de itens cujo saldo em estoque seja zero ou insuficiente.
**RN03 —**  Inadimplência:** Clientes com faturas em atraso no "Contas a Receber" não podem realizar novas compras a prazo.
**RN04 —**  Atualização Automática:** Toda compra de fornecedor deve alimentar o estoque e gerar um título no "Contas a Pagar" simultaneamente.
**RN05 —**  Registro de Perdas:** Baixas de estoque por validade ou avaria devem ser justificadas e aprovadas pelo Gerente.

(Adicione mais se quiser.)

---

# 3. Requisitos Funcionais (mínimo: 8)
Liste os requisitos funcionais do seu MVP.

**RF01 —**  O sistema vai permitir o cadastro de produtos com descrição, preço de venda e fabricante.
**RF02 —**  O sistema ira realizar a baixa automática de estoque após a confirmação da venda.
**RF03 —**  O sistema deve permitir o cadastro rápido de clientes no PDV.
**RF04 —**  O sistema deve registrar vendas a prazo no módulo de Contas a Receber.
**RF05 —**  O sistema vai emitir alertas quando o produto atingir o nível de estoque mínimo.
**RF06 —**  O sistema ira permitir a entrada de mercadorias via Pedido de Compra.
**RF07 —**  O sistema consegue gerar relatórios de produtos mais vendidos por período.
**RF08 —**  O sistema permite a transferência de itens entre unidades da rede.

(Adicione mais se quiser.)

---

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

**RNF01 —**  O sistema deve ser acessível via navegador (Web) e responsivo para tablets.  
**RNF02 —**  O tempo de resposta para busca de produtos não deve ultrapassar 2 segundos.
**RNF03 —**  O sistema deve utilizar autenticação por níveis de acesso (RBAC).
**RNF04 —**  Os dados financeiros devem ser criptografados em repouso no banco de dados.

(Adicione mais se quiser.)

---

# 5. Casos de Uso (mínimo: 10)
### Inserir **diagrama de casos de uso geral**, demonstrando claramente:
- os 10 casos
- relação entre eles e atores
- pelo menos 3 includes
- pelo menos 3 extends
```mermaid
usecaseDiagram
    actor Atendente
    actor Farmaceutico
    actor Gerente
    actor Financeiro
    actor Administrador

    Atendente --> UC01
    Atendente --> UC04
    UC01 ..> UC02 : include
    UC03 ..> UC01 : extend
    UC04 ..> UC01 : extend
    UC08 ..> UC01 : extend
    UC01 ..> UC05 : include
    Gerente --> UC06
    Gerente --> UC08
    Gerente --> UC09
    UC06 ..> UC07 : include
    Financeiro --> UC05
    Financeiro --> UC07
    Administrador --> UC10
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


