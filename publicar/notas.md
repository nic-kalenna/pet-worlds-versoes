### Corrigido
- O radar (o aviso de parede e o radar da frente e dos lados) dizia "parede" no portão do lote, porque o portão fica no muro. Agora ele acha a porta.
- Quando o jogo desiste de reconectar ao servidor, ou o servidor manda você embora, a sua casa volta para a Rua das Gaivotas, como ao desconectar pelo menu. Antes ela ficava presa ao lote, com a porta antiga fechada, mesmo offline.
- Em "não perturbe", o bilhete deixado na sua porta e a campainha chegam em silêncio e ficam como não lidos no histórico privado, como as mensagens privadas. Antes tocavam e eram lidos na hora.
- O /reply logo depois de entrar responde a quem mandou a última mensagem guardada enquanto você estava fora. Antes ele não sabia para quem responder.
- Jogando offline, enquanto o save ia para o servidor em segundo plano, o jogo abria o perfil do disco a cada quadro. Agora só confere quando vai mandar.
- Servidor: comandos do jogo com apelido (/tell, /pm, /msg, /block, /unblock, /name...) dados pela linha de comando do Debian davam um erro interno. Agora respondem que só funcionam dentro do jogo.
- Servidor: uma conexão que caía no mesmo instante em que recebia uma mensagem podia interromper o envio de "quem está perto" para todos naquele décimo de segundo, e deixar de avisar que uma casa ficou fechada.
- Servidor: com muitas mensagens chegando sem parar, o tick (quem está perto, a gravação dos saves e o /reboot marcado) podia atrasar. Agora ele roda na hora certa.
