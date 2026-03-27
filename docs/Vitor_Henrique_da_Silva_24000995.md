# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno: Vitor Henrique da Silva
RA: 24000995 
Data: 26/03/2026 

---

# 1. Definição do MVP
Meu MVP cobre o processo de sobrevivência da farmácia que é a Venda no Balcão e a Atualização de Estoque/Financeiro vinculada a ela

- **O que está dentro do MVP**
Consulta de produtos, verificação de estoque da unidade atual, venda de medicamentos comuns e controlados com receita, baixa imediata de estoque e geração automática de contas

- **O que está fora do MVP**
Compras de fornecedores e transferências entre lojas/filiais

- **Por que fiz essas escolhas**
Pois se a farmácia não vende, ela quebra. Pensa subir o app da farmácia e o usuario não consegue finalizar a compra porque o carrinho bugou ou algo do tipo, garantir que a venda aconteça de forma fluida e sem furar o inventário é a prioridade, e depois podemos proseguir com as novas funcionalidade

---

# 2. Regras de Negócio (mínimo: 5)

**RN01 — Bloqueio de venda com estoque insuficiente** 
O sistema não pode permitir a venda de um item se a quantidade solicitada for maior que o saldo do estoque daquele produto/medicamento. Ou seja se o atendente tentar colocar 5 caixas de dipirona no carrinho, e nosso backend buscar no banco e ver que só tem 3, deve barrar a requisição 

**RN02 — Liberação restrita de medicamentos controlados** 
Remedio Cadastrado com o Indice "controlado" = true no banco só podem ser vendidos com a apresentação da receita.
O atendente bipa o remedio, mas o sistema trava na mesma hora, informando que o item não pode ser vendido sem receita, O farmacêutico precisa digitar a senha dele no terminal pra liberar o item e vincular a receita apresentada

**RN03 — Obrigatoriedade de cadastro para venda parceladas** 
Nenhuma venda com forma de pagamento "A prazo"/"Parcelado" pode ser finalizada se o id_cliente for nulo ou sem ter um CPF válido associado pra gente conseguir gerar o boleto de cobrança depois

**RN04 — Atualização de estoque automtica** 
Assim que a venda é finalizada e o comprovante é gerado, a baixa no estoque tem que acontecer na mesma função, ou seja, criamos uma função que recebe o id do produto e subtrai 1 na coluna estoque. E esta função é chamada dentro da action que finaliza a venda

**RN05 — Geração automática em contas a receber:** 
Toda venda a prazo confirmada aciona uma action que faz um insert na tabela financeiro (Contas a Receber) com o status "Aberta", pegando o valor total e calculando a data de vencimento, evitando erros de digitação pelo atendente

**RN06 — Produto sem preço de venda é bloqueado:** 
Se por algum erro de cadastro o produto estiver com preco_venda <= 0.00, o sistema recusa a adição do item no carrinho e acion uma action alerta informando pro gerente revisar o cadastro


---


# 3. Requisitos Funcionais (mínimo: 8)
Liste os requisitos funcionais do seu MVP.

**RF01 — Registro de venda no balcão** 
O sistema deve permitir a inclusão de produtos no carrinho através de busca por nome, código de barras ou fabricante, suportando pagamentos à vista ou a parcelado

**RF02 — Validação de estoque tempo real** 
Ao tentar adicionar um item, o sistema deve consultar o banco de dados e verificar se há estoque do produto, se o estoque for zero, bloqueia a adição no carrinho 

**RF03 — Baixa imediata de inventário** 
Assim que a venda for confirmada e finalizada, o sistema deve subtrair as quantidades vendidas do estoque daquela farmácia automaticamente

**RF04 — Liberação de medicamento controlado:** 
Para produtos que exigem receita médica, o sistema deve travar a venda e exigir a senha/autenticação de um usuário com perfil "Farmacêutico" para autorizar a venda

**RF05 — Cadastro expresso de cliente** 
deve existir um modal ou formulário simplificado na própria tela de venda para cadastrar clientes novos passando nome e cpf sem precisar sair da tela e perder o fluxo da venda

**RF06 — Integração com contas a receber** 
Quando a venda for a prazo/parcelada ou fiada, o sistema deve gerar automaticamente um registro de Contas a Receber com o status "Aberta" e a data de vencimento calculada

**RF07 — Registro Financeiro de venda à vista** 
Para vendas pagas na hora, o valor total deve ser contabilizado imediatamente no fluxo de caixa do turno atual do atendente logado, associando o valor da vendo ao atendente, possibilitando emissão de relatorios detalhados sobre desempenho individual

**RF08 — Geração de comprovante de venda:** 
Finalizada a vend, o sistema deve compilar os dados da compra como itens, valores, troco, dados do cliente e gerar o recibo pronto para impressão


---


# 🛡 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

**RNF01 — Desempenho no ponto de venda** 
A tela do caixa não pode engasgar, a busca pelo código de barras e a validação de estoque devem retornar da em no máximo 1 segundo pra não travar a fila da farmacia

