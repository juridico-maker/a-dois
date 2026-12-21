# A Dois — Agenda & Finanças do casal (iPhone)

App para o celular (PWA, instalado pelo Safari na tela inicial) com quatro páginas (mais Ajustes):

- **Agenda**: o que vocês anotam no app é gravado numa agenda compartilhada do Google ("Casal"). O iPhone sincroniza essa agenda com o app **Calendário** nativo, então o compromisso aparece lá automaticamente, com lembrete.
- **Finanças**: lançamentos de receitas e despesas numa planilha Google compartilhada. Mostra os totais do mês, a sobra (positiva ou negativa), o **saldo acumulado** mês a mês, as despesas por categoria e o histórico mensal. Despesa pendente entra no total de despesas do mês, mas só sai do saldo acumulado quando é marcada como paga.
- **Pagamentos**: agenda de contas recorrentes (aluguel, condomínio, luz…) com valor, dia de vencimento e status **pendente** ou **pago**. Cada conta gera sozinha o lançamento do mês; o que não foi pago continua aparecendo como **em atraso** nos meses seguintes. Conta de valor variável (luz, água) pede o valor na hora de pagar. Opcionalmente, cada conta vira um lembrete mensal na agenda.
- **Aplicações**: carteira de investimentos (sem ligação com bancos): produto, banco, emissor, titular, taxa contratada no formato de cada produto (ex.: LCI/LCA em % do CDI, prefixado ou IPCA+; Tesouro Selic em Selic + spread; poupança pela regra própria), valor aplicado, carência, vencimento e histórico de valores. O app estima a taxa líquida de IR, o % do CDI, o equivalente em CDB para os isentos, a projeção no vencimento e o limite do FGC. O vencimento vai para a agenda com aviso 7 dias antes e na véspera, por notificação e e-mail.

Não há servidor nem mensalidade: o app é um site estático, e os dados ficam na conta Google de vocês.

---

## Passo 1 — Publicar o app (GitHub Pages, gratuito)

1. Crie uma conta em github.com (se ainda não tiver).
2. Crie um repositório novo, por exemplo `a-dois` (pode ser **público**; o código não contém dados de vocês).
3. Envie os arquivos desta pasta: `index.html`, `manifest.json`, `sw.js` e a pasta `icons/` (*Add file → Upload files*).
4. Em *Settings → Pages*, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
5. Em cerca de 1 minuto o app estará em `https://SEU-USUARIO.github.io/a-dois/`.

## Passo 2 — Autorizar o app no Google (uma única vez, ~10 min)

1. Acesse console.cloud.google.com e crie um projeto (ex.: "A Dois").
2. *APIs e serviços → Biblioteca*: ative a **Google Calendar API** e a **Google Sheets API**.
3. *Tela de consentimento OAuth* (ou *Google Auth Platform*): tipo **Externo**, nome "A Dois", seu e-mail de suporte. Em **Usuários de teste**, adicione **o seu e-mail e o da sua esposa**. Mantenha o app em modo "Teste": para uso só de vocês dois, não é preciso publicar nem passar por verificação.
4. *Credenciais → Criar credenciais → ID do cliente OAuth → Aplicativo da Web*:
   - **Origens JavaScript autorizadas**: `https://SEU-USUARIO.github.io`
   - **URIs de redirecionamento autorizados**: `https://SEU-USUARIO.github.io/a-dois/` (com a barra final, exatamente o endereço do app)
5. Copie o **ID do cliente** (termina em `.apps.googleusercontent.com`).

> Ao entrar, o Google vai avisar que o "app não foi verificado". Isso é normal para um app pessoal em modo de teste: toque em *Continuar*.

## Passo 3 — Agenda compartilhada

1. No computador, em calendar.google.com: *Outras agendas → + → Criar nova agenda*, com o nome **Casal**.
2. Nas configurações da agenda "Casal", em *Compartilhar com pessoas específicas*, adicione o e-mail da sua esposa com a permissão **"Fazer alterações nos eventos"**.

## Passo 4 — Configurar no seu iPhone

1. Abra o endereço do app no **Safari** → botão *Compartilhar* → **Adicionar à Tela de Início**.
2. Abra o app pela tela inicial → **Ajustes**:
   - escreva os nomes (ex.: Alexandre / nome da esposa);
   - escolha **Google (sincronizado)**;
   - cole o **Client ID** → **Conectar ao Google**;
   - em "Agenda onde gravar", escolha **Casal**;
   - toque em **Criar planilha nova**, informe o saldo inicial (se houver) e toque em **Salvar ajustes**.
3. Abra a planilha (botão *Abrir planilha*) e compartilhe-a com sua esposa como **Editor**.
4. Toque em **Gerar link de configuração para o outro celular** e envie o link para ela (WhatsApp, por exemplo).

