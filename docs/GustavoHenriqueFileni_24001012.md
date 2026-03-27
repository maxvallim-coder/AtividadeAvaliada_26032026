# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno: Gustavo Henrique Fileni  
RA: 24001012  
Data: 26/03/2026  

---

# 1. Definição do MVP

Dentro do MVP esta o ciclo completo de vendas, cadastro rápido de clientes, controle de estoque automatizado por movimentação, registro de compras e fornecedores e o módulo básico de contas a pagar e receber

Fora do MVP estão relatórios de BI avançados, transferências entre unidades, gestão de impostos complexos e o portak do administrador de sistemas.

Justificativa: Sem venda e sem estoque confiável, a farmácia para, decidi focar na integração de venda, estoque e finamceiro.



---

# 2. Regras de Negócio (mínimo: 5)
Liste e descreva **cada RN** de forma clara.

**RN01 _** Venda de Controlados: medicamentos tarjados ou controlados só podem ser finalizados após validação de receita médica.
**RN02 —** Estoque Negativo: O sistema não deve permitir a finalização de uma venda se a quantidade em estoque for insuficiente.
**RN03 —** Limite de Crédito: Vendas a prazo só são permitidas para clientes com cadastro aprovado e sem pendências financeiras. 
**RN04 —** Alerta de Reposição: Sempre que o estoque atingir o nível considerado baixo de um produto, o sistema deve gerar um alerta automáico para o gerente. 
**RN05 —** Atualização de Custo: Ao registrar uma nova compra de fornecedor, o preço de custo do produto deve ser atualizadp automaticamente pela média. 



---

# 3. Requisitos Funcionais (mínimo: 8)
Liste os requisitos funcionais do seu MVP.

**RF01 —** Pesquisar produtos por nome, código ou fabricante. 
**RF02 —** Realizar cadastro rápido de clientes no momento da venda. 
**RF03 —** Efetuar venda de produtos com baixa automática no estoque. 
**RF04 —** registrar compras de fornecedores alimentando o estoque. 
**RF05 —** Gerar lançamentos em contas a receber para vendas a prazo. 
**RF06 —** Gerar lançamentos em contas a pagar ao confirmar uma compra. 
**RF07 —** Validar receitas médicas para nedicamentos controlados. 
**RF08 —** Emitir comprovante e venda não fiscal. 
**RF09 —** Consultar status de pagamentos.



---

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

**RNF01 —** Disponibilidade: O sistema deve estar disponível praticamente todo o tempo durante o horário comercial das farmácias. 
**RNF02 —** Tempo de resposta: A consulta de produtos não deve demorar mais que 2 segundos. 
**RNF03 —** Segurança: Os dados dos clientes devem ser criptografados e acessíveis apenas por níveis de permissão autorizados. 
**RNF04 —** Portabilidade: O sistema deve ser acessível via navegador web para facilitar o uso em diferentes hardwares da rede. 



---

# 5. Casos de Uso (mínimo: 10)
### Inserir **diagrama de casos de uso geral**, demonstrando claramente:
- os 10 casos
- relação entre eles e atores
- pelo menos 3 includes
- pelo menos 3 extends

---

# 6. Documentação dos Casos de Uso




---

## **UC01 — Registrar Venda de Produtos**
**Ator(es):** Atendente.  
**Descrição:** Registro da saída de mercadorias para o consumidor final no balcão.  
**Pré-condições:** Atendente logado; Produtos com estoque disponível.  
**Pós-condições:** Estoque baixado; Venda registrada; Comprovante emitido.  

### Fluxo Principal
* 1- O Atendente inicia uma nova venda no terminal.  
* 2- O Atendente pesquisa e adiciona os itens solicitados (**Include: UC02**).  
* 3- O Atendente identifica o cliente no sistema (**Include: UC03**).  
* 4- O Atendente seleciona a forma de pagamento e finaliza a transação.  

### Fluxos Alternativos / Exceções
* FA01 — Medicamento Controlado: O sistema trava a venda e exige liberação técnica (**Extend: UC04**).  
* FA02 — Venda a Prazo: O sistema valida o crédito e gera um título financeiro (**Extend: UC05**).  

### Relacionamentos
* **Include:** UC02 — Consultar Estoque, UC03 — Identificar Cliente.  
* **Extend:** UC04 — Validar Receita Médica, UC05 — Registrar Conta a Receber.  

---

## **UC02 — Consultar Estoque**
**Ator(es):** Atendente, Gerente.  
**Descrição:** Verificação em tempo real da quantidade disponível de um produto.  
**Pré-condições:** Produto previamente cadastrado.  
**Pós-condições:** Informação de saldo exibida na tela.  

