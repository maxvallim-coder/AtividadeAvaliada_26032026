# Avaliação - Engenharia de Software
**Sistema Integrado de Gestão de Farmácia - MVP Definido pelo Estudante**

Aluno: Renan Augusto Cristi Avelar
RA: 24000603
Data: 26/Março/2026

---

# 1. Definição do MVP

O MVP cobre o processo central de venda, desde a identificação ou cadastro do cliente até a emissão do comprovante, incluindo verificação e atualização de estoque, tratamento de estoque insuficiente, registro de vendas a prazo em contas a receber, e o fluxo de compra de fornecedor com atualização de estoque e lançamento em contas a pagar.

### Dentro do MVP
- Identificação e cadastro de clientes
- Consulta de produtos (nome, código de barras, fabricante)
- Verificação de estoque por unidade
- Registro de venda (à vista e a prazo)
- Emissão de comprovante de venda
- Registro de compra de fornecedor
- Atualização automática de estoque
- Lançamento em contas a pagar (compras) e contas a receber (vendas a prazo)
- Consulta de contas a pagar e a receber

### Fora do MVP
- Relatórios estratégicos e indicadores de desempenho
- Transferência de estoque entre unidades
- Gestão de usuários e permissões
- Integração com convênios
- Devolução e perda de produtos
- Validação de receitas controladas pelo farmacêutico

### Justificativa
O núcleo operacional de qualquer farmácia é o ciclo **compra → estoque → venda → financeiro**. Ao cobrir esse ciclo completamente, o MVP entrega valor imediato ao negócio e valida a integração entre os módulos mais críticos antes de expandir para relatórios e administração de usuários.

---

# 2. Regras de Negócio (mínimo: 5)

**RN01 — Venda bloqueada sem estoque disponível**
Um produto não pode ser vendido se a quantidade disponível no estoque da unidade for zero ou inferior à quantidade solicitada pelo cliente. O sistema deve bloquear a operação e informar o atendente.

**RN02 — Venda a prazo gera lançamento em contas a receber**
Toda venda finalizada com forma de pagamento "a prazo" deve gerar automaticamente um registro em contas a receber, com valor, data de vencimento e status inicial "Aberta".

**RN03 — Compra de fornecedor gera lançamento em contas a pagar**
Ao registrar uma compra de fornecedor, o sistema deve criar automaticamente um lançamento em contas a pagar com valor total, data de vencimento e status inicial "Aberta".

**RN04 — Estoque atualizado automaticamente após movimentação**
Qualquer venda confirmada ou compra registrada deve atualizar o saldo de estoque da unidade de forma imediata e automática, sem intervenção manual.

**RN05 — Alerta de estoque mínimo**
Quando o saldo de um produto em uma unidade atingir ou ficar abaixo do nível mínimo cadastrado, o sistema deve emitir um alerta visível ao gerente responsável pela unidade.

**RN06 — Comprovante obrigatório ao final de toda venda**
Toda venda finalizada com sucesso deve gerar um comprovante contendo: data, hora, itens, quantidades, valores unitários, valor total e forma de pagamento.

**RN07 — Cliente pode ser identificado ou vendido de forma anônima**
O cadastro de cliente é obrigatório apenas para vendas a prazo. Vendas à vista podem ser realizadas sem identificação do cliente.

---

# 3. Requisitos Funcionais (mínimo: 8)

**RF01 — Registrar venda**
O sistema deve permitir ao atendente registrar uma venda informando cliente (opcional para à vista), produtos, quantidades e forma de pagamento.

**RF02 — Consultar produto**
O sistema deve permitir busca de produtos por nome, código de barras ou fabricante, retornando descrição, preço de venda, unidade de medida e fabricante.

**RF03 — Verificar disponibilidade de estoque**
Antes de confirmar qualquer venda, o sistema deve verificar se a quantidade solicitada está disponível no estoque da unidade em uso.

**RF04 — Cadastrar e identificar cliente**
O sistema deve permitir cadastrar um novo cliente ou identificar um já existente pelo nome ou CPF durante o processo de venda.

