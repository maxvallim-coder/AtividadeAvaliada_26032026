# Avaliação — Engenharia de Software
## Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante

**Aluno:** JULIO BRAIDO  
**RA:** 24001364 
**Data:** 26/03/2026

---

## 1. Definição do MVP

Meu MVP cobre o núcleo operacional da farmácia: o processo de **venda** (desde a identificação do cliente até a emissão do comprovante), o **controle de estoque** (verificação, atualização e alertas) e o **registro de compras de fornecedores** (com geração automática de contas a pagar). Esses três processos representam o coração do negócio e são interdependentes — sem eles, nenhuma outra parte do sistema funciona.

### O que está dentro do MVP

- Cadastro e identificação de clientes durante o atendimento
- Registro de vendas (à vista e a prazo)
- Validação de receita médica para medicamentos controlados
- Verificação e atualização automática de estoque
- Registro de compras de fornecedores
- Geração automática de Contas a Pagar após compra
- Geração automática de Contas a Receber após venda a prazo
- Gestão de produtos (cadastro, edição, inativação)
- Transferência de estoque entre unidades

### O que está fora do MVP

- Relatórios gerenciais avançados (exportação PDF/CSV, dashboards)
- Gestão completa de usuários e permissões (Administrador)
- Integração com sistemas fiscais e emissão de NF-e
- Módulo de convênios empresariais
- Aplicativo mobile para clientes

### Por que essas escolhas

O MVP precisa viabilizar a operação diária da farmácia imediatamente. Venda, estoque e compras são os processos que, se falharem, paralisam o negócio. As funcionalidades deixadas de fora agregam valor estratégico e analítico, mas não impedem o funcionamento do dia a dia — podem ser entregues em ciclos posteriores.

---

## 2. Regras de Negócio (mínimo: 5)

**RN01 —** Um produto só pode ser vendido se houver quantidade disponível no estoque da unidade onde a venda está sendo realizada. O sistema deve bloquear a adição do item caso o saldo seja zero.

**RN02 —** Vendas de medicamentos controlados exigem receita médica válida, que deve ser analisada e aprovada por um farmacêutico antes da conclusão da venda. Sem aprovação, o item não pode ser incluído.

**RN03 —** Toda venda a prazo gera automaticamente um lançamento em Contas a Receber, vinculado ao cliente, com valor, data de vencimento e status inicial "Aberta".

**RN04 —** Toda compra registrada junto a um fornecedor gera automaticamente um lançamento em Contas a Pagar, com valor, data de vencimento e status inicial "Aberta". O status muda para "Atrasada" automaticamente quando a data de vencimento é ultrapassada sem pagamento.

**RN05 —** O estoque de cada unidade deve ser atualizado automaticamente após qualquer operação que altere sua quantidade: venda, devolução, perda, transferência entre unidades ou reposição por compra. Atualizações manuais isoladas não são permitidas.

**RN06 —** Quando a quantidade em estoque de um produto ficar igual ou abaixo do nível mínimo configurado, o sistema deve emitir um alerta ao gerente responsável pela unidade.

**RN07 —** Somente usuários com perfil Gerente ou Administrador podem cadastrar novos produtos, alterar preços de venda ou inativar produtos do catálogo.

**RN08 —** Transferências de estoque entre unidades devem ser registradas como saída na unidade de origem e entrada na unidade de destino, de forma atômica — as duas operações ocorrem juntas ou nenhuma ocorre.

**RN09 —** Um cliente pode ser cadastrado durante o atendimento. Caso não seja identificado, a venda é registrada como "venda avulsa", sem vínculo a nenhum cliente no histórico.

**RN10 —** Vendas a prazo só podem ser realizadas para clientes com cadastro completo no sistema. Venda avulsa só é permitida para pagamento à vista.

---

## 3. Requisitos Funcionais (mínimo: 8)

**RF01 —** O sistema deve permitir o registro de vendas, possibilitando a busca de produtos por nome, código de barras ou fabricante, com exibição de preço e disponibilidade em tempo real.

**RF02 —** O sistema deve verificar a disponibilidade em estoque antes de confirmar qualquer item de venda e impedir a inclusão do item caso o saldo seja insuficiente.

**RF03 —** O sistema deve permitir o cadastro rápido de clientes durante o atendimento (nome, CPF, telefone) e vincular a venda ao histórico do cliente.

**RF04 —** O sistema deve registrar vendas a prazo e gerar automaticamente lançamentos em Contas a Receber com data de vencimento, valor e status.

**RF05 —** O sistema deve emitir comprovante de venda ao final de cada operação, contendo itens, quantidades, valores unitários, total e dados do cliente (quando identificado).

**RF06 —** O sistema deve atualizar o estoque de cada unidade automaticamente após venda, devolução, perda, transferência ou reposição por compra, registrando log de auditoria de cada alteração.

