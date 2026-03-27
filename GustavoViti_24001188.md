Avaliação — Engenharia de Software
Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante

Aluno: Gustavo Miguel da Silva viti
RA: 24001188
Data: 26/03/2025

1. Definição do MVP
Descreva aqui qual parte do sistema foi incluída no seu MVP.
Explique claramente: O MVP foca no Core Business da farmácia: a parte de venda, o controle de estoque e a gestão financeira (contas a receber).

Dentro do MVP: Cadastro de produtos, clientes e fornecedores; Processo de venda (à vista e a prazo); Baixa automática de estoque; Validação de receitas para controlados; Lançamentos de contas a pagar/receber e relatórios de vendas.

Fora do MVP: Módulo de RH/Folha de pagamento, sistema de fidelidade com pontos e integração com convênios externos complexos via API.

Justificativa: Estas escolhas priorizam a estabilização da operação diária e a eliminação de erros de estoque e perdas financeiras relatadas pela gestão.

2. Regras de Negócio (mínimo: 5)
Liste e descreva cada RN de forma clara.

RN01 — Validação de remedios Controlados: Medicamentos de tarja preta/retidos só podem ser vemdidos mediante liberação do CRF e senha do Farmacêutico.
RN02 — Estoque Negativo: O sistema não consegue realizar vendas de produtos cujo saldo em estoque na unidade seja menor que a quantidade a ser vendida.
RN03 — Inadimplência: Clientes com parcelas em atraso no "Contas a Receber" ficam bloqueados para novas compras na modalidade "A prazo".
RN04 — Atualização em Tempo Real: Toda movimentação (Venda, Compra ou Perda) deve atualizar o saldo de estoque imediatamente após a confirmação para evitar divergencias no estoque.
RN05 — Nível de Reposição: Ao atingir o estoque mínimo, o sistema deve mostrar um alerta visual para o Gerente na tela principal.

3. Requisitos Funcionais (mínimo: 8)
Liste os requisitos funcionais do seu MVP.

RF01 — O sistema deve ter o CRUD (Criar, Ler, Atualizar, Deletar) de produtos, clientes e fornecedores.
RF02 — O sistema deve fazer a pesquisa de produtos por nome, código de barras ou fabricante.
RF03 — O sistema deve realizar vendas vinculando itens ao estoque da unidade local.
RF04 — O sistema deve salvar automaticamente contas a receber para vendas realizadas a prazo.
RF05 — O sistema deve permitir a entrada de mercadorias vinculando o produto ao fornecedor e gerando contas a pagar.
RF06 — O sistema deve emitir comprovante de venda detalhado ao final da venda.
RF07 — O sistema deve gerar relatórios de fechamento de caixa diariamente.
RF08 — O sistema deve permitir a consulta de histórico de compras por cliente.

🛡 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

RNF01 — Segurança: O sistema deve implementar controle de acesso baseado em perfis (Atendente, Farmacêutico, Gerente, Financeiro e Admin).
RNF02 — Performace: O sitema não pode levar masi de 1 segundo para verificar o estoque durante a venda.
RNF03 — Disponibilidade: O sistema deve operar de maneira offline durante as vendas e sincronizar com a matriz assim que houver conexão.
RNF04 — Agilidade: O PDV deve ser operado primariamente via teclado para agilizar o atendimento

5. Casos de Uso (mínimo: 10)
Inserir diagrama de casos de uso geral, demonstrando claramente:
os 10 casos
relação entre eles e atores
pelo menos 3 includes
pelo menos 3 extends

Lista de Casos de Uso:
UC01 - Realizar Venda
UC02 - Consultar Produto (include em UC01)
UC03 - Atualizar Estoque (include em UC01 e UC07)
UC04 - Validar Receita (extend em UC01)
UC05 - Cadastrar Cliente (extend em UC01)
UC06 - Registrar Venda a Prazo (extend em UC01)
UC07 - Registrar Compra de Fornecedor
UC08 - Gerenciar Contas a Pagar
UC09 - Gerar Relatório de Vendas
UC10 - Configurar Permissões de Usuário