**RF05 — Emitir comprovante de venda**
Ao finalizar uma venda, o sistema deve gerar e exibir um comprovante com todos os detalhes da operação.

**RF06 — Registrar venda a prazo em contas a receber**
Quando a forma de pagamento for "a prazo", o sistema deve registrar automaticamente o valor em contas a receber com data de vencimento definida.

**RF07 — Registrar compra de fornecedor**
O sistema deve permitir ao gerente registrar uma compra informando fornecedor, produto, quantidade, valor total, data e unidade receptora.

**RF08 — Atualizar estoque automaticamente**
Após confirmação de venda ou compra, o sistema deve atualizar o saldo de estoque da unidade correspondente de forma automática.

**RF09 — Emitir alerta de estoque mínimo**
O sistema deve monitorar os saldos de estoque e emitir alertas quando um produto atingir ou ficar abaixo do nível mínimo configurado.

**RF10 — Consultar contas a pagar e a receber**
O sistema deve permitir ao setor financeiro consultar lançamentos filtrando por status (Aberta, Paga/Recebida, Atrasada) e por intervalo de datas.

**RF11 — Registrar compra em contas a pagar**
Ao registrar uma compra de fornecedor, o sistema deve criar automaticamente o lançamento correspondente em contas a pagar.

---

# 4. Requisitos Não Funcionais (mínimo: 4)

**RNF01 — Disponibilidade**
O sistema deve estar disponível 99,5% do tempo em dias úteis, com janelas de manutenção programadas fora do horário de funcionamento das unidades.

**RNF02 — Desempenho**
Consultas de produtos e verificações de estoque devem retornar resultado em até 3 segundos sob carga normal de operação.

**RNF03 — Segurança e controle de acesso**
O acesso às funcionalidades deve ser controlado por perfil de usuário (RBAC). Dados financeiros e de clientes devem ser armazenados com criptografia em repouso.

**RNF04 — Rastreabilidade**
Todas as operações de venda, compra e movimentação de estoque devem ser registradas em log de auditoria com usuário, data, hora e dados da operação.

**RNF05 — Usabilidade**
A interface de registro de venda deve permitir ao atendente concluir uma venda simples em até 5 interações, sem necessidade de treinamento avançado.

---

# 5. Casos de Uso (mínimo: 10)

| ID    | Nome do Caso de Uso              | Ator Principal       |
|-------|----------------------------------|----------------------|
| UC01  | Realizar Venda                   | Atendente            |
| UC02  | Consultar Produto                | Atendente            |
| UC03  | Verificar Estoque                | Sistema              |
| UC04  | Emitir Comprovante               | Sistema              |
| UC05  | Registrar Venda a Prazo          | Atendente            |
| UC06  | Tratar Estoque Insuficiente      | Sistema              |
| UC07  | Cadastrar Cliente                | Atendente            |
| UC08  | Registrar Compra de Fornecedor   | Gerente              |
| UC09  | Atualizar Estoque                | Sistema              |
| UC10  | Consultar Contas a Pagar/Receber | Financeiro           |

### Relacionamentos

| Tipo         | Origem                         | Destino                    |
|--------------|--------------------------------|----------------------------|
| `<<include>>`| UC01 - Realizar Venda          | UC02 - Consultar Produto   |
| `<<include>>`| UC01 - Realizar Venda          | UC03 - Verificar Estoque   |
| `<<include>>`| UC01 - Realizar Venda          | UC04 - Emitir Comprovante  |
| `<<include>>`| UC08 - Registrar Compra        | UC09 - Atualizar Estoque   |
| `<<extend>>` | UC05 - Registrar Venda a Prazo | UC01 - Realizar Venda      |
| `<<extend>>` | UC06 - Tratar Estoque Insuf.   | UC03 - Verificar Estoque   |
| `<<extend>>` | UC07 - Cadastrar Cliente       | UC01 - Realizar Venda      |

### Diagrama em mermaid - Casos de Uso