**RF07 —** O sistema deve emitir alertas ao gerente quando o estoque de qualquer produto estiver igual ou abaixo do nível mínimo configurado.

**RF08 —** O sistema deve permitir o registro de compras de fornecedores, vinculando cada compra ao fornecedor, produto, quantidade, valor e unidade receptora.

**RF09 —** O sistema deve gerar automaticamente lançamentos em Contas a Pagar após o registro de uma compra, com data de vencimento e status inicial "Aberta".

**RF10 —** O sistema deve permitir o acompanhamento de Contas a Pagar e Contas a Receber, com consulta e filtro por status (Aberta, Paga/Recebida, Atrasada) e atualização automática de status vencidos.

**RF11 —** O sistema deve permitir o cadastro, edição e inativação de produtos no catálogo, com validação de código de barras único e configuração de nível mínimo de estoque.

**RF12 —** O sistema deve permitir a transferência de estoque de um produto entre duas unidades distintas, registrando saída na origem e entrada no destino de forma simultânea.

---

## 4. Requisitos Não Funcionais (mínimo: 4)

**RNF01 — Desempenho:** Consultas de produtos e verificações de estoque devem retornar resultados em no máximo 2 segundos, mesmo sob acesso simultâneo de múltiplas unidades e atendentes.

**RNF02 — Segurança:** Todos os acessos devem ser autenticados com login e senha. Dados financeiros e de receitas médicas devem ser protegidos por controle de perfil de acesso e tráfego criptografado (HTTPS/TLS). Nenhum usuário pode executar operações além das permitidas pelo seu perfil.

**RNF03 — Disponibilidade:** O sistema deve estar disponível 99,5% do tempo durante o horário comercial das unidades (6h–22h), com janelas de manutenção planejadas e comunicadas previamente fora desse período.

**RNF04 — Usabilidade:** A interface do balcão deve ser otimizada para agilidade, permitindo o registro de uma venda completa em no máximo 5 interações principais, sem necessidade de treinamento técnico avançado por parte do atendente.

**RNF05 — Rastreabilidade:** Toda operação que altere estoque, Contas a Pagar ou Contas a Receber deve ser registrada em log de auditoria com identificação do usuário, data/hora e valores anterior e posterior à alteração.

**RNF06 — Escalabilidade:** O sistema deve suportar a adição de novas unidades de farmácia sem necessidade de reestruturação da base de dados ou da arquitetura de serviços.

---

## 5. Casos de Uso (mínimo: 10)

### Diagrama de Casos de Uso

