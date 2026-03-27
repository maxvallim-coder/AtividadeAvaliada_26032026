# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

- Aluno: Leandro Coelho 
- RA: 24001964
- Data: 26/03/2026  

---

# 1. Definição do MVP

- **O que está dentro do MVP**
O foco inicial é garantir a operação básica do balcão e a integridade do estoque, que são as maiores dores atuais da rede.
Módulo de Vendas (PDV): Pesquisa de produtos por nome, código de barras ou fabricante e a realização da venda com emissão de comprovante.
Gestão de Estoque Essencial: Verificação de saldo em tempo real durante a venda e atualização automática (baixa) após a finalização da operação.
Validação de Receitas: Funcionalidade para que o farmacêutico autorize a venda de medicamentos controlados, garantindo a conformidade legal desde o início.
Cadastro Rápido de Clientes: Registro simplificado para vincular compras ao histórico do cliente.
Controle de Acesso Básico: Perfis de Atendente, Farmacêutico e Gerente para garantir segurança nas operações de balcão.
- **O que está fora do MVP**
Funcionalidades que, embora importantes, não impedem a operação imediata das farmácias e podem ser implementadas em etapas posteriores:
Módulo Financeiro Completo: Gestão detalhada de contas a pagar (fornecedores) e contas a receber (vendas a prazo).
Relatórios Avançados e Indicadores de Desempenho: Gráficos de produtos que nunca foram vendidos ou dashboards estratégicos para a matriz.
Gestão de Compras e Fornecedores: O processo formal de entrada de pedidos e cotações com fornecedores externos.
Transferências entre Unidades e Devoluções: Movimentações de estoque que não sejam originadas diretamente por uma venda.
- **Por que essas escolhas foram feitas?**
As escolhas visam atacar diretamente os problemas de "estoques divergentes" e "dificuldades no registro de vendas" citados como prioridades.
Integridade do Estoque: O sistema atual sofre com atualizações manuais que geram erros; por isso, a automação da baixa de estoque é inegociável para o MVP.
Agilidade no Atendimento: O objetivo de "aumentar a eficiência do atendimento" exige que a interface de busca de produtos e cadastro de clientes esteja funcional imediatamente.
Segurança e Compliance: A rede possui unidades de portes distintos, o que torna a validação de receitas pelo farmacêutico essencial para evitar vendas irregulares de substâncias controladas.
Complexidade Adicional: Gerir contas a pagar e relatórios de auditoria exige uma integração de dados maior que pode ser construída após a base operacional (venda/estoque) estar estabilizada.

---

# 2. Regras de Negócio

**RN01 — Validação de Receita: Medicamentos controlados só podem ter a venda finalizada após a validação da receita médica por um farmacêutico**  
**RN02 — Venda sob Estoque: Não é permitida a venda de produtos que não possuam saldo disponível no estoque da unidade**  
**RN03 — Vendas a Prazo: A modalidade de venda a prazo é restrita a clientes cadastrados ou empresas conveniadas**  
**RN04 — Atualização Automática: Todo movimento de saída (venda, perda) ou entrada (compra, devolução) deve atualizar o saldo de estoque imediatamente**  
**RN05 — Controle de Acesso: O acesso às funcionalidades é restrito pelo perfil do usuário (Atendente, Farmacêutico, Gerente, Financeiro, Administrador)**  

---

# 3. Requisitos Funcionais 

**RF01 — Pesquisa de Produtos: O sistema deve permitir buscar itens por nome, código de barras ou fabricante**  
**RF02 — Cadastro de Clientes: Deve ser possível registrar rapidamente novos clientes durante o atendimento**  
**RF03 — Emissão de Comprovante: O sistema deve gerar um comprovante de detalhes da operação ao finalizar uma venda**  
**RF04 — Alerta de Estoque Baixo: O sistema deve emitir notificações quando um produto atingir o nível mínimo de segurança**  
**RF05 — Registro de Compras: O sistema deve permitir o registro de aquisições junto a fornecedores**  
**RF06 — Gestão de Contas: Deve-se registrar automaticamente contas a pagar (compras) e contas a receber (vendas a prazo)**  
**RF07 — Relatórios Gerenciais: O sistema deve gerar relatórios de produtos mais vendidos e faturamento por período**  
**RF08 — Gestão de Usuários: O administrador deve poder cadastrar usuários e definir suas permissões de acesso**  

---

# 🛡 4. Requisitos Não Funcionais 

**RNF01 — Centralização: O sistema deve operar de forma centralizada para integrar todas as unidades da rede**  
**RNF02 — Segurança: Todas as operações devem exigir autenticação de usuário**  
**RNF03 — Integridade de Dados: O sistema deve garantir que os lançamentos financeiros estejam sincronizados com as movimentações de estoque**  
**RNF04 — Usabilidade: A interface de venda deve ser ágil para permitir um atendimento rápido no balcão**  

---

# 5. Casos de Uso 
<img width="659" height="241" alt="image" src="https://github.com/user-attachments/assets/19a2150b-36b7-440b-a4c7-4b27be23ea02" />

---