```mermaid
graph TD
    A((Atendente))
    G((Gerente))
    F((Financeiro))
    S((Sistema))

    subgraph "Sistema de Gestão de Farmácia"
        UC01["UC01\nRealizar Venda"]
        UC02["UC02\nConsultar Produto"]
        UC03["UC03\nVerificar Estoque"]
        UC04["UC04\nEmitir Comprovante"]
        UC05["UC05\nRegistrar Venda a Prazo"]
        UC06["UC06\nTratar Estoque Insuficiente"]
        UC07["UC07\nCadastrar Cliente"]
        UC08["UC08\nRegistrar Compra de Fornecedor"]
        UC09["UC09\nAtualizar Estoque"]
        UC10["UC10\nConsultar Contas a Pagar/Receber"]
    end

    A --> UC01
    A --> UC07
    G --> UC08
    F --> UC10

    UC01 -->|"<<include>>"| UC02
    UC01 -->|"<<include>>"| UC03
    UC01 -->|"<<include>>"| UC04
    UC08 -->|"<<include>>"| UC09

    UC05 -->|"<<extend>>"| UC01
    UC06 -->|"<<extend>>"| UC03
    UC07 -->|"<<extend>>"| UC01
```

---

# 6. Documentação dos Casos de Uso

## UC01 — Realizar Venda

**Ator(es):** Atendente
**Descrição:** Registra a venda de um ou mais produtos para um cliente, verificando estoque, calculando totais e finalizando a operação com emissão de comprovante.
**Pré-condições:** Atendente autenticado no sistema; ao menos um produto cadastrado com estoque disponível.
**Pós-condições:** Venda registrada; estoque atualizado; comprovante emitido.

### Fluxo Principal
1. Atendente inicia nova venda.
2. Sistema solicita identificação do cliente (opcional para venda à vista).
3. Atendente informa o produto desejado - **`<include>` UC02 Consultar Produto**.
4. Sistema verifica disponibilidade - **`<include>` UC03 Verificar Estoque**.
5. Atendente informa a quantidade; sistema adiciona o item ao carrinho com valor calculado.
6. Atendente repete os passos 3–5 para cada produto adicional.
7. Atendente seleciona a forma de pagamento (à vista ou a prazo).
8. Atendente confirma a venda.
9. Sistema registra a venda e emite o comprovante - **`<include>` UC04 Emitir Comprovante**.

### Fluxos Alternativos / Exceções
- **FA01 — Estoque insuficiente:** Se a quantidade solicitada for maior que o saldo disponível, o sistema aciona **`<extend>` UC06 Tratar Estoque Insuficiente** e bloqueia o item.
- **FA02 — Cliente não cadastrado:** Se o cliente não for encontrado e a venda for a prazo, o sistema aciona **`<extend>` UC07 Cadastrar Cliente** antes de prosseguir.
- **FA03 — Forma de pagamento a prazo:** Ao confirmar venda a prazo, o sistema aciona **`<extend>` UC05 Registrar Venda a Prazo**.

### Relacionamentos
- **Include:** UC02 - Consultar Produto; UC03 - Verificar Estoque; UC04 - Emitir Comprovante
- **Extend:** UC05 - Registrar Venda a Prazo; UC06 - Tratar Estoque Insuficiente; UC07 - Cadastrar Cliente

## UC01 — Diagrama de Atividade

```mermaid
flowchart TD
    A([Início]) --> B[Atendente inicia nova venda]
    B --> C{Cliente identificado?}
    C -->|Não / Venda à vista| D[Prosseguir sem cliente]
    C -->|Não / Venda a prazo| E[Cadastrar Cliente - UC07]
    C -->|Sim| F[Vincular cliente à venda]
    E --> F
    D --> G[Informar produto]
    F --> G
    G --> H[Consultar Produto - UC02]
    H --> I[Verificar Estoque - UC03]
    I --> J{Estoque suficiente?}
    J -->|Não| K[Tratar Estoque Insuficiente - UC06]
    K --> L{Adicionar outro produto?}
    J -->|Sim| M[Adicionar item ao carrinho]
    M --> L
    L -->|Sim| G
    L -->|Não| N[Selecionar forma de pagamento]
    N --> O{Pagamento a prazo?}
    O -->|Sim| P[Registrar Venda a Prazo - UC05]
    O -->|Não| Q[Confirmar venda]
    P --> Q
    Q --> R[Atualizar estoque]
    R --> S[Emitir Comprovante - UC04]
    S --> T([Fim])
```