```
╔══════════════════════════════════════════════════════════════════════╗
║         Sistema Integrado de Gestão de Farmácia "Saúde & Vida"       ║ 
║                                                                      ║
║  ┌─────────────────────────────────────────────────────────────┐     ║
║  │                                                             │     ║
║  │   (UC01) Realizar Venda                                     │     ║
║  │       │ <<include>> ──────────► (UC02) Verificar Estoque    │     ║
║  │       │ <<include>> ──────────► (UC03) Identificar Cliente  │     ║
║  │       ▲ <<extend>>  ───────────  (UC04) Registrar Venda     │     ║
║  │       ▲ <<extend>>  ───────────  (UC05) Validar Receita     │     ║
║  │       ▲ <<extend>>  ───────────  (UC014) Emitir Comprovante │     ║
║  │                                                             │     ║
║  │   (UC06) Registrar Compra                                   │     ║
║  │       │ <<include>> ──────────► (UC07) Atualizar Estoque    │     ║
║  │                                         ▲                   │     ║
║  │   (UC13) Transferir Estoque              │                  │     ║
║  │       │ <<include>> ─────────────────────┘                  │     ║
║  │                                                             │     ║
║  │   (UC08) Gerenciar Produtos                                 │     ║
║  │   (UC09) Gerenciar Contas a Pagar                           │     ║
║  │   (UC10) Gerenciar Contas a Receber                         │     ║
║  │   (UC11) Gerar Relatórios Gerenciais                        │     ║
║  │   (UC12) Gerenciar Usuários e Permissões                    │     ║
║  │                                                             │     ║
║  └─────────────────────────────────────────────────────────────┘     ║
║                                                                      ║
║  Atores:                                                             ║
║    Atendente     → UC01, UC03                                        ║
║    Farmacêutico  → UC05                                              ║
║    Gerente       → UC06, UC08, UC11, UC13                            ║
║    Financeiro    → UC09, UC10, UC11                                  ║
║    Administrador → UC12                                              ║
║                                                                      ║
║  <<include>>: UC01→UC02 | UC01→UC03 | UC06→UC07 | UC13→UC07          ║
║  <<extend>>:  UC04──►UC01 | UC05──►UC01  | UC14──►UC01               ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

## 6. Documentação dos Casos de Uso

---

### UC01 — Realizar Venda

**Ator(es):** Atendente  
**Descrição:** Registra a venda de produtos ao cliente, verificando estoque, calculando valores e emitindo comprovante ao final.  
**Pré-condições:** Atendente autenticado no sistema; ao menos um produto ativo cadastrado no catálogo.  
**Pós-condições:** Venda registrada; estoque atualizado; comprovante emitido ao cliente.

#### Fluxo Principal

1. Atendente inicia uma nova venda no sistema.
2. Sistema solicita identificação do cliente. *(include → UC03)*
3. Atendente busca produto por nome, código de barras ou fabricante.
4. Sistema exibe produto com preço de venda e disponibilidade em estoque. *(include → UC02)*
5. Atendente informa a quantidade desejada.
6. Sistema verifica estoque e adiciona o item à venda com subtotal calculado.
7. Atendente repete os passos 3–6 para cada produto adicional.
8. Atendente seleciona a forma de pagamento (à vista ou a prazo).
9. Sistema registra a venda, atualiza o estoque e emite o comprovante.

#### Fluxos Alternativos / Exceções

- **FA01 —** Estoque insuficiente (passo 6): sistema exibe alerta "Quantidade indisponível" e impede a adição do item. Atendente pode ajustar a quantidade ou remover o item.
- **FA02 —** Produto controlado (passo 4): sistema identifica a exigência de receita e aciona a validação. *(extend → UC05)*
- **FA03 —** Pagamento a prazo (passo 8): sistema aciona o registro em Contas a Receber. *(extend → UC04)*
- **FA04 —** Produto não encontrado (passo 3): sistema exibe mensagem "Produto não cadastrado". Atendente pode refazer a busca.

#### Relacionamentos

- **Include:** UC02 (Verificar Estoque), UC03 (Identificar Cliente)
- **Extend:** UC04 (Registrar Venda a Prazo), UC05 (Validar Receita Médica)

#### Diagrama de Atividades — UC01

```
[Atendente]                  [Sistema]                    [Farmacêutico]
     |                           |                               |
     |── Inicia nova venda ─────►|                               |
     |                           |── (UC03) Identificar Cliente  |
     |◄── Cliente vinculado ─────|                               |
     |── Busca produto ─────────►|                               |
     |                           |── Consulta catálogo           |
     |                           |── (UC02) Verifica estoque     |
     |◄── Exibe produto/saldo ───|                               |
     |── Informa quantidade ────►|                               |
     |                           |── Item controlado?            |
     |                           |   [Sim] ─────────────────────►|
     |                           |         (UC05) Valida receita |
     |                           |◄── Aprovado / Rejeitado ──────|
     |                           |── Estoque suficiente?         |
     |                           |   [Não] ─ Alerta (FA01) ─────►| volta p/ busca
     |                           |   [Sim] ─ Adiciona item       |
     |── Mais itens? ───────────►|                               |
     |   [Sim] ─────────────────── volta ao passo de busca       |
     |   [Não]                   |                               |
     |── Seleciona pagamento ───►|                               |
     |                           |── A prazo? [Sim] ─ (UC04)     |
     |                           |── Registra venda              |
     |                           |── Atualiza estoque (UC07)     |
     |◄── Emite comprovante ─────|                               |
     |                           |                               |
                        [FIM]
```

---

### UC02 — Verificar Estoque

**Ator(es):** Sistema (invocado automaticamente por UC01 e UC13)  
**Descrição:** Consulta o saldo disponível de um produto em uma unidade específica e verifica se está acima do nível mínimo.  
**Pré-condições:** Produto selecionado; unidade da farmácia identificada.  
**Pós-condições:** Quantidade disponível retornada ao caso de uso chamador; alerta emitido ao gerente se abaixo do mínimo.

#### Fluxo Principal

1. Sistema recebe produto e unidade como parâmetros.
2. Sistema consulta o saldo em estoque daquela unidade.
3. Sistema retorna a quantidade disponível ao caso de uso chamador.
4. Sistema verifica se quantidade ≤ nível mínimo configurado.
5. Se sim, sistema dispara alerta ao gerente da unidade.

#### Fluxos Alternativos / Exceções

- **FA01 —** Quantidade zero: sistema retorna saldo zero; o caso de uso chamador trata a impossibilidade de venda.
- **FA02 —** Produto sem nível mínimo configurado: sistema ignora a verificação de alerta e retorna apenas o saldo.

#### Relacionamentos

- **Include:** nenhum
- **Extend:** nenhum *(este UC é incluído por UC01 e UC13)*

#### Diagrama de Atividades — UC02

```
[Sistema]
    |
    |── Recebe: produto + unidade
    |── Consulta saldo no banco de dados
    |── Saldo > 0?
    |   [Não] ── Retorna INDISPONÍVEL ao chamador ──────────────► [FIM]
    |   [Sim] ── Retorna quantidade disponível
    |── Nível mínimo configurado?
    |   [Sim] ── Saldo ≤ nível mínimo?
    |            [Sim] ── Emite alerta ao Gerente
    |            [Não] ── (segue)
    |   [Não] ── (segue)
    |── Retorna resultado ao chamador
    |
             [FIM]