### Fluxo Principal
* 1- O Usuário insere o nome, código de barras ou fabricante do item.  
* 2- O Sistema consulta a base de dados da unidade local.  
* 3- O Sistema exibe a quantidade disponível e o preço atualizado.  
* 4- O Usuário confirma a disponibilidade para o procedimento seguinte.  

### Fluxos Alternativos / Exceções
* FA01 — Produto Inexistente: O sistema sugere a busca por princípios ativos similares.  

### Relacionamentos
* **Include:** (Nenhum).  
* **Extend:** (Nenhum).  

---

## **UC03 — Identificar Cliente**
**Ator(es):** Atendente.  
**Descrição:** Localização do registro do cliente para fins de fidelidade ou histórico.  
**Pré-condições:** Acesso ao módulo de busca de clientes.  
**Pós-condições:** Cliente vinculado à operação de venda.  

### Fluxo Principal
* 1- O Atendente solicita o CPF ou nome do cliente.  
* 2- O Sistema realiza a busca na base central da rede.  
* 3- O Atendente confirma os dados de contato e convênios ativos.  
* 4- O Sistema anexa o registro do cliente ao carrinho de compras.  

### Fluxos Alternativos / Exceções
* FA01 — Cliente não cadastrado: O Atendente realiza o cadastro rápido (Nome/Telefone) antes de prosseguir.  

### Relacionamentos
* **Include:** (Nenhum).  
* **Extend:** (Nenhum).  

---

## **UC04 — Validar Receita Médica**
**Ator(es):** Farmacêutico.  
**Descrição:** Conferência e autorização de venda para medicamentos de uso controlado.  
**Pré-condições:** Item controlado adicionado no UC01.  
**Pós-condições:** Item liberado para venda.  

### Fluxo Principal
* 1- O Farmacêutico visualiza a solicitação de liberação no painel.  
* 2- O Farmacêutico confere os dados da receita física apresentada.  
* 3- O Farmacêutico insere o CRM do médico e a data de emissão no sistema.  
* 4- O Sistema registra a autorização e libera o fluxo de venda.  

### Fluxos Alternativos / Exceções
* FA01 — Receita Inválida: O Farmacêutico reprova a validação e o item é removido da venda.  

### Relacionamentos
* **Include:** (Nenhum).  
* **Extend:** UC01 — Registrar Venda de Produtos.  

---

## **UC05 — Registrar Conta a Receber**
**Ator(es):** Sistema.  
**Descrição:** Criação automática de débito para vendas faturadas ou convênios.  
**Pré-condições:** Venda a prazo selecionada; Cliente identificado.  
**Pós-condições:** Lançamento financeiro criado com status "Aberto".  

### Fluxo Principal
* 1- O Sistema identifica a condição de pagamento parcelado/faturado.  
* 2- O Sistema calcula as datas de vencimento conforme a regra do convênio.  
* 3- O Sistema registra o título na conta corrente do cliente.  
* 4- O Sistema emite o canhoto de promissória para assinatura.  

### Fluxos Alternativos / Exceções
* FA01 — Limite Excedido: O sistema bloqueia a operação e solicita o pagamento de débitos anteriores.  

### Relacionamentos
* **Include:** (Nenhum).  
* **Extend:** UC01 — Registrar Venda de Produtos.  

---

## **UC06 — Registrar Compra de Fornecedor**
**Ator(es):** Gerente.  
**Descrição:** Entrada de mercadorias e atualização do inventário.  
**Pré-condições:** Recebimento físico da mercadoria e nota fiscal.  
**Pós-condições:** Estoque atualizado; Contas a pagar gerada.  

### Fluxo Principal
* 1- O Gerente acessa o módulo de compras e seleciona o fornecedor.  
* 2- O Gerente bipa os itens da nota fiscal para conferência (**Include: UC02**).  
* 3- O Gerente confirma os valores unitários e impostos.  
* 4- O Sistema finaliza a entrada e gera o financeiro (**Include: UC07**).  

### Fluxos Alternativos / Exceções
* FA01 — Divergência de Quantidade: O Gerente registra a falta e o sistema gera nota de devolução parcial.  

### Relacionamentos
* **Include:** UC02 — Consultar Estoque, UC07 — Gerar Conta a Pagar.  
* **Extend:** (Nenhum).  

---

## **UC07 — Gerar Conta a Pagar**
**Ator(es):** Sistema.  
**Descrição:** Registro de obrigação financeira decorrente de compras.  
**Pré-condições:** Confirmação da entrada de mercadoria no UC06.  
**Pós-condições:** Título agendado no fluxo de caixa.  