##Diagrama
```mermaid
graph LR
    %% Atores
    ATD(["👤 Atendente"])
    FAR(["👤 Farmacêutico"])
    GER(["👤 Gerente"])
    FIN(["👤 Financeiro"])
    ADM(["👤 Admin"])

    %% Casos de Uso
    UC01("UC01\nRealizar Venda")
    UC02("UC02\nConsultar Produto")
    UC03("UC03\nAtualizar Estoque")
    UC04("UC04\nValidar Receita")
    UC05("UC05\nCadastrar Cliente")
    UC06("UC06\nRegistrar Venda a Prazo")
    UC07("UC07\nRegistrar Compra de Fornecedor")
    UC08("UC08\nGerenciar Contas a Pagar")
    UC09("UC09\nGerar Relatório de Vendas")
    UC10("UC10\nConfigurar Permissões de Usuário")

    %% Atores → Casos de Uso
    ATD --> UC01
    ATD --> UC02
    ATD --> UC05
    FAR --> UC04
    GER --> UC07
    GER --> UC09
    GER --> UC05
    FIN --> UC08
    FIN --> UC09
    ADM --> UC10

    %% Includes
    UC01 -->|"«include»"| UC02
    UC01 -->|"«include»"| UC03
    UC07 -->|"«include»"| UC02
    UC07 -->|"«include»"| UC03

    %% Extends
    UC04 -.->|"«extend»"| UC01
    UC05 -.->|"«extend»"| UC01
    UC06 -.->|"«extend»"| UC01
```

6. Documentação dos Casos de Uso
Para cada caso de uso, utilize o template abaixo:
## UC01 — Realizar Venda

**Ator(es):** Atendente, Farmacêutico (quando controlado)
**Descrição:** Registra a venda de produtos ao cliente, atualizando o estoque e gerando os registros financeiros correspondentes.
**Pré-condições:** Atendente autenticado; produto cadastrado e com saldo em estoque.
**Pós-condições:** Venda registrada; estoque atualizado; comprovante emitido; conta a receber gerada (se a prazo).

### Fluxo Principal
1. Atendente inicia nova venda no PDV.
2. Sistema solicita identificação do cliente (opcional para venda à vista).
3. Atendente pesquisa e adiciona produtos ao carrinho (UC02).
4. Sistema verifica disponibilidade em estoque (RN02).
5. Atendente seleciona forma de pagamento (à vista ou a prazo).
6. Sistema confirma a venda, atualiza o estoque (UC03) e emite comprovante (RF06).

### Fluxos Alternativos / Exceções
- FA01 — Produto controlado: Sistema detecta tarja preta e aciona UC04 (Validar Receita).
- FA02 — Cliente inadimplente: Sistema detecta parcelas em atraso e bloqueia venda a prazo (RN03), exibindo mensagem ao atendente.
- FA03 — Estoque insuficiente: Sistema exibe alerta e impede a finalização da venda (RN02).
- FA04 — Cliente não cadastrado: Sistema oferece opção de cadastro rápido (UC05).

### Relacionamentos
- **Include:** UC02 (Consultar Produto), UC03 (Atualizar Estoque)
- **Extend:** UC04 (Validar Receita), UC05 (Cadastrar Cliente), UC06 (Registrar Venda a Prazo)

