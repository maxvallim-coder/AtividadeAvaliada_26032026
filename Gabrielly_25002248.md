# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno: Gabrielly Simao Domingos
RA: 25002248
Data: 26/03/2026
---

# 1. Definição do MVP
Descreva aqui **qual parte do sistema** foi incluída no seu MVP.  
Explique claramente: Meu MVP cobre o processo de venda de produtos na farmácia, desde a identificação ou cadastro do cliente até a finalização da venda com emissão de comprovante, incluindo verificação de estoque e tratamento de exceções.

- O que está **dentro** do MVP  
- O que está **fora** do MVP  
- Por que você fez essas escolhas  

Exemplo de início:  
> Meu MVP cobre o processo de venda desde a identificação/cadastro do cliente até a emissão do comprovante, incluindo tratamento de estoque insuficiente.

---

# 2. Regras de Negócio (mínimo: 5)
Liste e descreva **cada RN** de forma clara.

RN01 - Não é permitido vender produtos sem estoque disponível
RN02 - Toda venda deve estar associada a um cliente (cadastrado ou recém-cadastrado)
RN03 - Vendas a prazo devem gerar automaticamente uma conta a receber
RN04 - Apenas farmacêuticos podem autorizar venda de medicamentos controlados
RN05 - O sistema deve emitir comprovante ao final de cada venda
RN06 - O estoque deve ser atualizado automaticamente após a venda  

(Adicione mais se quiser.)

---

# 3. Requisitos Funcionais (mínimo: 8)
Liste os requisitos funcionais do seu MVP.

RF01 — O sistema deve permitir identificar clientes
RF02 — O sistema deve permitir cadastrar clientes
RF03 — O sistema deve permitir consultar produtos
RF04 — O sistema deve verificar estoque antes da venda
RF05 — O sistema deve registrar vendas
RF06 — O sistema deve emitir comprovante de venda
RF07 — O sistema deve registrar vendas a prazo
RF08 — O sistema deve gerar contas a receber automaticamente
RF09 - O sistema deve permitir autorização de medicamentos controlados

(Adicione mais se quiser.)

---

# 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

RNF01 — O sistema deve responder em até 3 segundos
RNF02 — O sistema deve garantir autenticação de usuários
RNF03 — O sistema deve manter integridade dos dados nas transações 
RNF04 — O sistema deve possuir interface simples e intuitiva

(Adicione mais se quiser.)

---

# 5. Casos de Uso (mínimo: 10)
### Inserir **diagrama de casos de uso geral**, demonstrando claramente:
- os 10 casos
- relação entre eles e atores
- pelo menos 3 includes
- pelo menos 3 extends
<img width="236" height="1726" alt="image" src="https://github.com/user-attachments/assets/fb1569ef-bac7-4fe6-b0e9-7e1896ee606c" />

---

# 6. Documentação dos Casos de Uso
Para **cada caso de uso**, utilize o template abaixo:

UC01 — Realizar Venda

Ator(es): Atendente
Descrição: Registrar a venda de produtos para um cliente
Pré-condições: Sistema ativo
Pós-condições: Venda registrada

Fluxo Principal
Atendente inicia venda
Sistema solicita identificação do cliente
Atendente seleciona produtos
Sistema verifica estoque
Atendente informa quantidade
Sistema calcula total
Atendente finaliza venda
Fluxos Alternativos / Exceções
FA01 — Cliente não cadastrado → direciona para cadastro
FA02 — Produto sem estoque → venda não permitida
Relacionamentos
Include: Identificar Cliente, Consultar Produto, Verificar Estoque
Extend: Registrar Conta a Receber, Autorizar Venda Controlada
<img width="281" height="680" alt="image" src="https://github.com/user-attachments/assets/4b472239-51fc-42dd-9f7c-94a645ed67aa" />


UC02 — Identificar Cliente

Ator(es): Atendente
Descrição: Localizar cliente no sistema
Pré-condições: Sistema ativo
Pós-condições: Cliente identificado

Fluxo Principal
Atendente informa CPF ou nome
Sistema realiza busca
Sistema exibe dados do cliente
Fluxos Alternativos / Exceções
FA01 — Cliente não encontrado → permitir cadastro
Relacionamentos
Extend: Cadastrar Cliente
<img width="242" height="312" alt="image" src="https://github.com/user-attachments/assets/a4835d50-ac09-41b7-9f9b-7cdd83c3de18" />


UC03 — Cadastrar Cliente

Ator(es): Atendente
Descrição: Registrar novo cliente
Pré-condições: Cliente não existente
Pós-condições: Cliente cadastrado