# 6. Documentação dos Casos de Uso
---
## **UC01 — Realizar Venda**
- **Ator(es): Atendente, Farmacêutico (secundário).** 
- **Descrição: Processo principal de atendimento ao cliente no balcão para venda de medicamentos e produtos de conveniência.**
- **Pré-condições: Atendente autenticado no sistema**
- **Pós-condições: Venda registrada, estoque atualizado e comprovante emitido**

### Fluxo Principal
1. O Atendente inicia uma nova venda.
2. O Atendente realiza a pesquisa do produto (UC02).
3. O Sistema verifica a disponibilidade em estoque (UC03).
4. O Atendente informa a quantidade e confirma a inclusão do item.
5. O Atendente seleciona a forma de pagamento e finaliza a operação.
6. O Sistema emite o comprovante da operação.

### Fluxos Alternativos / Exceções
- FA01 — Medicamento Controlado: Se o item exigir receita, o Farmacêutico deve validar a venda (UC04).
- FA02 — Cliente não Cadastrado: Se o cliente desejar vincular a compra ao histórico, o Atendente realiza o cadastro (UC05).
- FA03 — Venda a Prazo: Se o pagamento for a prazo, o sistema registra em contas a receber (UC06).
- EX01 — Estoque Insuficiente: O sistema impede a venda se a quantidade solicitada for superior ao saldo.
  
### Relacionamentos
- **Include: UC02 (Pesquisar Produto), UC03 (Verificar Estoque).**
- **Extend: UC04 (Validar Receita), UC05 (Cadastrar Cliente), UC06 (Registrar Venda a Prazo).**

### Diagrama de Atividades
<img width="650" height="757" alt="image" src="https://github.com/user-attachments/assets/d3b608e1-0f48-4267-8129-35ba53eb1134" />

--------------------------------------------------------------------------------
## **UC02 — Pesquisar Produto**
- **Ator(es): Atendente.** 
- **Descrição: Localizar itens no catálogo por meio de critérios específicos.**
- **Pré-condições: Acesso à interface de busca.**
- **Pós-condições: Produto localizado ou erro retornado.**

### Fluxo Principal
1. O Atendente insere o nome, código de barras ou fabricante.
2. O Sistema consulta o banco de dados.
3. O Sistema exibe a descrição, preço e unidade de medida.

### Fluxos Alternativos / Exceções
- FA01 — Produto Inexistente: O sistema informa que o item não foi encontrado.

### Relacionamentos
- **Include: Utilizado por UC01 e UC07.**

### Diagrama de Atividades
<img width="353" height="312" alt="image" src="https://github.com/user-attachments/assets/dd927a7e-2ef8-4383-891c-c11c4c6f5910" />

--------------------------------------------------------------------------------
## **UC03 — Verificar Estoque**
- **Ator(es): Sistema (Automático).**
- **Descrição: Validar a quantidade física disponível na unidade atual.**
- **Pré-condições: Identificação do produto.**
- **Pós-condições: Status da disponibilidade retornado.**

### Fluxo Principal
1. O Sistema acessa o saldo da unidade local.
2. O Sistema compara o saldo com a quantidade solicitada.
3. O Sistema retorna a autorização para a venda.

### Fluxos Alternativos / Exceções
- FA01 — Alerta de Nível Mínimo: Se o saldo for positivo mas abaixo do mínimo, o sistema emite um alerta após a venda.

### Relacionamentos
- **Include: Utilizado por UC01.**

### Diagrama de atividades
<img width="428" height="460" alt="image" src="https://github.com/user-attachments/assets/21a9b84a-0f99-4374-ab82-1fbd501f035b" />


--------------------------------------------------------------------------------
## **UC04 — Validar Receita Médica**
- **Ator(es): Farmacêutico.**
- **Descrição: Autorização profissional para dispensação de medicamentos controlados.**
- **Pré-condições: Item controlado identificado na venda.**
- **Pós-condições: Item liberado para faturamento.**

### Fluxo Principal
1. O Farmacêutico analisa a receita física.
2. O Farmacêutico insere sua credencial no sistema.
3. O Sistema registra a autorização vinculada àquela venda.

### Fluxos Alternativos / Exceções
- FA01 — Receita Inválida: O Farmacêutico recusa a venda; o item é removido do carrinho.

### Relacionamentos
- **Extend: Estende UC01.**

### Diagrama de atividade

<img width="479" height="422" alt="image" src="https://github.com/user-attachments/assets/ab2f0ad1-3657-4730-95b8-4be7739e688d" />


--------------------------------------------------------------------------------
## **UC05 — Cadastrar Novo Cliente**
- **Ator(es): Atendente.**
- **Descrição: Registro rápido de dados básicos para histórico de compras.**
- **Pré-condições: Cliente não localizado no sistema.**
- **Pós-condições: Novo perfil de cliente criado.**

### Fluxo Principal
1. O Atendente solicita os dados (Nome, CPF/Identificação).
2. O Atendente insere as informações no formulário rápido.
3. O Sistema salva o registro e o vincula à venda atual.