### Diagrama de Atividades
```mermaid
flowchart TD
    A([Início]) --> B[Iniciar nova venda no PDV]
    B --> C[Identificar cliente]
    C --> D{Cliente cadastrado?}
    D -- Não --> E[Cadastrar cliente\nUC05 - extend]
    E --> F
    D -- Sim --> F[Pesquisar e adicionar produtos\nUC02 - include]
    F --> G{Estoque suficiente?\nRN02}
    G -- Não --> H[Exibir alerta de\nestoque insuficiente]
    H --> Z2([Venda cancelada])
    G -- Sim --> I{Produto controlado?}
    I -- Sim --> J[Validar receita\nUC04 - extend]
    J --> K
    I -- Não --> K[Selecionar forma de pagamento]
    K --> L{Pagamento a prazo?}
    L -- Sim --> M{Cliente inadimplente?\nRN03}
    M -- Sim --> N[Bloquear venda a prazo\nExibir mensagem]
    M -- Não --> O[Registrar venda a prazo\nUC06 - extend]
    O --> P
    L -- Não --> P[Confirmar venda\nAtualizar estoque - UC03]
    P --> Q[Emitir comprovante\nRF06]
    Q --> Z([Fim])
```
---

## UC02 — Consultar Produto

**Ator(es):** Atendente
**Descrição:** Permite localizar um produto no catálogo por nome, código de barras ou fabricante para adicioná-lo à venda ou verificar disponibilidade.
**Pré-condições:** Atendente autenticado no PDV; produto cadastrado no sistema (RF01).
**Pós-condições:** Produto localizado e exibido com preço, saldo em estoque e tipo de tarja.

### Fluxo Principal
1. Atendente digita nome, código de barras ou fabricante no campo de busca.
2. Sistema realiza pesquisa na base de dados local.
3. Sistema exibe lista de resultados com nome, preço, fabricante e saldo em estoque.
4. Atendente seleciona o produto desejado.
5. Sistema retorna os dados do produto ao fluxo que originou a consulta (ex.: UC01).

### Fluxos Alternativos / Exceções
- FA01 — Nenhum resultado encontrado: Sistema exibe mensagem "Produto não encontrado" e permite nova busca.
- FA02 — Múltiplos resultados: Sistema exibe lista paginada e atendente refina a busca.
- FA03 — Produto com estoque zero: Sistema exibe o produto, mas sinaliza indisponibilidade e bloqueia adição ao carrinho.

### Relacionamentos
- **Include:** —
- **Extend:** —
- **Utilizado por:** UC01 (include), UC07 (include)

### Diagrama de Atividades

```mermaid
flowchart TD
    A([Início]) --> B[Digitar critério de busca\nNome, código de barras ou fabricante]
    B --> C[Pesquisar na base de dados]
    C --> D{Encontrou resultados?}
    D -- Não --> E[Exibir 'Produto não encontrado']
    E --> B
    D -- Sim --> F[Exibir lista de resultados\nNome, preço, fabricante, estoque]
    F --> G{Estoque = 0?}
    G -- Sim --> H[Sinalizar indisponível\nBloquear adição ao carrinho]
    H --> I[Atendente seleciona produto]
    G -- Não --> I
    I --> J[Retornar dados ao fluxo de origem\nUC01 ou UC07]
    J --> Z([Fim])
```

## UC03 — Atualizar Estoque

**Ator(es):** Sistema (automático)
**Descrição:** Realiza a baixa ou entrada de itens no estoque imediatamente após a confirmação de uma venda ou compra, garantindo que o saldo seja sempre real.
**Pré-condições:** Venda (UC01) ou compra (UC07) confirmada; produto cadastrado com saldo atual registrado.
**Pós-condições:** Saldo de estoque atualizado em tempo real; alerta visual gerado caso o nível mínimo seja atingido (RN05).

### Fluxo Principal
1. Sistema recebe evento de movimentação (venda, compra ou perda).
2. Sistema identifica o produto e a quantidade da movimentação.
3. Sistema calcula o novo saldo (saldo atual ± quantidade).
4. Sistema persiste o novo saldo imediatamente (RN04).
5. Sistema verifica se o novo saldo atingiu o nível mínimo (RN05).
6. Saldo atualizado é confirmado e registrado no log de movimentações.

### Fluxos Alternativos / Exceções
- FA01 — Nível mínimo atingido: Sistema dispara alerta visual na tela do Gerente (RN05).
- FA02 — Falha na persistência: Sistema exibe erro e cancela a operação para evitar divergência.