**RNF02 — Controle de acesso e segurança (RBAC)** 
Os perfis (Atendente, Farmaceutico, Gerente) precisam ser separados, tem que ter validação em cada requisição para garantir que um atendente não aprove a própria venda de remédio controlado, por exemplo, ou acesse funcionalidades de outro grupo de usuarios

**RNF03 — Disponibilidade 24/7** 
Como a farmácia não pode parar de vender, o sistema de vendas não pode ficar offline para manutenções longas, precisa de alta disponibilidade a todo momento

**RNF04 — Resiliência de interface**
O sistema de vendas do balcão vai rodar em monitores diversos, o front-end precisa ser fluido e se adaptar bem as diferentes resoluções das telas dos caixas sem quebrar botões ou esconder itens 

---

# 5. Casos de Uso (mínimo: 10)
### Inserir **diagrama de casos de uso geral**, demonstrando claramente:
**UC01: Realizar Venda**

**UC02: Consultar Produto/Estoque**

**UC03: Validar Receita Médica**

**UC04: Registrar Cliente**

**UC05: Atualizar Saldo de Estoque** 

**UC06: Registrar Venda a Prazo/Convênio** 

**UC07: Emitir Comprovante de Venda** 

**UC08: Autenticar Usuário**

**UC09: Registrar Devolução de Produto**

**UC10: Gerar Relatório de Vendas Diárias**


<img width="512" height="329" alt="image" src="https://github.com/user-attachments/assets/f9613880-9151-4066-b04b-4de00f99655c" />


---

# 6. Documentação dos Casos de Uso
Para **cada caso de uso**, utilize o template abaixo:
---
## **UC01 — Realizar Venda**
**Ator(es):** Atendente  
**Descrição:** Registro de produtos e finalização da compra no ponto de venda
**Pré-condições:** Usuário logado e caixa aberto 
**Pós-condições:** Venda concluida e comprovante gerado

### Fluxo Principal
1. Atendente inicia o atendimento
2. Atendente identifica o produto via código ou nome (UC02)
3. Atendente informa a quantidade e adiciona ao carrinho
4. Sistema calcula o total e solicita a forma de pagamento
5. Atendente finaliza a operação
6. Sistema imprime o cupom (UC07) e atualiza o inventário (UC05)

### Fluxos Alternativos / Exceções
- FA01 — Medicamento controlado: Sistema exige validação técnica (UC03)
- FA02 — Cliente não cadastrado: Sistema permite o registro rápido (UC04)
- FA03 — Pagamento a prazo: Sistema gera título no financeiro (UC06)

### Relacionamentos
- **Include:** UC02, UC05, UC07
- **Extend:** UC03, UC04, UC06

<img width="512" height="182" alt="image" src="https://github.com/user-attachments/assets/29246374-7617-4fe1-a4cf-4a3531dbb619" />

---

## **UC02 — Consultar Produto/Estoque**
**Ator(es):** Atendente  
**Descrição:** Busca de informações de preço e saldo real na unidade
**Pré-condições:** Acesso ao módulo de consulta
**Pós-condições:** Dados exibidos em tela

### Fluxo Principal
1. Atendente digita o termo de busca ou bipa o item
2. Sistema consulta a base de dados local
3. Sistema retorna descrição, fabricante, preço e saldo

### Fluxos Alternativos / Exceções
- FA01 — Produto não encontrado: Sistema sugere busca por fabricante

### Relacionamentos
- **Include:** 
- **Extend:**

<img width="390" height="88" alt="image" src="https://github.com/user-attachments/assets/99f7b9f8-9eff-478b-a4da-cb316bb6d5cc" />


---

## **UC03 — Validar Receita Médica**
**Ator(es):** Farmacêutico  
**Descrição:** Verificação e retenção da receita para medicamentos controlados
**Pré-condições:** Item restrito inserido no carrinho (UC01)
**Pós-condições:** Item liberado para venda

### Fluxo Principal
1. Sistema trava o PDV e solicita senha do farmaceutico
2. Farmacêutico analisa a validade da receita física
3. Farmacêutico insere suas credenciais
4. Sistema desbloqueia a venda do item

### Fluxos Alternativos / Exceções
- FA01 — Receita inválida: Farmacêutico cancela o item e o sistema remove do carrinho

### Relacionamentos
- **Include:**
- **Extend:** 


<img width="512" height="66" alt="image" src="https://github.com/user-attachments/assets/244daf34-a87c-425f-9814-c692ed8daba2" />


---

## **UC04 — Registrar Cliente**
**Ator(es):** Atendente  
**Descrição:** Cadastro de novos clientes para histórico ou convênio
**Pré-condições:** Cliente solicita cadastro ou CPF não encontrado
**Pós-condições:** Registro salvo no banco de dados

### Fluxo Principal
1. Atendente acessa tela de cadastro
2. Preenche Nome, CPF e Telefone
3. Sistema valida a integridade do CPF
4. Atendente confirma o salvamento

### Fluxos Alternativos / Exceções
- FA01 — Cadastro incompleto: Sistema alerta campos obrigatórios

