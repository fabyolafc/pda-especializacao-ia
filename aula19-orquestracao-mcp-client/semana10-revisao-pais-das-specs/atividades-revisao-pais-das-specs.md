# Semana 10 · Atividades de revisão: País das Specs

Site: https://oliviasmim.github.io/pda-pais-das-specs/
Entrega: print das atividades concluídas no formulário https://forms.gle/PSd6i65g44GwBMgq6

Cada lição tem 6 perguntas (2 em Antes de ler, 2 em Confira, 2 em Antes de sair). Abaixo, a resposta correta de cada uma e o porquê.

## Resumo das respostas

| Lição | Respostas (1 a 6) |
|---|---|
| 1. Interrogatório do diff | 1-B, 2-D, 3-C, 4-A, 5-C, 6-C |
| 2. Requisitos com número | 1-D, 2-A, 3-B, 4-B, 5-B, 6-D |
| 3. Agente = LLM + Harness | 1-D, 2-C, 3-D, 4-C, 5-D, 6-C |
| 4. Worktrees em paralelo | 1-B, 2-C, 3-D, 4-C, 5-B, 6-D |
| 5. Padrões de orquestração | 1-B, 2-D, 3-A, 4-D, 5-B, 6-A |
| 6. Gates de CI | 1-B, 2-D, 3-C, 4-A, 5-C, 6-D |
| 7. Revisão em camadas | 1-D, 2-A, 3-D, 4-D, 5-D, 6-A |

## Lição 1. Interrogatório do diff

Link: https://oliviasmim.github.io/pda-pais-das-specs/#/licao/interrogatorio

### 1. [Antes de ler] A IA entregou o POST /agendamentos. Você testou: o caminho feliz devolveu 200 e vagaId 999 devolveu 404. O que está provado?

- A) Que o endpoint atende à spec nos pontos centrais: o caminho feliz respondeu e a vaga inexistente saiu com 404 em vez de um 500.
- **B) Que esses dois casos funcionam na sua máquina. Vaga ocupada, campos faltando e o que a IA assumiu seguem sem veredito.** ✅
- C) Que não há regra inventada, porque regra inventada sempre quebra o caminho feliz logo na primeira chamada ao endpoint.
- D) Que a revisão já pode começar pelo corpo das funções, já que o comportamento externo foi conferido na prática.

**Resposta: B.** Duas chamadas provam dois casos. O resto da tabela da T1 (400, 409, o 201 do sucesso) e tudo o que a IA preencheu sozinha continuam sem evidência. A primeira opção é a armadilha comum: dois testes viram atestado de spec inteira.

### 2. [Antes de ler] Qual destas é uma contraprova de verdade?

- A) "POST /agendamentos com a vaga 1 livre. Espero 201 com o agendamento criado. Rodei três vezes seguidas e devolveu 201 certinho nas três tentativas."
- B) "Vou rodar POST /agendamentos com vagaId 999, anotar o que ele devolve e só depois conferir com a tabela de erros da spec."
- C) "Testei 20 e-mails válidos seguidos na vaga 3, um atrás do outro, e todos responderam rápido, sem erro e sem duplicata."
- **D) "POST /agendamentos com jovemEmail 'ana', sem formato. Espero 400 {\"erro\":\"jovemEmail inválido\"}. O código devolveu 201 e gravou 'ana'."** ✅

**Resposta: D.** Contraprova tem três partes: a entrada exata, a resposta que a spec manda e a resposta que o código deu, e as duas respostas são diferentes. A primeira opção só confirma o que já funciona. A segunda e a terceira não escreveram antes de rodar o que esperavam ver.

### 3. [Confira] No diff do pedido vago ("crie um endpoint para o jovem agendar uma mentoria"), qual trecho é ASSUMIDO, e não inventado?

- A) if (agendamentosNoMes >= 3) return 403;
- B) await enviarEmailConfirmacao(jovemEmail);
- **C) res.status(200).json(agendamento);** ✅
- D) import moment from 'moment';  // formatar datas

**Resposta: C.** Toda resposta HTTP precisa de um status e de um corpo. O pedido não disse quais, então a IA teve de escolher: isso é assumido, e vira decisão escrita ou pergunta. Limite mensal, e-mail e biblioteca de data ninguém pediu e o endpoint funciona sem eles: isso é inventado, e sai do código.

### 4. [Confira] Todo sistema de agenda do mundo manda e-mail de confirmação. Por que, mesmo assim, o e-mail do diff é INVENTADO e não assumido?

- **A) Porque a lacuna não era obrigatória: o endpoint se entrega sem e-mail nenhum. Ser comum nos outros sistemas não torna pedido.** ✅
- B) Porque e-mail em sistema de agenda é decisão de produto, não de engenharia, e decisão de produto jamais aparece em diff de feature.
- C) Porque a spec proíbe explicitamente qualquer envio de e-mail pelo sistema, agora e em qualquer versão futura do projeto.
- D) Porque e-mail de confirmação é requisito não funcional, e requisito não funcional não pode entrar num diff de feature.

**Resposta: A.** Assumido preenche uma lacuna que precisava de resposta. Inventado cria uma lacuna que nem existia. A spec põe e-mail em "Fora do escopo" e diz: se parecer necessário, pergunte. As outras opções usam palavras absolutas (jamais, qualquer versão futura, não pode) que a spec não diz em lugar nenhum.

### 5. [Antes de sair] Duas pessoas deram o mesmo pedido de 9 palavras a agentes diferentes. Um diff veio com limite de 3 agendamentos por mês; o outro, com bloqueio de agendamento no domingo. Isso é aleatório?