---

## UC02 — Consultar Produto

**Ator(es):** Atendente
**Descrição:** Permite buscar produtos pelo nome, código de barras ou fabricante, retornando informações detalhadas.
**Pré-condições:** Atendente autenticado; produto cadastrado no sistema.
**Pós-condições:** Produto localizado e exibido com preço e unidade de medida.

### Fluxo Principal
1. Atendente informa o critério de busca (nome, código de barras ou fabricante).
2. Sistema realiza a consulta no banco de dados de produtos.
3. Sistema exibe a lista de produtos correspondentes com descrição, preço, unidade de medida e fabricante.
4. Atendente seleciona o produto desejado.

### Fluxos Alternativos / Exceções
- **FA01 — Produto não encontrado:** Se nenhum produto corresponder ao critério, o sistema exibe mensagem "Produto não encontrado" e solicita nova busca.
- **FA02 — Múltiplos resultados:** Se houver mais de um resultado, o sistema lista todos e aguarda seleção do atendente.

### Relacionamentos
- **Include:** Nenhum
- **Extend:** Nenhum

### Diagrama em mermaid - UC02

```mermaid
flowchart TD
    A([Início]) --> B[Atendente informa critério de busca]
    B --> C[Sistema consulta produtos]
    C --> D{Produtos encontrados?}
    D -->|Não| E[Exibir mensagem de produto não encontrado]
    E --> F[Solicitar nova busca]
    F --> B
    D -->|Sim - único| G[Exibir produto]
    D -->|Sim - múltiplos| H[Exibir lista de resultados]
    H --> I[Atendente seleciona produto]
    I --> J([Fim - produto selecionado])
    G --> J
```

---

## UC03 — Verificar Estoque

**Ator(es):** Sistema
**Descrição:** Verifica a quantidade disponível de um produto no estoque da unidade atual e determina se a quantidade solicitada pode ser atendida.
**Pré-condições:** Produto selecionado; unidade da farmácia identificada na sessão.
**Pós-condições:** Resultado de disponibilidade retornado ao processo chamador.

### Fluxo Principal
1. Sistema recebe produto selecionado e quantidade desejada.
2. Sistema consulta o saldo do produto no estoque da unidade em uso.
3. Sistema compara o saldo com a quantidade solicitada.
4. Se suficiente, retorna confirmação de disponibilidade.
5. Sistema verifica se o saldo ficará abaixo do mínimo após a operação e, se sim, agenda alerta.

### Fluxos Alternativos / Exceções
- **FA01 — Estoque insuficiente:** Se o saldo for menor que a quantidade solicitada, o sistema aciona **`<extend>` UC06 Tratar Estoque Insuficiente**.

### Relacionamentos
- **Include:** Nenhum
- **Extend:** UC06 - Tratar Estoque Insuficiente

### Diagrama de Atividades - UC03

```mermaid
flowchart TD
    A([Início]) --> B[Receber produto e quantidade desejada]
    B --> C[Consultar saldo no estoque da unidade]
    C --> D{Saldo >= quantidade solicitada?}
    D -->|Não| E[Acionar UC06 - Tratar Estoque Insuficiente]
    E --> F([Fim - indisponível])
    D -->|Sim| G[Confirmar disponibilidade]
    G --> H{Saldo pós-operação < mínimo?}
    H -->|Sim| I[Registrar alerta de estoque mínimo]
    I --> J([Fim - disponível])
    H -->|Não| J
```

---

## UC04 — Emitir Comprovante

**Ator(es):** Sistema
**Descrição:** Gera e exibe o comprovante da venda contendo todos os detalhes da operação finalizada.
**Pré-condições:** Venda confirmada e registrada com sucesso no sistema.
**Pós-condições:** Comprovante gerado e disponibilizado para impressão ou envio digital.

### Fluxo Principal
1. Sistema recebe os dados da venda confirmada.
2. Sistema compila: data, hora, itens, quantidades, preços unitários, valor total e forma de pagamento.
3. Sistema gera o comprovante no formato configurado.
4. Sistema exibe o comprovante na tela e disponibiliza opção de impressão.

