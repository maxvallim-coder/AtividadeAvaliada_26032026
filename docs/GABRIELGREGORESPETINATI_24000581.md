# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno: *Gabriel Gregores Petinati*  
RA: *24000581*  
Data: *26/03/2026*  

---

# 1. Definição do MVP
Descreva aqui **qual parte do sistema** foi incluída no seu MVP.  
Explique claramente: Meu MVP cobre o processo de venda de produtos em uma unidade da farmaciaa, desde a identificar ou cadastro do cliente até a finalizar da venda e emissão do comprovante, incluindo validação de estoque e controle básico de receitas medicas.


- O que está **dentro** do MVP  
- O sistema permite o registro de vendas à vista, a consulta de produtos por nome ou codigor, a verificar de estoque em tempo real, o cadastro de clientes durante a venda, a atualização automática do estoque, a emitir de comprovantes e a validação de receita médica quando necessario.
- O que está **fora** do MVP  
- O sistema nao contempla o controle completa de compras com fornecedores, o controle de contas a pagar, relatórios gerenciais avançados, transferência de estoque entre unidades, controlar financeiro detalhado como fluxo de caixa completo e gestão integrada de muitas unidades.
- Por que você fez essas escolhas  
- Essas escolhas foram feitas para focar no processo de vendas, que é a principal atividade da farmácia, permitindo uma validação rápida do sistema e a entrega de valor imediato.

Exemplo de início:  
> “Meu MVP cobre o processo de venda desde a identificação/cadastro do cliente até a emissão do comprovante, incluindo tratamento de estoque insuficiente.”

---

# 2. Regras de Negócio (mínimo: 5)
Liste e descreva **cada RN** de forma clara.

**RN01 —Nao é permitido vender produtos sem estoque .**  
**RN02 —O sistema deve proibir a finalização da venda caso o produto nao existir.**  
**RN03 —Clientes podem ser cadastrados no momento de vender.**  
**RN04 —Nenhum item pode ser comercializado caso não haja unidades no estoqui**  
**RN05 —A venda de medicamentos sujeitos a controle médico só pode ser concluída por um profissional**  

---

# 3. Requisitos Funcionais (mínimo: 8)
Liste os requisitos funcionais do seu MVP.

**RF01 —Registro de venda de produto**  
**RF02 —Consultar produtos por nome ou SKU (codigo)**  
**RF03 —Cadastrar cliente**  
**RF04 —Permitir venda a vista**  
**RF05 —Gerar conta a receber automaticamente o dinheiro**  
**RF06 —Atualizar estoque automaticamente**  
**RF07 —Validar receita medica quando necessario**  
**RF08 —Emitir comprovante de venda para a pessoa**  

---

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

**RNF01 —O sistema deve ser acessível no navegador**  
**RNF02 —O sistema deve garantir autenticação de usuários**  
**RNF03 —O sistema deve garantir integridade do dados**  
**RNF04 —O tempo de resposta tem que ser menor que 2 segundos**  


---

# 5. Casos de Uso (mínimo: 10)
### Inserir **diagrama de casos de uso geral**, demonstrando claramente:
- os 10 casos
- relação entre eles e atores
- pelo menos 3 includes
- pelo menos 3 extends
<img width="636" height="276" alt="image" src="https://github.com/user-attachments/assets/19007757-ae19-45b9-a040-fe4d7da7ac8a" />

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

## **UC01 — Realizar Venda**
**Ator(es):*Atendente*  
**Descrição:*Permite registrar a venda de produtos ao cliente*  
**Pré-condições:*: Usuário autenticado no sistema*  
**Pós-condições:*Venda registrada e estoque atualizado*  

### Fluxo Principal
1. O atendente inicia a venda 
2. O sistema solicita os produtos
3. O atendente adiciona os itens 
4. O sistema calcula o total e finaliza a venda

### Fluxos Alternativos / Exceções
- FA01 — Produto não encontrado  
- FA02 — Estoque insuficiente

### Relacionamentos
- **Include:*Consultar Produto, Verificar Estoque* 
- **Extend:*Cadastrar Cliente, Validar Receita* 

<img width="508" height="431" alt="image" src="https://github.com/user-attachments/assets/18376509-ce5f-46ed-83a7-7b3c39bf34ab" />

## **UC02 — Consultar Produto**
**Ator(es):*Atendente*  
**Descrição:*Permite buscar produtos no sistema*  
**Pré-condições:*Usuário autenticado*  
**Pós-condições:*Produto exibido na tela*  

### Fluxo Principal
1. O atendente informa nome ou código
2. O sistema busca o produto
3.O sistema retorna os dados
4. O atendente visualiza o produto

### Fluxos Alternativos / Exceções
- FA01 — Produto não encontrado
- FA02 — Erro de sistema

### Relacionamentos
- **Include:*--* 
- **Extend:*--a* 
<img width="225" height="257" alt="image" src="https://github.com/user-attachments/assets/e67f5dce-1c76-41d9-9928-b05658f8981e" />

## **UC03 — Verificar Estoque**
**Ator(es):*Sistema*  
**Descrição:*Verifica a quantidade disponível de um produto*  
**Pré-condições:*Produto informado*  
**Pós-condições:*Quantidade retornada*  

### Fluxo Principal
1. O sistema recebe o produto
2. O sistema consulta o estoque
3. O sistema verifica a quantidade
4. O sistema retorna disponibilidade

### Fluxos Alternativos / Exceções
- FA01 — Produto sem estoque
- FA02 — Produto inexistente

