# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno:Álvaro Gruli  
RA:24000183 
Data:26/03/2026

---

# 1. Definição do MVP
Descreva aqui **qual parte do sistema** foi incluída no seu MVP.  
Explique claramente:  Para essa versão do sistema da farmácia, foquei apenas no essencial: a venda no balcão. Isso inclui consultar produto, cadastrar cliente, emitir o comprovante e, claro, a validação de receita pra remédio controlado, garantindo que o estoque sempre atualize. Deixamos pra depois a venda a prazo, as compras e contas a pagar, e os relatórios mais complexos, pra entregar algo que funcione de verdade e traga valor logo de cara. É tipo construir a casa pelo alicerce, primeiro o básico e depois os detalhes.


# 2. Regras de Negócio (mínimo: 5)
Liste e descreva **cada RN** de forma clara.

**RN01 —**   Não vende sem estoque: Tipo assim, o sistema não pode deixar o atendente vender um produto se não tiver ele lá no estoque da loja. Se o saldo tiver zero ou negativo, a venda não acontece, bloqueia na hora.
**RN02 —**  Venda a prazo precisa de cliente: Se o cliente for comprar a prazo, é obrigatorio que ele esteja cadastrado. E o sistema, já cria uma "Conta a Receber" automática pra não esquecer de cobrar depois
**RN03 —**   Estoque atualiza na hora: Vendeu, devolveu, perdeu ou chegou mercadoria nova, o estoque tem que mudar sozinho e rapido, em tempo real, nada de estoque desatualizado.
**RN04 —**  Compra gera conta a pagar: Quando o gerente registra que chegou coisa nova do fornecedor, o sistema já tem que lançar uma "Conta a Pagar" para o financeiro. Assim, a farmacia não esquece de pagar a conta e evita juros.
**RN05 —**  Remédio controlado só com farmacêutico: Pra vender aqueles remédios que precisam de receita, o sistema só libera se o farmacêutico for lá e autorizar com a senha dele é pra segurança
.
(Adicione mais se quiser.)

---

# 3. Requisitos Funcionais (mínimo: 8)
Liste os requisitos funcionais do seu MVP.

**RF01 —**   O sistema tem a opção de cadastrar, editar e ver os produtos, nome, preço, quem fabricou.
**RF02 —**  Registrar venda: O sistema vai ter que registrar as vendas que o atendente faz no balcão e já tirar os itens do estoque quando a venda fecha.
**RF03 —**   Cadastro rápido de cliente: Pra não perder tempo, o sistema precisa ter um jeito de cadastrar o cliente rapidinho, direto na tela de venda.
**RF04 —**  Gerenciar Contas a Receber: O sistema  ajuda a controlar o que a farmácia tem pra receber, se a conta tá aberta, já recebeu ou tá atrasada.
**RF05 —**  Registrar compras: O sistema registra as compras que chegam dos fornecedores e já atualizar o estoque da loja.
**RF06 —**  Gerenciar Contas a Pagar: O sistema tem que controlar as contas que a farmácia precisa pagar, mostrando se tá aberta, paga ou atrasada.
**RF07 —**  Emitir comprovante: No final de cada venda, o sistema tem que imprimir um comprovante com todos os detalhes da operação pro cliente.
**RF08 —**  Alertas de estoque: O sistema precisa avisar o gerente automaticamente quando algum produto estiver acabando, tipo quando o estoque chega no mínimo.

(Adicione mais se quiser.)

---

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

**RNF01 —**  Usabilidade: A tela de vendas (PDV) e rápida de usar, principalmente com teclado e leitor de código de barras. Evitando filas na farmacia.
**RNF02 —**  Desempenho: O sistema precisa ser rapido, achar o produto e fechar a venda, evitando filas dentro na farmacia.
**RNF03 —**  Disponibilidade: O sistema tem que tá no ar quase em 99% tempo, fechar só para uma eventual manutenção.
**RNF04 —**  Segurança e Auditoria: Tudo que acontece no sistema tem que ficar registrado. Quem fez a venda, quem autorizou o remédio, quem deu baixa na conta, tudo regstrado para evitar comflitos.

(Adicione mais se quiser.)

---

# 5. Casos de Uso (mínimo: 10)
### Inserir **diagrama de casos de uso geral**, demonstrando claramente:

<img width="730" height="341" alt="Captura de tela 2026-03-26 201939" src="https://github.com/user-attachments/assets/e8002b61-a4b0-4cfd-bfd2-cf23e92f0ae6" />

UC01: Realizar Venda UC01, Include ..> UC02 UC01 ..> UC03 UC01 ..> UC04

UC02: Consultar Produto,Include

UC03: Processar Pagamento,Include

UC04: Emitir Comprovante

UC05: Cadastrar Cliente, Extend

UC06: Validar Receita, Extend

UC07: Registrar Venda a Prazo, Extend

UC08: Registrar Compra

UC09: Gerenciar Contas

UC10: Gerar Relatórios





---

# 6. Documentação dos Casos de Uso
Para **cada caso de uso**, utilize o template abaixo:

UC01 — Realizar Venda

Ator: Atendente