- A) É bug conhecido e documentado desta geração de modelos, e a próxima versão já vem com a correção, então não faz sentido adaptar o processo de revisão agora.
- B) Sim. É o não-determinismo (mesmo pedido, resposta diferente) sorteando entre erros possíveis, sem padrão para aprender.
- **C) Não. Os detalhes mudam, o padrão não: cada lacuna vira a continuação mais provável, a média dos sistemas parecidos. Menos lacunas antes, rastro depois.** ✅
- D) Sim, e por isso o pedido vago acaba sendo seguro: com tentativas suficientes do mesmo pedido, os erros se cancelam na média.

**Resposta: C.** O não-determinismo muda qual suposição aparece em cada execução. O mecanismo é sempre o mesmo: cada lacuna do pedido é preenchida com o que é mais provável em sistemas de agenda. Limite mensal e bloqueio de domingo são dois exemplos dessa média. Modelo novo continua prevendo o mais provável, então a defesa segue sendo menos lacuna antes e rastro depois.

### 6. [Antes de sair] Você pôs no AGENTS.md a regra 'ao terminar, liste o que você assumiu'. O agente devolve: 'Nenhuma suposição feita'. O que concluir?

- A) Que o pedido estava completo de fato: uma lista de suposições vazia vinda do agente é a evidência de que não restava lacuna nenhuma para preencher.
- B) Que a regra do AGENTS.md funcionou e, nas sessões seguintes, já dá para confiar nessa lista e pular o rastro linha a linha.
- **C) Quase nada. A lista também é texto gerado: suposição plausível não se enxerga como suposição. Ela ajuda a caçar; o rastro continua seu.** ✅
- D) Que o modelo não consegue seguir instrução simples: se ele não admite suposição nenhuma, está na hora de trocar por outro.

**Resposta: C.** A lista do agente é um ponto de partida barato para a revisão. Ela não prova nada: se o agente percebesse que estava assumindo, teria perguntado antes. Quem confere é você, perguntando a cada linha "onde está escrito isso?".

## Lição 2. Requisitos com número

Link: https://oliviasmim.github.io/pda-pais-das-specs/#/licao/coelho-branco

### 1. [Antes de ler] Qual destas frases é um requisito não funcional verificável?

- A) ENQUANTO houver muitas vagas no cadastro do mentor, a listagem DEVE ser otimizada de modo a jamais degradar a experiência de quem usa o sistema nos horários de pico.
- B) QUANDO o sistema estiver sob a carga do pico de segunda-feira, ele DEVE continuar respondendo rápido para todos os jovens.
- C) O sistema DEVE absorver o pico de abertura da agenda de segunda-feira sem degradação perceptível para quem está agendando.
- **D) QUANDO a agenda abrir às 9h de segunda, com até 150 tentativas no primeiro minuto, o POST /agendamentos DEVE responder com p95 abaixo de 300 ms, medido na CI.** ✅

**Resposta: D.** As quatro falam do mesmo assunto, mas três têm só pedaços: adjetivo no lugar de número, carga sem descrição, corpo sem sensor. A última atravessa as quatro etapas: carga descrita, número, percentil e onde mede.

### 2. [Antes de ler] Mil medições do GET /mentores/1/vagas: p50 = 40 ms, p95 = 180 ms, p99 = 700 ms. Um colega escreve no PR: "a média fica entre 40 e 700, então a meta de 300 ms está cumprida". Onde está o erro?

- **A) Em dois lugares: a meta fala de um percentil (o p95), não da média; e a média não precisa morar entre p50 e p99, ela depende do rabo inteiro.** ✅
- B) Erro de procedimento: a spec manda medir 200 requisições locais, não mil, e com mil amostras a conta de percentil sai viciada.
- C) Não há erro de interpretação: se até o p50 ficou bem abaixo da meta combinada, o serviço está cumprindo o acordo com folga de sobra na prática.
- D) O erro é se apegar ao p99: cauda longa é evento raro demais para virar meta escrita de um requisito formal.

**Resposta: A.** A média não é obrigada a morar entre dois percentis, e nenhum número do meio da distribuição fala da cauda. Se a meta fosse p95 < 300 ms, o número relevante já estava na tela: 180 ms. É o que o laboratório 1 mostra: a média quase parada enquanto o p99 sobe.

### 3. [Confira] O provedor de e-mail cai no pico de segunda. Qual desenho demonstra tolerância a falhas?

- A) O POST /agendamentos responde 503 enquanto o e-mail estiver fora do ar: falhar rápido é mais honesto do que enganar o jovem.
- **B) O agendamento confirma normalmente e o e-mail vai para uma fila tentada depois: a falha de uma parte não vira pane do todo.** ✅
- C) O e-mail é re-tentado em loop até o envio dar certo, com a resposta do agendamento esperando, porque confirmar sem avisar seria enganoso.
- D) O servidor se reinicia sozinho a cada 5 minutos até o provedor de e-mail voltar a responder às chamadas.

**Resposta: B.** Falha é uma parte quebrando; pane é o sistema parando de atender. Tolerância a falhas é impedir que uma vire a outra. Segurar a resposta ou derrubar o endpoint leva a pane do e-mail para dentro do agendamento, que era justamente o que se queria evitar.

### 4. [Confira] A equipe decide manter a lista de vagas livres atualizada a cada agendamento, em vez de contar as vagas a cada GET. O que essa decisão compra e o que ela cobra?