```

---

### UC03 — Identificar Cliente

**Ator(es):** Atendente  
**Descrição:** Localiza ou cadastra o cliente durante o atendimento e o vincula à venda em andamento.  
**Pré-condições:** Venda em andamento; sistema com módulo de clientes ativo.  
**Pós-condições:** Cliente vinculado à venda, ou venda marcada como "avulsa".

#### Fluxo Principal

1. Sistema apresenta campo de busca de cliente.
2. Atendente busca por nome, CPF ou telefone.
3. Sistema localiza o cliente e exibe seus dados.
4. Atendente confirma a seleção.
5. Sistema vincula o cliente à venda.

#### Fluxos Alternativos / Exceções

- **FA01 —** Cliente não encontrado: sistema oferece opção de cadastro rápido. Atendente preenche nome, CPF e telefone. Sistema salva e vincula à venda.
- **FA02 —** Atendente opta por não identificar: venda registrada como "avulsa" (permitido apenas para pagamento à vista — RN10).

#### Relacionamentos

- **Include:** nenhum
- **Extend:** nenhum *(este UC é incluído por UC01)*

#### Diagrama de Atividades — UC03

```
[Atendente]                  [Sistema]
     |                           |
     |── Busca cliente ─────────►|
     |                           |── Pesquisa no cadastro
     |                           |── Encontrado?
     |                           |   [Sim] ── Exibe dados do cliente
     |◄── Dados do cliente ──────|
     |── Confirma seleção ───────►|
     |                           |── Vincula cliente à venda ──────────► [FIM]
     |                           |
     |                           |   [Não] ── Exibe opções
     |◄── "Cadastrar ou avulsa?" ─|
     |── Opção: Cadastrar ───────►|
     |   Preenche dados           |── Salva novo cliente
     |                           |── Vincula à venda ────────────────► [FIM]
     |── Opção: Venda avulsa ────►|── Registra como avulsa ──────────► [FIM]
```

---

### UC04 — Registrar Venda a Prazo *(extend de UC01)*

**Ator(es):** Atendente  
**Descrição:** Estende a venda comum quando o cliente opta por pagamento a prazo, gerando automaticamente um lançamento em Contas a Receber.  
**Pré-condições:** Venda em andamento com itens adicionados; cliente identificado com cadastro completo; forma de pagamento "a prazo" selecionada.  
**Pós-condições:** Lançamento gerado em Contas a Receber com status "Aberta".

#### Fluxo Principal

1. Atendente seleciona "Pagamento a prazo".
2. Sistema verifica se o cliente está identificado com cadastro completo.
3. Sistema solicita data de vencimento (e número de parcelas, se aplicável).
4. Atendente informa os dados.
5. Sistema gera lançamento em Contas a Receber vinculado ao cliente e à venda.
6. Sistema confirma o registro e retorna ao fluxo principal de UC01.

#### Fluxos Alternativos / Exceções

- **FA01 —** Cliente sem cadastro completo (passo 2): sistema exige complemento do cadastro antes de prosseguir.
- **FA02 —** Venda avulsa com pagamento a prazo: sistema bloqueia e exibe "Pagamento a prazo requer cliente identificado" (RN10).

#### Relacionamentos

- **Include:** nenhum
- **Extend:** estende UC01

#### Diagrama de Atividades — UC04

```
[Atendente]                  [Sistema]
     |                           |
     |── Seleciona "A prazo" ───►|
     |                           |── Cliente identificado?
     |                           |   [Não] ── Bloqueia (FA02) ─────────► [FIM]
     |                           |── Cadastro completo?
     |                           |   [Não] ── Exige complemento (FA01)
     |◄── Solicita dados ────────|
     |── Informa vencimento/parcelas►|
     |                           |── Gera lançamento em C. a Receber
     |                           |── Status = "Aberta"
     |◄── Confirmação ───────────|
     |                           |── Retorna ao fluxo de UC01
     |                           |
                        [FIM]