### Fluxos Alternativos / Exceções
- **FA01 — Falha na impressora:** Se a impressora estiver indisponível, o sistema salva o comprovante em formato digital e notifica o atendente.

### Relacionamentos
- **Include:** Nenhum
- **Extend:** Nenhum

### Diagrama de Atividades - UC04

```mermaid
flowchart TD
    A([Início]) --> B[Receber dados da venda confirmada]
    B --> C[Compilar itens, valores e forma de pagamento]
    C --> D[Gerar comprovante]
    D --> E{Impressora disponível?}
    E -->|Sim| F[Imprimir comprovante]
    E -->|Não| G[Salvar comprovante digital]
    G --> H[Notificar atendente sobre falha na impressão]
    F --> I([Fim])
    H --> I
```

---

## UC05 — Registrar Venda a Prazo

**Ator(es):** Atendente
**Descrição:** Estende o processo de venda, registrando o valor total em contas a receber com data de vencimento e status "Aberta".
**Pré-condições:** Venda em andamento com forma de pagamento "a prazo"; cliente identificado e cadastrado.
**Pós-condições:** Lançamento criado em contas a receber com status "Aberta".

### Fluxo Principal
1. Sistema detecta forma de pagamento "a prazo" na finalização da venda.
2. Sistema solicita a data de vencimento do pagamento.
3. Atendente informa ou confirma a data de vencimento.
4. Sistema cria lançamento em contas a receber: descrição (número da venda), valor total, data de vencimento, status "Aberta".
5. Sistema confirma o registro para o atendente.

### Fluxos Alternativos / Exceções
- **FA01 — Cliente não cadastrado:** Venda a prazo sem cliente identificado é bloqueada. O sistema exige identificação antes de prosseguir.

### Relacionamentos
- **Include:** Nenhum
- **Extend:** Estende UC01 - Realizar Venda

### Diagrama de Atividades - UC05

```mermaid
flowchart TD
    A([Início]) --> B{Cliente identificado?}
    B -->|Não| C[Bloquear operação - exigir cadastro]
    C --> D([Fim - bloqueado])
    B -->|Sim| E[Solicitar data de vencimento]
    E --> F[Atendente informa data de vencimento]
    F --> G[Criar lançamento em Contas a Receber]
    G --> H[Status: Aberta]
    H --> I[Confirmar registro ao atendente]
    I --> J([Fim])
```

---

## UC06 — Tratar Estoque Insuficiente

**Ator(es):** Sistema
**Descrição:** Trata a situação em que a quantidade solicitada de um produto supera o saldo disponível no estoque da unidade.
**Pré-condições:** UC03 identificou saldo insuficiente.
**Pós-condições:** Atendente notificado; item bloqueado ou quantidade ajustada.

### Fluxo Principal
1. Sistema identifica que o saldo disponível é menor que a quantidade solicitada.
2. Sistema exibe mensagem informando o saldo atual disponível.
3. Sistema bloqueia a adição do item na quantidade solicitada.
4. Sistema oferece as opções: ajustar quantidade para o saldo disponível ou cancelar o item.
5. Atendente escolhe uma das opções.

### Fluxos Alternativos / Exceções
- **FA01 — Saldo zero:** Se o saldo for zero, a opção de ajustar quantidade não é oferecida; apenas cancelar o item.

### Relacionamentos
- **Include:** Nenhum
- **Extend:** Estende UC03 - Verificar Estoque

### Diagrama de Atividades - UC06

```mermaid
flowchart TD
    A([Início]) --> B[Receber saldo insuficiente de UC03]
    B --> C{Saldo atual = 0?}
    C -->|Sim| D[Exibir: produto sem estoque]
    D --> E[Cancelar item]
    C -->|Não| F[Exibir saldo disponível]
    F --> G{Atendente escolhe ação}
    G -->|Ajustar quantidade| H[Definir quantidade = saldo disponível]
    G -->|Cancelar item| E
    H --> I([Fim - item ajustado])
    E --> J([Fim - item cancelado])
```

---

## UC07 — Cadastrar Cliente