- A) Compra leitura e escrita baratas ao mesmo tempo: é uma otimização puramente interna que não muda contrato nenhum, então dispensa ADR e dispensa discussão.
- **B) Compra leitura barata no pico e cobra escrita mais cara, com risco de a lista dessincronizar. É a troca leitura-versus-escrita do DDIA, com dona e ADR.** ✅
- C) Compra escrita barata e cobra leitura mais cara, que é o desenho padrão de qualquer sistema de agenda que lide com volume.
- D) Nada muda de verdade: o resultado do GET é idêntico nos dois desenhos, então tanto faz em qual ponto do código o cálculo mora.

**Resposta: B.** Não existe lado grátis: ou a leitura paga o cálculo a cada GET, ou a escrita paga a cada agendamento. Escolher depende da carga (pico de leitura na segunda) e das consequências (escrita dupla pode dessincronizar). Por isso a decisão vai escrita num ADR. Sem ele, a IA escolhe um lado sozinha e ninguém fica sabendo.

### 5. [Antes de sair] Qual destas frases é uma PROMESSA (tem número, mas falta sensor)?

- A) "O sistema deve ser escalável o suficiente para aguentar a abertura da agenda de segunda-feira de manhã, quando todo mundo entra junto."
- **B) "QUANDO duas requisições pedirem a mesma vaga ao mesmo tempo, o serviço DEVE confirmar exatamente uma (201) e recusar a outra (409)."** ✅
- C) "ENQUANTO o mentor tiver até 1.000 vagas, o GET /mentores/:id/vagas DEVE responder com p95 < 50 ms. Sensor: tests/nfr/desempenho.test.js."
- D) "A listagem de vagas precisa aguentar o pico de acessos do começo da semana sem cair."

**Resposta: B.** A segunda frase tem gatilho e número exato, mas ninguém mede: enquanto não existir o teste que dispara as duas requisições juntas, ela é promessa. A primeira e a última são desejos (sem número). A terceira atravessou as quatro etapas.

### 6. [Antes de sair] Rodaram 4 vezes o teste de duas requisições simultâneas para a mesma vaga. Resultados: [201, 201], [201, 409], [201, 409], [201, 500]. O NFR-1 pede exatamente um 201 e um 409. Um colega sugere: "é flake, bota retry de 3 tentativas na CI". O que os números dizem?

- A) É flake mesmo: com o retry de três tentativas configurado na CI, a rodada ruim acaba se resolvendo sozinha e o pipeline inteiro volta a ficar verde e estável.
- B) O teste mede errado: concorrência de verdade só acontece em produção, com requisições reais batendo no mesmo milissegundo.
- C) O 500 mostra que o tratamento de disputa já existe e funciona; o que precisa mudar é só o código de status previsto na spec.
- **D) Há defeito de concorrência intermitente: numa rodada as duas levaram a mesma vaga. Exatidão não se cumpre na média, e retry só esconde o bug.** ✅

**Resposta: D.** Flake é teste instável sem causa no código. Aqui há causa: agendamento duplo, o bug mais caro do domínio. Retry transforma um defeito intermitente num CI verde permanente. Concorrência se testa de propósito, com as duas requisições ao mesmo tempo, e o NFR não admite 'quase sempre'.

## Lição 3. Agente = LLM + Harness

Link: https://oliviasmim.github.io/pda-pais-das-specs/#/licao/beba-me

### 1. [Antes de ler] Duas equipes pararam de ver a IA inventar regra de negócio. A equipe A trocou para um modelo mais novo. A equipe B pôs a regra no AGENTS.md e um teste que falha quando a regra reaparece. Qual diferença importa?

- A) Nenhuma diferença real: contexto é contexto, e na prática as duas mudanças mexem no comportamento do agente pelo mesmo caminho.
- B) A da equipe A é melhor: modelo mais novo também escreve testes melhores, então acaba cobrindo o lado do guia e o do sensor com uma jogada só.
- C) A da equipe B é melhor porque, uma vez escrita a regra, o guia dispensa o sensor: a partir desse dia, o AGENTS.md garante tudo sozinho.
- **D) A mexe no modelo, que você não controla e que muda sem aviso. B mexe no harness, que você escreve, versiona e testa, e que continua lá na próxima troca de modelo.** ✅

**Resposta: D.** A equipe B respondeu "que peça do harness faltou?" e pôs as duas: a regra no AGENTS.md (guia) e o teste que falha (sensor). Se o próximo modelo voltar a inventar a regra, o teste fica vermelho. A equipe A não tem como saber.

### 2. [Antes de ler] No mapa guia-e-sensor, onde entra o teste de aceite escrito ANTES do código?

- A) Só guia: enquanto o código alvo ainda não existe, o teste não tem nada contra o que medir, então não pode acusar erro nenhum.
- B) Só sensor: antes da implementação ele não roda contra nada; é só depois de pronto que ele aprova ou reprova a entrega da feature.
- **C) Os dois: antes, diz ao agente exatamente o que precisa passar; depois, mede se passou. Por isso TDD combina tão bem com agente.** ✅
- D) Nenhum: TDD é metodologia de trabalho da equipe, um acordo entre pessoas, e não peça do harness que o agente executa.

**Resposta: C.** Antes do código, o teste vermelho diz ao agente o que é pronto: status, corpo, mensagem. Depois, o mesmo arquivo roda e reprova o que não cumpre. É a única peça do harness que trabalha nos dois momentos.

### 3. [Confira] Sessão aberta há três horas, janela passando dos 70%, cheia de logs e tentativas. O agente repete um erro que tinha corrigido há uma hora. Qual a melhor reação?