### Relacionamentos
- **Include:** —
- **Extend:** —
- **Utilizado por:** UC01 (include), UC07 (include)

### Diagrama de Atividades
```mermaid
flowchart TD
    A([Início]) --> B[Receber evento de movimentação\nVenda, compra ou perda]
    B --> C[Identificar produto e quantidade]
    C --> D[Calcular novo saldo\nSaldo atual ± quantidade]
    D --> E{Persistência OK?}
    E -- Não --> F[Exibir erro\nCancelar operação]
    F --> Z2([Fim - erro])
    E -- Sim --> G[Persistir novo saldo\nRN04]
    G --> H[Registrar log de movimentação]
    H --> I{Atingiu nível mínimo?\nRN05}
    I -- Sim --> J[Disparar alerta visual\nTela do Gerente]
    J --> K[Confirmar atualização de estoque]
    I -- Não --> K
    K --> Z([Fim])
```

---

## UC04 — Validar Receita

**Ator(es):** Farmacêutico
**Descrição:** Valida a prescrição médica para liberação de medicamentos controlados (tarja preta/retidos), exigindo aprovação do Farmacêutico responsável com senha.
**Pré-condições:** Venda em andamento (UC01); produto identificado como controlado; Farmacêutico disponível e autenticado.
**Pós-condições:** Receita validada e arquivada; venda liberada para prosseguir, ou bloqueada caso a receita seja inválida.

### Fluxo Principal
1. Sistema detecta produto controlado e interrompe o fluxo de venda.
2. Sistema solicita apresentação da receita médica.
3. Farmacêutico verifica dados da receita (CRM, data, posologia, nome do paciente).
4. Farmacêutico insere senha e libera o medicamento via CRF.
5. Sistema registra a receita vinculada à venda.
6. Fluxo retorna ao UC01 com liberação confirmada.

### Fluxos Alternativos / Exceções
- FA01 — Receita inválida ou vencida: Farmacêutico nega a liberação; sistema bloqueia o item e registra a tentativa.
- FA02 — Farmacêutico ausente: Sistema impede a venda do item controlado até que um responsável autorize.
- FA03 — Receita de retenção: Sistema retém fisicamente a receita e registra o número no prontuário da venda.

### Relacionamentos
- **Include:** —
- **Extend:** UC01 (extend — ativado quando o produto é controlado)

### Diagrama de Atividades
```mermaid
flowchart TD
    A([Início]) --> B[Detectar produto controlado\nInterromper fluxo de venda]
    B --> C[Solicitar apresentação da receita]
    C --> D{Farmacêutico presente?}
    D -- Não --> E[Bloquear item\nAguardar responsável]
    E --> Z2([Fim - bloqueado])
    D -- Sim --> F[Farmacêutico verifica receita\nCRM, data, posologia, paciente]
    F --> G{Receita válida?}
    G -- Não --> H[Negar liberação\nRegistrar tentativa]
    H --> Z3([Fim - negado])
    G -- Sim --> I{Receita de retenção?}
    I -- Sim --> J[Reter receita fisicamente\nRegistrar no prontuário]
    J --> K
    I -- Não --> K[Farmacêutico insere senha CRF\nLiberar medicamento]
    K --> L[Registrar receita na venda\nRetornar liberação ao UC01]
    L --> Z([Fim])
```

---

## UC05 — Cadastrar Cliente

**Ator(es):** Atendente
**Descrição:** Registra um novo cliente no sistema para permitir vendas a prazo, consulta de histórico e controle de inadimplência.
**Pré-condições:** Atendente autenticado; cliente não possui cadastro existente.
**Pós-condições:** Cliente cadastrado e disponível para vinculação a vendas; dados persistidos no sistema.

### Fluxo Principal
1. Atendente acessa a função de cadastro de cliente (via UC01 ou menu principal).
2. Sistema apresenta formulário com campos obrigatórios (nome, CPF, telefone, endereço).
3. Atendente preenche os dados do cliente.
4. Sistema valida o CPF (formato e duplicidade).
5. Sistema salva o cadastro e retorna o ID do cliente.
6. Fluxo retorna ao contexto de origem (ex.: UC01).

