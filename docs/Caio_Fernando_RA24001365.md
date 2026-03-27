# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

**Aluno:** Caio Fernando Pereira Silva
**RA:** 24001365
**Data:** 26/03/2026

---

# 1. Definição do MVP
Este MVP foi desenhado para organizar a base operacional da farmácia, focando em eliminar erros de digitação e a falta de sincronia entre as vendas e o saldo real do estoque.

- **O que está dentro do MVP:** Cadastro de itens e clientes, frente de caixa (PDV), baixa automática de mercadoria, conferência de receitas e gestão financeira de pagamentos e recebimentos.
- **O que está fora do MVP:** Sistemas de fidelidade/pontuação e relatórios estatísticos complexos de BI.
- **Por que você fez essas escolhas:** Escolhi focar no financeiro porque percebi que muitas farmácias de bairro perdem o controle do 'caderninho' de clientes antigos, e o sistema resolve isso com o UC05

---

# 2. Regras de Negócio (mínimo: 5)

**RN01 — Venda de Controlados:** Medicamentos controlados só podem ser vendidos se o farmacêutico validar a operação com sua senha pessoal.  
**RN02 — Bloqueio de Estoque:** O sistema impede a finalização de vendas de produtos que estejam com saldo zerado no banco de dados.  
**RN03 — Restrição de Crédito:** Clientes que possuem parcelas vencidas ficam automaticamente bloqueados para novas compras na modalidade "A Prazo".  
**RN04 — Entrada de Mercadoria:** Ao registrar uma nota de fornecedor, o estoque deve ser atualizado e o boleto gerado no Contas a Pagar simultaneamente.  
**RN05 — Justificativa de Perdas:** Retiradas de estoque por vencimento ou avaria exigem uma justificativa por escrito e aprovação do gerente.
**RN06 — Medicamentos genéricos têm desconto automático de 10% se o cliente levar 3 ou mais unidades.
**RN07 — Vendas acima de R$ 50,00 permitem o agendamento de entrega em um raio de 5km. 

---

# 3. Requisitos Funcionais (mínimo: 8)

**RF01 —** Registro de Itens com Alerta de Vencimento Próximo. 
**RF02 —** Baixa automática no saldo de estoque assim que a venda é confirmada no PDV.  
**RF03 —** Interface para cadastro rápido de clientes diretamente na tela de vendas.  
**RF04 —** Registro automático de parcelas no Contas a Receber para vendas feitas no carnê ou prazo.  
**RF05 —** Monitoramento de Gôndola e Estoque de Segurança.  
**RF06 —** Módulo para importação e registro de mercadorias via nota fiscal.  
**RF07 —** Emissão de relatório de fechamento de caixa e ranking de produtos mais vendidos.  
**RF08 —** Função de transferência de itens entre diferentes unidades da mesma rede.

---

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)

**RNF01 —** O sistema deve ser acessível via navegador Web, sendo responsivo para tablets.  
**RNF02 —** O tempo de resposta para busca de produtos não deve ultrapassar 2 segundos.  
**RNF03 —** O sistema deve possuir diferentes níveis de permissão (Atendente, Farmacêutico, Gerente).  
**RNF04 —** Dados financeiros e de clientes devem ser protegidos por criptografia no banco de dados.

---

# 5. Casos de Uso (mínimo: 10)

```mermaid
graph TD
    A[Atendente] --> UC01[UC01: Efetuar Venda]
    A --> UC04[UC04: Cadastrar Cliente]
    F[Farmaceutico] --> UC03[UC03: Validar Receita]
    G[Gerente] --> UC06[UC06: Registrar Compra]
    G --> UC08[UC08: Aplicar Desconto]
    G --> UC09[UC09: Ajustar Estoque]
    FI[Financeiro] --> UC05[UC05: Contas a Receber]
    FI --> UC07[UC07: Contas a Pagar]
    AD[Admin] --> UC10[UC10: Gerir Usuarios]
    
    UC01 --- UC02[UC02: Consultar Estoque - include]
    UC01 --- UC11[UC11: Emitir Cupom - include]
```

---

# 6. Documentação dos Casos de Uso

## UC01 — Efetuar Venda
**Ator(es):** Atendente.  
**Descrição:** Registrar produtos, consultar estoque e finalizar o recebimento do valor.  
**Pré-condições:** Funcionário logado e caixa aberto.  
**Pós-condições:** Estoque baixado, financeiro atualizado e cupom emitido.

### Fluxo Principal
1. O Atendente bipa os itens no sistema.
2. O sistema checa automaticamente a disponibilidade (UC02).
3. O Atendente seleciona a forma de pagamento.
4. O sistema encerra a transação e imprime o comprovante (UC11).

### Fluxos Alternativos / Exceções
- **FA01 — Remédio Controlado:** O sistema exige a validação do Farmacêutico (UC03).
- **FA02 — Pagamento a Prazo:** O sistema cria um título no Contas a Receber (UC05).

### Relacionamentos
- **Include:** UC02, UC11.
- **Extend:** UC03, UC04, UC05, UC08.

```mermaid
graph TD
    A[Bipar Produtos] --> B[Checar Estoque]
    B --> C{É Controlado?}
    C -- Sim --> D[Pedir Senha Farmacêutico]
    C -- Não --> E[Escolher Pagamento]
    D --> E
    E --> F[Emitir Cupom]
```

## UC06 — Registrar Compra
**Ator(es):** Gerente.  
**Descrição:** Entrada de mercadorias no estoque via nota fiscal.  
**Fluxo:** O gerente registra os dados da nota, o estoque é atualizado e o sistema gera o Contas a Pagar (UC07).

## UC02 — Consultar Estoque
**Ator(es):** Sistema.  
**Descrição:** Verificação automática da quantidade disponível para evitar vendas sem produto físico.

## UC03 — Validar Receita
**Ator(es):** Farmacêutico.  
**Descrição:** Autorização técnica para venda de medicamentos de uso controlado.

## UC04 — Cadastrar Cliente
**Ator(es):** Atendente.  
**Descrição:** Registro de novos consumidores para histórico e compras a prazo.

## UC05 — Contas a Receber
**Ator(es):** Financeiro.  
**Descrição:** Controle e baixa de parcelas de vendas efetuadas a prazo.

## UC07 — Contas a Pagar
**Ator(es):** Financeiro.  
**Descrição:** Gerenciamento das obrigações financeiras com os fornecedores.

## UC08 — Aplicar Desconto
**Ator(es):** Gerente.  
**Descrição:** Liberação manual de descontos que ultrapassam o limite do atendente.

## UC09 — Ajustar Estoque
**Ator(es):** Gerente.  
**Descrição:** Correção do saldo em estoque devido a avarias ou produtos vencidos.

## UC10 — Gerenciar Usuários
**Ator(es):** Administrador.  
**Descrição:** Criação de acessos e controle das permissões de cada cargo.

## UC11 — Emitir Cupom
**Ator(es):** Sistema.  
**Descrição:** Impressão ou geração digital do comprovante de venda finalizada.
```