**Ator(es):** Atendente
**Descrição:** Registra um novo cliente no sistema durante o processo de venda, permitindo vinculação da compra ao seu histórico.
**Pré-condições:** Cliente não encontrado na base; venda em andamento.
**Pós-condições:** Cliente cadastrado e vinculado à venda corrente.

### Fluxo Principal
1. Atendente aciona a opção de cadastrar novo cliente.
2. Sistema exibe formulário de cadastro: nome, CPF, telefone, endereço.
3. Atendente preenche os dados obrigatórios (nome e CPF).
4. Sistema valida o CPF (formato e duplicidade).
5. Sistema registra o cliente e retorna o cadastro confirmado.
6. Sistema vincula o cliente à venda em andamento.

### Fluxos Alternativos / Exceções
- **FA01 — CPF já cadastrado:** Se o CPF informado já existir, o sistema localiza o cadastro existente e o vincula à venda, sem criar duplicata.
- **FA02 — CPF inválido:** Se o CPF não passar na validação de formato, o sistema solicita correção antes de prosseguir.

### Relacionamentos
- **Include:** Nenhum
- **Extend:** Estende UC01 - Realizar Venda

### Diagrama de Atividades - UC07

```mermaid
flowchart TD
    A([Início]) --> B[Exibir formulário de cadastro]
    B --> C[Atendente informa nome e CPF]
    C --> D{CPF válido?}
    D -->|Não| E[Exibir erro de formato]
    E --> C
    D -->|Sim| F{CPF já cadastrado?}
    F -->|Sim| G[Localizar cadastro existente]
    G --> H[Vincular cliente existente à venda]
    F -->|Não| I[Registrar novo cliente]
    I --> H
    H --> J([Fim - cliente vinculado])
```

---

## UC08 — Registrar Compra de Fornecedor

**Ator(es):** Gerente
**Descrição:** Registra a aquisição de produtos de um fornecedor, atualizando estoque e gerando lançamento em contas a pagar.
**Pré-condições:** Gerente autenticado; fornecedor e produto cadastrados no sistema.
**Pós-condições:** Compra registrada; estoque atualizado (**`<extend>` UC09**); lançamento criado em contas a pagar.

### Fluxo Principal
1. Gerente acessa o módulo de compras e inicia novo registro.
2. Gerente seleciona o fornecedor.
3. Gerente informa produto, quantidade e valor total.
4. Gerente confirma a data da compra e a data de vencimento do pagamento.
5. Sistema registra a compra.
6. Sistema atualiza o estoque da unidade - **`<include>` UC09 Atualizar Estoque**.
7. Sistema cria lançamento em contas a pagar com status "Aberta".
8. Sistema confirma o registro ao gerente.

### Fluxos Alternativos / Exceções
- **FA01 — Produto não cadastrado:** Se o produto não existir, o sistema oferece a opção de cadastrá-lo antes de continuar.
- **FA02 — Fornecedor não cadastrado:** Sistema bloqueia o registro e orienta o gerente a cadastrar o fornecedor primeiro.

### Relacionamentos
- **Include:** UC09 - Atualizar Estoque
- **Extend:** Nenhum

### Diagrama de Atividades - UC08

```mermaid
flowchart TD
    A([Início]) --> B[Gerente inicia novo registro de compra]
    B --> C[Selecionar fornecedor]
    C --> D{Fornecedor cadastrado?}
    D -->|Não| E[Bloquear - orientar cadastro]
    E --> F([Fim - bloqueado])
    D -->|Sim| G[Informar produto e quantidade]
    G --> H{Produto cadastrado?}
    H -->|Não| I[Oferecer cadastro de produto]
    I --> G
    H -->|Sim| J[Informar valor total e datas]
    J --> K[Registrar compra]
    K --> L[Atualizar Estoque - UC09]
    L --> M[Criar lançamento em Contas a Pagar]
    M --> N[Status: Aberta]
    N --> O[Confirmar registro ao gerente]
    O --> P([Fim])
```

---

## UC09 — Atualizar Estoque