### Fluxos Alternativos / Exceções
- FA01 — CPF já cadastrado: Sistema exibe mensagem de duplicidade e abre o cadastro existente.
- FA02 — Campos obrigatórios em branco: Sistema destaca os campos e impede o salvamento.

### Relacionamentos
- **Include:** —
- **Extend:** UC01 (extend — ativado quando o cliente não está cadastrado)

### Diagrama de Atividades
```mermaid
flowchart TD
    A([Início]) --> B[Acessar cadastro de cliente\nVia UC01 ou menu principal]
    B --> C[Exibir formulário de cadastro\nNome, CPF, telefone, endereço]
    C --> D[Atendente preenche os dados]
    D --> E{Campos obrigatórios OK?}
    E -- Não --> F[Destacar campos inválidos\nImpedir salvamento]
    F --> D
    E -- Sim --> G{CPF único e válido?}
    G -- Não --> H[Exibir duplicidade\nAbrir cadastro existente]
    H --> Z2([Fim - duplicado])
    G -- Sim --> I[Salvar cadastro do cliente\nGerar ID do cliente]
    I --> J[Retornar ao contexto de origem\nUC01 ou menu principal]
    J --> Z([Fim])
```

---

## UC06 — Registrar Venda a Prazo

**Ator(es):** Atendente, Sistema
**Descrição:** Gera o parcelamento da venda e registra as parcelas em Contas a Receber, vinculando os valores ao cliente.
**Pré-condições:** Venda confirmada (UC01); cliente identificado e sem restrição de inadimplência (RN03); forma de pagamento "a prazo" selecionada.
**Pós-condições:** Parcelas geradas e registradas em Contas a Receber; comprovante emitido com datas de vencimento.

### Fluxo Principal
1. Sistema identifica que a forma de pagamento é "a prazo".
2. Atendente informa número de parcelas e data da primeira parcela.
3. Sistema calcula os valores e datas de vencimento de cada parcela.
4. Sistema cria os registros em Contas a Receber vinculados ao cliente e à venda.
5. Sistema emite comprovante com detalhamento das parcelas (RF06).

### Fluxos Alternativos / Exceções
- FA01 — Cliente inadimplente: Fluxo bloqueado antes de iniciar (RN03) — tratado no UC01.
- FA02 — Número de parcelas inválido (ex.: zero): Sistema exige correção antes de prosseguir.

### Relacionamentos
- **Include:** —
- **Extend:** UC01 (extend — ativado quando pagamento é selecionado como "a prazo")

### Diagrama de Atividades
```mermaid
flowchart TD
    A([Início]) --> B[Detectar pagamento a prazo\nIniciado pelo UC01]
    B --> C[Atendente informa parcelamento\nNº de parcelas e 1ª data]
    C --> D{Parcelas válidas?}
    D -- Não --> E[Exigir correção\nParcelas inválidas]
    E --> C
    D -- Sim --> F[Calcular valores e vencimentos\nValor total ÷ Nº de parcelas]
    F --> G[Criar registros em Contas a Receber\nVinculados ao cliente e à venda]
    G --> H[Emitir comprovante de parcelas\nDatas e valores de vencimento]
    H --> I[Retornar ao UC01\nVenda a prazo concluída]
    I --> Z([Fim])
```
---

## UC07 — Registrar Compra de Fornecedor

**Ator(es):** Gerente, Financeiro
**Descrição:** Registra a entrada de mercadorias no estoque vinculando o produto ao fornecedor e gerando automaticamente os lançamentos de Contas a Pagar.
**Pré-condições:** Usuário autenticado com perfil Gerente ou Financeiro; produto e fornecedor cadastrados (RF01).
**Pós-condições:** Estoque atualizado (UC03); lançamento em Contas a Pagar gerado; nota fiscal registrada.