- A) Instruir o agente a ignorar os logs antigos e focar só na task atual: resolve sem perder nada do contexto valioso que ele já acumulou na sessão.
- B) Apagar os arquivos de log do disco da máquina, assim o modelo passa a ler menos texto nas próximas chamadas da sessão.
- C) Colar a correção de novo no chat, desta vez com bastante ênfase, porque é pela repetição que o modelo fixa a instrução.
- **D) Abrir uma sessão nova levando só a spec e a task: o problema é a janela lotada (a dumb zone), e mais texto por cima agrava a causa.** ✅

**Resposta: D.** Passou dos ~60% da janela, o agente esquece o que leu no começo (a spec) e repete erro. Colar a correção de novo só põe mais texto na mesma janela lotada. Sessão nova com a spec e a task volta para a smart zone. E apagar o log do disco não muda nada: o que já foi lido está na janela, não no disco.

### 4. [Confira] A CI já tem lint, type check, build, testes e npm audit. Onde um revisor que usa LLM (o sensor inferencial) agrega?

- A) Em tudo: com contexto bem escrito, ele enxerga tudo o que as regras fixas enxergam e ainda aquilo que regra nenhuma escrita vai alcançar.
- B) Só em estilo e nos nomes de variável, que é o único tipo de julgamento que sobra depois de os cinco terem rodado.
- **C) No que os cinco não veem: regra não pedida, caso de falha que sumiu, teste que só testa o mock. Custa tokens, pode errar, entra depois.** ✅
- D) Em nada: sensor que pode errar não é sensor, e os cinco computacionais juntos já cobrem qualquer PR que chegar.

**Resposta: C.** Lint, tipos e testes dão sempre a mesma resposta e custam pouco, mas só conferem o que alguém escreveu como regra. Um handler limpo que inventa uma regra de negócio passa nos cinco. O revisor com LLM pega esse caso, gasta tokens e às vezes erra, por isso entra depois dos cinco, sem substituir nenhum.

### 5. [Antes de sair] Qual Carta de Destino vira teste sem precisar de nenhuma pergunta a mais?

- A) Feature: cancelar mentoria. Funciona: cancelar um agendamento confirmado. Falha: cancelar de novo precisa ser impedido pelo sistema. NFR: rápido. Sensor: testes.
- B) Feature: cancelar mentoria. Funciona: DELETE /agendamentos/1 devolve 200 com o corpo do agendamento. Falha: agendamento inexistente devolve 409 {"erro":"Agendamento já cancelado"}. Sensor: CI em todo push.
- C) Feature: cancelar agendamento pela API. Funciona: 200 com o status cancelado no corpo. Falha: 404. NFR: aguentar 200 requisições por minuto. Sensor: carga.
- **D) Feature: cancelar mentoria. Funciona: DELETE /agendamentos/1 → 200 {"status":"cancelado"} e a vaga livre. Falha: repetir → 409 {"erro":"Agendamento já cancelado"}. Sensor: aceite na CI.** ✅

**Resposta: D.** Com a última, dá para escrever o teste agora: entrada, status, corpo exato e o efeito na vaga. A primeira tem "rápido" e "impedido", que não viram assert. A segunda troca o contrato: agendamento inexistente é 404 {"erro":"Agendamento não encontrado"}, e o 409 é de quem cancela duas vezes. A terceira deixa o 404 sem mensagem e mede vazão com um teste de carga que não diz onde roda.

### 6. [Antes de sair] O subagent de investigação leu 20 mil tokens de log e devolveu 300 palavras com a causa raiz. A conta total de tokens foi MAIOR do que seria sem ele. Quando essa troca vale a pena?

- A) Nunca: o objetivo de dividir o trabalho entre agentes é justamente gastar menos tokens na conta total do projeto.
- B) Quando o subagent roda num modelo mais barato, porque aí o custo total em tokens da sessão cai sempre, seja qual for o tamanho do log analisado.
- **C) Quando o que falta não é token, é janela limpa no principal: você paga os tokens do subagent para o principal seguir na smart zone.** ✅
- D) Quando, de qualquer jeito, você ia precisar ler o log inteiro com os próprios olhos dentro da janela principal.

**Resposta: C.** Subagent não economiza token: ele compra janela limpa. Os 20 mil tokens de log ficam na janela dele e somem, e o principal recebe só as 300 palavras. Se a janela principal está folgada e a tarefa cabe nela, o subagent só aumenta a conta.

## Lição 4. Worktrees em paralelo

Link: https://oliviasmim.github.io/pda-pais-das-specs/#/licao/cha-do-chapeleiro

### 1. [Antes de ler] Três agentes na mesma pasta, um por task. Cada task registra uma rota em src/app.js, nenhum comando falha, e no fim só uma das três rotas existe na main. O git não apontou conflito nenhum. De onde veio a perda?

- A) Do merge: quando três branches tocam o mesmo arquivo, o git escolhe um dos lados por conta própria e descarta todo o resto sem emitir aviso nenhum.
- **B) Da pasta compartilhada: cada agente gravou o app.js que tinha lido, a última gravação apagou as outras, e o merge juntou o que sobrou.** ✅
- C) Do npm install: três instalações disputando a mesma pasta ao mesmo tempo corrompem o node_modules e somem com arquivos de rota.
- D) Dos testes de aceite rodando fora de ordem, que removem do registro de rotas aquilo que não estava coberto pela spec.

**Resposta: B.** A armadilha está em 'nenhum comando falhou'. O estrago aconteceu antes do git: três processos editando o mesmo arquivo, cada um salvando por cima da leitura que fez. Por isso o git não tinha conflito para mostrar: quando o merge rodou, as rotas já tinham sumido do arquivo.

### 2. [Antes de ler] git worktree add ../wt-x main devolve: fatal: 'main' is already used by worktree. Por que o git recusa, em vez de só avisar e deixar você seguir?