Descrição: O atendente registra uma nova venda no caixa, adiciona os produtos escolhidos pelo cliente, realiza a cobrança e entrega o comprovante.

Pré-condições: O atendente tem que tá logado no sistema. Se não, não acontece.

Pós-condições: Venda registrada, estoque atualizado automaticamente e o comprovante entregue pro cliente.

Fluxo Principal
O Atendente começa uma nova venda no sistema.

O sistema pede pra ele incluir os produtos.

O Atendente coloca a quantidade de cada item.

O sistema calcula o total e o Atendente processa o pagamento.

O sistema atualiza o estoque automaticamente.

O sistema emite o comprovante da venda.

Fluxos Alternativos / Exceções
FA01 — Cliente não cadastrado: Se o cliente for novo e quiser se cadastrar, o atendente faz o cadastro na hora.

FA02 — Venda de Remédio Controlado: Se tiver remédio de receita, o sistema trava e pede a liberação do farmacêutico.

FA03 — Pagamento a Prazo: Se o pagamento não for à vista, o sistema joga pro crediário (a prazo).

Relacionamentos
Include: UC02 (Consultar Produto), UC03 (Processar Pagamento), UC04 (Emitir Comprovante).

Extend: UC05 (Cadastrar Cliente), UC06 (Validar Receita), UC07 (Registrar Venda a Prazo).

Diagrama

<img width="238" height="782" alt="image" src="https://github.com/user-attachments/assets/fc74ebcc-84d3-4ada-b780-8d116fd034db" />


UC02 — Consultar Produto
Ator: Atendente

Descrição: O atendente busca um produto no sistema para ver o preço e se ainda tem no estoque da loja.

Pré-condições: Nenhuma, pode consultar a qualquer hora.

Pós-condições: Produto identificado na tela ou mensagem de "não encontrado" exibida.

Fluxo Principal
O atendente digita o nome, código de barras ou fabricante do produto.

O sistema procura na base de dados.

O sistema acha o produto e mostra os detalhes e a quantidade no estoque.

Fluxos Alternativos / Exceções

FA01 — Produto inexistente: Se o sistema não achar nada com a busca digitada, avisa que o produto não foi encontrado.

Relacionamentos
Include: Não tem

Extend: Não tem

Diagrama

<img width="404" height="321" alt="image" src="https://github.com/user-attachments/assets/18838420-0193-478a-a9d0-be7faca46761" />

UC03 — Processar Pagamento

Ator: Atendente

Descrição: O atendente finaliza a cobrança da venda, informando como o cliente vai pagar a conta.

Pré-condições: A venda já tem que ter os itens incluídos e o total calculado.

Pós-condições: Pagamento registrado e venda liberada pra fechar.

Fluxo Principal

O sistema mostra o valor total da venda.

O Atendente escolhe a forma que o cliente vai pagar (dinheiro, cartão, Pix).

O sistema registra o recebimento do valor e conclui a etapa.

Fluxos Alternativos / Exceções

FA01 — Pagamento a Prazo: Se o cliente escolher "a prazo", o sistema muda o fluxo pra registrar a dívida.

Relacionamentos
Include: Não tem

Extend: UC07 (Registrar Venda a Prazo).

Diagrama

<img width="391" height="356" alt="image" src="https://github.com/user-attachments/assets/60320f83-c762-4ee8-96f6-f9ccfc5e82e0" />

UC04 — Emitir Comprovante
Ator: Sistema 

Descrição: O sistema gera o cupom não fiscal/recibo pra entregar pro cliente.

Pré-condições: A venda já foi finalizada e o pagamento confirmado.

Pós-condições: Comprovante gerado e mandado pra impressora.

Fluxo Principal

O sistema pega todos os dados da venda que acabou de ser fechada.

Formata tudo bonitinho num layout de recibo.

Manda a impressão pro equipamento do caixa (PDV).

Fluxos Alternativos / Exceções
Nenhum.

Relacionamentos
Include: Não tem

Extend: Não tem

Diagrama

<img width="233" height="255" alt="image" src="https://github.com/user-attachments/assets/37b7d42a-435d-4e75-9582-595bb0ea9c47" />

UC05 — Cadastrar Cliente

Ator: Atendente

Descrição: O atendente insere os dados de um cliente novo no sistema ou vincula um que já existe.

Pré-condições: O cliente não está cadastrado no sistema ou quer atualizar os dados pro crediário.

Pós-condições: Cliente salvo no banco e vinculado à operação atual, tipo da venda.

Fluxo Principal
O Atendente pede o CPF do cliente.

O sistema verifica no banco e não acha.

O Atendente insere Nome, CPF e Contato.

O sistema salva no banco de dados e vincula o cliente na venda.

Fluxos Alternativos / Exceções

FA01 — CPF já cadastrado: Se o CPF já existir, o sistema pula o cadastro novo e só vincula o cliente que já tava lá.

Relacionamentos
Include: Não tem

Extend: Não tem

Diagrama

 <img width="363" height="359" alt="image" src="https://github.com/user-attachments/assets/168e83e2-2659-41af-a601-ebe59ea7be76" />

 UC06 — Validar Receita