### Fluxo Principal
1. Gerente acessa o módulo de entrada de mercadorias.
2. Sistema solicita seleção do fornecedor e nota fiscal.
3. Gerente pesquisa e seleciona os produtos recebidos (UC02) e informa as quantidades.
4. Sistema valida os dados e calcula o total da compra.
5. Sistema atualiza o estoque dos produtos recebidos (UC03).
6. Sistema gera o lançamento em Contas a Pagar com valor e data de vencimento.

### Fluxos Alternativos / Exceções
- FA01 — Produto não cadastrado: Sistema oferece opção de cadastrar o novo produto (RF01) antes de prosseguir.
- FA02 — Nota fiscal duplicada: Sistema alerta e impede o registro para evitar entrada duplicada.

### Relacionamentos
- **Include:** UC02 (Consultar Produto), UC03 (Atualizar Estoque)
- **Extend:** —

### Diagrama de Atividades
```mermaid
flowchart TD
    A([Início]) --> B[Acessar entrada de mercadorias]
    B --> C[Selecionar fornecedor e nota fiscal]
    C --> D{Nota fiscal duplicada?}
    D -- Sim --> E[Alertar duplicidade\nBloquear registro]
    E --> Z2([Fim - bloqueado])
    D -- Não --> F[Pesquisar e selecionar produtos\nUC02 - include]
    F --> G{Produto cadastrado?}
    G -- Não --> H[Cadastrar novo produto\nRF01]
    H --> I
    G -- Sim --> I[Informar quantidades recebidas\nValidar e calcular total]
    I --> J[Atualizar estoque\nUC03 - include]
    J --> K[Gerar lançamento em Contas a Pagar\nValor e data de vencimento]
    K --> Z([Fim])
```

---

## UC08 — Gerenciar Contas a Pagar

**Ator(es):** Financeiro, Gerente
**Descrição:** Permite visualizar, quitar e controlar os lançamentos de obrigações financeiras com fornecedores gerados pelas compras.
**Pré-condições:** Usuário com perfil Financeiro ou Gerente autenticado; lançamentos de Contas a Pagar existentes.
**Pós-condições:** Pagamento registrado; saldo de obrigações atualizado; comprovante gerado.

### Fluxo Principal
1. Financeiro acessa o módulo de Contas a Pagar.
2. Sistema exibe lista de lançamentos por status (aberto, vencido, pago).
3. Financeiro seleciona o lançamento a ser quitado.
4. Financeiro informa data e forma de pagamento.
5. Sistema registra o pagamento e altera o status do lançamento para "pago".
6. Sistema gera comprovante de quitação.

### Fluxos Alternativos / Exceções
- FA01 — Lançamento vencido: Sistema destaca visualmente e exibe alerta de atraso ao abrir o módulo.
- FA02 — Pagamento parcial: Sistema permite registro de pagamento parcial e mantém o saldo em aberto.

### Relacionamentos
- **Include:** —
- **Extend:** —

### Diagrama de Atividades
```mermaid
flowchart TD
    A([Início]) --> B[Acessar módulo Contas a Pagar]
    B --> C[Exibir lista de lançamentos\nAberto, vencido, pago]
    C --> D{Há lançamento vencido?}
    D -- Sim --> E[Exibir alerta de atraso\nDestaque visual]
    E --> F
    D -- Não --> F[Selecionar lançamento a quitar]
    F --> G[Informar data e forma de pagamento]
    G --> H{Pagamento parcial?}
    H -- Sim --> I[Registrar pagamento parcial\nManter saldo em aberto]
    I --> J
    H -- Não --> J[Registrar quitação total\nStatus para Pago]
    J --> K[Gerar comprovante de quitação]
    K --> Z([Fim])
```
---

## UC09 — Gerar Relatório de Vendas

