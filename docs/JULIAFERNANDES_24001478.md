# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno: Julia Fernandes Ovidio 

RA: 24001478 

Data: 26/03/2026 

---

# 1. Definição do MVP
Descreva aqui **qual parte do sistema** foi incluída no seu MVP.  
Explique claramente:

- O que está **dentro** do MVP  
- O que está **fora** do MVP  
- Por que você fez essas escolhas  

A decisão do MVP consiste em um sistema com funcionalidades essenciais para operação básica da farmácia, onde o funcionário consegue cadastrar os produtos, registrar as vendas e ter um controle automotivo do estoque.

Dentro do MVP estará: 
Cadastro dos clientes - nome e informações adicionais
Cadastro dos Produtos - nome, preço, quantidade de estoque
Venda do Produto- Buscar produto, informar quantidade, validação de estoque, atualização de estoque e finalização de venda
Controle de estoque- notificar estoque baixo, não permitir venda sem estoque

Fora do MVP estará: compras de fornecedores, relatórios, perfis de usuário, sistema financeiro completo

A decisão dos critérios do MVP foram selecionados pensando em na funcionalidade de um sistema inicialmente básico que ajudasse no dia a dia do vendedor, otimizando seu tempo no momento da venda de um produto. Os requisitos que ficaram de fora são importantes, mas podem ser feitos separados por outros funcionários e adicionados no sistema caso tenha um upgrade. 

---

# 2. Regras de Negócio (mínimo: 5)
Liste e descreva **cada RN** de forma clara.

**RN01 Cadastro obrigatório de produto —**  Só poderá vender um produto se ele estiver cadastrado com preço de venda e quantidade de estoque

**RN02 Alerta de estoque negativo —** O sistema deve notificar caso um produto esteja chegando perto do estoque negativo

**RN03 Atualização automática de estoque —** A cada venda realizada o sistema deve reduzir automaticamente a quantidade do produto no estoque da farmácia  

**RN04 Validação de estoque na venda —**  O sistema só vai permitir a realização da venda caso a quantidade solicitada estiver disponível no estoque 

**RN05 Registro obrigatório da venda —** Toda venda deve ser registrada contendo o nome do produto vendido, a quantidade e o valor total  


---

# 3. Requisitos Funcionais (mínimo: 8)
Liste os requisitos funcionais do seu MVP.

**RF01 Registrar histórioc de vendas —** O sistema deve armazenar as informações das vendas realizadas

**RF02 Calcular valor total da venda —** O sistema deve fazer o calculo automatico do total da venda, considerando o valor do produto e a quantidade vendida

**RF03 Atualizar o estoque automaticamente —**  O sistema deve atualizar automaticamente após o termino da venda

**RF04 Validar disponibilidade em estoque —** O sistema deve conferir se tem estoque suficiente antes de concluir a venda

**RF05 Registrar venda —** Para realizar o registro da venda no sistema, precisa obrigatoriamente das informações de nome do produto e quantidade 

**RF06 Exibir informações do produto —** O sistema deve exibir os dados do produto, sua desrição, preço e quantidade de estoque

**RF07 Consultar produto —** O sistema deve permitir busca do produto pelo nome

**RF08 Cadastro do produto —**  O sistema deve permitir o cadastro do produtos informando o nome, preço e quantidade de estoque

---

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

**RNF01 Desempenho —** O sistema deve responder as consultas e registro de vendas em até 2 segundos 

**RNF02 Usabilidade —**  O sistema deve ter uma interface simples e intuitiva 

**RNF03 Confiabilidae —**  O sistema deve garantir a integridade dos dados para evitar inconsistências no estoque e nas vendas

**RNF04 Disponibilidade —** O sistema deve estar disponivel durante todo horario de espediente da farmacia  

---

# 5. Casos de Uso (mínimo: 10)
### Inserir **diagrama de casos de uso geral**, demonstrando claramente:
- os 10 casos
- relação entre eles e atores
- pelo menos 3 includes
- pelo menos 3 extends

<img width="786" height="374" alt="image" src="https://github.com/user-attachments/assets/b33d209f-7001-49b0-b162-cce434969fca" />


---

# 6. Documentação dos Casos de Uso
Para **cada caso de uso**, utilize o template abaixo:
---

## **UC01 — Consultar histórico de vendas**
**Ator(es):** Atendente 
**Descrição: ** Vizualizar vendas realizadas 
**Pré-condições: ** vendas registradas
**Pós-condições:**  historico 

### Fluxo Principal
1. Atendente acessa o histórico 
2. O sistema busca vendas  
3.  Exibe resultado


### Fluxos Alternativos / Exceções
- FA01 — nenhuma venda encontrada 


### Relacionamentos
- **Include:** 
- **Extend:** finaizar venda

### Diagrama de atividades do Caso de Uso

<img width="196" height="261" alt="image" src="https://github.com/user-attachments/assets/096d4060-0b8f-46ab-9040-a50c29f40be0" />

---

## **UC02 — Cancelar venda**
**Ator(es):** Atendente 
**Descrição: ** Cancelar venda em andamento 
**Pré-condições: ** Venda iniciada
**Pós-condições:** Venda cancelada

### Fluxo Principal
1. Atendente cancela venda
2. O sistema interrompe a venda  
3.  O sistema descarta os dados


### Fluxos Alternativos / Exceções
- FA01 — Uma venda finalizada, não pode ser cancelada


### Relacionamentos
- **Include:** 
- **Extend:** registar venda

### Diagrama de atividades do Caso de Uso
<img width="271" height="261" alt="image" src="https://github.com/user-attachments/assets/0fb76ced-54bb-4253-aec8-b461239be348" />

---

