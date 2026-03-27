# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno: Julia Docema de Carvalho 
RA: 24000133  
Data: 26/03/2026  

---

# 1. Definição do MVP
Descreva aqui **qual parte do sistema** foi incluída no seu MVP.  
Explique claramente:

- O que está **dentro** do MVP  
- O que está **fora** do MVP  
- Por que você fez essas escolhas  

Dentro do meu MVP tem o cadastro de clientes que serve para ter controle das compras que são feitas, tem uma gestão financeira onde pode visualizar contas em aberto para receber, contas que já foram recebidas, tem vários tipos de pagamento quando for realizar a venda dos produtos, tem cadastro de produtos que se relacionam com a venda, a cada venda o produto muda o estoque sozinho, e tem a venda que realiza para cliente que tenha ou não cadastro, podendo ser cadastrado na hora da venda.
Fora do meu MVP tem as vendas a prazo, a parte de contas a pagar, o módulo de compras de fornecedores e os relatórios mais avançados.
Eu fiz essa escolha porque diz no relatório que não tem controle de estoque, e com as vendas atualizando o estoque sozinho já resolve esse problema. Também falava em "falhas em lançamentos financeiros" de clientes que compram, e com essa integração entre venda e financeirofaz com que nenhuma venda fique 'errada' no sistema e que o setor financeiro possa ter acesso às suas contas para receber. As vendas a prazo, contas a pagar e compras ficaram de fora porque dependem dessa base pronta primeiro e vão vir depois.


---

# 2. Regras de Negócio (mínimo: 5)
Liste e descreva **cada RN** de forma clara.

**RN01 PRODUTO SEM ESTOQUE NÃO PODE SER VENDIDO —** O produto quando não tem estoque não pode deixar realizar a venda, então antes de finalizar a venda deve conferir se tem algum produto e se não tiver aparece uma mensagem dizendo 'produto sem estoque'.

**RN02 VENDA REDUZ AUTOMATICAMENTE O ESTOQUE  —** Quando realiza a venda de um produto automaticamente a quantidade daquele produto no estoque é reduzida e atualizada automatica para não pecisar realizar manualmente. 

**RN03 CLIENTE CADASTRADO DURANTE A VENDA —** Se o cliente não tiver cadastro o atendente pode cadastra ele dentro da tela de vendas sem te que fechar a venda ou interromper a venda e entra em outra parte para realizar o cadastro.

**RN04 VENDA GERA REGISTRO DE CONTAS A RECEBER —** Quando um cliente compra a prazo e gera uma venda ele cai para receber na aba financeira para ver o que esta em aberto.

**RN05 SOMENTE USUARIO COM ACESSO FINANCEIRO —** Vai ter somente algumas pessoas com acesso ao financeiro e são elas que podem alterar as contas recebidas como recebida ou apagar como pagas.

---

# 3. Requisitos Funcionais (mínimo: 8)
Liste os requisitos funcionais do seu MVP.

**RF01  CADASTRO DE PRODUTO —** O sistema tem uma parte em que o usuário com perfil de Gerente cadastre produtos com alguns dados tipo a descrição, preço de venda, unidade de medida, fabricante e quantidade inicial em estoque.

**RF02 CONSULTA PRODUTO —** O sistema deve permitir que quando for fazer uma venda o atendente possa realizar uma busca do produto pelo codigo ou nomeou codigo de barras.

**RF03 CADASTRA CLIENTE —** O sistema tem que permitir o cadastro de clientes com dados básicos (nome, CPF, telefone, endereço) ou mais complexos dentro da venda ou na aba somente do cliente.

**RF04 REALIZAR VENDA —** O sistema tem que autorizar que o atendente realize uma venda, mostrando o cliente (podendo ser não cadastrado), os produtos e as suas informações e a forma de pagamento.

**RF05 VERIFICAR ESTOQUE NA VENDA —** Ver a disponibilidade de estoque antes de adicionar um produto à venda pra não dar conflito e dai impedindo a venda caso a quantidade solicitada seja maior que a disponível.

**RF06 ATUALIZAR ESTOQUE AUTOMATICAMENTE —** Tem que atualizar sempre o estoque automatico, se realiza a venda remove a unidade e se adiciona por compra aumenta.

**RF07 VERIFICAR CONTAS A RECEBER —** A pessoa que tiver autorização deve poder consultar todas contas a receber/recebidas e apagar/pagas e filtrar elas por status, meio de pagamento, data ou cliente. 

**RF08  DAR BAIXAS NAS CONTAS A RECEBER —** A pessoa que tiver autorização deve poder dar baixas em contas de 'aberta' para 'recebida' e a data é registrada por ele também.