```

---

### UC05 — Validar Receita Médica *(extend de UC01)*

**Ator(es):** Farmacêutico  
**Descrição:** Estende a venda quando um medicamento controlado é adicionado, exigindo análise e aprovação de receita pelo farmacêutico.  
**Pré-condições:** Item de medicamento controlado selecionado na venda; receita médica apresentada pelo cliente.  
**Pós-condições:** Receita registrada e validada no sistema; item liberado ou bloqueado na venda.

#### Fluxo Principal

1. Sistema identifica que o produto adicionado é medicamento controlado.
2. Sistema notifica o farmacêutico responsável pela unidade.
3. Farmacêutico analisa a receita (CRM do médico, data de emissão, dosagem, validade).
4. Farmacêutico registra os dados da receita no sistema.
5. Farmacêutico aprova a venda do item.
6. Sistema libera o item para inclusão na venda e retorna ao fluxo de UC01.

#### Fluxos Alternativos / Exceções

- **FA01 —** Receita inválida ou vencida (passo 3): farmacêutico rejeita. Sistema remove o item da venda e registra a tentativa.
- **FA02 —** Farmacêutico ausente: venda do item controlado é bloqueada até que haja farmacêutico disponível.

#### Relacionamentos

- **Include:** nenhum
- **Extend:** estende UC01

#### Diagrama de Atividades — UC05

```
[Sistema]                    [Farmacêutico]
     |                               |
     |── Detecta item controlado     |
     |── Notifica farmacêutico ─────►|
     |                               |── Farmacêutico disponível?
     |                               |   [Não] ── Bloqueia item (FA02) ──► [FIM]
     |                               |── Analisa receita
     |                               |── Receita válida?
     |                               |   [Não] ── Rejeita
     |◄── Registra rejeição ─────────|── Sistema remove item da venda ──► [FIM]
     |                               |   [Sim] ── Registra dados da receita
     |◄── Aprovação ─────────────────|
     |── Libera item na venda        |
     |── Retorna ao fluxo de UC01    |
     |                               |
                          [FIM]
```

---

### UC06 — Registrar Compra de Fornecedor

**Ator(es):** Gerente  
**Descrição:** Registra a aquisição de produtos junto a um fornecedor, atualizando o estoque da unidade e gerando lançamento em Contas a Pagar.  
**Pré-condições:** Gerente autenticado; fornecedor e produtos cadastrados no sistema.  
**Pós-condições:** Compra registrada; estoque da unidade atualizado; lançamento gerado em Contas a Pagar com status "Aberta".

#### Fluxo Principal

1. Gerente acessa o módulo de compras.
2. Gerente seleciona o fornecedor.
3. Gerente adiciona produtos, informando quantidade e valor unitário de cada item.
4. Gerente informa a data da compra e a data de vencimento do pagamento.
5. Sistema calcula o valor total da compra.
6. Gerente confirma a compra.
7. Sistema atualiza o estoque da unidade receptora. *(include → UC07)*
8. Sistema gera lançamento em Contas a Pagar com status "Aberta".

#### Fluxos Alternativos / Exceções

- **FA01 —** Produto não cadastrado (passo 3): sistema exibe erro e orienta o gerente a cadastrar o produto antes de prosseguir.
- **FA02 —** Fornecedor inativo: sistema bloqueia o registro e exibe mensagem de aviso.

#### Relacionamentos

- **Include:** UC07 (Atualizar Estoque)
- **Extend:** nenhum

#### Diagrama de Atividades — UC06

```
[Gerente]                    [Sistema]
     |                           |
     |── Acessa módulo compras ─►|
     |── Seleciona fornecedor ──►|── Fornecedor ativo?
     |                           |   [Não] ── Bloqueia (FA02) ──────────► [FIM]
     |── Adiciona produtos ─────►|── Produto cadastrado?
     |   (qtd + valor unit.)     |   [Não] ── Exibe erro (FA01)
     |── Informa datas ─────────►|
     |                           |── Calcula valor total
     |── Confirma compra ────────►|
     |                           |── (UC07) Atualiza estoque
     |                           |── Gera lançamento Contas a Pagar
     |                           |── Status = "Aberta"
     |◄── Confirmação ───────────|
     |                           |
                        [FIM]
```

---

### UC07 — Atualizar Estoque

**Ator(es):** Sistema (invocado automaticamente)  
**Descrição:** Aplica a variação de quantidade no estoque de um produto em uma unidade, com log de auditoria e verificação de nível mínimo.  
**Pré-condições:** Operação de origem concluída (venda, compra, devolução, transferência ou perda); produto e unidade identificados.  
**Pós-condições:** Saldo em estoque atualizado; log de auditoria registrado; alerta emitido se abaixo do mínimo.

#### Fluxo Principal

1. Sistema recebe tipo de operação, produto, unidade e quantidade (positiva para entrada, negativa para saída).
2. Sistema calcula o novo saldo.
3. Sistema salva o novo saldo no banco de dados.
4. Sistema registra log de auditoria com usuário, data/hora e valores anterior e posterior.
5. Sistema verifica se novo saldo ≤ nível mínimo e emite alerta se necessário.
6. Sistema retorna confirmação ao caso de uso chamador.

#### Fluxos Alternativos / Exceções

- **FA01 —** Novo saldo resultaria negativo (passo 2): sistema bloqueia a operação, não persiste nenhuma alteração e notifica o chamador com erro "Saldo insuficiente".

#### Relacionamentos

- **Include:** nenhum
- **Extend:** nenhum *(este UC é incluído por UC06 e UC13)*

#### Diagrama de Atividades — UC07

```
[Sistema]
    |
    |── Recebe: tipo operação, produto, unidade, quantidade (±)
    |── Busca saldo atual
    |── Calcula novo saldo
    |── Novo saldo < 0?
    |   [Sim] ── Bloqueia operação
    |           ── Notifica chamador "Saldo insuficiente" ────────► [FIM]
    |   [Não] ── Salva novo saldo no banco
    |── Registra log de auditoria (usuário, data/hora, antes, depois)
    |── Novo saldo ≤ nível mínimo?
    |   [Sim] ── Emite alerta ao Gerente
    |   [Não] ── (segue)
    |── Retorna SUCESSO ao chamador
    |
             [FIM]
