# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno: *Gustavo Pomeranzi Ledesma* 
RA: *24000029* 
Data: *26/03/2026*

---

# 1. Definição do MVP
Descreva aqui **qual parte do sistema** foi incluída no seu MVP.  
Explique claramente:

Para este projeto, escolhi o núcleo operacional da farmácia ou seja o fluxo que garante que o produto saia da prateleira e o dinheiro entre no caixa com o estoque batendo.
O que faz parte: Todo o processo de frente de caixa (venda, consulta de estoque e cadastro de cliente), a validação obrigatória de receitas para medicamentos controlados e o "fechamento" financeiro básico (contas a pagar e receber gerados por compras e vendas).
O que ficou de fora: Módulos secundários como gestão de escalas de funcionários, relatórios de auditoria profunda, transferências complexas entre filiais e programas de fidelidade/pontuação.
Justificativa: A prioridade é resolver o caos atual de estoque divergente e falta de integração financeira. Estabilizando o balcão e a entrada de mercadorias, a rede já recupera o controle da operação.

---

# 2. Regras de Negócio (mínimo: 5)
Liste e descreva **cada RN** de forma clara.

**RN01 —*Validação de Receita: Medicamentos de tarja preta ou antibióticos bloqueiam a venda até que o Farmacêutico insira sua credencial e os dados da receita no sistema*  
**RN02 —*Estoque Real: O sistema impede a finalização de qualquer venda caso a quantidade solicitada seja maior que o saldo físico em estoque (estoque negativo desabilitado)*  
**RN03 —*Trava de Inadimplência: Clientes com pendências no "Contas a Receber" há mais de 15 dias não podem realizar novas compras na modalidade "A Prazo"*  
**RN04 —*Custo Médio: Toda entrada de nota fiscal de fornecedor deve recalcular automaticamente o preço de custo médio do produto*  
**RN05 —*Alerta de Reposição: Ao atingir o estoque mínimo definido pelo gerente, o sistema deve disparar um aviso automático na tela de compras*  

---

# 3. Requisitos Funcionais (mínimo: 8)
Liste os requisitos funcionais do seu MVP.

**RF01 —*Cadastrar e editar produtos (nome, fabricante, código de barras e preço)*  
**RF02 —*Consultar disponibilidade de itens por nome ou código de barras no balcão*  
**RF03 —*Registrar vendas selecionando produtos, quantidades e vendedor*  
**RF04 —*Cadastro simplificado de clientes (CPF, Nome e Contato) durante o atendimento*  
**RF05 —*Gerar lançamentos de "Contas a Receber" automaticamente para vendas faturadas/convênio*  
**RF06 —*egistrar entrada de mercadorias (compras) atualizando o saldo de estoque na hora*  
**RF07 —*Gerar lançamentos de "Contas a Pagar" vinculados às notas fiscais de fornecedores*  
**RF08 —*Emitir comprovante de venda detalhado para o cliente*  

---

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

**RNF01 —*Segurança: O sistema deve ter níveis de acesso por perfil (Atendente não acessa o financeiro, por exemplo)*  
**RNF02 —*Disponibilidade: O módulo de vendas precisa funcionar offline ou em modo de contingência caso a conexão com a matriz caia*  
**RNF03 —*Performance: A busca de produtos não pode demorar mais que 2 segundos para não gerar fila no balcão*  
**RNF04 —*Interface: O sistema deve ser responsivo para rodar tanto em desktops quanto em tablets de inventário*  

---

# 5. Casos de Uso (mínimo: 10)
### Inserir **diagrama de casos de uso geral**, demonstrando claramente:

UC01: Realizar Venda (Atendente)

UC02: Consultar Estoque (Include em UC01)

UC03: Identificar Cliente (Include em UC01)

UC04: Validar Receita Médica (Extend em UC01 - para controlados)

UC05: Aplicar Desconto Especial (Extend em UC01 - exige gerente)

UC06: Registrar Compra de Fornecedor (Gerente)

UC07: Gerar Conta a Pagar (Include em UC06)

UC08: Gerenciar Cadastro de Produtos (Gerente)

UC09: Baixar Títulos Financeiros (Setor Financeiro)

UC10: Registrar Perda/Avaria de Produto (Farmacêutico/Gerente)

<img width="689" height="613" alt="image" src="https://github.com/user-attachments/assets/25b360d3-4f5b-4703-bdde-e32c1931957a" />


---

# 6. Documentação dos Casos de Uso
Para **cada caso de uso**, utilize o template abaixo:
---

UC01 — Realizar Venda
Atores: Atendente.
Descrição: Registro de produtos e finalização da compra no balcão.
Pré-condições: Usuário logado e caixa aberto.
Pós-condições: Estoque atualizado e comprovante emitido.

Fluxo Principal
 - Atendente inicia venda no Sistema
 - Atendente bipagem ou digita o nome do produto (UC02)
 - tendente identifica o cliente para histórico ou convênio (UC03)
 - Sistema calcula o total com impostos
 - Atendente seleciona a forma de pagamento e finaliza
 - Sistema imprime o comprovante e abate o estoque
   
Fluxos Alternativos / Exceções:

FA01 — Produto Controlado: O sistema exige validação do farmacêutico (UC04).

FA02 — Venda a Prazo: O sistema verifica limite e gera o título (UC05).

<img width="379" height="580" alt="image" src="https://github.com/user-attachments/assets/3c42d72a-012e-4768-bc3f-e4d51e339cad" />