Ator: Farmacêutico

Descrição: O farmacêutico confere a receita física e bota a senha dele no sistema pra liberar a venda de remédio tarja preta/vermelha.

Pré-condições: Um item controlado foi adicionado na venda e exigiu autorização.

Pós-condições: Item controlado liberado para ser vendido ou arrancado do carrinho.

Fluxo Principal

O sistema bloqueia a venda por causa de um item restrito.

O Atendente chama o Farmacêutico, que coloca a credencial dele no sistema.

O Farmacêutico olha a receita de papel pra ver se tá certa.

O Farmacêutico clica em "Aprovar" e o sistema libera o remédio.

Fluxos Alternativos / Exceções
FA01 — Acesso Negado / Reprovado: Se a senha tiver errada ou a receita inválida, aparece "Acesso Negado" e o item sai do carrinho.

Relacionamentos
Include: Não tem

Extend: Não tem

Diagrama

<img width="393" height="419" alt="image" src="https://github.com/user-attachments/assets/b6d938ba-931f-4288-8c04-dddd01854ca4" />

UC07 — Registrar Venda a Prazo
Ator: Atendente e Sistema

Descrição: O sistema gera um pendura no financeiro pra cobrar o cliente depois.

Pré-condições: O cliente escolheu pagar "a prazo" e tem que tá identificado na venda.

Pós-condições: Título gerado lá no "Contas a Receber".

Fluxo Principal

O Atendente seleciona a opção "A Prazo" na hora do pagamento.

O sistema confere que tem um cliente certinho vinculado.

O sistema calcula quando vence.

O sistema gera o título no Contas a Receber com o status "Aberta".

Fluxos Alternativos / Exceções

FA01 — Cliente Não Vinculado: Se tentar vender a prazo pra fantasma (sem cliente), o sistema dá erro pedindo pra vincular alguém e volta pra tela de pagar.

Relacionamentos

Include: Não tem

Extend: Não tem

Diagrama

<img width="430" height="354" alt="image" src="https://github.com/user-attachments/assets/2ddf9a15-27ec-4b57-806b-b9df81187dbc" />

UC08 — Registrar Compra
Ator: Gerente

Descrição: O gerente dá entrada nas notas fiscais de fornecedor que chegam com as mercadorias.

Pré-condições: Chegou uma nota fiscal de compra na farmácia.

Pós-condições: Estoque lá em cima (atualizado) e os boletos gerados no "Contas a Pagar".

Fluxo Principal
O Gerente joga o XML ou digita os dados da Nota Fiscal no sistema.

O sistema checa se o fornecedor e os itens tão válidos.

O sistema soma a quantidade dos produtos no estoque da loja.

O sistema cria os boletos/lançamentos automáticos no Contas a Pagar.

O registro é finalizado e salvo.

Fluxos Alternativos / Exceções

Nenhum fluxo alternativo mapeado nesta versão.

Relacionamentos
Include: Não tem

Extend: Não tem

Diagrama

<img width="250" height="346" alt="image" src="https://github.com/user-attachments/assets/12320cca-d971-4b8f-892c-ace8df14a936" />

UC09 — Gerenciar Contas (Pagar/Receber)

Ator: Financeiro

Descrição: O pessoal do financeiro entra no sistema pra dar baixa nos boletos que a farmácia pagou ou no que os clientes pagaram pra ela.

Pré-condições: Tem que existir conta registrada no banco de dados.

Pós-condições: Status da continha atualizado pra "Paga" ou "Recebida".

Fluxo Principal

O usuário do Financeiro acessa a tela do módulo financeiro.

Ele aplica uns filtros de busca pra achar o que precisa.

Ele clica num título que tá com status "Aberta".

Ele digita a data que foi pago e o valor.

O sistema atualiza o status do título pra "Paga" ou "Recebida".

Fluxos Alternativos / Exceções

Nenhum fluxo alternativo mapeado nesta versão.

Relacionamentos
Include: Não tem

Extend: Não tem

Diagrama

<img width="243" height="352" alt="image" src="https://github.com/user-attachments/assets/e334a279-b39c-4dcc-b83d-e0632d40d8af" />

UC10 — Gerar Relatórios

Ator: Administrador

Descrição: O admin puxa uns relatórios bolados pra ver como tá a saúde da empresa (vendas, estoque, grana).

Pré-condições: Tem que ter dado registrado no sistema, se tiver vazio não sai nada.

Pós-condições: Relatório gerado na tela ou salvo em PDF pro chefe.

Fluxo Principal
O Administrador escolhe qual tipo de relatório ele quer ver.

Ele define as datas e a loja.

O sistema vai lá no banco de dados e consulta tudo.

O sistema junta as informações.

O sistema mostra tudo na tela e dá a opção de salvar em PDF.

Fluxos Alternativos / Exceções

Nenhum fluxo alternativo mapeado nesta versão.

Relacionamentos
Include: Não tem

Extend: Não tem

Diagrama

<img width="231" height="363" alt="image" src="https://github.com/user-attachments/assets/8718d4a1-49ec-44a4-807d-2b5d409702cf" />