```

---

### UC08 — Gerenciar Produtos

**Ator(es):** Gerente  
**Descrição:** Permite ao gerente manter o catálogo de produtos, incluindo cadastro, edição e inativação.  
**Pré-condições:** Gerente autenticado com permissão de gestão de catálogo.  
**Pós-condições:** Produto criado, atualizado ou inativado no catálogo do sistema.

#### Fluxo Principal

1. Gerente acessa o módulo de produtos.
2. Gerente escolhe a operação desejada: cadastrar, editar ou inativar.
3. **Cadastrar:** gerente preenche descrição, código de barras, fabricante, preço de venda, unidade de medida e nível mínimo de estoque.
4. **Editar:** gerente localiza o produto e atualiza os campos desejados.
5. **Inativar:** gerente seleciona o produto e confirma a inativação.
6. Sistema valida os dados e salva as alterações.

#### Fluxos Alternativos / Exceções

- **FA01 —** Código de barras duplicado (cadastro): sistema rejeita e exibe mensagem de erro, solicitando correção.
- **FA02 —** Inativar produto com estoque positivo: sistema exige confirmação adicional com justificativa antes de prosseguir.

#### Relacionamentos

- **Include:** nenhum
- **Extend:** nenhum

#### Diagrama de Atividades — UC08

```
[Gerente]                    [Sistema]
     |                           |
     |── Acessa módulo produtos ►|
     |── Escolhe operação:       |
     |                           |
     |   [CADASTRAR]             |
     |── Preenche campos ───────►|── Código de barras duplicado?
     |                           |   [Sim] ── Rejeita, exibe erro (FA01) ──► [FIM]
     |                           |── Salva produto ───────────────────────► [FIM]
     |                           |
     |   [EDITAR]                |
     |── Localiza produto ──────►|── Exibe dados atuais
     |── Altera campos ─────────►|── Valida e salva ──────────────────► [FIM]
     |                           |
     |   [INATIVAR]              |
     |── Seleciona produto ─────►|── Estoque > 0?
     |                           |   [Sim] ── Exige confirmação + justificativa (FA02)
     |── Confirma ───────────────►|── Inativa produto ──────────────────► [FIM]
```

---

### UC09 — Gerenciar Contas a Pagar

**Ator(es):** Financeiro  
**Descrição:** Permite ao setor financeiro consultar, registrar e quitar lançamentos de Contas a Pagar, com atualização automática de status.  
**Pré-condições:** Usuário com perfil Financeiro autenticado.  
**Pós-condições:** Lançamento registrado, atualizado ou quitado; status refletido corretamente.

#### Fluxo Principal

1. Financeiro acessa o módulo de Contas a Pagar.
2. Sistema exibe painel com lançamentos por status (Aberta, Paga, Atrasada) e atualiza automaticamente os vencidos.
3. Financeiro seleciona um lançamento para registrar pagamento.
4. Financeiro informa data e valor pago.
5. Sistema verifica se o pagamento é integral.
6. Sistema atualiza o status para "Paga" e registra a data de pagamento.

#### Fluxos Alternativos / Exceções

- **FA01 —** Pagamento parcial (passo 5): sistema registra o valor pago, calcula saldo residual e mantém o lançamento com status "Aberta" até quitação total.
- **FA02 —** Registro manual de conta (despesa, imposto, serviço): financeiro preenche descrição, valor, vencimento e beneficiário. Sistema salva com status "Aberta".

#### Relacionamentos

- **Include:** nenhum
- **Extend:** nenhum

#### Diagrama de Atividades — UC09

```
[Financeiro]                 [Sistema]
     |                           |
     |── Acessa Contas a Pagar ─►|
     |                           |── Atualiza vencidas → "Atrasada"
     |                           |── Exibe painel por status
     |── Seleciona lançamento ──►|── Exibe detalhes
     |── Informa pagamento ─────►|
     |   (data + valor pago)     |── Pagamento integral?
     |                           |   [Sim] ── Status = "Paga"
     |                           |           Registra data ───────────► [FIM]
     |                           |   [Não] ── Registra valor parcial
     |                           |           Mantém status "Aberta" ──► [FIM]