### Relacionamentos
- **Include:*—* 
- **Extend:*—* 

<img width="296" height="257" alt="image" src="https://github.com/user-attachments/assets/dddcd748-0f03-4b71-813a-e48e2e489be0" />

## **UC04 — Cadastrar Cliente**
**Ator(es):*Atendente*  
**Descrição:*Permite cadastrar um novo cliente*  
**Pré-condições:*Cliente não cadastrado*  
**Pós-condições:*Cliente registrado no sistema*  

### Fluxo Principal
1. O atendente inicia cadastro
2. O sistema solicita dados
3. O atendente informa dados
4. O sistema salva o cliente

### Fluxos Alternativos / Exceções
- FA01 — Dados inválidos
- FA02 — Cliente já existe

### Relacionamentos
- **Include:*—* 
- **Extend:*—* 

<img width="233" height="257" alt="image" src="https://github.com/user-attachments/assets/f066bc9e-86ce-4209-aa45-dad7c0fc822c" />

## **UC05 — Validar Receita**
**Ator(es):*Farmacêutico*  
**Descrição:*Valida receitas médicas para medicamentos controlados*  
**Pré-condições:*Receita apresentada*  
**Pós-condições:*Receita validada ou rejeitada*  

### Fluxo Principal
1. O farmacêutico recebe a receita
2. O sistema analisa os dados
3. O farmacêutico valida
4. O sistema autoriza a venda

### Fluxos Alternativos / Exceções
- FA01 — Receita inválida
- FA02 — Receita vencida

### Relacionamentos
- **Include:*—* 
- **Extend:*—* 

<img width="235" height="257" alt="image" src="https://github.com/user-attachments/assets/dc90483d-620f-4538-94a7-c17853e17ad0" />

## **UC06 — Atualizar Estoque**
**Ator(es):*Sistema*  
**Descrição:*Atualiza o estoque após uma venda*  
**Pré-condições:*Venda finalizada*  
**Pós-condições:*Estoque atualizado*  

### Fluxo Principal
1. O sistema recebe a venda
2. O sistema identifica produtos
3. O sistema subtrai quantidades
4. O sistema salva o novo estoque

### Fluxos Alternativos / Exceções
- FA01 — Erro ao atualizar estoque
- FA02 — Produto inconsistente

### Relacionamentos
- **Include:*—* 
- **Extend:*—* 

<img width="136" height="193" alt="image" src="https://github.com/user-attachments/assets/51651a46-308b-4a6d-8009-8bf077ae8182" />

## **UC07 — Emitir Comprovante**
**Ator(es):*Sistema*  
**Descrição:*Gera comprovante da venda*  
**Pré-condições:*Venda concluída*  
**Pós-condições:*Comprovante emitidoo*  

### Fluxo Principal
1. O sistema coleta dados
2. O sistema gera comprovante
3. O sistema exibe comprovante
4. O cliente recebe comprovante

### Fluxos Alternativos / Exceções
- FA01 — Erro na geração
- FA02 — Falha de impressão

### Relacionamentos
- **Include:*—* 
- **Extend:*—* 

<img width="147" height="193" alt="image" src="https://github.com/user-attachments/assets/7f083226-4726-4ee3-b51f-4ee2f6574ec2" />

## **UC08 — Registrar Conta a Receber**
**Ator(es):*Sistema*  
**Descrição:*Registra vendas a prazo*  
**Pré-condições:*Venda a prazo realizada*  
**Pós-condições:*Conta registrada*  

### Fluxo Principal
1. O sistema identifica venda a prazo
2. O sistema cria registro
3. O sistema define vencimento
4. O sistema salva conta

### Fluxos Alternativos / Exceções
- FA01 — Erro no registro
- FA02 — Dados inválidos

### Relacionamentos
- **Include:*—* 
- **Extend:*—* 

<img width="157" height="193" alt="image" src="https://github.com/user-attachments/assets/2aeda428-3ad2-478e-9cbe-69f49a76e4f9" />

## **UC09 — Identificar Cliente**
**Ator(es):*Atendente*  
**Descrição:*Busca cliente já cadastrado*  
**Pré-condições:*Cliente existente*  
**Pós-condições:*Cliente identificado*  

### Fluxo Principal
1. O atendente informa CPF
2. O sistema busca cliente
3. O sistema encontra registro
4. O sistema retorna cliente

### Fluxos Alternativos / Exceções
- FA01 — Cliente não encontrado
- FA02 — Dados inválidos

### Relacionamentos
- **Include:*—* 
- **Extend:*—* 

<img width="297" height="257" alt="image" src="https://github.com/user-attachments/assets/d183e2df-1506-4709-8f76-f1407922908b" />

## **UC10 — Autenticar Usuário**
**Ator(es):*Usuário*  
**Descrição:*Permite acesso ao sistemo*  
**Pré-condições:*Usuário cadastrado*  
**Pós-condições:*Acesso liberado*  

### Fluxo Principal
1. O usuário informa login
2. O sistema valida credenciais
3. O sistema autentica
4. O sistema libera acesso

### Fluxos Alternativos / Exceções
- FA01 — Login inválido
- FA02 — Usuário bloqueado

### Relacionamentos
- **Include:*—* 
- **Extend:*—* 

<img width="260" height="257" alt="image" src="https://github.com/user-attachments/assets/46e9c3ea-ab8b-4af0-927d-e88c19e8bb94" />





---