---

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

**RNF01 USABILIDADE —** Tem que ter um visual bem simples mais ao mesmo tempo intuitivo e de facil usabilidade, e criando comandos com apenas alguns cliques para ser realizada a venda rapida.

**RNF02 SEGURANÇA E CONTROLE DE ACESSO —** Sempre que terminar de reallizar a venda o atendente deve coloca sua senha que seja simples de 4 digitos para autentificar que ele ralizou a venda , e sempre q entrar em alguma aba que seja bloqueada dependendo da senha que é a pessoa no caso ela nao tem acesso.

**RNF03 CONFIABILIDADE E INTEGRIDADE DE DADOS —** Quando a atualização do estoque e o registro da venda ocorram nas duas operações e são concluídas com sucesso ou nenhuma delas é efetivada, deve verificar fazendo com que evite inconsistências como venda registrada sem baixa no estoque.

**RNF04 DESEMPENHO —** O sistema deve fazer consultas e finalizar vendas no maximo em 10 segundos para não prejudicar o atentimento.


---

# 5. Casos de Uso (mínimo: 10)
<img width="731" height="543" alt="image" src="https://github.com/user-attachments/assets/56d172af-4ad3-494a-8722-2d5399711c51" />
<img width="795" height="217" alt="image" src="https://github.com/user-attachments/assets/b9363a67-8366-47d4-9ccc-20784ff478fc" />


---

# 6. Documentação dos Casos de Uso
# UC01 — Realizar Venda

**Ator:** Atendente  

## Descrição
O atendente realiza a venda de produtos para um cliente, que pode estar cadastrado ou não no sistema.

## Pré-condições
- O usuário deve estar logado como atendente  
- Os produtos precisam estar cadastrados no sistema  

## Pós-condições
- A venda é registrada no sistema  
- O estoque é atualizado  
- O comprovante é emitido  

---

## Fluxo Principal

1. O atendente acessa a tela de vendas  
2. O atendente consulta um produto (UC04)  
3. O sistema exibe as informações do produto e o estoque disponível  
4. O atendente informa a quantidade desejada  
5. O sistema verifica se há estoque suficiente (UC05)  
6. O atendente informa o cliente (cadastrado ou não)  
7. Caso o cliente não esteja cadastrado, pode ser realizado o cadastro (UC03 - extend)  
8. O atendente informa a forma de pagamento  
9. O sistema registra a venda e atualiza o estoque automaticamente (RN02)  
10. O sistema emite o comprovante (UC10 - include)  
11. O sistema gera registro em contas a receber, se necessário (RN04)  

---

## Fluxos Alternativos / Exceções

### FA01 — Estoque insuficiente
Se a quantidade solicitada for maior que o estoque disponível, o sistema exibe a mensagem **"Estoque insuficiente"** e impede a venda (RN01).  
O fluxo retorna ao passo 4.

### FA02 — Produto não encontrado
Caso o produto não seja encontrado, o sistema informa e permite uma nova tentativa.

---

## Relacionamentos

- **Include:** UC04 (Consultar Produto), UC05 (Consultar Estoque), UC10 (Emitir Comprovante)  
- **Extend:** UC03 (Cadastrar Cliente)

<img width="414" height="859" alt="image" src="https://github.com/user-attachments/assets/444eae96-9203-4fa0-81e9-00e372c942e1" />





# UC02 — Cadastrar Produto

**Ator:** Gerente  

## Descrição
O gerente cadastra novos produtos no sistema, informando os dados necessários para que eles possam ser vendidos.

## Pré-condições
- O usuário deve estar logado como gerente  

## Pós-condições
- O produto fica cadastrado no sistema  
- O produto passa a estar disponível para venda  

---

## Fluxo Principal

1. O gerente acessa a tela de cadastro de produtos  
2. Ele preenche as informações do produto, como:
   - descrição  
   - preço de venda  
   - unidade de medida  
   - fabricante  
   - quantidade inicial em estoque  
3. O sistema valida os dados informados  
4. O sistema salva o produto  
5. O sistema confirma que o cadastro foi realizado com sucesso  

---

## Fluxos Alternativos / Exceções

### FA01 — Produto já existente
Se já existir um produto com o mesmo código, o sistema mostra uma mensagem e não permite cadastrar novamente.

### FA02 — Dados incompletos
Se algum campo obrigatório não for preenchido, o sistema avisa e pede para completar as informações.

---

## Relacionamentos

- **Include:** Nenhum  
- **Extend:** Nenhum

