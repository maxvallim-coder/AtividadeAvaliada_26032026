# Avaliação — Engenharia de Software  
## Sistema Integrado de Gestão de Farmácia — MVP

**Aluno:** Rafael Alves Blaske  
**RA:** 24000158  
**Data:** 26/03/2026 

---

## 1. Definição do MVP

Nosso MVP para o Sistema Integrado de Gestão de Farmácia **"Saúde & Vida"** foca na otimização do processo de vendas e no controle essencial de estoque para uma única unidade da farmácia.

### Dentro do MVP
- Registro e Gestão de Vendas  
- Controle de Estoque por Unidade  
- Cadastro e Consulta de Produtos  
- Cadastro Rápido de Clientes  
- Perfis de Usuários Essenciais (Atendente e Gerente)  

### Fora do MVP
- Vendas a Prazo e Contas a Receber  
- Módulo de Compras e Fornecedores  
- Relatórios Gerenciais Avançados  
- Validação de Receitas e Vendas Controladas  
- Transferência de Estoque entre Unidades  
- Módulo Administrativo da Matriz  

**Justificativa:**  
Foco nos problemas mais urgentes: precisão do estoque e eficiência do processo de vendas. Isso garante valor imediato e permite evolução ágil.

---

## 2. Regras de Negócio

- **RN01** — Disponibilidade de Estoque para Venda  
- **RN02** — Atualização Automática de Estoque  
- **RN03** — Alerta de Estoque Mínimo  
- **RN04** — Cadastro de Cliente Opcional na Venda  
- **RN05** — Emissão de Comprovante de Venda  
- **RN06** — Permissão de Acesso por Perfil  

---

## 3. Requisitos Funcionais

- **RF01** — Pesquisar produtos por nome, código de barras ou fabricante  
- **RF02** — Exibir detalhes do produto pesquisado  
- **RF03** — Adicionar produtos à lista de itens da venda  
- **RF04** — Verificar disponibilidade de estoque  
- **RF05** — Cadastro rápido de cliente durante a venda  
- **RF06** — Finalizar venda e registrar transação  
- **RF07** — Emitir comprovante de venda  
- **RF08** — Atualizar estoque automaticamente  
- **RF09** — Cadastrar novos produtos  
- **RF10** — Atualizar informações de produtos existentes  
- **RF11** — Gerar alerta de estoque mínimo  

---

## 4. Requisitos Não Funcionais

- **RNF01** — Usabilidade: interface intuitiva  
- **RNF02** — Desempenho: resposta em até 3 segundos  
- **RNF03** — Segurança: acesso apenas para usuários autenticados  
- **RNF04** — Confiabilidade: integridade dos dados  
- **RNF05** — Disponibilidade: 99% em horário comercial  

---

## 5. Casos de Uso

### Atores
- Atendente  
- Gerente  
- Sistema  

### Lista de Casos de Uso
1. UC01 — Pesquisar Produto  
2. UC02 — Adicionar Produto à Venda  
3. UC03 — Verificar Disponibilidade de Estoque  
4. UC04 — Finalizar Venda  
5. UC05 — Emitir Comprovante de Venda  
6. UC06 — Atualizar Estoque  
7. UC07 — Cadastrar Cliente  
8. UC08 — Gerar Alerta de Estoque Mínimo  
9. UC09 — Cadastrar Produto  
10. UC10 — Atualizar Produto  

---

## 6. Documentação dos Casos de Uso

### UC01 — Pesquisar Produto
**Ator(es):** Atendente, Gerente  
**Descrição:** Permite buscar produtos no sistema.  
**Pré-condições:** Usuário logado.  
**Pós-condições:** Exibe detalhes ou mensagem de erro.  

**Fluxo Principal:**  
1. Inicia pesquisa  
2. Informa critério (nome, código, fabricante)  
3. Sistema busca produto  
4. Exibe detalhes  

**Fluxo Alternativo:**  
- Produto não encontrado → mensagem exibida  

**Relacionamentos:**  
- Include: —  
- Extend: —  

---

### UC02 — Adicionar Produto à Venda
**Ator(es):** Atendente  
**Descrição:** Inclui produto na venda, verificando estoque.  
**Pré-condições:** Venda iniciada.  
**Pós-condições:** Produto adicionado ou erro exibido.  

**Fluxo Principal:**  
1. Inicia processo  
2. Pesquisa produto (inclui UC01)  
3. Informa quantidade  
4. Verifica estoque (inclui UC03)  
5. Adiciona produto à venda  

**Fluxos Alternativos:**  
- Produto não encontrado  
- Estoque insuficiente  

**Relacionamentos:**  
- Include: UC01, UC03  
- Extend: —  

---

### UC03 — Verificar Disponibilidade de Estoque
**Ator(es):** Sistema  
**Descrição:** Confere se há estoque suficiente.  
**Pré-condições:** Produto e quantidade informados.  
**Pós-condições:** Retorna status.  

**Fluxo Principal:**  
1. Recebe solicitação  
2. Consulta estoque  
3. Compara quantidade  
4. Retorna resultado  

**Fluxo Alternativo:**  
- Estoque insuficiente  

**Relacionamentos:**  
- Include: —  
- Extend: —  

---