### Fluxos Alternativos / Exceções
- FA01 — Cliente já cadastrado: O sistema alerta que o CPF já existe.

### Relacionamentos
- **Extend: Estende UC01.**

### Diagrama de atividade
<img width="431" height="422" alt="image" src="https://github.com/user-attachments/assets/73a917b3-46e1-4d9f-a520-3db08b2a4050" />

--------------------------------------------------------------------------------
## **UC06 — Registrar Venda a Prazo**
- **Ator(es): Atendente.**
- **Descrição: Lançamento financeiro para convênios ou clientes recorrentes.**
- **Pré-condições: Venda em processamento; cliente deve ser elegível.**
- **Pós-condições: Título gerado em Contas a Receber.**
  
###Fluxo Principal
1. O Atendente seleciona a opção "A Prazo".
2. O Sistema gera o lançamento com valor, vencimento e status "Aberta".
3. O Sistema vincula a dívida ao cadastro do cliente.

### Fluxos Alternativos / Exceções
- FA01 — Limite Excedido: O sistema impede a venda se o cliente tiver débitos em atraso.

### Relacionamentos
- **Extend: Estende UC01.**
  
### Diagrama de atividade
<img width="416" height="422" alt="image" src="https://github.com/user-attachments/assets/7b95f6a5-c29c-4eb3-9b99-a93aec01c770" />

--------------------------------------------------------------------------------
## **UC07 — Registrar Compra de Fornecedor**
- **AtorR(es): Gerente.**
- **Descrição: Entrada de mercadorias adquiridas pela rede para reposição de estoque.**
- **Pré-condições: Nota fiscal ou pedido do fornecedor em mãos.**
- **Pós-condições: Estoque atualizado e conta a pagar registrada.**
  
### Fluxo Principal
1. O Gerente informa o fornecedor e a unidade recebedora.
2. O Gerente lança os produtos e quantidades.
3. O Sistema aciona a atualização automática de estoque (UC08).
4. O Sistema gera um registro em Contas a Pagar.

### Fluxos Alternativos / Exceções
- FA01 — Novo Produto: Se o item não existir, o Gerente realiza o cadastro antes da entrada.

### Relacionamentos
- **Include: UC08 (Atualizar Saldo de Estoque).**

### Diagrama de atividade
<img width="275" height="413" alt="image" src="https://github.com/user-attachments/assets/2eb50320-997f-49b0-86fb-110bfbe20ae0" />

--------------------------------------------------------------------------------
## **UC08 — Atualizar Saldo de Estoque**
- **Ator(es): Sistema (Automático).**
- **Descrição: Sincronização imediata das quantidades após movimentações.**
- **Pré-condições: Ocorrência de Venda, Compra, Devolução ou Perda.**
- **Pós-condições: Saldo refletindo a realidade física.**

### Fluxo Principal
1. O Sistema identifica o tipo de operação (Entrada ou Saída).
2. O Sistema soma ou subtrai a quantidade do saldo da unidade específica.
3. O Sistema salva o novo saldo no banco de dados centralizado.

### Relacionamentos
- **Include: Utilizado por UC01 e UC07.**

### Diagrama de atividade
<img width="460" height="422" alt="image" src="https://github.com/user-attachments/assets/8011886e-2132-402d-bae3-0e1ab755c7b1" />

--------------------------------------------------------------------------------
## **UC09 — Gerar Relatório de Desempenho**
- **Ator(es): Financeiro, Gerente.**
- **Descrição: Extração de dados para decisões estratégicas e auditoria.**
- **Pré-condições: Usuário com perfil administrativo ou financeiro.**
- **Pós-condições: Documento gerado em tela ou arquivo.**
  
### Fluxo Principal
1. O Usuário seleciona o tipo de relatório (Vendas, Estoque, Contas).
2. O Usuário define o período (dia, semana, mês).
3. O Sistema consolida os dados e exibe o indicador.

### Fluxos Alternativos / Exceções
- FA01 — Sem dados no período: O sistema informa que não há registros.

### Diagrama de Atividades
<img width="422" height="367" alt="image" src="https://github.com/user-attachments/assets/01d65347-4a81-45be-8752-1c50f377a510" />

--------------------------------------------------------------------------------
## **UC10 — Gerenciar Permissões de Acesso**
- **Ator(es): Administrador.**
- **Descrição: Administração de usuários e seus respectivos níveis de acesso.**
- **Pré-condições: Acesso ao módulo de administração central.**
- **Pós-condições: Perfis de acesso configurados.**

### Fluxo Principal
1. O Administrador acessa a gestão de usuários.
2. O Administrador cadastra ou seleciona um colaborador.
3. O Administrador atribui um perfil (Atendente, Farmacêutico, Gerente, etc.).
4. O Sistema aplica as restrições de funcionalidade conforme o perfil.
   
### Fluxos Alternativos / Exceções
- FA01 — Desativação: O administrador inativa o acesso de um ex-colaborador.

### Diagrama de atividade
<img width="428" height="477" alt="image" src="https://github.com/user-attachments/assets/e47fc1c4-2c75-47b6-8e1e-61151779d21e" />

---