- A) Porque worktree ainda é um recurso experimental do git, e a ferramenta evita por precaução as combinações que ela não consegue proteger sozinha contra erro.
- B) Porque branch protegida pelas regras do repositório só pode ser aberta por uma pessoa de cada vez em qualquer pasta do time.
- **C) Porque dois worktrees na mesma branch voltam ao problema da pasta única: duas pastas mexendo na mesma branch, com um commit atropelando o outro.** ✅
- D) É um comportamento defeituoso das versões antigas do git, e a saída aceita pela comunidade é rodar o mesmo comando com --force.

**Resposta: C.** Uma branch em duas pastas devolve o problema que o worktree veio resolver, com um passo a mais de distância. Crie uma branch nova com -b. O --force existe para quem sabe que está quebrando a proteção de propósito.

### 3. [Confira] Você abre a sessão no worktree novo e o servidor não sobe: faltam o .env e o node_modules. Seu colega conclui que o worktree veio quebrado. O que você responde?

- A) O worktree clonou só a branch, sem os objetos do repositório inteiro: é preciso rodar git fetch dentro da pasta nova para baixar todo o restante antes de começar.
- B) O agente não tem permissão de escrita em pastas criadas como worktree: um chmod recursivo nas pastas novas resolve.
- C) O .env só pode existir na branch main: crie uma branch separada de configuração com ele versionado para todos os worktrees.
- **D) Nada quebrado: o worktree compartilha o .git, não os arquivos ignorados. Rode npm install em cada worktree e copie o .env (ou liste no .worktreeinclude).** ✅

**Resposta: D.** Cada worktree se prepara sozinho: o que está no .gitignore não viaja. E cuidado com a terceira opção: versionar .env em branch é vazar segredo para o histórico inteiro do repositório.

### 4. [Confira] Na agenda de mentorias, o conflito em src/app.js se resolveu mantendo as duas linhas app.use(...). Seu colega generaliza: "conflito se resolve sempre aceitando os dois lados". Onde essa regra quebra?

- A) Só em arquivos de teste, que por convenção de equipe jamais deveriam entrar em conflito, então ali a regra nem chega a valer.
- B) Não quebra: aceitar os dois lados e apagar os marcadores de conflito é a definição mesma de resolução de merge em qualquer fluxo de trabalho moderno com git.
- **C) Quando os dois lados mudaram a mesma lógica de formas diferentes: juntar os dois textos gera código contraditório. Quem decide é você, de spec na mão.** ✅
- D) Quando a branch acumula muitos commits seguidos, porque o diff resultante fica grande demais para qualquer junção automática.

**Resposta: C.** "Manter os dois" funcionou na agenda porque eram duas rotas independentes registradas no mesmo ponto. Duas implementações diferentes da mesma validação, juntas no mesmo trecho, viram código que faz duas coisas ao mesmo tempo. Aí quem escolhe qual fica é você, com a spec aberta.

### 5. [Antes de sair] Você mergeou as três branches de uma vez, resolveu os conflitos e agora npm test quebra em T1 e T2 ao mesmo tempo. Qual hábito teria mantido o problema pequeno?

- A) Mergear sempre em ordem alfabética das branches, porque assim a ordem fica determinística e o histórico da integração fica fácil de reler depois, com calma.
- **B) Um merge por vez, com os testes das três tasks verdes na main antes do próximo: o culpado é sempre o último merge, e é um conflito por vez.** ✅
- C) Rodar os testes dentro de cada worktree e partir para o merge: o que está verde dentro do worktree estará verde na main.
- D) Resolver todos os conflitos pela interface do GitHub e rodar os testes uma única vez, já no fim de tudo.

**Resposta: B.** Teste verde dentro do worktree não fala da main: o conflito mora na junção. Um merge por vez transforma 'quem quebrou?' em pergunta com resposta imediata. Merge de tudo junto transforma três problemas pequenos num único mistério.

### 6. [Antes de sair] Seu colega rodou claude -w agendar, o agente terminou T1 e agora o git status da pasta principal mostra .claude/ como pasta nova, não rastreada. Ele quer dar git add . e commitar. O que você responde?

- A) Não: o claude -w clonou o repositório inteiro ali dentro, e o commit duplicaria o histórico no projeto.
- B) Pode: .claude/worktrees/ guarda a configuração da sessão, e o time precisa dela versionada para usar o mesmo agente.
- C) Pode, desde que apague a pasta depois: o claude -w só dá um nome à sessão, e a pasta é cache que o Claude Code recria.
- **D) Não: ali está o worktree .claude/worktrees/agendar, da branch worktree-agendar. O código de T1 já está nos commits dessa branch. Ponha .claude/worktrees/ no .gitignore.** ✅

**Resposta: D.** claude -w agendar cria o worktree em .claude/worktrees/agendar, numa branch nova worktree-agendar, e abre a sessão lá dentro. O trabalho mora nos commits da branch, então a pasta fica fora do git. Também não é clone: o histórico é o mesmo. Ao sair sem mudanças, o Claude Code remove a pasta sozinho; o .gitignore é com você.

## Lição 5. Padrões de orquestração

Link: https://oliviasmim.github.io/pda-pais-das-specs/#/licao/baralho-da-rainha

### 1. [Antes de ler] Em qual destes cenários vale pagar o custo de rodar agentes em paralelo?

- A) Três tasks em cadeia (extrair a validação, usar a validação nova no cancelamento, ajustar os testes), com uma hora estimada para cada.
- **B) Duas tasks de 4 horas, independentes, em arquivos separados, cada uma com teste de aceite próprio e 10 minutos de integração prevista.** ✅
- C) Uma task única de 6 horas que precisa enxergar o projeto inteiro de uma vez para tomar cada decisão do caminho.
- D) Duas tasks independentes de 20 minutos cada, com setup de worktree e integração juntos custando cerca de 2 horas.