Fluxo Principal
Atendente inicia cadastro
Informa dados do cliente
Sistema valida dados
Sistema salva cliente
Fluxos Alternativos / Exceções
FA01 — Dados inválidos → solicitar correção
Relacionamentos
Extend: Identificar Cliente
<img width="234" height="312" alt="image" src="https://github.com/user-attachments/assets/a4a81820-1cb9-4dca-a1a5-aea66ca18f92" />


UC04 — Consultar Produto

Ator(es): Atendente
Descrição: Buscar produtos disponíveis
Pré-condições: Sistema ativo
Pós-condições: Produto exibido

Fluxo Principal
Atendente informa nome/código
Sistema busca produto
Sistema exibe informações
Fluxos Alternativos / Exceções
FA01 — Produto não encontrado
Relacionamentos
Include: —
<img width="289" height="312" alt="image" src="https://github.com/user-attachments/assets/199a8e46-5fba-4099-91d1-eac2f7f667ed" />

UC05 — Verificar Estoque

Ator(es): Sistema
Descrição: Verificar disponibilidade do produto
Pré-condições: Produto selecionado
Pós-condições: Estoque validado

Fluxo Principal
Sistema consulta estoque
Sistema compara quantidade
Sistema retorna disponibilidade
Fluxos Alternativos / Exceções
FA01 — Estoque insuficiente
Relacionamentos
Include: —
<img width="206" height="257" alt="image" src="https://github.com/user-attachments/assets/d5e0078f-3fe1-4440-a13b-01369bc1f91c" />

UC06 - Emitir Comprovante
Ator(es): Sistema
Descrição: Gerar comprovante da venda
Pré-condições: Venda finalizada
Pós-condições: Comprovante emitido

Fluxo Principal
Sistema gera dados da venda
Sistema formata comprovante
Sistema exibe/imprime comprovante
Fluxos Alternativos / Exceções
FA01 — Falha na impressão
Relacionamentos
Include: 
<img width="161" height="257" alt="image" src="https://github.com/user-attachments/assets/8638239d-1d00-4ef4-b2fc-d822632aa104" />


UC07 — Registrar Conta a Receber

Ator(es): Sistema
Descrição: Registrar venda a prazo
Pré-condições: Venda a prazo realizada
Pós-condições: Conta registrada

Fluxo Principal
Sistema identifica venda a prazo
Sistema gera registro financeiro
Sistema define vencimento
Sistema salva conta
Fluxos Alternativos / Exceções
FA01 — Falha no registro
Relacionamentos
Extend: Realizar Venda
<img width="163" height="257" alt="image" src="https://github.com/user-attachments/assets/23badda3-adaf-4683-be20-50beb7f86f59" />

UC08 — Autorizar Venda Controlada

Ator(es): Farmacêutico
Descrição: Autorizar venda de medicamento controlado
Pré-condições: Produto controlado selecionado
Pós-condições: Venda autorizada

Fluxo Principal
Sistema solicita autorização
Farmacêutico valida receita
Sistema autoriza venda
Fluxos Alternativos / Exceções
FA01 — Receita inválida → venda bloqueada
Relacionamentos
Extend: Realizar Venda
<img width="179" height="257" alt="image" src="https://github.com/user-attachments/assets/ca9c93c1-1da1-4dd1-b0df-d0c29ec4e064" />

UC09 — Informar Quantidade

Ator(es): Atendente
Descrição: Informar quantidade do produto
Pré-condições: Produto selecionado
Pós-condições: Quantidade registrada

Fluxo Principal
Atendente informa quantidade
Sistema valida quantidade
Sistema confirma entrada
Fluxos Alternativos / Exceções
FA01 — Quantidade inválida
Relacionamentos
Include: —
<img width="178" height="257" alt="image" src="https://github.com/user-attachments/assets/2bd020bd-85fc-4ce6-8e7c-5b786226bc87" />

UC10 — Finalizar Venda

Ator(es): Atendente
Descrição: Concluir a venda
Pré-condições: Produtos adicionados
Pós-condições: Venda concluída

Fluxo Principal
Atendente confirma venda
Sistema calcula total final
Sistema registra venda
Sistema chama emissão de comprovante
Fluxos Alternativos / Exceções
FA01 — Erro no processamento
Relacionamentos
Include: Emitir Comprovante
<img width="211" height="312" alt="image" src="https://github.com/user-attachments/assets/62335380-76de-4985-890e-5642e54646cf" />

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.


---

> Repita essa estrutura para **todos os seus casos de uso** (mínimo 10).