### Fluxo Principal
* 1- O Sistema extrai o valor total e parcelas da nota fiscal de compra.  
* 2- O Sistema agenda as datas de pagamento conforme o cadastro do fornecedor.  
* 3- O Sistema vincula o documento à unidade compradora.  
* 4- O Sistema atualiza a previsão de saídas do dia.  

### Relacionamentos
* **Include:** (Nenhum).  
* **Extend:** (Nenhum).  

---

## **UC08 — Consultar Fluxo Financeiro**
**Ator(es):** Financeiro.  
**Descrição:** Gestão visual de todos os títulos em aberto da farmácia.  
**Pré-condições:** Financeiro autenticado.  
**Pós-condições:** Listagem de títulos exibida.  

### Fluxo Principal
* 1- O Usuário define os filtros de busca (vencimento, tipo ou status).  
* 2- O Sistema exibe a grade de resultados com somatórios de saldo.  
* 3- O Usuário seleciona um título para conferência de detalhes.  
* 4- O Usuário gera um relatório em PDF da posição financeira.  

### Fluxos Alternativos / Exceções
* FA01 — Título Pago/Recebido: O usuário realiza a liquidação do valor no sistema (**Extend: UC09**).  

### Relacionamentos
* **Include:** (Nenhum).  
* **Extend:** UC09 — Realizar Baixa de Título.  

---

## **UC09 — Realizar Baixa de Título**
**Ator(es):** Financeiro.  
**Descrição:** Processo de liquidação (pagamento ou recebimento) de valores.  
**Pré-condições:** Seleção de título no UC08.  
**Pós-condições:** Status do título alterado para "Recebido" ou "Pago".  

### Fluxo Principal
* 1- O Usuário informa o valor real movimentado (líquido).  
* 2- O Usuário seleciona a conta bancária ou caixa onde o dinheiro entrou/saiu.  
* 3- O Sistema calcula eventuais multas ou descontos por atraso/antecipação.  
* 4- O Sistema confirma a transação e atualiza o saldo da conta.  

### Relacionamentos
* **Include:** (Nenhum).  
* **Extend:** UC08 — Consultar Fluxo Financeiro.  

---

## **UC10 — Gerar Relatório de Reposição**
**Ator(es):** Gerente.  
**Descrição:** Identificação de produtos críticos para evitar ruptura de estoque.  
**Pré-condições:** Movimentações de estoque registradas.  
**Pós-condições:** Lista de compras gerada.  

### Fluxo Principal
* 1- O Gerente solicita o relatório de "Estoque Crítico".  
* 2- O Sistema analisa os itens onde Saldo Atual <= Estoque Mínimo.  
* 3- O Sistema exibe a lista agrupada por fornecedor com sugestão de quantidade.  
* 4- O Gerente confirma a lista e exporta para o setor de compras.  

### Relacionamentos
* **Include:** (Nenhum).  
* **Extend:** (Nenhum).  

---

<img width="851" height="463" alt="image" src="https://github.com/user-attachments/assets/614c7bbc-b5a6-442b-adf1-3014ac79db5f" />



### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.

---

<img width="359" height="1053" alt="image" src="https://github.com/user-attachments/assets/a9fc24c9-300d-45a1-8ff6-3ddc0f5db093" />

---

<img width="372" height="405" alt="image" src="https://github.com/user-attachments/assets/83104624-f13a-4612-b12c-a043583fa5b0" />

---

<img width="307" height="405" alt="image" src="https://github.com/user-attachments/assets/526c8ce4-57f5-4154-a927-75b5d89c88ce" />

---

<img width="289" height="405" alt="image" src="https://github.com/user-attachments/assets/ed99ff8d-360e-4995-a409-79182d73c86e" />

---

<img width="289" height="375" alt="image" src="https://github.com/user-attachments/assets/95b28f16-95cd-4316-8558-8e795a8b9ab4" />

---

<img width="384" height="516" alt="image" src="https://github.com/user-attachments/assets/4c41ee52-7300-4db8-93f7-30b2d7b085f0" />

---

<img width="233" height="397" alt="image" src="https://github.com/user-attachments/assets/60ac212d-8340-409d-a176-da8d00345601" />

---

<img width="282" height="489" alt="image" src="https://github.com/user-attachments/assets/14b631f9-8b00-4439-859a-347b05221a55" />

---

<img width="255" height="397" alt="image" src="https://github.com/user-attachments/assets/318be978-3465-405a-a9e9-3c2dc03131ea" />

---

<img width="300" height="452" alt="image" src="https://github.com/user-attachments/assets/4de4dd77-50ac-417e-a784-938d8d05d71e" />

---