### Relacionamentos
- **Include:** 
- **Extend:**


<img width="512" height="71" alt="image" src="https://github.com/user-attachments/assets/20eecbfa-7f32-4ffc-9af5-ee2a96490bbc" />


---

## **UC05 — Atualizar Saldo de Estoque**
**Ator(es):** Sistema  
**Descrição:** Movimentação de baixa ou entrada física de itens
**Pré-condições:** Operação de venda ou devolução finalizada
**Pós-condições:** Saldo atualizado no banco

### Fluxo Principal
1. Sistema identifica os itens processados
2. Sistema abate a quantidade do estoque da unidade
3. Sistema registra a data/hora da movimentação

### Fluxos Alternativos / Exceções
- FA01 — Erro de sincronização: Sistema armazena log para reprocessar depois

### Relacionamentos
- **Include:**
- **Extend:**


<img width="374" height="88" alt="image" src="https://github.com/user-attachments/assets/c084bc08-2391-42a3-9e6a-2a3c50fa793c" />


---

## **UC06 — Registrar Venda a Prazo/Convênio**
**Ator(es):** Sistema  
**Descrição:** Lançamento de duplicata para pagamento posterior
**Pré-condições:** Modalidade "Prazo" escolhida no UC01
**Pós-condições:** Título gerado em Contas a Receber

### Fluxo Principal
1. Sistema verifica o limite de crédito do cliente
2. Sistema projeta a data de vencimento
3. Sistema grava o débito vinculado ao histórico do cliente

### Fluxos Alternativos / Exceções
- FA01 — Cliente inadimplente: Sistema recusa a venda a prazo

### Relacionamentos
- **Include:**
- **Extend:**


<img width="512" height="63" alt="image" src="https://github.com/user-attachments/assets/cb51175a-efdf-4be0-aee9-31384b50f87d" />


---

## **UC07 — Emitir Comprovante de Venda**
**Ator(es):** Sistema  
**Descrição:** Geração física ou digital do cupom da transação
**Pré-condições:** Transação financeira aprovada
**Pós-condições:** Documento entregue ao cliente

### Fluxo Principal
1. Sistema formata os dados da venda
2. Sistema envia o arquivo para o driver de impressão
3. Sistema salva cópia do comprovante para consulta futura

### Fluxos Alternativos / Exceções
- FA01 — Impressora offline: Sistema oferece salvar em PDF ou reenviar depois

### Relacionamentos
- **Include:**
- **Extend:**


<img width="470" height="106" alt="image" src="https://github.com/user-attachments/assets/d57ffc4a-a088-4c5d-a19a-9658e4062db5" />


---

## **UC08 — Autenticar Usuário**
**Ator(es):** Todos  
**Descrição:** Controle de acesso por perfil  
**Pré-condições:** Usuário cadastrado no sistema
**Pós-condições:** Menu principal liberado conforme permissão

### Fluxo Principal
1. Usuário digita login e senha
2. Sistema valida as credenciais
3. Sistema abre a interface correspondente ao cargo (PDV ou Admin)

### Fluxos Alternativos / Exceções
- FA01 — Login inválido: Sistema bloqueia após 3 tentativas

### Relacionamentos
- **Include:**
- **Extend:**


  <img width="376" height="88" alt="image" src="https://github.com/user-attachments/assets/ec625a30-1832-48bc-964c-3a2d1e6994c1" />


---

## **UC09 — Registrar Devolução de Produto**
**Ator(es):** Gerente  
**Descrição:** Estorno de item vendido por erro ou desistência
**Pré-condições:** Venda original localizada no histórico
**Pós-condições:** Estoque retornado e financeiro corrigido

### Fluxo Principal
1. Gerente pesquisa o número da venda
2. Seleciona o item que será devolvido
3. Sistema solicita justificativa
4. Sistema atualiza o estoque (UC05) e gera o estorno

### Fluxos Alternativos / Exceções
- FA01 — Cupom inexistente: Gerente deve contatar suporte administrativo

### Relacionamentos
- **Include:** UC05
- **Extend:** 


<img width="512" height="58" alt="image" src="https://github.com/user-attachments/assets/85054f5c-44d4-4ff4-9e2f-61086d6f717a" />


---

## **UC10 — Gerar Relatório de Vendas Diárias**
**Ator(es):** Gerente  
**Descrição:** Consolidado de tudo que foi vendido no turno
**Pré-condições:** Existência de transações no dia
**Pós-condições:** Relatório exibido em tela

### Fluxo Principal
1. Gerente acessa o módulo financeiro
2. Seleciona o filtro por data
3. Sistema processa os dados e exibe totais por forma de pagamento

### Fluxos Alternativos / Exceções
- FA01 — Sem dados: Sistema exibe mensagem de período vazio

### Relacionamentos
- **Include:**
- **Extend:**

<img width="421" height="88" alt="image" src="https://github.com/user-attachments/assets/7b9c9cb5-1b3f-4c7c-8849-8f9edb6f72d4" />