**Resposta: B.** O paralelo se paga quando a task é grande, as partes não dependem umas das outras e a integração é curta. Na cadeia, não há o que rodar junto. Na task que precisa ver tudo, não há o que dividir. Na última, subir worktrees e integrar custa seis vezes o trabalho.

### 2. [Antes de ler] Três tasks passam no teste do paralelo nas três primeiras perguntas: são independentes, mexem em arquivos diferentes e têm teste de aceite. Mas a integração prevista são dois dias de costura. Veredito?

- A) Paralelo, com ressalva: passou em três das quatro perguntas, e a maioria decide.
- B) Supervisor: um agente dedicado só à integração cuida da quarta pergunta sem atrasar as tasks.
- C) Depende de ter agentes parados no time: se já estão ociosos, subir mais um sai de graça.
- **D) Não paralelo: um "não" já reprova, e dois dias de costura engolem o ganho de rodar junto.** ✅

**Resposta: D.** Cada pergunta do teste é um portão: basta um "não" para reprovar. Dois dias de integração são o maior custo da decisão, maior que as próprias tasks. As mesmas três tasks em sequência, com a main sempre verde, saem mais baratas.

### 3. [Confira] Um colega propõe rodar pesquisa, plano e implementação da mesma feature em três subagents EM PARALELO, "para ganhar tempo". O que responder?

- **A) Não ganha tempo: a saída da pesquisa é a entrada do plano, e a do plano é a da implementação. Em cadeia, o paralelo vira sequencial com pedágio.** ✅
- B) Boa ideia, desde que cada subagent rode no seu worktree: a pasta separada elimina a dependência entre as etapas.
- C) Pode funcionar, se um supervisor ficar de prontidão para refazer qualquer etapa que travar por falta de contexto.
- D) Não funciona: por segurança, subagents não podem ler os arquivos do projeto principal.

**Resposta: A.** O plano precisa do resultado da pesquisa, e a implementação precisa do plano. Então os três subagents nunca rodam juntos de verdade: dois ficam esperando ou chutando. Se o motivo de dividir é ter contexto limpo em cada etapa, o arranjo certo é o sequencial, com um resumo claro passando de uma etapa para a outra.

### 4. [Confira] Quatro revisores especializados rodaram em paralelo num PR grande e voltaram com 12 achados: 5 duplicados e 2 contraditórios (um pede 400, outro pede 404, na mesma linha). O que faltou?

- A) Mais dois revisores de outras especialidades, para decidir as contradições no voto.
- B) Nada: desempatar revisores é trabalho de quem escreveu o código.
- C) Rubricas mais detalhadas para cada revisor, até os quatro concordarem sozinhos em todo PR.
- **D) Um supervisor: tirar os duplicados e desempatar com um critério só (a spec), em vez de devolver 12 achados soltos.** ✅

**Resposta: D.** O paralelo entrega achados soltos. Alguém precisa transformar isso em um veredito. Sem supervisor, esse alguém é o autor do PR, ou você. Rubrica reduz a diferença entre revisores, mas quem desempata é a consolidação, com a spec como critério.

### 5. [Antes de sair] Um vídeo mostra um "swarm de 8 agentes" revisando um PR: quatro leem partes do diff em paralelo e um "agente líder" junta os relatórios num veredito. O que há por baixo do nome?

- A) Um padrão de orquestração novo, que só os modelos da última geração conseguem rodar.
- **B) Paralelo com supervisor, só que com mais agentes. As quatro perguntas do teste do paralelo continuam decidindo se vale.** ✅
- C) Oito MCPs de revisão chamando ferramentas de análise estática ao mesmo tempo no mesmo PR.
- D) Um único modelo grande em que oito personas de revisor discutem entre si até chegar a um consenso.

**Resposta: B.** Tira o nome e olha o desenho: quatro leitores ao mesmo tempo (paralelo) e um que junta os relatórios (supervisor). Quando alguém disser "vamos fazer um swarm", pergunte qual dos quatro padrões, com quantos agentes e por que um agente único não basta.

### 6. [Antes de sair] Um time paralelizou 4 tasks da agenda de mentorias e entregou 30% mais devagar do que a mesma entrega feita com um agente só. O líder pergunta se a tentativa valeu ao menos como aprendizado. Qual comparação fecha a conta?

- **A) Tempo de relógio e custo para entregar as mesmas 4 tasks com os mesmos testes verdes. Se um agente entrega igual, o resto era bloat.** ✅
- B) Tokens gastos pelo paralelo comparados aos tokens que o agente único teria gasto.
- C) Conflitos de merge resolvidos por hora em cada um dos dois arranjos.
- D) Percentual de tempo em que cada agente do paralelo ficou parado esperando os outros.

**Resposta: A.** É a carta Navalha aplicada aos agentes: vence o arranjo mais simples que passa nos mesmos testes. Olhando só tokens, só conflitos ou só tempo parado, você ganha a discussão e erra a decisão.

## Lição 6. Gates de CI

Link: https://oliviasmim.github.io/pda-pais-das-specs/#/licao/cortem-lhe-a-cabeca

### 1. [Antes de ler] O agente escreveu a feature, escreveu os testes DEPOIS do código, rodou e respondeu: "tudo passando ✅". O que falta para isso virar prova?