```

---

### UC10 — Gerenciar Contas a Receber

**Ator(es):** Financeiro  
**Descrição:** Permite ao setor financeiro consultar e registrar recebimentos de lançamentos em Contas a Receber, com atualização automática de status.  
**Pré-condições:** Usuário com perfil Financeiro autenticado.  
**Pós-condições:** Lançamento atualizado ou quitado; status refletido corretamente.

#### Fluxo Principal

1. Financeiro acessa o módulo de Contas a Receber.
2. Sistema exibe painel com lançamentos por status (Aberta, Recebida, Atrasada) e atualiza automaticamente os vencidos.
3. Financeiro seleciona um lançamento para registrar recebimento.
4. Financeiro informa data e valor recebido.
5. Sistema verifica se o recebimento é integral.
6. Sistema atualiza o status para "Recebida" e registra a data de recebimento.

#### Fluxos Alternativos / Exceções

- **FA01 —** Recebimento parcial (passo 5): sistema registra o valor recebido, calcula saldo residual e mantém o lançamento com status "Aberta" até quitação total.

#### Relacionamentos

- **Include:** nenhum
- **Extend:** nenhum

#### Diagrama de Atividades — UC10

```
[Financeiro]                 [Sistema]
     |                           |
     |── Acessa C. a Receber ───►|
     |                           |── Atualiza vencidas → "Atrasada"
     |                           |── Exibe painel por status
     |── Seleciona lançamento ──►|── Exibe detalhes
     |── Informa recebimento ───►|
     |   (data + valor recebido) |── Recebimento integral?
     |                           |   [Sim] ── Status = "Recebida"
     |                           |           Registra data ───────────► [FIM]
     |                           |   [Não] ── Registra valor parcial
     |                           |           Mantém status "Aberta" ──► [FIM]
```

---

### UC11 — Gerar Relatórios Gerenciais

**Ator(es):** Gerente, Financeiro  
**Descrição:** Permite a geração de relatórios operacionais e financeiros para apoio à decisão gerencial e auditoria interna.  
**Pré-condições:** Usuário com permissão de relatórios autenticado.  
**Pós-condições:** Relatório gerado e disponível para visualização ou exportação.

#### Fluxo Principal

1. Usuário acessa o módulo de relatórios.
2. Usuário seleciona o tipo de relatório desejado.
3. Usuário informa os filtros pertinentes (período, unidade, fornecedor etc.).
4. Sistema processa a consulta e exibe o relatório na tela.
5. Usuário pode exportar o relatório em PDF ou CSV.

#### Tipos de relatório disponíveis

- Produtos mais vendidos
- Estoque por unidade
- Vendas totais por dia, semana e mês
- Total comprado por fornecedor
- Contas a pagar/receber em aberto ou vencidas
- Produtos comprados mas ainda não estocados
- Produtos que nunca foram vendidos

#### Fluxos Alternativos / Exceções

- **FA01 —** Nenhum dado no filtro selecionado: sistema exibe "Nenhum resultado encontrado para os filtros informados."
- **FA02 —** Exportação: sistema gera arquivo e disponibiliza link de download. Se falhar, exibe mensagem de erro.

#### Relacionamentos

- **Include:** nenhum
- **Extend:** nenhum

#### Diagrama de Atividades — UC11

```
[Gerente/Financeiro]         [Sistema]
     |                           |
     |── Acessa relatórios ─────►|
     |── Seleciona tipo ─────────►|
     |── Informa filtros ────────►|
     |                           |── Processa consulta
     |                           |── Dados encontrados?
     |                           |   [Não] ── Exibe mensagem (FA01) ───► [FIM]
     |                           |   [Sim] ── Exibe relatório na tela
     |◄── Resultado na tela ─────|
     |── Exportar? ──────────────►|
     |   [Sim]                    |── Gera arquivo PDF/CSV
     |◄── Link de download ──────|────────────────────────────────────► [FIM]
     |   [Não] ──────────────────────────────────────────────────────► [FIM]