### UC04 — Finalizar Venda
**Ator(es):** Atendente  
**Descrição:** Conclui venda, atualiza estoque e gera comprovante.  
**Pré-condições:** Venda iniciada com itens.  
**Pós-condições:** Venda registrada.  

**Fluxo Principal:**  
1. Inicia finalização  
2. Verifica cliente  
3. Se não cadastrado → UC07  
4. Informa forma de pagamento  
5. Calcula total  
6. Registra venda  
7. Atualiza estoque (inclui UC06)  
8. Emite comprovante (inclui UC05)  

**Fluxos Alternativos:**  
- Falha no cadastro do cliente  
- Falha na atualização de estoque  

**Relacionamentos:**  
- Include: UC05, UC06  
- Extend: UC07  

---

### UC05 — Emitir Comprovante de Venda
**Ator(es):** Sistema  
**Descrição:** Gera comprovante detalhado.  
**Pré-condições:** Venda finalizada.  
**Pós-condições:** Comprovante gerado.  

**Fluxo Principal:**  
1. Coleta dados da venda  
2. Formata comprovante  
3. Exibe ou imprime  

**Fluxo Alternativo:**  
- Falha na impressão  

**Relacionamentos:**  
- Include: —  
- Extend: —  

---

### UC06 — Atualizar Estoque
**Ator(es):** Sistema  
**Descrição:** Ajusta estoque após movimentação.  
**Pré-condições:** Produto e quantidade informados.  
**Pós-condições:** Estoque atualizado.  

**Fluxo Principal:**  
1. Recebe solicitação  
2. Ajusta quantidade (venda/devolução/reposição)  
3. Registra movimentação  
4. Verifica nível mínimo  
5. Se abaixo → UC08  

**Fluxo Alternativo:**  
- Produto não encontrado  

**Relacionamentos:**  
- Include: —  
- Extend: UC08  

---

### UC07 — Cadastrar Cliente
**Ator(es):** Atendente  
**Descrição:** Registra novo cliente.  
**Pré-condições:** Usuário logado.  
**Pós-condições:** Cliente cadastrado.  

**Fluxo Principal:**  
1. Inicia cadastro  
2. Informa dados  
3. Valida dados  
4. Registra cliente  

**Fluxo Alternativo:**  
- Dados inválidos  

**Relacionamentos:**  
- Include: —  
- Extend: —  

---

### UC08 — Gerar Alerta de Estoque Mínimo
**Ator(es):** Sistema  
**Descrição:** Notifica gerente sobre estoque baixo.  
**Pré-condições:** Estoque atualizado.  
**Pós-condições:** Alerta gerado.  

**Fluxo Principal:**  
1. Detecta estoque baixo  
2. Identifica produto  
3. Gera alerta  

**Fluxo Alternativo:**  
- Nível mínimo não configurado  

**Relacionamentos:**  
- Include: —  
- Extend: —  

---

### UC09 — Cadastrar Produto
**Ator(es):** Gerente  
**Descrição:** Registra novo produto.  
**Pré-condições:** Usuário logado.  
**Pós-condições:** Produto cadastrado.  

**Fluxo Principal:**  
1. Inicia cadastro  
2. Informa características  
3. Valida dados  
4. Registra produto  

**Fluxos Alternativos:**  
- Dados inválidos  
- Produto já existente  

**Relacionamentos:**  
- Include: —  
- Extend: —  

---

### UC10 — Atualizar Produto
**Ator(es):** Gerente  
**Descrição:** Atualiza informações de produto existente.  
**Pré-condições:** Usuário logado.  
**Pós-condições:** Produto atualizado.  

**Fluxo Principal:**  
1. Pesquisa produto (inclui UC01)  
2. Exibe detalhes  
3. Informa novas características  
4. Valida dados  
5. Atualiza produto  

**Fluxos  Alternativos / Exceções**

•FA01 — Produto não encontrado: Se o produto não for encontrado durante a pesquisa, o sistema exibe a mensagem "Produto não encontrado" e o processo é encerrado.
•FA02 — Dados inválidos: Se as novas informações forem inválidas (ex: campos obrigatórios vazios, preço negativo), o sistema exibe uma mensagem de "Dados inválidos" e solicita a correção.

Relacionamentos
•Include: UC01 - Pesquisar Produto.
•Extend: Não aplicável.

### Diagramas
<img width="819" height="224" alt="image" src="https://github.com/user-attachments/assets/cc790c6a-00d0-4f32-93f4-b002caa1f4f6" />
<img width="642" height="209" alt="image" src="https://github.com/user-attachments/assets/8ea94a7f-4388-4e8d-a6f0-2db458c9042e" />
<img width="819" height="292" alt="image" src="https://github.com/user-attachments/assets/20f96672-e156-4fbd-9a90-d00b9ac40bf3" />
<img width="501" height="685" alt="image" src="https://github.com/user-attachments/assets/ffc58e05-8b6e-46da-ba90-0ccbc35ee09b" />
<img width="644" height="490" alt="image" src="https://github.com/user-attachments/assets/077e28a0-028c-43ae-badd-46a6007b1ee5" />
<img width="819" height="251" alt="image" src="https://github.com/user-attachments/assets/5875bd79-d1f5-4428-9d6c-344846ece20b" />
<img width="819" height="441" alt="image" src="https://github.com/user-attachments/assets/dcdeddca-db42-4206-b189-4307f7b44439" />