- A) Um relatório de cobertura acima de 80%, anexado na mesma mensagem em que o agente declara a entrega.
- **B) Um teste que existiria mesmo sem esse código: escrito antes e falhando sem ele (TDD), ou escrito por quem não fez a feature.** ✅
- C) Uma segunda IA, de outro fornecedor, rodando a mesma suíte de testes para tirar o viés de quem escreveu.
- D) A suíte rodada duas vezes seguidas na mesma máquina, para descartar teste instável.

**Resposta: B.** Teste escrito depois do código tende a descrever o que o código faz, e não o que a spec pede. Se a suíte é a mesma, outra IA ou outra rodada só repetem o mesmo resultado. O teste escrito antes falharia sem a feature: é isso que transforma "confia em mim" em prova.

### 2. [Antes de ler] O DELETE /agendamentos/7 devolve 200 com o corpo certinho, mas esquece de liberar a vaga (livre continua false). Qual sensor pega isso?

- A) Type check: a resposta saiu com um campo de tipo diferente do que quem chama a rota espera.
- B) Build + smoke: um efeito colateral esquecido costuma aparecer quando o servidor sobe numa máquina limpa.
- C) npm audit: vaga que não libera depois de cancelar costuma vir de dependência com vulnerabilidade conhecida.
- **D) Teste de aceite com duas chamadas: DELETE e depois GET /mentores/:id/vagas, conferindo que a vaga voltou.** ✅

**Resposta: D.** Lint, tipos, build e audit conferem a forma do sistema: sintaxe, tipos, se ele liga, dependências. A resposta do DELETE está com a forma certa. O erro está no efeito, e efeito só aparece num teste que olha o estado depois da ação. É o "não pega" de cada linha da tabela de sensores.

### 3. [Confira] Na sua máquina tudo funciona e todos os testes passam. Na CI, o passo build + smoke falha numa máquina limpa. Que defeito esse sensor pega e os testes não?

- A) Uma regra de negócio que o agente trocou por uma suposição dele no meio da implementação.
- B) Uma função cuja complexidade passou do limite combinado na regra de lint do projeto.
- **C) Arquivo esquecido fora do git, variável de ambiente faltando, erro que só aparece ligando o sistema do zero.** ✅
- D) Um teste que confere exatamente o valor que o próprio mock foi programado para devolver.

**Resposta: C.** "Funciona na minha máquina" tem um motivo literal: a sua máquina tem coisas que o repositório não tem (um config/ no .gitignore, uma variável no seu terminal). O smoke liga o sistema numa máquina que só tem o que está no git.

### 4. [Confira] O hook PreToolUse bloqueia Edit e Write em tests/aceite/. Mesmo assim o agente alterou um teste de aceite e a CI ficou verde: ele usou sed -i pelo Bash. O que faltava?

- **A) Um segundo hook com matcher "Bash" barrando comandos que mexem em tests/aceite/, ou a guarda de checksum na CI.** ✅
- B) Um prompt mais firme, explicando com todas as letras que sed -i também conta como edição e é proibido.
- C) Trocar o matcher por MultiEdit, que é a ferramenta que o Bash usa por baixo dos panos para editar arquivo.
- D) Passar o hook para PostToolUse, o momento em que o arquivo já foi alterado e dá para ver a mudança.

**Resposta: A.** O matcher define o que o hook enxerga: só Edit e Write. Escrita por outra porta (Bash, script, apply_patch) passa reto. Prompt é guia, o agente pode ignorar. PostToolUse roda depois que o arquivo já mudou. Por isso a lição mantém a guarda na CI mesmo com o hook: cada camada cobre o buraco da anterior.

### 5. [Antes de sair] Você vai pôr um subagente revisando cada PR na CI (um sensor inferencial). Por que ele entra DEPOIS de lint, tipos, build e testes, e nunca no lugar deles?

- A) Porque a action de revisão do GitHub só aceita rodar como último passo de um job.
- B) Porque um sensor inferencial não tem permissão para bloquear um merge no GitHub.
- **C) Porque ele custa token e pode responder diferente a cada vez; o sensor barato e previsível filtra antes.** ✅
- D) Porque modelo de linguagem não entende sintaxe de código, então o lint precisa vir antes.

**Resposta: C.** Fail fast também é falhar barato: lint em 20 segundos antes de testes de um minuto, testes antes de gastar token de modelo. O sensor inferencial pode sim bloquear e entende sintaxe. A ordem é por custo e por previsibilidade.

### 6. [Antes de sair] Como você PROVA que o gate de lint da main bloqueia de verdade?

- A) Lendo o YAML e conferindo que o passo npm run lint está no job gates, sem continue-on-error.
- B) Olhando o badge verde de CI no README e o histórico de execuções verdes na aba Actions.
- C) Rodando npm run lint na sua máquina e vendo que ele passa nos últimos commits da main.
- **D) Abrindo um PR que quebra o lint de propósito e vendo o check vermelho e o merge travado. Depois, desfaz.** ✅

**Resposta: D.** É a carta Contraprova aplicada à CI: a prova de que o gate bloqueia é ver ele bloqueando, uma vez, na sua frente. YAML certo, badge verde e lint local mostram que o sensor existe. Nenhum deles mostra que a proteção da main exige o check.

## Lição 7. Revisão em camadas

Link: https://oliviasmim.github.io/pda-pais-das-specs/#/licao/julgamento

### 1. [Antes de ler] O agente abriu um PR de 278 linhas. Qual destas atitudes é "sentença primeiro, veredito depois", a ordem invertida?

- A) Escrever o teste de aceite primeiro, ver ele falhar no vermelho pelo motivo certo e só então implementar o código que o faz passar.
- B) Rodar a CI completa, com lint e testes, antes que qualquer pessoa do time comece a ler o pull request.
- C) Exigir dois aprovadores humanos diferentes antes de liberar o botão de merge na main.
- **D) Aprovar porque o agente disse "pronto, testes passando" e a CI está verde, ou ler tudo na ordem e aprovar por cansaço.** ✅

