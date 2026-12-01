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