## Passo 5 — iPhone da esposa

1. Ela abre o link no Safari e adiciona o app à Tela de Início (*Compartilhar → Adicionar à Tela de Início*).
2. **Importante no iPhone**: o app da tela inicial não enxerga o que foi aberto no Safari. Por isso, dentro do app, em **Ajustes → "Recebeu um link de configuração?"**, ela cola o mesmo link e toca em **Aplicar link**. Depois, **Conectar ao Google** com a conta dela e **Salvar ajustes**.

## Passo 6 — Fazer a agenda "Casal" aparecer no Calendário do iPhone (nos dois celulares)

1. *Ajustes do iPhone → Calendário → Contas → Adicionar Conta → Google*, entre com a conta Google e ative **Calendários**.
2. **Passo que costuma ser esquecido**: agendas compartilhadas não sincronizam no iPhone até serem marcadas. No Safari, abra `https://calendar.google.com/calendar/syncselect`, marque a agenda **Casal** e salve.
3. No app Calendário → *Calendários* (embaixo), confira se "Casal" está marcada.

A partir daí, o que for anotado no app aparece no Calendário do iPhone dos dois, em geral em poucos segundos ou minutos (o iOS controla o intervalo de busca). Observação: o iPhone mostra os eventos com a cor da agenda "Casal". As cores por pessoa (azul, rosa e verde) aparecem no app e no Google Agenda.

---

## Uso no dia a dia

- **+** na aba Agenda: novo compromisso (dia inteiro ou com hora, duração, de quem, lembrete, repetição semanal, mensal ou anual).
- Toque num compromisso para ver, editar ou excluir.
- **+** na aba Finanças: receita ou despesa avulsa (mercado, viagem, um presente).
- **+** na aba Pagamentos: conta recorrente (ou receita fixa, como salário). Botão **Pagar** registra valor e data; **Desfazer** volta para pendente; **Dispensar mês** tira a conta só daquele mês. **Encerrar** para de gerar meses novos.
- O círculo à esquerda de cada lançamento (aba Finanças) também marca como pago ou recebido.
- **Saldo acumulado** = saldo inicial + o que foi efetivamente recebido − o que foi efetivamente pago, mês a mês. O cartão mostra também quanto seria se tudo o que está pendente fosse pago/recebido.
- **+** na aba Aplicações: nova aplicação. Depois, use **Atualizar valor** de tempos em tempos (com o valor que aparece no banco): isso forma o histórico e mostra o rendimento real. Ao vencer, use **Resgatar**.
- **Taxas de mercado** (aba Aplicações): Selic, CDI e IPCA usados nas estimativas. Há um botão para buscar no Banco Central; se o navegador bloquear, digite à mão.
- A planilha pode ser aberta e editada direto no Google Planilhas (abas Lancamentos, Recorrentes, Aplicacoes e Config). Linhas digitadas lá também são lidas pelo app (datas em `dd/mm/aaaa` ou `aaaa-mm-dd`).

## Avisos no celular e por e-mail

O app não tem servidor, então não envia notificações sozinho. Os avisos saem pelo Google Agenda: cada vencimento (de conta ou de aplicação) vira um evento na agenda "Casal" com lembretes de notificação **e** de e-mail. No iPhone, a notificação aparece pelo app Calendário. Para garantir que os dois recebam:

1. No Google Agenda (computador), em Configurações → agenda "Casal" → **Notificações de eventos**, deixe ativas notificações e e-mails (cada pessoa faz isso na própria conta).
2. Os lembretes por e-mail do Google vão para o dono da conta que vê a agenda; confira se chegam nas duas contas após o primeiro vencimento.

Além disso, ao abrir o app, aplicações que vencem em até 30 dias aparecem em destaque, e a aba Aplicações ganha um ponto vermelho quando falta uma semana ou menos.

## Limitações conhecidas

- **Reconectar a cada ~1 hora de uso**: por segurança, o acesso concedido pelo Google a um app só de navegador dura 1 hora. Depois disso, o app mostra **Reconectar**, e basta um toque (não pede senha de novo se a conta já estiver logada no Safari).
- Sem internet, o app abre, mas não lê nem grava no Google.
- As estimativas de rendimento usam as taxas de mercado digitadas e as regras tributárias conhecidas; não consideram IOF, custódia nem mudanças futuras. Regras de IR e de carência de LCI/LCA mudam: confira as vigentes.
- O modo "Só neste celular" serve para testar. No iPhone, dados de sites podem ser apagados pelo sistema se o app ficar semanas sem uso, por isso use o modo Google no dia a dia.