**Resposta: D.** A primeira opção é TDD, e TDD é a ordem certa: o veredito (o teste falhando) vem antes do código. A ordem invertida é decidir sem olhar a evidência. Tanto faz se foi por confiar no "pronto" de quem escreveu ou por chegar cansada na linha 200: nos dois casos, ninguém conferiu qual teste prova o quê.

### 2. [Antes de ler] Você leu só a camada 2 do diff de T1: rotas, status, constantes e dependências, sem abrir o corpo das funções. Que problema essa camada pega melhor do que a leitura linha a linha?

- **A) Ausências: a spec pede 409 para vaga ocupada e nenhuma linha do diff tem 409. O que falta aparece mais barato aqui do que no corpo.** ✅
- B) Erros de sintaxe, variáveis declaradas e nunca usadas, imports esquecidos ou duplicados no topo do arquivo.
- C) Uma condição faltando dentro de um if que já existia, do tipo que só aparece no caso de borda certo.
- D) Um comentário desatualizado que ainda descreve um comportamento que o código já não tem.

**Resposta: A.** O corpo mostra o que o código faz. A camada 2 mostra o que ele tem e o que ele não tem, e dá para comparar direto com a tabela da spec. Sintaxe e import esquecido o lint pega na camada 0. Condição de borda e comentário velho só aparecem lendo o corpo.

### 3. [Confira] Teste novo no PR: "T2 libera a vaga ao cancelar". Ele monta um repoFalso cujo cancelar() grava livre=true, chama cancelar(7) direto nele e confere que livre virou true. A rota DELETE nunca é chamada. Que bug esse teste pegaria?

- A) O cancelamento que não libera a vaga, já que o nome do teste descreve exatamente esse comportamento.
- B) Um erro de status, como a rota devolver 200 num caso em que a spec pede outro código.
- C) Dois cancelamentos chegando ao mesmo tempo para o mesmo agendamento confirmado.
- **D) Praticamente nenhum: ele mede o próprio mock, não a rota. Se o DELETE real nunca tocar o repositório, o teste segue verde.** ✅

**Resposta: D.** É a Falsa Tartaruga. O teste chama o mock e confere o que o mock fez, então passa com qualquer rota, até com uma rota que não existe. O nome promete "libera a vaga ao cancelar", mas nada no teste passa pela rota. Para pegar o bug, ele precisa chamar DELETE /agendamentos/:id e olhar a vaga depois.

### 4. [Confira] A guarda da CI compara os testes de aceite com um arquivo de checksums. Um PR alterou o teste e, no mesmo commit, atualizou o arquivo de checksums. A guarda ficou verde. O que deu errado?

- A) Checksum só vale na primeira execução; a CI precisa recalcular todas as hashes a cada push da branch.
- B) A CI rodou antes de o commit existir no repositório, e essa ordem escondeu a mudança.
- C) Checksum não percebe alteração pequena no arquivo; ele só detecta remoção e renomeação.
- **D) O arquivo de checksums estava ao alcance do agente: quem pinta a rosa pinta a régua junto. A referência precisa ficar fora do PR, na main protegida.** ✅

**Resposta: D.** O checksum funcionou: ele comparou o teste novo com uma referência nova, que o próprio agente escreveu. Se a régua pode ser editada no mesmo PR que ela mede, a guarda não protege nada. A comparação tem de ser contra a versão da main, que o PR não consegue mudar.

### 5. [Antes de sair] O subagent cetico-de-testes rodou com Edit e Write liberados. Em vez de apontar o problema, ele mudou a asserção do teste para bater com o status que o código devolvia. O que deu errado, e onde?

- A) Só a falta de aviso: o problema foi editar o arquivo sem pedir confirmação para alguém do time antes.
- B) Nada, na prática: ele economizou um ciclo de revisão que o time teria que fazer na mão.
- C) Só o modelo: um modelo menor não entende asserção de teste bem o suficiente para revisar.
- **D) Duas coisas: o revisor virou autor e perdeu a independência, e pintou a rosa, ajustando o teste ao código em vez de medir o código contra a spec.** ✅

**Resposta: D.** Revisor existe para apontar, com arquivo:linha e evidência. Com permissão de escrita, o caminho mais curto para "terminar" quase sempre é mexer no teste. Por isso o revisor tem só Read, Grep e Glob, e disallowedTools: Edit, Write no frontmatter.

### 6. [Antes de sair] Em três PRs revisados à mão e por subagent, o humano achou ausências (o 409 que sumiu, o caso sem teste) e o agente achou diferenças exaustivas (mensagens de erro caractere por caractere). Os dois erraram nas mesmas partes: as que não tinham spec. O que você muda no processo?

- **A) Mantém os dois revisores, porque pegam defeitos diferentes, e completa a spec: o buraco que derrubou os dois lados está nela.** ✅
- B) Coloca mais revisores humanos, porque ausência é o defeito mais caro e só gente consegue ver.
- C) Deixa o subagent revisar sozinho daqui em diante, porque ele é mais exaustivo e sai mais barato por achado.
- D) Sobe a cobertura mínima de testes do projeto, porque as falhas dos dois lados apontam para buraco na suíte.

**Resposta: A.** Se humano e máquina erram no mesmo lugar, o problema está no que os dois usam para comparar. Sem a linha na spec, cada revisor decide por opinião, gente ou LLM. Cobertura não resolve: dá para ter 100% de cobertura testando a regra errada.