<img width="789" height="387" alt="image" src="https://github.com/user-attachments/assets/45f6d07b-10df-493d-a436-ca7052a72fe8" />




# UC03 — Cadastrar Cliente

**Ator:** Atendente, Gerente  

## Descrição
Permite cadastrar um novo cliente no sistema com seus dados pessoais.

## Pré-condições
- O usuário deve estar logado  

## Pós-condições
- O cliente é cadastrado no sistema  
- O cliente pode ser usado em vendas  

---

## Fluxo Principal

1. O usuário acessa a tela de cadastro de clientes  
2. Ele preenche os dados, como:
   - nome  
   - CPF  
   - telefone  
   - endereço  
3. O sistema valida os dados informados  
4. O sistema salva o cliente  
5. O sistema confirma que o cadastro foi feito com sucesso  

---

## Fluxos Alternativos / Exceções

### FA01 — CPF já cadastrado
Se o CPF já existir no sistema, ele mostra uma mensagem e não deixa cadastrar de novo.

### FA02 — Dados incompletos
Se algum campo obrigatório estiver vazio, o sistema pede para completar.

---

## Relacionamentos

- **Include:** Nenhum  
- **Extend:** Este caso de uso estende UC01 (Realizar Venda)

<img width="696" height="401" alt="image" src="https://github.com/user-attachments/assets/2cc76696-f1c1-4f49-b573-bf4b07025f8d" />



# UC04 — Consultar Produto

**Ator:** Atendente, Gerente  

## Descrição
Permite buscar produtos pelo nome, código de barras ou fabricante.

## Pré-condições
- Os produtos devem estar cadastrados  

## Pós-condições
- Os produtos encontrados são exibidos na tela  

---

## Fluxo Principal

1. O usuário acessa a tela de consulta de produtos  
2. Ele digita o que quer buscar (nome, código ou fabricante)  
3. O sistema mostra uma lista com os produtos encontrados  
4. O usuário seleciona um produto  
5. O sistema exibe os detalhes do produto (preço, estoque, fabricante)  

---

## Fluxos Alternativos / Exceções

### FA01 — Nenhum resultado
Se nenhum produto for encontrado, o sistema mostra a mensagem **"Nenhum produto encontrado"**.

---

## Relacionamentos

- **Include:** Este caso de uso é incluído em UC01 (Realizar Venda)  
- **Extend:** Nenhum

<img width="560" height="474" alt="image" src="https://github.com/user-attachments/assets/0d731c02-fa08-4719-be19-be99f3b659de" />


# UC05 — Consultar Estoque

**Ator:** Atendente, Gerente  

## Descrição
Permite verificar a quantidade disponível de um produto no estoque.

## Pré-condições
- O produto deve estar cadastrado  

## Pós-condições
- A quantidade disponível do produto é exibida  

---

## Fluxo Principal

1. O usuário acessa a tela de consulta de estoque  
2. Ele informa qual produto deseja consultar (pode usar o UC04)  
3. O sistema mostra a quantidade disponível  

---

## Fluxos Alternativos / Exceções

### FA01 — Produto sem estoque
Se a quantidade for zero, o sistema mostra a mensagem **"Produto sem estoque"**.

---

## Relacionamentos

- **Include:** Este caso de uso é incluído em UC01 (Realizar Venda)  
- **Extend:** Nenhum

<img width="756" height="383" alt="image" src="https://github.com/user-attachments/assets/7f0b7aef-5ca2-439a-b49a-f29443e3da9d" />


# UC06 — Verificar Contas a Receber

**Ator:** Financeiro  

## Descrição
Permite visualizar as contas a receber usando filtros como status, data ou cliente.

## Pré-condições
- O usuário deve estar logado como financeiro  
- Já devem existir vendas registradas  

## Pós-condições
- A lista de contas é exibida conforme os filtros escolhidos  

---

## Fluxo Principal

1. O usuário acessa a tela de contas a receber  
2. Ele aplica filtros, como:
   - status (Aberta, Recebida, Atrasada)  
   - data  
   - cliente  
3. O sistema mostra a lista de contas com base nesses filtros  
4. O usuário seleciona uma conta para ver mais detalhes  

---

## Fluxos Alternativos / Exceções

### FA01 — Nenhuma conta encontrada
Se não houver contas com os filtros escolhidos, o sistema mostra uma mensagem informando.

---

## Relacionamentos

- **Include:** Nenhum  
- **Extend:** UC07 (Dar Baixa em Conta a Receber)

<img width="543" height="475" alt="image" src="https://github.com/user-attachments/assets/0e1e67eb-c256-4dc6-bc3f-100dbbebb210" />


