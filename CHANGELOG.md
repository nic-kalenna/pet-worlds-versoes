# Changelog do Pet Worlds

Este arquivo lista, versão por versão, o que entrou, o que mudou e o que foi corrigido. A mais nova fica no alto. As versões antigas, com os arquivos para baixar, ficam nas releases do GitHub.

## 0.15.4: correções da revisão de bugs, 02/12/2026

### Corrigido
- O radar (o aviso de parede e o radar da frente e dos lados) dizia "parede" no portão do lote, porque o portão fica no muro. Agora ele acha a porta.
- Quando o jogo desiste de reconectar ao servidor, ou o servidor manda você embora, a sua casa volta para a Rua das Gaivotas, como ao desconectar pelo menu. Antes ela ficava presa ao lote, com a porta antiga fechada, mesmo offline.
- Em "não perturbe", o bilhete deixado na sua porta e a campainha chegam em silêncio e ficam como não lidos no histórico privado, como as mensagens privadas. Antes tocavam e eram lidos na hora.
- O /reply logo depois de entrar responde a quem mandou a última mensagem guardada enquanto você estava fora. Antes ele não sabia para quem responder.
- Jogando offline, enquanto o save ia para o servidor em segundo plano, o jogo abria o perfil do disco a cada quadro. Agora só confere quando vai mandar.
- Servidor: comandos do jogo com apelido (/tell, /pm, /msg, /block, /unblock, /name...) dados pela linha de comando do Debian davam um erro interno. Agora respondem que só funcionam dentro do jogo.
- Servidor: uma conexão que caía no mesmo instante em que recebia uma mensagem podia interromper o envio de "quem está perto" para todos naquele décimo de segundo, e deixar de avisar que uma casa ficou fechada.
- Servidor: com muitas mensagens chegando sem parar, o tick (quem está perto, a gravação dos saves e o /reboot marcado) podia atrasar. Agora ele roda na hora certa.

## 0.15.3: a Vila das Casas com 40 lotes, 02/12/2026

### Novo
- A Vila das Casas agora tem 40 lotes, perto da praça e da casa da Rua das Gaivotas. Os lotes 1 a 4 continuam no mesmo lugar, e as casas que já existem não mudam. Os portões aparecem no radar e pelo teclado, cada um no seu lote.
- Para a equipe: quando 80% dos lotes tiverem dono, o servidor avisa (no registro e para quem é da equipe e está conectado) que é hora de abrir um bairro novo na borda da cidade.

### Mudou
- Uns 300 prédios fechados perto da praça deram lugar aos lotes novos. Os outros prédios continuam com o mesmo id e no mesmo lugar.

### Corrigido
- A cidade sai igual no jogo e no servidor mesmo sem os arquivos de idioma (o mercado e a padaria eram achados pelo nome traduzido).

## 0.15.2: o portão da sua casa, 02/12/2026

### Corrigido
- Online, o portão do seu lote na Vila das Casas não levava para dentro da sua casa: o portão fica no muro do lote, e o jogo tratava como parede. Agora você entra andando contra o portão ou apertando Enter nele.
- Online, a porta antiga da Rua das Gaivotas ainda levava para a sua casa. Agora ela fica fechada online; a sua casa é a do seu lote. Offline, a casa da Rua das Gaivotas continua sendo a sua.
- Se algo desfizer a ligação da sua casa com o portão do lote, o jogo liga de novo sozinho.

### Mudou
- Enter numa porta entra por ela, como andar contra a porta.

## 0.15.1: o save nos dois lados, o status e o menu de criar conta, 01/12/2026

### Novo
- O save nos dois lados: com a conta online, o jogo guarda o save no aparelho e manda uma cópia para o servidor.
  - Jogando online, o save vai logo depois de cada vez que o jogo salva (no máximo de 20 em 20 segundos) e ao sair.
  - Jogando offline, com o perfil ligado a uma conta, o save vai em segundo plano de 5 em 5 minutos, se algo mudou, e ao sair, sem você aparecer online.
  - O servidor grava os saves a cada 10 minutos e quando o jogador sai. A chave de sessão do aparelho nunca vai para o servidor.
- "Qual save manter?": se o save do aparelho e o do servidor forem diferentes (por exemplo, você jogou em outro aparelho), o jogo mostra os dois, com a data, os pets e as moedas, e você escolhe. O que sai fica guardado numa cópia, na pasta perfis/copias. Esc decide depois.
- O menu novo de criar conta: nome da conta, nome do personagem, senha, repetir a senha, e-mail (opcional, para recuperar a senha), país (com "Não informado") e a caixa "Marcar presença online". Marcada, a conta é criada também no servidor, com o save igual nos dois lados; desmarcada, a conta fica só neste aparelho. Depois, "Enviar" ou "Cancelar e voltar".
- O seu status: online (o padrão ao entrar), ausente ou não perturbe. Muda no menu **Servidor** ou com `/online`, `/away` e `/dnd`.
  - Em não perturbe, as mensagens privadas chegam em silêncio e ficam como não lidas. Ao voltar para online, o jogo diz quantas são.
  - Quem manda uma mensagem privada fica sabendo se você está ausente ou em não perturbe.
  - Na lista do **F6**, aparece quem está ausente ou em não perturbe.
- O histórico privado: as 20 mensagens privadas mais recentes, mandadas e recebidas, voltam ao entrar. Só você vê o seu.

### Mudou
- Quando você manda uma mensagem no chat ou no privado, o jogo toca o som e lê o que você mandou.

## 0.15.0: a loja sempre cheia, a campainha e a conta segura, 01/12/2026

### Novo
- A loja Animais & Vida nunca fica vazia, online e offline. Com menos de 2 pets, chegam novos na hora; depois, chega um a cada 10 minutos, até 12, com raças, idades e jeitos variados (às vezes filhotes). Quem está na loja ouve a chegada; online, o aviso também fica no chat local.
- Os portões da Vila das Casas dizem "Casa de fulano". Quando o dono não está conectado, dizem "Casa de fulano, indisponível no momento". Enter no portão de outra pessoa abre "Tocar a campainha" e "Deixar um bilhete na porta". Conectado, o dono ouve a campainha na hora; fora, fica sabendo ao entrar quantas vezes tocaram e quem foi, e lê os bilhetes (que ficam no histórico das mensagens privadas).
- Online, a hora do dia e o clima são os do servidor (horário de Brasília), iguais para todos. Offline, cada jogo continua com a sua hora e o seu clima.
- As frases da hora: online, a cada hora cheia do servidor, o jogo fala uma frase do momento do dia, como "está amanhecendo", "está na hora do almoço", "está ficando tarde" ou "está anoitecendo". São 20 para a manhã, 20 para a tarde e 20 para a noite, nos três idiomas, e combinam com o tempo (sem "o sol está a pino" na chuva). A tecla **T** também diz a frase, junto com a hora e o clima.
- **F2** diz o ping (o tempo que o servidor leva para responder).
- A conta segura:
  - A senha precisa ter pelo menos 6 caracteres, com letras e números.
  - Depois de 5 senhas erradas, a conta fica 5 minutos bloqueada. A cada erro, o jogo diz quantas tentativas faltam.
  - No menu **Servidor**: "Trocar a senha" (este aparelho continua entrando sozinho; os outros pedem a senha nova) e "Esqueci a senha", com um código de recuperação.
  - O código de recuperação vale 24 horas. A equipe cria com `/recoverycode nome`: se a conta tem e-mail e o servidor tem o envio configurado, o código vai por e-mail e ninguém da equipe vê; se não, ele aparece para quem pediu, que manda por mensagem privada.
  - Quando a conta entra por um aparelho novo, o jogo avisa na próxima vez que você entrar pelo seu aparelho de sempre.
  - Se o nome da conta já existe no servidor, o aviso sugere um nome livre (por exemplo, luna2).
  - Os saves no aparelho e as contas no servidor ficam criptografados. Os saves antigos abrem normalmente e são criptografados na próxima gravação.