## **UC03 — Atualizar estoque**
**Ator(es):** Sistema 
**Descrição: ** Atualiza quantidade de estoque depois da venda
**Pré-condições: ** Venda concluida
**Pós-condições:** estoqu atualizado

### Fluxo Principal
1. Sistema recebe os dados das vendas
2. Consulta a quantidade no sistema
3.  Salva nova quantidade


### Fluxos Alternativos / Exceções
- FA01 — Erro na atualização


### Relacionamentos
- **Include:** 
- **Extend:** 

### Diagrama de atividades do Caso de Uso
<img width="193" height="261" alt="image" src="https://github.com/user-attachments/assets/58f9bc3c-3308-4f0f-a7a6-d725fd11df7c" />

---

## **UC04 — Finalizar venda**
**Ator(es):** Atendente 
**Descrição: ** Finalizar venda e registrar no sistema
**Pré-condições: ** Venda iniciada
**Pós-condições:** Venda concluida e estoque atualizado

### Fluxo Principal
1. Atendente finaliza venda
2. Sistema registra compra
3. Sistema atualiza o estoque
4. Sistema exibe confirmação


### Fluxos Alternativos / Exceções
- FA01 — Falha no sistema


### Relacionamentos
- **Include:** Atualizar o estoque
- **Extend:** 

### Diagrama de atividades do Caso de Uso
<img width="199" height="307" alt="image" src="https://github.com/user-attachments/assets/06a4b618-db53-4a32-a119-95e1bab9923c" />

---

## **UC05 — Calcular valor total**
**Ator(es):** Sistema
**Descrição: ** Calcular o valor total das vendas
**Pré-condições: ** produto e quantidades definidas
**Pós-condições:** Valor calculado

### Fluxo Principal
1. Sistema identifica nome, preço e quantidade
2. Realiza calculo
3. Sistema retorna o valor

### Fluxos Alternativos / Exceções
- FA01 — Dados invalidos


### Relacionamentos
- **Include:** 
- **Extend:** 

### Diagrama de atividades do Caso de Uso
<img width="189" height="261" alt="image" src="https://github.com/user-attachments/assets/74f0a9e3-5922-46a5-906e-e5633fd76a8e" />

---

## **UC06 — Verificar estoque**
**Ator(es):** Sistema
**Descrição: ** Verificar disponibilidade de prduto
**Pré-condições: ** produto informado
**Pós-condições:** status do estoque retornado

### Fluxo Principal
1. Sistema identifica nome, preço e quantidade
2. Realiza calculo
3. Sistema retorna o valor

### Fluxos Alternativos / Exceções
- FA01 — Dados invalidos


### Relacionamentos
- **Include:** 
- **Extend:** 

### Diagrama de atividades do Caso de Uso
<img width="223" height="261" alt="image" src="https://github.com/user-attachments/assets/82392482-7b6a-485d-ba3c-e13de8e543c4" />

---

## **UC07 — Registrar venda**
**Ator(es):** Atendente
**Descrição: ** Reistrar venda de produtos
**Pré-condições: ** produto cadastrado
**Pós-condições:** venda registrada

### Fluxo Principal
1. Atendente inicia venda
2. Seleciona produto
3. Informa quantidade
4. Sistema verifica estoque
5. Sistema calcula o valor total
6. Atendente confirma venda
7. Sistema finaliza venda


### Fluxos Alternativos / Exceções
- FA01 — Estoque isuficiente
- FA02 — Produto inexistente


### Relacionamentos
- **Include:** Verificar estoque, calcular valor total, finalizar Venda
- **Extend:** 

### Diagrama de atividades do Caso de Uso
<img width="317" height="477" alt="image" src="https://github.com/user-attachments/assets/75f5b1af-a9a3-4415-986b-78b97189a3e0" />

---

## **UC08 — Visualizar produto**
**Ator(es):** Atendente
**Descrição: ** Permite visualizar produtp
**Pré-condições: ** produto localizado
**Pós-condições:** dados exibidos na tela

### Fluxo Principal
1. Atendente seleciona produto
2. Sistema exibe dados

### Fluxos Alternativos / Exceções
- FA01 — Produto indisponivel


### Relacionamentos
- **Include:** 
- **Extend:** Consultar produto

### Diagrama de atividades do Caso de Uso
<img width="248" height="257" alt="image" src="https://github.com/user-attachments/assets/66dfdcc2-b82e-4d7e-bb8d-2cd1eefeb07f" />

---

## **UC09 — Consultar produto**
**Ator(es):** Atendente
**Descrição: ** Permite buscar produto
**Pré-condições: ** produto localizado
**Pós-condições:** dados exibidos na tela

### Fluxo Principal
1. Atendente informa nome do produto
2. Sistema exibe dados

### Fluxos Alternativos / Exceções
- FA01 — Produto indisponivel
- FA02 — Campo vazio


### Relacionamentos
- **Include:** 
- **Extend:** Visualizar produto

### Diagrama de atividades do Caso de Uso
<img width="282" height="312" alt="image" src="https://github.com/user-attachments/assets/732f8f2b-febe-4a4f-8d73-b2390a4367c4" />

---

## **UC10 — Cadastrar produto**
**Ator(es):** Gerente
**Descrição: ** Permite cadastrar um novo produto
**Pré-condições: ** Usuaria permitido
**Pós-condições:** Produto cadastrado no sistema

### Fluxo Principal
1. Gerente solicita dados dos produtos
2. Gerente informa nome, preço e quantidade
3. Sistema salva o produto


### Fluxos Alternativos / Exceções
- FA01 — Dados invalidos
- FA02 — Produto existente


### Relacionamentos
- **Include:** 
- **Extend:** 

### Diagrama de atividades do Caso de Uso
<img width="228" height="367" alt="image" src="https://github.com/user-attachments/assets/dd4a3be3-bb93-4474-bb49-f3fdcff32760" />