# UC07 — Dar Baixa em Conta a Receber

**Ator:** Financeiro  

## Descrição
Permite marcar uma conta como recebida, mudando seu status de "Aberta" para "Recebida".

## Pré-condições
- O usuário deve estar logado como financeiro  
- A conta deve estar com status "Aberta"  

## Pós-condições
- O status da conta é atualizado  
- A data de recebimento é registrada  

---

## Fluxo Principal

1. O usuário acessa a tela de contas a receber (UC06)  
2. Ele seleciona uma conta com status "Aberta"  
3. Clica na opção "Dar Baixa"  
4. O sistema altera o status para "Recebida"  
5. O sistema registra automaticamente a data de recebimento  
6. O sistema confirma a operação  

---

## Fluxos Alternativos / Exceções

### FA01 — Conta já recebida
Se tentar dar baixa em uma conta que já está como "Recebida", o sistema mostra uma mensagem de erro.

---

## Relacionamentos

- **Include:** Nenhum  
- **Extend:** Este caso de uso estende UC06 (Verificar Contas a Receber)

<img width="509" height="445" alt="image" src="https://github.com/user-attachments/assets/ad4c87b0-9ccb-4126-8812-fe1b0bca9d04" />




# UC08 — Cadastrar Usuário

**Ator:** Administrador  

## Descrição
Permite cadastrar novos usuários no sistema com diferentes tipos de acesso.

## Pré-condições
- O usuário deve estar logado como administrador  

## Pós-condições
- O novo usuário é cadastrado  
- Ele pode acessar o sistema conforme seu perfil  

---

## Fluxo Principal

1. O administrador acessa a tela de cadastro de usuários  
2. Ele preenche os dados:
   - nome  
   - login  
   - senha  
   - perfil de acesso (Atendente, Gerente, Financeiro, Administrador)  
3. O sistema valida os dados  
4. O sistema salva o novo usuário  
5. O sistema confirma o cadastro  

---

## Fluxos Alternativos / Exceções

### FA01 — Login já existente
Se o login já estiver em uso, o sistema mostra uma mensagem e não permite repetir.

### FA02 — Dados incompletos
Se algum campo obrigatório não for preenchido, o sistema pede para completar.

---

## Relacionamentos

- **Include:** Nenhum  
- **Extend:** Este caso de uso estende UC09 (Realizar Login)

<img width="793" height="390" alt="image" src="https://github.com/user-attachments/assets/f7839654-44b1-4cc4-b313-77ac6c2f8860" />


# UC09 — Realizar Login

**Ator:** Todos os usuários  

## Descrição
Permite que o usuário entre no sistema usando login e senha.

## Pré-condições
- O usuário deve estar cadastrado  

## Pós-condições
- O usuário entra no sistema com acesso às funções do seu perfil  

---

## Fluxo Principal

1. O usuário acessa a tela de login  
2. Ele informa login e senha  
3. O sistema valida as informações  
4. O sistema libera o acesso e direciona para a tela principal  

---

## Fluxos Alternativos / Exceções

### FA01 — Credenciais inválidas
Se o login ou a senha estiverem errados, o sistema mostra a mensagem **"Login ou senha inválidos"** e pede para tentar novamente.

---

## Relacionamentos

- **Include:** Nenhum  
- **Extend:** UC08 (Cadastrar Usuário)

<img width="649" height="538" alt="image" src="https://github.com/user-attachments/assets/71219276-0353-4c46-babc-c3578e90f4ae" />


# UC10 — Emitir Comprovante

**Ator:** Sistema (automático)  

## Descrição
Gera um comprovante com os dados da venda realizada.

## Pré-condições
- A venda deve ter sido finalizada com sucesso  

## Pós-condições
- O comprovante é gerado  
- Pode ser visualizado ou impresso  

---

## Fluxo Principal

1. O sistema finaliza a venda  
2. O sistema coleta os dados (produtos, quantidades, valores, cliente, pagamento)  
3. O sistema gera o comprovante  
4. O sistema mostra o comprovante para impressão  

---

## Fluxos Alternativos / Exceções

### FA01 — Falha na impressão
Se a impressora não estiver funcionando, o sistema permite salvar o comprovante em PDF.

---

## Relacionamentos

- **Include:** Este caso de uso é incluído em UC01 (Realizar Venda)  
- **Extend:** Nenhum  

<img width="424" height="577" alt="image" src="https://github.com/user-attachments/assets/ac81917c-826e-412c-b46a-3d5fb6edd858" />