- Para o administrador: `/reboot minutos mensagem` (e `/shutdown`) avisa todos com a sua mensagem e reinicia depois do tempo. `pet-worlds-server password conta`, só no computador do servidor, troca a senha de uma conta de administrador sem mostrar a senha na tela.

### Mudou
- O menu inicial: sem nenhuma conta, começa em "Criar conta". Com conta, a ordem é "Jogar online", "Jogar offline" e "Criar conta". Jogar offline não conecta ao servidor; jogar online entra sozinho na conta ligada, ou abre o menu do servidor para criar ou entrar.
- Volume e velocidade da voz passaram para **Shift + F2** a **Shift + F5**.
- **[** e **]** param na primeira e na última sala do chat, com o som de borda, em vez de dar a volta.
- Conectado ao servidor, o menu do Esc não tem mais "Sair sem salvar": online, o jogo sempre salva.
- O **Shift + F12** do moderador e do construtor abre direto o menu deles (moderação ou construção). Só o administrador tem o menu de testes.

### Corrigido
- O **F6** dava erro quando havia um pedido de amizade, e o pedido não aparecia na lista.

## 0.14.2: a casa no seu lote e a troca de nome, 01/12/2026

### Novo
- Trocar o nome do personagem: no menu **Servidor**, "Mudar o nome do personagem", ou `/rename NomeNovo` no chat. O pedido vai para a equipe, e um moderador ou administrador aprova ou recusa no **Shift + F12**, em "Pedidos de troca de nome". O moderador e o administrador trocam o próprio nome na hora. O nome da conta nunca muda.

### Mudou
- Ao criar a conta no servidor, o nome do personagem não vem mais escrito. Em branco, ele usa o nome do perfil.
- O menu de testes do **Shift + F12** agora é só do administrador. Para quem não é da equipe, a tecla não faz nada.

### Corrigido
- Online, todo mundo saía de casa na mesma porta da Rua das Gaivotas. Agora a sua casa sai no portão do seu lote na Vila das Casas, e o portão leva para dentro dela.
- O servidor mostrava a data da lista de contas no formato mês/dia e com 3 horas de diferença.

## 0.14.1: o servidor central, 01/12/2026

### Mudou
- O jogo já conhece o servidor do Pet Worlds: em **Servidor**, criar a conta e entrar não perguntam mais o endereço. Quem já ligou o perfil na 0.14.0 continua entrando sozinho, sem fazer nada.

## 0.14.0: o primeiro servidor, chat e equipe, 01/12/2026

### Novo
- O jogo online. Num servidor do Pet Worlds, várias pessoas andam juntas pela Cidade Beramar, se ouvem andando e conversam. O jogo continua funcionando igual sem servidor.
  - No menu da conta, **Servidor** cria uma conta num servidor ou entra numa que já existe. A conta fica ligada ao perfil, e o jogo entra sozinho das próximas vezes. A senha nunca fica guardada no jogo.
  - Quem está perto aparece no mapa como uma pessoa, com o som dos passos. Enter ou Shift + Enter nela abre as opções.
  - Na Vila das Casas, cada portão diz de quem é a casa: aberta, com a pessoa conectada, ou trancada.
  - Quem está dentro de casa não aparece para ninguém.