**Ator(es):** Gerente, Financeiro
**Descrição:** Gera relatórios de fechamento de caixa diário e de histórico de vendas por período, produto ou cliente.
**Pré-condições:** Usuário com perfil Gerente ou Financeiro autenticado; ao menos uma venda registrada no período consultado.
**Pós-condições:** Relatório gerado e disponível para visualização ou impressão.

### Fluxo Principal
1. Gerente acessa o módulo de relatórios.
2. Sistema apresenta opções: fechamento de caixa diário ou relatório por período.
3. Gerente define o período e os filtros desejados (produto, cliente, forma de pagamento).
4. Sistema consolida os dados de vendas do período.
5. Sistema exibe o relatório com totais, formas de pagamento e itens mais vendidos.
6. Gerente opta por imprimir ou exportar o relatório.

### Fluxos Alternativos / Exceções
- FA01 — Nenhuma venda no período: Sistema exibe mensagem informativa e encerra.
- FA02 — Exportação: Sistema gera arquivo nos formatos disponíveis (PDF ou CSV).

### Relacionamentos
- **Include:** —
- **Extend:** —

### Diagrama de Atividades
```mermaid
flowchart TD
    A([Início]) --> B[Acessar módulo de relatórios]
    B --> C[Selecionar tipo de relatório\nCaixa diário ou por período]
    C --> D[Definir período e filtros\nProduto, cliente, pagamento]
    D --> E{Há vendas no período?}
    E -- Não --> F[Exibir mensagem informativa\nNenhuma venda no período]
    F --> Z2([Fim])
    E -- Sim --> G[Consolidar dados de vendas\nTotais e itens mais vendidos]
    G --> H[Exibir relatório na tela]
    H --> I{Exportar?}
    I -- Sim --> J[Gerar arquivo\nPDF ou CSV]
    J --> Z([Fim])
    I -- Não --> Z
```

---

## UC10 — Configurar Permissões de Usuário

**Ator(es):** Administrador (Admin)
**Descrição:** Permite ao Administrador criar, editar e remover usuários do sistema, definindo os perfis de acesso (Atendente, Farmacêutico, Gerente, Financeiro, Admin) conforme o RNF01.
**Pré-condições:** Usuário autenticado com perfil Admin.
**Pós-condições:** Usuário criado/editado/removido com perfil de acesso correto; log de auditoria registrado.

### Fluxo Principal
1. Admin acessa o módulo de gerenciamento de usuários.
2. Sistema exibe a lista de usuários cadastrados com seus perfis.
3. Admin seleciona a ação: criar, editar ou remover usuário.
4. Admin preenche ou altera os dados do usuário e define o perfil de acesso.
5. Sistema valida os dados e salva as alterações.
6. Sistema registra a operação no log de auditoria.

### Fluxos Alternativos / Exceções
- FA01 — Login duplicado: Sistema alerta e impede criação de usuário com login já existente.
- FA02 — Remoção do único Admin: Sistema bloqueia a operação para evitar que o sistema fique sem administrador.
- FA03 — Senha fraca: Sistema exige senha que atenda aos critérios mínimos de segurança.

### Relacionamentos
- **Include:** —
- **Extend:** —

### Diagrama de Atividades
```mermaid
flowchart TD
    A([Início]) --> B[Acessar gerenciamento de usuários]
    B --> C[Exibir lista de usuários\nCom perfis de acesso]
    C --> D{Ação?}
    D -- Criar --> E[Preencher dados do novo usuário]
    D -- Editar --> F[Alterar dados do usuário]
    D -- Remover --> G{Único Admin?}
    G -- Sim --> H[Bloquear remoção\nExibir aviso]
    H --> Z2([Fim - bloqueado])
    G -- Não --> I[Confirmar remoção]
    I --> Z([Fim])
    E --> J
    F --> J[Definir perfil de acesso\nAtendente, Farmacêutico, Gerente...]
    J --> K{Login único e senha OK?}
    K -- Não --> L[Exibir erro\nLogin ou senha inválidos]
    L --> J
    K -- Sim --> M[Salvar alterações\nRegistrar no log de auditoria]
    M --> Z
```