```

---

### UC12 — Gerenciar Usuários e Permissões

**Ator(es):** Administrador  
**Descrição:** Permite ao administrador criar, editar e inativar usuários do sistema, definindo seus perfis e permissões de acesso.  
**Pré-condições:** Administrador autenticado.  
**Pós-condições:** Usuário criado, atualizado ou inativado; permissões aplicadas imediatamente.

#### Fluxo Principal

1. Administrador acessa o módulo de usuários.
2. Administrador escolhe a operação: criar, editar ou inativar.
3. **Criar:** administrador preenche nome, login, senha temporária e perfil (Atendente, Farmacêutico, Gerente, Financeiro ou Administrador).
4. **Editar:** administrador localiza o usuário e atualiza dados ou perfil.
5. **Inativar:** administrador seleciona o usuário e confirma.
6. Sistema salva e aplica as permissões imediatamente.

#### Fluxos Alternativos / Exceções

- **FA01 —** Login duplicado (criação): sistema rejeita e solicita outro login.
- **FA02 —** Tentativa de inativar o único administrador ativo: sistema bloqueia a operação e exibe mensagem de aviso.

#### Relacionamentos

- **Include:** nenhum
- **Extend:** nenhum

#### Diagrama de Atividades — UC12

```
[Administrador]              [Sistema]
     |                           |
     |── Acessa módulo usuários ►|
     |── Escolhe operação:       |
     |                           |
     |   [CRIAR]                 |
     |── Preenche dados/perfil ─►|── Login duplicado?
     |                           |   [Sim] ── Rejeita (FA01) ──────────► [FIM]
     |                           |── Salva e aplica permissões ────────► [FIM]
     |                           |
     |   [EDITAR]                |
     |── Localiza usuário ──────►|── Exibe dados
     |── Altera dados/perfil ───►|── Salva e aplica permissões ────────► [FIM]
     |                           |
     |   [INATIVAR]              |
     |── Seleciona usuário ─────►|── Único admin ativo?
     |                           |   [Sim] ── Bloqueia (FA02) ─────────► [FIM]
     |── Confirma ───────────────►|── Inativa usuário ─────────────────► [FIM]
```

---

### UC13 — Transferir Estoque entre Unidades

**Ator(es):** Gerente  
**Descrição:** Registra a movimentação de um produto de uma unidade de farmácia para outra, debitando na origem e creditando no destino de forma atômica.  
**Pré-condições:** Gerente autenticado; produto com saldo positivo na unidade de origem; unidades de origem e destino distintas.  
**Pós-condições:** Estoque decrementado na origem e incrementado no destino; log de transferência registrado.

#### Fluxo Principal

1. Gerente acessa o módulo de transferências.
2. Gerente seleciona o produto, a unidade de origem e a unidade de destino.
3. Gerente informa a quantidade a transferir.
4. Sistema verifica saldo disponível na origem. *(include → UC07)*
5. Sistema aplica débito na origem e crédito no destino de forma atômica. *(include → UC07)*
6. Sistema registra a transferência com data, usuário e quantidades movimentadas.

#### Fluxos Alternativos / Exceções

- **FA01 —** Saldo insuficiente na origem (passo 4): sistema bloqueia a operação e exibe alerta com saldo atual disponível.
- **FA02 —** Origem igual ao destino (passo 2): sistema rejeita imediatamente com mensagem "Unidades de origem e destino devem ser diferentes."

#### Relacionamentos

- **Include:** UC07 (Atualizar Estoque) — aplicado duas vezes: débito na origem e crédito no destino
- **Extend:** nenhum

#### Diagrama de Atividades — UC13

```
[Gerente]                    [Sistema]
     |                           |
     |── Acessa transferências ─►|
     |── Seleciona produto ─────►|
     |── Seleciona origem/destino►|── Origem = Destino?
     |                           |   [Sim] ── Rejeita (FA02) ──────────► [FIM]
     |── Informa quantidade ─────►|
     |                           |── (UC07) Verifica saldo na origem
     |                           |── Saldo suficiente?
     |                           |   [Não] ── Bloqueia (FA01) ─────────► [FIM]
     |                           |── (UC07) Debita da origem
     |                           |── (UC07) Credita no destino
     |                           |── Registra log de transferência
     |◄── Confirmação ───────────|
     |                           |
                        [FIM]
```

---

### UC14 — Emitir Comprovante de Venda 

**Ator(es):** Sistema  
**Descrição:** Gera e disponibiliza o comprovante da venda ao final da operação, contendo os dados da transação.  
**Pré-condições:** Venda concluída com sucesso..  
**Pós-condições:** Comprovante gerado e disponibilizado para impressão ou envio digital.

#### Fluxo Principal

1. Sistema finaliza o registro da venda.
2. Sistema compila os dados da venda (itens, valores, cliente, forma de pagamento).
3. Sistema gera o comprovante.
4. Sistema disponibiliza para impressão ou envio digital.
5. Fluxo retorna ao UC01. *(extend → UC01)*


#### Fluxos Alternativos / Exceções

- **FA01 —** Falha na geração: sistema exibe erro e permite nova tentativa.
- **FA02 —** Cliente recusa comprovante: sistema registra a venda normalmente sem emissão."

#### Relacionamentos

- **Include:** nenhum
- **Extend:** estende UC01

#### Diagrama de Atividades — UC14

```
[Sistema]                    [Cliente]
     |                           |
     |── Venda finalizada        |
     |── Compila dados da venda  |
     |── Gera comprovante        |
     |── Disponibiliza comprovante ─────────►|
     |                           |── Aceita comprovante?
     |                           |   [Não] ── Recusa (FA02)
     |                           |   [Sim] ── Visualiza/Imprime
     |◄──────────────────────────|
     |                           |
                      [FIM]
```

---

*Fim da modelagem — Sistema Integrado de Gestão de Farmácia "Saúde & Vida"*