- O chat:
  - **;** escreve na sala do seu idioma (português, inglês ou espanhol). **[** e **]** trocam de sala: as 3 de idioma, a global (só para ler, com as mensagens de todas), a local, as mensagens privadas e, para a equipe, o chat da equipe.
  - **ç** (ou o apóstrofo, nos teclados sem ç) escreve no chat local, só para quem está no mesmo lugar. `/me` faz um emote.
  - **/** abre os sociais prontos, com som: rir, dar uma risadinha, acenar, bocejar, aplaudir, abraçar, torcer, assobiar, suspirar e pular de alegria, para ninguém ou para uma pessoa perto.
  - **vírgula** e **ponto** andam pelas mensagens da sala, sem abrir o chat.
  - Comandos com barra, em inglês: `/help` lista os que você pode usar.
- O histórico do jogo: **Page Up** e **Page Down** voltam e avançam pelas últimas 200 mensagens que o jogo falou (o que os pets fizeram, os avisos, o chat). Shift + Page Up vai para a mais antiga e Shift + Page Down para a mais nova. Funciona também sem servidor.
- **F6**: a lista de quem está conectado. Primeiro os convites e os pedidos de amizade, depois os amigos conectados, as outras pessoas e os amigos desconectados, com o "visto por último". Cada linha diz onde a pessoa está. Uma letra pula para o próximo nome com ela. Enter abre as opções: mensagem privada, convidar para onde você está ou para a frente da sua casa, estatísticas, amizade (por pedido), bloquear e denunciar.
- Mensagem privada para quem está desconectado fica guardada e chega quando a pessoa entra. Um som e um aviso quando um amigo entra ou sai, que dá para desligar nas opções.
- A equipe do servidor, com três cargos: administrador, moderador e construtor. Conectado, quem é da equipe tem no **Shift + F12** o menu de administração: contas, denúncias, mapas, relatórios sobre a equipe, o registro das ações, o chat da equipe e o servidor. Todo castigo tem tempo (10 minutos, 1 hora, 1 dia ou para sempre), e o moderador não castiga a equipe.
- Atualizações pelo servidor: `/update` diz o que há de novo, e `/update sounds`, `/update languages` ou `/update all` baixa só os sons ou os idiomas que mudaram, sem baixar o jogo inteiro.
- O espanhol, no jogo todo.
- O servidor é um programa separado, para o Debian, que quem joga não precisa baixar. Como instalar está em `docs/servidor.md`.

### Mudou
- Todos os textos do jogo, inclusive os dos mapas, dos produtos e das raças, agora ficam nos arquivos de idioma.
- As teclas de pontuação do chat valem pelo caractere que o teclado escreve: no teclado espanhol, o ; (Shift + vírgula) também abre o chat.
- As senhas, nas caixas de texto, falam "estrela" em vez da letra.

## 0.13.0: saúde, clima e o concurso de pets, 18/11/2026

### Novo
- Vacina e vermífugo, com datas. A vacina vale 14 dias e o vermífugo 7. Os pets que você já tem e os recém-adotados têm 3 dias para tomar a primeira vez. As datas seguem o calendário de verdade, mesmo com o jogo fechado. Mas, offline, o pet só sente a falta enquanto você joga:
  - com a vacina atrasada, o pet fica doente mais fácil;
  - com o vermífugo atrasado, ele sente mais fome e a saúde cai devagar, sem melhorar sozinha;
  - a Dra. Helena aplica na loja e na visita em casa (vacina 30 moedas, vermífugo 15) e diz a data da próxima. Se ainda está em dia, ela avisa e não cobra;
  - um dia antes de vencer, e quando vence, o jogo avisa;
  - a consulta também fala da vacina, do vermífugo e do peso.
- O diário do pet, no menu dele ("Diário de ..."), para ouvir linha por linha: a idade, o peso, há quantos dias ele está com você, as datas da vacina e do vermífugo, a comida favorita e o banho preferido (só depois que você descobre), o jeito, os truques e as histórias, da mais nova para a mais antiga (vacinas, doenças, truques aprendidos, concursos e descobertas).
- O peso: o pet engorda com a tigela sempre cheia, os petiscos e os doces, e emagrece com fome, passeios e brincadeiras. O diário diz o peso em quilos e se ele está magrinho, no peso certo ou gordinho.
- Clima e estações, com as estações do Brasil (o verão começa em dezembro). O tempo segue a data e a hora de verdade: sol, nublado, chuva e tempestade, com a temperatura de cada hora. No verão chove mais, com as pancadas de chuva à tarde; o inverno é seco e frio de manhã cedo.
  - A tecla T diz o tempo junto com a hora: "São 15:20. Primavera, chovendo, 21 graus."
  - O jogo avisa quando começa ou para de chover, quando vira tempestade e quando abre o sol.
  - Na chuva, os pets que estão lá fora correm para dentro, entram molhados e se sacodem. Quem está dentro não sai para o quintal. A chuva suja quem fica nela.
  - Na tempestade, os trovões assustam os pets acordados.
  - No frio, os pets ficam mais dentro de casa, cochilam mais e tremem lá fora. No calor, procuram a sombra e o cachorro ofega.
  - Sons do tempo: a chuva lá fora, a chuva no telhado quando você está dentro de casa, a tempestade, o vento, as cigarras nas tardes quentes e os grilos à noite. Os passarinhos cantam mais de manhã e ficam quietos à noite e na chuva. Os sons do tempo, da seringa, do diário e do concurso são provisórios, do Freesound, e dá para trocar depois.
- O concurso de pets na Animais & Vida, no menu da Marta. Traga o pet na coleira e pague 10 moedas de inscrição. A Marta dá as notas pela saúde, a alegria, a limpeza, o pelo, a confiança em você, os truques e o peso, com um pouco de sorte do dia, e três outros pets concorrem. O primeiro lugar ganha 100 moedas, o segundo 50 e o terceiro 25. É uma vez por dia para cada pet, com fanfarra, torcida e aplausos.
- Os sons que a Nicole escolheu no site de sons já estão no jogo, ajustados como ela pediu: o volume, o chiado de fundo tirado, os sons que estavam de um lado só agora no meio, e os sons longos cortados em vários pedaços. Quase todos têm várias versões, e o jogo sorteia uma a cada vez:
  - o trinado do gato, a campainha, o ressonar, o bocejo do cachorro e o do gato, coçar a orelha, se lamber, amassar pãozinho, se sacudir, o rabo abanando, o chorinho de medo, o sonho e o rosnado;
  - o latido pequeno e o grande dos vira-latas, os latidos de cada raça de cachorro e os miados do siamês, persa, bengal, sphynx, ragdoll e angorá.
- Abrir o diário toca o som de folhear a página, e a vacina tem o som da seringa.
- No modo desenvolvedor, dá para forçar o tempo (sol, nublado, chuva, tempestade, frio ou calor) para testar.

### Mudou
- O som dos passarinhos agora toca também no jardim da frente e na entrada do carro, e não só no quintal.

## 0.12.5: pets mais de verdade, sons da casa e correções do checkup, 18/11/2026

### Novo
- Cada pet tem a sua hora de dormir, e eles nunca vão dormir todos juntos. O cachorro dorme a noite toda e vai deitar entre 21h30 e 23h30. O gato vai mais tarde, dorme menos à noite e tira um cochilo à tarde. Fora da hora, o pet cansado ainda tira um cochilo, mas não quando metade da casa já está dormindo.
- Os pets fazem as coisas que pets de verdade fazem. O som toca de onde o pet está, e o que ele fez só é falado quando você está perto (até 4 metros), para não encher de mensagens:
  - os dois coçam a orelha com a pata, bocejam com sono e, com fome, olham para você e para a tigela pedindo comida;
  - dormindo, ressonam baixinho e às vezes sonham, mexendo as patinhas com um chorinho abafado, sem latir de verdade;
  - ao acordar, se espreguiçam e bocejam;
  - o cachorro dá umas voltinhas antes de deitar, olha para você abanando o rabo com as orelhas em pé, pula de alegria quando você chega em casa, se sacode todo depois do banho molhado e se assusta com barulho alto (a descarga e o portão);
  - o gato se lambe, amassa pãozinho, se esfrega na sua perna ronronando, pisca devagar para você (é o "eu confio em você") e às vezes traz um presente e larga aos seus pés. Ele também se assusta com barulho alto, e bufa.
- No carinho, o cachorro abana o rabo e mexe as orelhas conforme está feliz: bem feliz, abana com força e levanta as orelhas; triste, abana devagar, com as orelhas baixas. Dá para ouvir o rabo abanando.
- Som de item por perto, como o radar: quando você passa perto de uma coisa que dá para pegar (as tigelas, o regador e os brinquedos), toca um som uma vez, de onde a coisa está. Só toca de novo depois que você se afasta. As opções do som estão no site de sons.
- A geladeira de casa tem o som do motor, sempre ligado.
- Mais jeitos de pet de verdade:
  - o gato cumprimenta você com um trinado curtinho ("brrrp") quando você chega em casa;
  - o gato vira as orelhas para um barulhinho que você nem ouviu (só texto, de perto);
  - o cachorro fica agitado no fim do dia, das 20h às 22h: passeia e brinca mais, anda mais rápido e às vezes sai correndo pela casa;
  - a casa tem campainha no portão: de vez em quando, de dia, o carteiro toca. Os cachorros ouvem antes de você, latem e correm para o portão uns segundos antes de tocar. Lá de cima, você ouve de longe;
  - o cachorro fareja o seu bolso quando você tem petisco;
  - dá para oferecer um doce da padaria (o bolo ou o sonho) no menu do pet. O gato cheira e recusa, porque não sente o gosto doce, e o doce fica com você. O cachorro come, mas o jogo avisa que doce não faz bem para ele;
  - o latido do vira-lata segue o tamanho dele: mais grave no grande, mais fino no pequeno. Os vira-latas que você já tem também mudam.
- Os sons que a Nicole escolheu no site de sons: dois sons de item (um passando perto, outro do lado ou em cima da coisa), três bolas novas dentro de casa, uma na grama, o pet pegando a bola na boca, quatro bolinhas que apitam, quatro guizos para o ratinho, mais três farejares, duas cordas e dois sons de jogar. Quando tem várias versões, o jogo sorteia uma a cada vez. O bufo do gato perdeu o começo fraquinho. Os créditos dos sons do Freesound estão no CREDITOS.md.

### Mudou
- O relógio do jogo sempre mostra a hora de verdade. Com o jogo fechado, os pets continuam parados como você deixou (não sentem fome nem sede), mas a hora não fica mais para trás.
- Os pets latem e miam de vez em quando, sem hora certa, e não mais a cada poucos segundos. O agitado e o brincalhão falam mais; o calmo e o tímido, bem menos.
- O gato e o cachorro "sem raça definida" agora são da raça vira-lata.
- No Android, o jogo salva na hora em que vai para o fundo (quando você troca de app ou a tela desliga), porque o sistema pode fechar o jogo sem avisar.
- Fechar a janela com um menu que não pausa aberto (o do Shift + Enter, por exemplo) agora salva o jogo antes de fechar.

### Corrigido
- A torneira aberta quase não fazia som: a gravação da água correndo estava baixíssima. Agora ela tem uma água correndo de verdade, em volta.
- A hora do jogo travava atrás da hora de verdade cada vez que você fechava e abria o jogo.
- O jogo podia travar em casa: os pets, os carros e o salvamento automático paravam e só voltavam fechando o jogo. Acontecia quando um pet fazia cocô fora da caixa de areia, o cocô ficava no chão e depois algum pet mudava de lugar (subia a escada, saía com você na coleira, ou você comprava ou adotava algo). O próximo cocô do mesmo pet travava tudo.
- Quando um pet subia a escada, saía na coleira ou chegava em casa, os outros pets da casa esqueciam o que estavam fazendo: quem dormia na caminha continuava dormindo, mas como se fosse no chão (descansava mais devagar e outro pet podia deitar no mesmo lugar), o pega-pega parava, o pet que vinha pelo assobio desistia e a bola que rolava parava no meio. Agora cada um continua o que estava fazendo.
- A tigela (ou o brinquedo) na sua mão aparecia num lugar da casa quando você subia ao andar de cima ou saía para a rua com ela, e os pets iam comer ou beber nela lá. Agora ela fica com você, e os pets não comem na tigela que está na sua mão.
- Uma conta nova começava na hora parada da última conta aberta, e não na hora de agora.
- O pet latia e miava mesmo dormindo. Agora, dormindo, ele fica quieto, não reclama e não late quando você abre o menu dele.

## 0.12.4: menus sem pausa, tempo parado e pets mais espertos, 18/11/2026

### Novo
- Shift + Enter abre o menu do pet ou da coisa perto de você, com tudo o que dá para fazer e os detalhes. Sem nada perto, abre o menu do jogo.
- Esses menus não pausam o jogo: enquanto você escolhe, os pets continuam andando, brincando e fazendo barulho. O Esc continua pausando.
- Menu do jogo (Shift + Enter longe de tudo), com:
  - Minha ficha: o seu nome, quanto dinheiro você tem, quantos pets tem e quais são, com a espécie, a raça, o sexo e a idade de cada um;
  - Meus pets, o inventário e as coisas por perto, até 30 metros.
- A sua ficha também está na pausa (Esc).
- Shift + G assobia a qualquer hora, mesmo com um pet do seu lado, e chama todos os seus pets, até os do outro andar. O jogo diz quem vem, quem não quis vir e quem está dormindo.
- Pet dormindo não deixa mexer nele. Carinho, coleira, colo, petisco, escova e o resto não funcionam, e o jogo avisa que ele está dormindo. Se você insiste, ele pode acordar bravo, rosnar (o gato também chia) e sair de perto, um pouco menos feliz e confiando um pouco menos em você. Quem é calmo ou carinhoso aguenta mais; o tímido e o agitado acordam bravos mais fácil.
- Os pets conhecem você: quando você chega da rua, os que confiam em você vêm correndo receber você na porta.
- Os pets sabem onde fica cada coisa da casa: as tigelas, os brinquedos, as camas, o sofá e a caixa de areia. Se você muda uma coisa de lugar sem eles verem, eles vão até o lugar de sempre, farejam e acham no lugar novo. Eles lembram disso mesmo depois de fechar o jogo.

### Mudou
- Enter agora só faz a ação principal da coisa:
  - no seu pet, carinho;
  - no sofá, sentar; na cama, deitar;
  - na TV, ligar ou desligar; na torneira, abrir ou fechar;
  - na pessoa, conversar.
  O resto (detalhes, coleira, colo, banho, truques e as outras ações) fica no menu do Shift + Enter.
- Os detalhes do pet, que antes vinham no Shift + Enter, agora estão no menu dele (Ver como está).
- Offline, o tempo para enquanto o jogo está fechado. Os pets não sentem fome nem sede com o jogo fechado, e a hora do jogo continua de onde parou quando você abre de novo. No jogo online, que ainda vai chegar, o tempo da cidade vai continuar passando sempre.
- Os pets brincam bem mais com os brinquedos: o cachorro com a bola e a corda, o gato com o ratinho e o mordedor. Eles preferem o brinquedo mais perto, descansam menos entre uma brincadeira e outra, e depois de dormir logo querem brincar.
- O assobio do G não acorda mais o pet que está dormindo.
- A ajuda (F1) do mapa explica as teclas novas.

### Corrigido
- Os pets voltam a brincar com frequência com os mordedores, as bolas e os outros brinquedos.

## 0.12.3: controles, radar e tigelas, 18/11/2026

### Novo
- O aviso de parede voltou: andando, a uns 3 metros de uma parede à frente toca um aviso que fica mais agudo quanto mais perto você chega, e mais grave quanto mais longe. Ele toca com o radar ligado ou desligado.
- Enter abre as interações da coisa escolhida: o que dá para fazer com ela (sentar, ligar a TV, pegar o brinquedo, abrir o portão...) e Detalhes, que diz o que é, onde está e como está.
- No menu do seu pet, agora também dá para pôr ou tirar a coleira e pegar no colo ou pôr no chão. "Ver os detalhes" diz como ele está.
- Shift + Enter diz direto os detalhes do pet mais perto. Se nenhum está perto, não faz nada.
- Tab, sem nada escolhido, diz as coisas mais perto de você, até 30 metros.
- Os pets sobem e descem a escada sozinhos: quando passam perto dela, para ficar perto de você quando você está no outro andar, ou atendendo ao assobio (G) quando nenhum pet está no seu andar. O jogo avisa quando um pet sobe, desce ou chega onde você está.
- Categoria nova, Casa: as portas da casa, o portão da garagem e a escada.
- As tigelas ocupam lugar: você não passa por cima delas, e o jogo diz o nome da tigela quando você esbarra numa.
- As tigelas ficam em fila na cozinha, encostadas na parede: para quem olha para elas, a água fica à direita e a comida à esquerda. As que já existiam foram arrumadas assim, e as novas entram na fila. Se você levar uma tigela para outro cômodo, ela continua lá quando você volta ao jogo.

### Mudou
- Teclas novas no mapa:
  - A e D viram para a esquerda e para a direita (antes Shift com as setas);
  - K e L passam pelas coisas do lugar (antes J e K);
  - I e O trocam a categoria (antes U e I);
  - Control + R liga e desliga o radar (antes A);
  - J põe e tira a coleira (antes L);
  - P abre a lista dos seus pets (antes Shift + Enter).
  Se você tinha mudado alguma dessas teclas nas opções, a sua escolha continua valendo.
- A ajuda (F1) do mapa explica as teclas novas, as interações e a escada.
- No sofá e no banco, o Enter abre as interações, com a opção de sentar. Sentado, Enter levanta.

### Corrigido
- A mensagem ao entrar no jogo não diz mais que a cidade ainda está sendo construída.

## 0.12.2: móveis úteis e raças novas, 18/11/2026

### Novo
- Os móveis da casa agora servem para alguma coisa. Chegue perto e aperte Enter:
  - televisão: liga e desliga. Com ela ligada, você descansa três vezes mais rápido sentado no sofá, e os pets perto dela ficam mais felizes;
  - geladeira: um copo de água gelada (um pouco de energia, uma vez por minuto) ou um lanche do que você comprou;
  - fogão: cozinha a comida, que dá metade a mais de energia;
  - mesa: comer sentado à mesa dá um pouco mais de energia;
  - chuveiro: um banho renova a energia, uma vez a cada 5 minutos;
  - guarda-roupa: com um brinquedo na mão, Enter guarda; sem nada na mão, o menu mostra os brinquedos guardados para tirar. O que está guardado continua lá quando você volta ao jogo;
  - caminha e casinha: chame um pet cansado para descansar ali;
  - vaso e portão da garagem: dar descarga, abrir e fechar.
- Categorias novas no U e I: brinquedos, comida e água, descanso, aparelhos e plantas. As categorias sem nada no lugar onde você está são puladas.
- Raças novas na Animais & Vida:
  - gatos: maine coon, ragdoll, bengal, british shorthair e sphynx;
  - cachorros: golden retriever, pastor alemão, bulldog francês, shih tzu, border collie, yorkshire, husky siberiano, pinscher, chihuahua e rottweiler;
  - e cores novas para elas.
- Cada raça tem a sua voz: o chihuahua late fininho, o rottweiler bem grave, o husky e o beagle uivam, e cada gato de raça tem o seu miado. As características do animal na loja dizem como é a voz dele.

### Mudou
- Enter mexe na coisa que você escolheu com J e K, se ela está ao alcance da mão. Se não está, continua sendo a mais perto de você.
- Os pets de raça que você já adotou ganham a voz da raça deles. Os sem raça definida continuam com a mesma voz.
- A Luna e o Thor continuam sempre na loja; os outros animais são sorteados entre todas as raças.

## 0.12.1: radar ao virar, 18/11/2026

### Corrigido
- O radar não repete mais os sons quando você vira. Ele lembra o que já tinha em cada direção: depois de virar, só toca o que é novo, e uma parede ou um móvel que acabou de tocar não toca de novo.

## 0.12.0: brincar e passear, 18/11/2026

### Novo
- Guias para passear com mais de um pet:
  - a Animais & Vida vende a guia dupla (para 2 pets) e a guia com acoplador (para 3);
  - no inventário, Enter numa guia escolhe qual usar;
  - com a guia dupla ou a tripla, cada L põe a coleira em mais um pet, e eles andam em fila atrás de você, pela rua e pelas portas.
- Brinquedos novos na loja: a corda (para cachorros) e o ratinho de pano com guizo (para gatos). A corda vai para o quintal e o ratinho, para a sala.
- Jogue o brinquedo para o pet buscar:
  - Enter na bola, na corda ou no ratinho pega o brinquedo na mão;
  - com ele na mão, Enter joga para a frente, na direção em que você está virado;
  - um pet sai correndo atrás e traz de volta até os seus pés. O cachorro prefere a bola e a corda; o gato, o ratinho. Quem não gosta muito daquele brinquedo às vezes nem liga;
  - com a corda, o cachorro não solta: vocês brincam de cabo de guerra.
- Sozinhos, os pets também brincam com os brinquedos novos: o cachorro sacode a corda e leva para lá e para cá, e o gato dá o bote no ratinho e corre atrás.
- Truques: no menu do pet, "Truques" ensina senta, deita e dá a pata:
  - cada acerto enquanto o pet aprende ganha um petisco, se você tiver. É o petisco que mais ensina; sem ele, só o elogio, que ensina menos;
  - errar também ensina um pouquinho: é a repetição;
  - cada jeito aprende num ritmo, e os gatos aprendem mais devagar;
  - depois de umas tentativas seguidas, o pet cansa da aula e precisa de um intervalo;
  - triste ou sem confiança em você, ele não quer aula.
- O passeio ficou mais vivo:
  - o pet acha cheiros pelo caminho: o pão da padaria, a porta da loja, as flores da praça, o rastro de um cachorro que passou;
  - a Dona Célia passeia com o Bidu, e o Seu Raimundo com a Pipoca. Quando o seu pet chega perto, eles se encontram.
- Amizades e brigas: conforme o jeito de cada um, os bichos se cheiram, brincam, latem ou se estranham. A cada encontro a amizade cresce (ou não), e quem vira amigo brinca junto. Vale para os cachorros da vizinhança e para os seus pets em casa.
- Pelo embolado coça: se o pelo não for escovado, o pet se coça nos móveis, arranhando.
- Sons novos para jogar o brinquedo, a corda, o cabo de guerra, o guizo do ratinho, o farejar, os rosnados, o gato bufando e o arranhar.

### Mudou
- As salas de teste saíram do menu que aparece depois de entrar na conta.
- O menu do Esc ganhou "Sair para o menu da conta sem salvar". Ele pede Enter duas vezes, para não sair sem querer.
- As ajudas do mapa (F1) e do inventário falam das guias, dos brinquedos e dos truques.

## 0.11.0: a casa viva, energia e pega-pega, 17/11/2026

### Novo
- Você tem energia:
  - Shift com a seta para cima corre, e correr gasta energia;
  - trabalhar e brincar também cansam; ficar parado não;
  - comer e deitar na cama devolvem energia, e sentar no sofá ou no banco também, mais devagar;
  - cansado, você anda mais devagar, mas nunca para;
  - a tecla E diz quanta energia você tem;
  - no trabalho do mercado, com muita energia o turno ganha tempo, e muito cansado perde um pouco.
- Você também come com gosto: cada personagem adora duas comidas e não gosta de uma. A comida que você adora dá mais energia.
- A casa está muito maior:
  - sala, quarto, cozinha e banheiro mais largos, com lugar para os pets correrem;
  - uma garagem com portão e entrada de carro;
  - um corredor do lado da casa e um quintal grande, com árvore, banco e plantas;
  - uma escada no canto da sala, que leva a um andar de cima grande, ainda vazio.
- A casa agora precisa de cuidado:
  - Enter numa tigela abre o menu dela: encher com a ração que você escolher, ou pegar a tigela;
  - com a tigela ou o regador na mão, Enter numa torneira ou pia abre e fecha a água. A tigela enche de água, e a tigela suja é lavada (com sabão fica limpinha; só com água, melhora um pouco);
  - se você deixar a torneira aberta à toa, a água continua correndo e o jogo avisa que está desperdiçando;
  - as plantas precisam de água. Sem água elas murcham, e depois de alguns dias secam, e os pets perdem a sombra delas;
  - as tigelas sujam a cada refeição, e o pet não gosta de comer em vasilha suja;
  - pet sujo, tigela suja e cocô pela casa aumentam o risco de doença.
- Cocô e caixa de areia:
  - os gatos usam a caixa de areia; os cachorros, a grama do quintal ou do jardim;
  - Enter recolhe o cocô e limpa a caixa de areia;
  - caixa cheia demais, o gato faz fora dela.
- Higiene dos pets, no menu do pet (Enter perto dele):
  - banho em casa, na torneira do quintal, na banheira (se você comprar uma) ou a seco, com espuma;
  - cada pet prefere um tipo de banho, e a maioria dos gatos não gosta de água;
  - escovar o pelo e cortar as unhas;
  - o menu do pet diz o humor, a energia e se ele está limpo, com o pelo bonito e as unhas boas.
- Os pets têm energia e humor:
  - brincar e andar cansam; cansados, eles andam mais devagar e vão dormir;
  - dormem onde preferem: na cama, na caminha, na casinha, no sofá ou no chão;
  - no calor, deitam na sombra das árvores e das plantas.
- Comidas novas na Animais & Vida, com gostos diferentes: sachês, patê, ração de filhote, ração light e frango cozido. Cada pet tem uma comida favorita e uma de que não gosta.
- Vasilhas novas na Animais & Vida: pratinho, fonte de água e tigela alta. Cada pet prefere um tipo.
- Mais coisas na Animais & Vida: banheira, caminha macia, casinha grande, caixa de areia, shampoo, espuma de banho a seco, escova e cortador de unhas.
- Pega-pega no quintal: no menu do pet, no quintal, escolha brincar. O pet sai correndo com um bipe; corra atrás dele e chegue do lado para pegar. Ele fica feliz, ganhe ou perca.
- As pessoas da cidade têm rotina:
  - a Dona Célia passeia de manhã na rua de casa e no fim da tarde perto da praça;
  - a Ana, a carteira, entrega cartas de manhã perto do mercado, almoça na padaria e passa à tarde pela rua de casa;
  - o Seu José pesca na praia de manhã cedo e à tarde, e no fim da manhã passa pela padaria;
  - de noite, cada um está na sua casa;
  - o Seu Antônio, o gerente, sai para almoçar ao meio-dia, e o Seu Jorge, o padeiro, às vezes vai ao forno lá dentro.

### Mudou
- Quando você esbarra nos pets mais de 5 vezes seguidas, os que estão perto se afastam e abrem espaço por um tempo.
- A Vila das Casas ficou com lotes maiores, do tamanho da sua casa nova.
- A ajuda do F1 no mapa explica a corrida, a energia, a torneira, as tigelas, as plantas e a escada.

### Sons
- Novos: torneira, água enchendo, lavar, escovar, regar, caixa de areia, recolher cocô, cortar unhas e o pet dormindo.
- O assobio é novo, com quatro jeitos de assobiar.
- A bola tem sons novos: borracha no chão, quicando leve, macia na grama, e uma bolinha que apita quando o pet pega na boca.
- Trocados: lata, iogurte, queijo, pão, biscoito, ração e sabão no mercado; virar carta, aviso de tempo e fim do turno nos trabalhos; o cliente chegando na padaria; o gato e o cachorro no reflexo dos bichinhos.

## 0.10.1: ruas livres, a calçada falada e a Vila das Casas, 17/11/2026

### Novo
- Na cidade, o jogo fala o chão quando ele muda: calçada, "no asfalto da Rua das Gaivotas", faixa de pedestre, grama, terra e areia.
- Na beira da calçada, o jogo diz onde fica a faixa de pedestre mais perto, em metros e para que lado.
- Dá para desligar a fala do chão nas opções.
- Se um carro atinge um pet pequeno, vem uma cena contada, com sons:
  - o freio, a batida e o choro do pet;
  - o motorista ajuda e leva vocês para a Animais & Vida;
  - a Dra. Helena trata o machucado;
  - a conta, de 90 moedas, vem para você (ou o que você tiver, se for menos);
  - você termina no consultório, com o pet na coleira; ele fica com medo por um tempo.
- A cidade ganhou a Vila das Casas, perto de casa: lotes do mesmo tamanho, com muro e portão na calçada. Por enquanto estão vazios; as casas chegam nas próximas versões.

### Mudou
- Dá para atravessar a rua em qualquer lugar de novo. Fora da faixa:
  - os carros buzinam e desviam de você pela outra pista, devagar, quando ela está livre;
  - se não está livre, param antes e buzinam;
  - um pet pequeno, o motorista às vezes vê tarde demais.
- A faixa continua sendo o lugar seguro, com o sinal de pedestre.
- A ajuda do F1 no mapa explica isso.
- Os testes técnicos e as salas de som saíram do menu de opções.

### Sons
- Novos: freio, batida, choro de cachorro e de gato, porta do carro e o carro andando.

## 0.10.0: mercado, padaria, trabalhos e pausa, 17/11/2026

### Novo
- Menu de pausa no Esc, dentro do jogo: continuar, salvar, opções, atualização, sair para o menu da conta e sair do jogo.
- Shift + Enter abre a lista dos seus pets: onde cada um está, como está, se está doente e o jeito dele. Setas passam, Esc fecha.
- G ficou mais esperto:
  - com um pet a menos de 5 metros, faz carinho;
  - mais longe, você assobia e chama o pet mais perto;
  - até 15 metros ele vem fácil, se confia em você e estiver com vontade;
  - mais longe é bem mais difícil, e depende do jeito dele;
  - quando chega, ganha carinho.
- Q pega no colo um pet pequeno, e põe no chão de novo. No colo, ele vai junto pelas portas. Na rua e nas lojas, só desce se estiver na coleira.
- O Mercado Aurora tem lado de dentro, com 6 corredores, cada um com o seu som:
  - laticínios, padaria, limpeza, bebidas, hortifrúti e pet;
  - Enter numa prateleira mostra os produtos, e cada produto tem o seu som;
  - Enter ou seta para a direita põe na cesta, seta para a esquerda tira;
  - no caixa, a Bia passa tudo (bip, bip) e você paga de uma vez;
  - tem comida e bebida para você e ração e petiscos de marcas mais baratas.
- Trabalho de repositor no mercado, a qualquer hora, com o Seu Antônio, o gerente:
  - se ele foi ao depósito, deixe o nome no quadro de vagas e comece;
  - parte 1, a memória de pares: uma grade de cartas, cada uma com o som de um produto;
  - formou um par, escolha o corredor certo; o errado tira 5 segundos;
  - 6 etapas, cada uma com mais cartas e mais tempo;
  - T diz o tempo que falta, e o jogo avisa com 1 minuto, 30 e 10 segundos;
  - parte 2, arrumar uma prateleira: pelas etiquetas, juntando os iguais ou pela lista do gerente (um modo por turno);
  - no fim, o gerente diz como foi e paga um salário fixo de 25 moedas e um bônus de 20 a 150.
- A Padaria Estrela tem lado de dentro, com o balcão, o Seu Jorge, a vitrine e os fornos:
  - compre pão francês, bolo e sonho para você, e biscoito para pet;
  - trabalho no balcão: o cliente pede, você acha o produto na vitrine pelo som, escolhe quantos e entrega; rápido dá gorjeta maior;
  - trabalho nos fornos: o jogo do forno da 0.8, agora lá dentro.
- Na Animais & Vida, a Marta:
  - vende rações premium para gato e para cachorro, que os pets gostam mais;
  - dá banho no pet que veio com você (25 moedas): cachorro adora, gato tolera;
  - tem um trabalho novo, o reflexo dos bichinhos: um bichinho aparece pela esquerda ou pela direita, com o som dele, e você aperta a seta do lado certo. Acertos seguidos valem mais.
- Doenças que pedem remédio:
  - o pet maltratado pode pegar resfriado, verminose ou infecção de pele;
  - a Dra. Helena diz qual é a doença, o remédio, quantas doses e de quanto em quanto tempo;
  - o remédio é pago, e você dá no menu do pet, uma dose de cada vez.
- Pessoas pela cidade: a Dona Célia, o Seu Raimundo, a Ana carteira e o Seu José pescador andam pelas calçadas perto de casa, do mercado e da padaria. Enter perto de uma pessoa conversa. Elas têm uma categoria própria no J e K (U e I).
- A Praça das Gaivotas, perto de casa, com grama, caminhos de terra, bancos, uma fonte e um jardim.
- Comida e bebida no inventário (X): Enter come ou bebe.
- O aviso de versão nova, ao abrir o jogo, agora tem três opções: Atualizar agora, Ver mudanças e Pular versão. A versão pulada não avisa mais, mas continua no menu Atualização para instalar quando quiser.

### Mudou
- O radar passou do Q para o A. Se você tinha o radar no Q, ele muda sozinho para o A; as outras teclas que você mudou ficam como estão.
- Esc no jogo não sai mais direto para o menu: abre a pausa.
- O pet que foge age conforme o jeito dele:
  - o curioso, o agitado e o brincalhão exploram as calçadas, devagar;
  - o tímido, o calmo e o carinhoso ficam num lugar só: embaixo de um banco da praça ou no jardim.
- Quando o pet foge, a confiança em você volta a zero.
- Reconquistar pede comida na mão primeiro; o carinho só funciona com calma: chegue e fique parado um pouco do lado dele. Carinho apressado assusta.
- As ruas são movimentadas: só se atravessa na faixa de pedestre. Fora da faixa, o jogo avisa e não deixa entrar no asfalto. Os pets também não andam pelo asfalto.
- O jogo da memória de bipes do caixa saiu: no lugar dele, o trabalho de repositor.
- Ração e petisco de marcas diferentes contam juntos para encher a tigela e dar na mão.

### Corrigido
- A consulta com a Dra. Helena agora diz o que o pet tem, em vez de só curar tudo.
- Enter perto de um pet que está ao lado de um banco ou sofá agora fala com o pet, em vez de sentar.

## 0.9.2: teste da atualização, 17/11/2026

Esta versão existe para testar a 0.9.1 atualizando sozinha.

### Novo
- Esta é a versão de teste da atualização automática. Se você está ouvindo isto depois de atualizar, a atualização funcionou.
- O save passa a guardar a versão do jogo que salvou por último. Os saves da 0.9.1 são convertidos sozinhos para o formato novo, e o original fica guardado em dados/perfis/copias.

## 0.9.1: atualização automática, 17/11/2026

### Novo
- O jogo agora se atualiza sozinho. Ao abrir, ele procura versão nova e, se houver, fala qual é e o que mudou.
- Menu Atualização, no menu inicial: instalar a versão nova, ouvir o que há de novo, procurar agora e voltar para a versão anterior.
- A procura ao abrir pode ser desligada em Opções ou no menu Atualização.
- No Windows e no Linux, o jogo baixa a versão nova, confere o arquivo e troca os arquivos sozinho, sem tocar na pasta dados. Seus saves, contas e opções continuam.
- Antes de trocar, o jogo guarda uma cópia da versão antiga e dos saves. Se a troca falhar, tudo volta como estava.
- No Android, o jogo baixa o APK e abre o instalador do Android.
- Quando o formato do save mudar, o save antigo é convertido sozinho, e o original fica guardado em dados/perfis/copias.

### Mudou
- O APK do Android passa a ter uma assinatura permanente. Por isso, só desta vez, é preciso desinstalar a 0.9.0 antes de instalar a 0.9.1 no celular.
- O número da versão perdeu o nome da etapa: agora é só 0.9.1.

## 0.9.0 (etapa 10): o tempo com o jogo fechado e a fuga, 07/11/2026

### Novo
- O tempo passa com o jogo fechado. Ao abrir, os pets sentiram fome, sede e saudade, e comeram e beberam do que tinha nas tigelas.
- Ao entrar no jogo, a fala conta quanto tempo você ficou fora e o que cada pet comeu e bebeu.
- Depois de 2 dias com a comida ou a água zerada, o pet foge de casa para uma calçada da cidade. Isso vale com o jogo aberto ou fechado.
- A fala avisa da fuga e diz a rua perto de onde ele está. N repete onde ele está.
- O pet fugido fica quieto, fazendo barulho de vez em quando, para você achar pelo som.
- Reconquistar:
  - com medo, ele não deixa pôr a coleira, nem fazer carinho no começo;
  - petisco e ração na mão devolvem bastante confiança;
  - quando ele confia de novo, L põe a coleira e você leva para casa.
- O lugar do pet fugido fica salvo.

### Mudou
- Saves antigos começam a contar o tempo fechado a partir desta versão.

### Corrigido
- Um pet que sai do mapa onde você está não trava mais o som dos pets.

## 0.8.0 (etapa 9): minijogos de moedas e a veterinária, 06/11/2026

### Novo
- O mercado e a padaria mais perto de casa estão abertos, cada um com um jogo que dá moedas. O nome da porta diz que está aberto.
- Mercado, jogo da memória do caixa:
  - a máquina toca uma sequência de bipes, e você repete com as setas;
  - cada rodada põe um bipe a mais;
  - as moedas crescem a cada rodada, até 80.
- Padaria, jogo do forno:
  - um forno apita à esquerda, à frente ou à direita, e você aperta a seta daquele lado;
  - fica cada vez mais rápido;
  - são 20 pães, cada um vale 2 moedas, e três erros acabam o jogo.
- A Dra. Helena, a veterinária, atende no consultório da loja. Traga o pet na coleira; a consulta custa 40 moedas.
- O telefone de casa liga para ela, que vem examinar todos os pets por 70 moedas.
- A consulta deixa a saúde cheia, e ela dá conselhos (fome, sede, tristeza, confiança).
- O pet com a saúde baixa reclama baixinho e avisa para levar à veterinária.

### Mudou
- Enter só senta quando o sofá ou o banco é a coisa mais perto. Perto do telefone, de uma tigela ou de um pet, Enter mexe neles.
- As prateleiras da loja não dizem mais "em breve dá para comprar".

### Corrigido
- O Alt com as setas ainda andava. Agora não faz nada, como você pediu.

## 0.7.0 (etapa 8): carros na cidade e passeio com coleira, 06/11/2026

### Novo
- Carros nas ruas da Cidade Beramar, cada um com o seu som de motor, que anda com ele.
- Semáforos em todos os cruzamentos. Os carros param no vermelho, antes da faixa de pedestre.
- Sinal sonoro de pedestre: virado para uma faixa, você ouve:
  - um tique grave e lento, para esperar;
  - um tique agudo e rápido, para atravessar.
- A fala avisa quando o sinal abre ou fecha.
- Os carros param para você e para o seu pet. Buzinam quando você está fora da faixa, ou na faixa com o sinal aberto para eles.
- Se um carro freia perto demais, você ouve um aviso, e o pet na coleira leva um susto.
- Coleira na tecla L: chegue perto do seu pet, e ele passa a andar logo atrás de você.
  - Ele passa pelas portas junto com você.
  - Na rua e na loja não dá para tirar a coleira; em casa dá.
  - No passeio, ele cheira a calçada, puxa a coleira, late ou mia e fica contente.
  - Passear deixa o pet mais feliz e com mais confiança em você.
  - O jogo salvo no meio do passeio abre com o pet na coleira, do seu lado.

## 0.6.0 (etapa 7): pets vivos, 06/11/2026

### Novo
- Cada pet adotado sente fome, sede, felicidade, confiança e saúde. Tudo muda com o tempo do jogo aberto e fica salvo.
- Os pets vão comer e beber sozinhos nas tigelas quando têm fome ou sede.
- As tigelas começam vazias. Enter perto de uma tigela em casa enche:
  - a de comida gasta uma porção de ração e dá 3 refeições;
  - a de água é de graça.
- J e K dizem se a tigela está vazia, com um pouco ou cheia.
- O pet reclama, miando ou latindo:
  - na tigela vazia;
  - de onde estiver, quando está com muita fome, muita sede ou triste.
- Menu do pet: Enter perto de um pet seu. Tem:
  - fazer carinho;
  - dar um petisco;
  - dar ração na mão;
  - ver como está;
  - as características.
- A tecla N diz como está o seu pet mais perto.
- A felicidade e a confiança sobem quando você fica por perto, e com carinho, petisco e brinquedos.
- O tímido chega desconfiado e só segue você quando confia bastante.
- O relatório anota em que coisa você apertou Enter.

### Mudou
- O andar ficou mais rápido: agora tem a velocidade do antigo correr.
- O carinho com G num pet seu também conta para a felicidade e a confiança dele.

### Tirado
- O correr. A tecla V e o Alt com as setas ficaram livres.

## 0.5.0 (etapa 6): moedas, compras e o kit inicial, 06/11/2026

### Novo
- Moedas. Um jogo novo começa com um valor sorteado entre 150 e 300. A tecla M diz quantas você tem.
- Compras com a Marta, a atendente da Animais & Vida: chegue perto do balcão ou dela e aperte Enter. Ela vende:
  - ração de gato e ração de cachorro (10 porções cada);
  - petiscos (5);
  - bola e mordedor, entregues em casa;
  - par de tigelas, entregue na cozinha.
- Kit inicial na primeira adoção: um pacote de ração da espécie e o brinquedo preferido dela.
- Inventário na tecla X: moedas, ração e petiscos.
- Hora do relógio na tecla T.
- Control + S salva na hora.
- Sons de comprar e de moedas.

### Mudou
- Cada pet adotado ganha o seu par de tigelas, e o nome diz de quem é ("tigela de comida da Mel").
- O teste de áudio da sala de testes passou de T para Control + T.

## 0.4.1 (etapa 5): correções depois do teste da Nicole, 06/11/2026

### Novo
- Sons de fundo, que entram e saem devagar:
  - a casa por dentro;
  - os passarinhos no quintal (e bem baixinho dentro de casa);
  - a loja;
  - a cidade na rua;
  - o mar, mais forte perto da praia.
- A Luna e o Thor ficam na loja para adoção. O nome deles já vem escrito, e dá para trocar.
- O jeito de cada pet muda a vida dele:
  - o carinhoso vem até você e segue você;
  - o tímido quase não chega perto;
  - o brincalhão brinca mais;
  - o calmo espera mais e anda devagar;
  - o curioso passeia longe e cheira tudo;
  - o agitado não para.
- Relatório automático: cada vez que o jogo abre, ele cria `dados/relatorios/relatorio-DATA_HORA.txt`, com tudo até a saída e o resumo no fim. Ficam guardados os 30 últimos.

### Mudou
- A sua casa no jogo é a casa da 0.3.2 (sala com tapete, cozinha e quintal), com a porta da rua na parede sul da sala.
- O radar só toca quando algo muda ao redor, e não a cada passo.
- O bipe-farol (B) ficou bem mais baixo.
- Os passos dos pets ficaram mais altos, para ouvir onde eles andam pela casa.

### Corrigido
- O personagem virava sozinho ao passar por uma porta. Agora ele continua virado para o mesmo lado.
- Apertar outra tecla (J, Z, Tab, Shift) enquanto segurava a seta parava o andar.
- As vozes do SAPI falavam ao abrir o jogo. Agora o teste das vozes é feito em silêncio.

## 0.4.0 (etapa 5): a loja, a adoção, a casa e a Cidade Beramar, 06/11/2026

### Novo
- No menu do jogo, "Começar" (depois "Continuar"). O jogo abre com uma introdução e começa dentro da Animais & Vida.
- A loja tem balcão, a atendente Marta, a área dos gatos, a dos cachorros e o consultório.
- 3 gatos e 3 cachorros sorteados para cada conta, com sexo, raça, cor, porte, idade, jeito e voz.
- Adoção com nome: Enter perto do animal descreve como ele é, e "Adotar" pede o nome. Dá para adotar até 6.
- A Cidade Beramar, gerada sempre igual, com 1000 por 1000 metros:
  - o mar e a praia no sul;
  - ruas e avenidas com nome, calçadas e faixas de pedestre;
  - 9 bairros e prédios com porta.
- Portas entre mapas: para passar, ande contra a porta. Os prédios fechados avisam que estão fechados.
- Z diz todas as zonas onde você está (rua e bairro).
- As portas viraram uma categoria no U e I.
- O jogo salva sozinho o lugar e os pets.
- Saída de som em Opções: fones (estéreo) ou alto-falante (mono). No mono, os sons dos lados mudam de tom.

## 0.3.2 (etapa 4): radar ativo e pets mais calmos, 06/11/2026

### Novo
- Radar ativo, como no A Hero's Call: em silêncio quando você está parada, e tocando a cada passo o que está à frente e as aberturas dos lados.
- A bola rola pelo mapa, e o Thor vai buscar.
- O mordedor da Luna, que ela morde e leva para outro canto.
- Refeições em tempo real: a cada 2 a 3 horas, cada pet come e bebe nas suas tigelas.

### Mudou
- Os pets andam mais devagar e esperam mais entre uma brincadeira e outra.

## 0.3.1 (etapa 4): pular, sentar, pets vivos e radar, 06/11/2026

### Novo
- Espaço pula, e a queda soa diferente em cada chão.
- Enter perto do sofá ou do banco senta; andar ou Enter de novo levanta.
- A Luna e o Thor andam sozinhos: passeiam, sobem no sofá, brincam com a bola, comem, bebem e vêm até você.
- Carinho com G (a gata ronrona).
- Radar sonoro com os sons do A Hero's Call (parede, porta, objeto, pet e espaço livre).
- As vozes do RHVoice Plus e outras que o System.Speech recusa são abertas pelo SAPI direto. Quando não abrem, o relatório diz por quê.

## 0.3.0 (etapa 4): movimento e orientação numa casa de teste

### Novo
- Casa de teste com sala, cozinha e quintal, a gata Luna e o cachorro Thor.
- Passos com o som de cada chão (madeira, tapete, azulejo, grama, terra).
- Esbarrar nos móveis e nos pets, ouvindo o nome do que esbarrou.
- Teclas:
  - J e K passam pelas coisas;
  - U e I trocam a categoria;
  - Tab diz a distância e a direção;
  - Home vira você para a coisa escolhida;
  - B liga o bipe-farol;
  - Z diz a zona, e Shift + Z descreve o lugar;
  - F diz a direção, e C a posição.
- Correr com V ou com Alt e as setas.

## 0.2.0 (etapa 3): menu inicial, contas, opções, idiomas e teclas

### Novo
- Menu inicial com criar conta, jogar com conta, opções, sobre e sair.
- Contas locais: criar, mudar o nome e apagar (o apagar pergunta antes).
- Opções:
  - idioma (português e inglês);
  - voz do jogo, velocidade e volume;
  - leitor de tela;
  - gráficos;
  - teclas.
- Teclas mudáveis: quando a nova tecla já é de outra ação, as duas trocam. Também dá para voltar todas ao padrão.
- O jogo é portátil: contas, opções, teclas, registro e relatórios ficam na pasta `dados`, dentro da pasta do jogo.

### Corrigido
- As vozes SAPI 5 que não abrem (como as "Online") ficam fora da lista, e um erro de voz é anotado uma vez só.
- O som do Steam Audio gasta menos processador.

## 0.1.1 (etapa 1): ajustes do teste técnico no Windows

### Novo
- Vozes SAPI 5 clássicas do Windows. A voz, a velocidade, o caminho da fala e o volume ficam guardados.
- Correr nas salas de teste.

### Corrigido
- O som falhava quando o jogo dava uma pausa. Agora a mistura do Steam Audio roda separada.
- O miado tinha ruído de fundo e foi trocado.

## 0.1.0 (etapa 1): teste técnico

### Novo
- Teste da base técnica:
  - som 3D com Steam Audio;
  - fala pelo NVDA, SAPI, Speech Dispatcher e TTS do Android;
  - tela desligada.
- Testado em Windows, Linux e Android.