---

UC02 — Consultar Estoque

Atores: Atendente, Gerente.

Descrição: Verificação da disponibilidade física do produto na unidade.

Relacionamento: **include** em UC01.

Fluxo Principal
 - Atendente insere o termo de busca (nome, EAN ou princípio ativo).
 - Sistema filtra os produtos correspondentes.
 - Sistema exibe a quantidade disponível e o preço atualizado.

<img width="333" height="312" alt="image" src="https://github.com/user-attachments/assets/fa1a6b2e-6dbb-44d3-9c20-0e36fb9b8bbf" />

---

UC03 — Identificar Cliente
Atores: Atendente.

Descrição: Vincula a venda a um CPF cadastrado ou realiza novo registro.

Relacionamento: **include** em UC01.

Fluxo Principal

 - Atendente solicita o CPF do cliente.
 - Sistema busca no banco de dados.
 - Exceção: Se não encontrado, abre tela de cadastro rápido (Nome e Telefone).

Sistema vincula o cliente à sessão de venda atual.

<img width="316" height="312" alt="image" src="https://github.com/user-attachments/assets/b04d732b-3bb1-4545-8d78-1232575e8052" />

---

UC04 — Validar Receita Médica
Atores: Farmacêutico.
Descrição: Autorização técnica obrigatória para venda de medicamentos controlados.
Relacionamento: **extend** em UC01.

Fluxo Principal

 - Sistema detecta item controlado e trava a continuidade da venda.
 - Farmacêutico insere suas credenciais de acesso.
 - Farmacêutico digita os dados da receita (CRM e Data).
 - Sistema libera o item para o checkout.

<img width="225" height="367" alt="image" src="https://github.com/user-attachments/assets/63b6334f-25f3-4aee-aaa9-ea064bb7b457" />

---

UC05 — Registrar Venda a Prazo
Atores: Atendente.
Descrição: Venda via convênio ou crediário próprio com geração de dívida.
Relacionamento: **extend** em UC01.

Fluxo Principal

 - Atendente seleciona "A Prazo" como forma de pagamento.
 - Sistema verifica se o cliente possui restrições financeiras.
 - Atendente confirma o plano de parcelas.

Sistema gera automaticamente o registro no Contas a Receber.

<img width="323" height="312" alt="image" src="https://github.com/user-attachments/assets/af57713f-c1c4-4845-881e-5355516d9620" />

---

UC06 — Aplicar Desconto Especial
Atores: Gerente.
Descrição: Concessão de desconto manual acima da margem permitida ao atendente.
Relacionamento: **extend** em UC01.

Fluxo Principal

 - Atendente solicita desconto no item.
 - Sistema solicita autorização de nível superior.
 - Gerente insere credenciais e valida o novo valor.
 - Sistema recalcula o total da venda.

<img width="248" height="312" alt="image" src="https://github.com/user-attachments/assets/85079cf8-625b-4e4a-b795-4c13e6f76440" />

---

UC07 — Registrar Entrada de Mercadoria
Atores: Gerente.
Descrição: Entrada de produtos no estoque através de Nota Fiscal de fornecedor.
Pós-condições: Estoque atualizado e financeiro provisionado.

Fluxo Principal

 - Gerente acessa o módulo de compras/entradas.
 - Insere os dados da nota fiscal e fornecedor.
 - Lança as quantidades recebidas por item.
 - Sistema atualiza o saldo de estoque e executa o UC08.

Relacionamentos
 - Include: UC08.

<img width="160" height="303" alt="image" src="https://github.com/user-attachments/assets/544cf0e8-48fd-4415-b6d3-3d6e7c10cc71" />

---

UC08 — Atualizar Contas a Pagar
Ator(es): Sistema / Financeiro.
Descrição: Geração de obrigações financeiras originadas de compras.
Relacionamento: **include** em UC07.

Fluxo Principal

 - Após a confirmação da entrada de mercadoria, o sistema abre a tela financeira.
 - Usuário confirma as datas de vencimento das parcelas.
 - O título é salvo no banco de dados com status "Em Aberto".

<img width="194" height="248" alt="image" src="https://github.com/user-attachments/assets/c3e12c66-d36f-4e1d-b176-c32b3d7f2be6" />

---

UC09 — Baixar Título Financeiro
Ator(es): Setor Financeiro.
Descrição: Registro de liquidação de contas a pagar ou a receber.

Fluxo Principal

 - Financeiro busca o título por vencimento ou favorecido.
 - Seleciona o título pago ou recebido.
 - Insere a data da transação e confirma a baixa.
 - Sistema altera o status do título para "Liquidado".

<img width="241" height="248" alt="image" src="https://github.com/user-attachments/assets/456107b9-e3b5-492e-b193-cf7c42d9c2c7" />

---

UC10 — Manter Cadastro de Produto
Ator(es): Gerente, Farmacêutico.
Descrição: Gestão da base de dados de produtos (Cadastro, Edição e Exclusão).

Fluxo Principal

 - Usuário acessa o menu de produtos.
 - Insere ou altera descrição, fabricante e estoque mínimo.
 - Sistema valida a duplicidade do código de barras.
 - Usuário salva as alterações.

<img width="170" height="303" alt="image" src="https://github.com/user-attachments/assets/dee0fac6-f92f-4ab3-ab1b-5e3160fe377d" />
