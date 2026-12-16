# Trilha do Saber TEIA

Jogo de perguntas para a confraternização da equipe. A TV mostra o tabuleiro, o notebook mostra o painel do mestre e cada pessoa joga pelo celular.

## Como jogar
1. Ligue o notebook na TV pelo HDMI em modo **estender** (não espelhar).
2. Abra o link do jogo no notebook. Essa janela é o **tabuleiro**.
3. Clique em **🎛️ Painel do mestre**. Abre uma segunda janela, que fica no notebook.
4. Arraste a janela do tabuleiro para a TV e clique em **⛶ Tela cheia**.
5. No painel, clique em **📂 Carregar perguntas** e escolha o arquivo `perguntas.json`. As perguntas não ficam neste repositório.
6. Cada pessoa aponta a câmera para o QR code da TV e entra com nome e avatar (Wi-Fi ou 4G).
7. Conduza tudo pelo painel: Avançar (ou barra de espaço), pular pergunta, respiro extra, ajustar pontos, remover jogador.

Poderes: a cada 3 perguntas clássicas cada pessoa ganha 1 poder (ajuda 50/50 ou pegadinha) e escolhe em qual dessas 3 perguntas usar. Se não usar, ele expira.

A cada 3 perguntas entra uma tela de respiro, que espera o mestre avançar. Para mudar, use `?respiro=4` no endereço.

## Conexão
Os celulares conversam com o tabuleiro por um retransmissor MQTT público (WebSocket seguro), com troca automática entre servidores se um falhar. Só trafegam nome, avatar e respostas.

Para ensaiar sozinho, com jogadores-robô, adicione `?demo=11` ao endereço.