**Ator(es):** Sistema
**Descrição:** Incrementa ou decrementa o saldo de um produto no estoque da unidade após uma movimentação confirmada (venda ou compra).
**Pré-condições:** Operação de venda ou compra confirmada no sistema.
**Pós-condições:** Saldo do produto atualizado no estoque da unidade.

### Fluxo Principal
1. Sistema recebe o tipo de operação (entrada por compra ou saída por venda), produto, quantidade e unidade.
2. Para compra: sistema soma a quantidade ao saldo atual.
3. Para venda: sistema subtrai a quantidade do saldo atual.
4. Sistema persiste o novo saldo.
5. Sistema verifica se o novo saldo está abaixo do mínimo e emite alerta se necessário (RN05).

### Fluxos Alternativos / Exceções
- **FA01 - Erro de persistência:** Se o banco de dados retornar erro, o sistema reverte a operação e notifica o administrador.

### Relacionamentos
- **Include:** Nenhum
- **Extend:** Nenhum

### Diagrama de Atividades - UC09

```mermaid
flowchart TD
    A([Início]) --> B[Receber tipo de operação, produto e quantidade]
    B --> C{Tipo de operação?}
    C -->|Compra - entrada| D[Saldo = Saldo + Quantidade]
    C -->|Venda - saída| E[Saldo = Saldo - Quantidade]
    D --> F[Persistir novo saldo]
    E --> F
    F --> G{Persistência bem-sucedida?}
    G -->|Não| H[Reverter operação]
    H --> I[Notificar administrador]
    I --> J([Fim - erro])
    G -->|Sim| K{Saldo < mínimo?}
    K -->|Sim| L[Emitir alerta de estoque mínimo]
    L --> M([Fim - atualizado com alerta])
    K -->|Não| N([Fim - atualizado])
```

---

## UC10 — Consultar Contas a Pagar/Receber

**Ator(es):** Financeiro
**Descrição:** Permite ao setor financeiro consultar e filtrar lançamentos de contas a pagar e a receber por status e intervalo de datas.
**Pré-condições:** Usuário do perfil Financeiro autenticado no sistema.
**Pós-condições:** Lista de lançamentos exibida conforme filtros aplicados.

### Fluxo Principal
1. Financeiro acessa o módulo financeiro.
2. Financeiro seleciona o tipo de consulta: contas a pagar ou contas a receber.
3. Financeiro define os filtros: status (Aberta, Paga/Recebida, Atrasada) e intervalo de datas.
4. Sistema executa a consulta com os filtros informados.
5. Sistema exibe a lista de lançamentos com descrição, valor, vencimento e status.
6. Financeiro pode exportar a lista ou marcar lançamentos como pagos/recebidos.

### Fluxos Alternativos / Exceções
- **FA01 — Nenhum resultado:** Se não houver lançamentos para os filtros informados, o sistema exibe mensagem e permite ajustar os critérios.
- **FA02 — Marcar como pago/recebido:** Financeiro seleciona um lançamento "Aberto" ou "Atrasado" e registra a data de pagamento/recebimento, alterando o status para "Pago" ou "Recebido".

### Relacionamentos
- **Include:** Nenhum
- **Extend:** Nenhum

### Diagrama de Atividades - UC10

```mermaid
flowchart TD
    A([Início]) --> B[Financeiro acessa módulo financeiro]
    B --> C[Selecionar tipo: Pagar ou Receber]
    C --> D[Definir filtros: status e intervalo de datas]
    D --> E[Executar consulta]
    E --> F{Resultados encontrados?}
    F -->|Não| G[Exibir mensagem: nenhum resultado]
    G --> H{Ajustar filtros?}
    H -->|Sim| D
    H -->|Não| I([Fim])
    F -->|Sim| J[Exibir lista de lançamentos]
    J --> K{Ação do financeiro?}
    K -->|Exportar| L[Gerar relatório/exportação]
    L --> I
    K -->|Marcar como pago/recebido| M[Informar data de pagamento/recebimento]
    M --> N[Atualizar status do lançamento]
    N --> J
    K -->|Sair| I
```

---

> **Observação:** Todos os diagramas de atividade estão escritos em sintaxe *mermaid*, da qual é compatível com renderização nativa do GitHub
