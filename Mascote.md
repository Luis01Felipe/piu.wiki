# Mascote

O mascote é uma janela no canto da tela com um chat próprio com o Claude. Ele também é o painel dos gestos.

<p align="center">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/claude-copilot/main/docs/img/inicio.png" alt="Tela inicial" width="270">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/claude-copilot/main/docs/img/conversas.png" alt="Lista de conversas" width="270">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/claude-copilot/main/docs/img/minimizado.png" alt="Mascote minimizado com balão" width="230">
</p>

## Abrir e fechar

| Ação | Como |
| :--- | :--- |
| Abrir | Atalho **Claude Copilot**, no menu Iniciar ou na área de trabalho. Ou peça ao Claude do app para ligar os gestos. |
| Abrir com o Windows | Ligue **Ajustes > Abrir com o Windows**. O mascote abre minimizado. |
| Minimizar | Botão `—`, tecla `Esc` ou um clique no mascote. Fica só o bichinho. |
| Abrir de novo | Um clique no mascote ou `Ctrl+Alt+F8`. |
| Mover | Arraste o mascote ou o cabeçalho do painel. |
| Fechar | Botão `✕`. Desliga também os gestos. |
| Menu rápido | Botão direito no mascote. |

## O painel

O topo tem cinco botões:

| Botão | Função |
| :--- | :--- |
| `☰` | Lista as conversas guardadas. |
| Nova conversa | Começa uma conversa do zero. |
| Ajustes | Gestos, mouse, câmera, voz, pausa, tamanho da interface e a lista de comandos. |
| `—` | Minimiza. |
| `✕` | Fecha o mascote. |

Embaixo fica o campo de texto. O `+` à esquerda anexa algo da tela. À direita ficam o microfone e o botão de enviar.

Pare o mouse sobre um botão para ver o que ele faz e o atalho dele.

## Conversar

- **Texto.** Escreva e pressione `Enter`. `Shift+Enter` quebra a linha.
- **Resposta ao vivo.** O texto aparece enquanto o Claude escreve. O botão de enviar vira um botão de parar.
- **Ações agrupadas.** O que o Claude faz aparece numa linha só, por exemplo "▸ 3 ações · Ver a tela". Clique nela para ver todas.
- **Conversa separada.** O chat do mascote não é o mesmo do app do Claude. Cada um tem a sua conversa.

## Voz

1. Toque no microfone ou use `Ctrl+Alt+F10`.
2. Fale.
3. Pare de falar. O mascote transcreve e envia sozinho.

A pausa que encerra a gravação é de 1 s em comandos curtos. Em falas longas ela cresce até 2 s, para dar tempo de pensar. Uma gravação vai até 5 min.

Para enviar na hora, toque no microfone de novo.

A transcrição roda no seu computador, com o Whisper. O áudio não sai dele.

O mascote também lê as respostas em voz alta, com as vozes do Windows. Ligue e desligue em **Ajustes > Ler as respostas em voz alta**.

## Apontar coisas na tela

### Marcar a tela

1. Use `Ctrl+Alt+F7` ou o `+` do campo de texto.
2. A tela do monitor onde está o cursor congela.
3. Arraste sobre o que interessa, ou clique num ponto.
4. Escreva um comentário para cada marcação.
5. Envie com `Ctrl+Enter`. `Esc` cancela.

O Claude recebe a captura com as marcações numeradas, um recorte de cada região e os seus comentários. Uma marcação sem comentário fica anexada à próxima mensagem que você escrever.

### Texto selecionado

Selecione um texto em qualquer programa e use `Ctrl+Alt+F6`. O texto fica anexado à próxima mensagem.

## Conversas guardadas

- O botão `☰` mostra as conversas, agrupadas por dia, da mais recente para a mais antiga.
- Clique numa conversa para continuar de onde parou. O Claude retoma com a memória dela.
- A lixeira apaga a conversa. Ela pede confirmação: clique na lixeira e depois em **Apagar?**.
- **Voltar** retorna para a conversa aberta.

As conversas ficam em `logs\chats`, só no seu computador.

## Aprovações

<p align="center">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/claude-copilot/main/docs/img/aprovacao.png" alt="Pedido de aprovação" width="270">
</p>

| O Claude faz sem perguntar | O Claude pede aprovação |
| :--- | :--- |
| Ver a tela | Rodar comandos que alteram algo |
| Ler arquivos | Editar e gravar arquivos |
| Rodar comandos que só consultam | Clicar, digitar e usar atalhos |
| Listar janelas e processos | Usar a área de transferência e a webcam |
| Pesquisar na web | Abrir programas e encerrar processos |

Em cada pedido você escolhe:

| Botão | Efeito |
| :--- | :--- |
| **Permitir** | Libera só esta ação. |
| **Sempre** | Libera esta ferramenta até o fim da conversa. Use com cuidado. |
| **Negar** | Não executa. O Claude é avisado. |

Com os gestos ligados, você também responde com a mão: joinha permite, polegar para baixo nega.

Quem decide se um comando "só consulta" é o Claude Code. Leia o comando antes de permitir.

## Tamanho da interface

| Ajuste | Como |
| :--- | :--- |
| Tudo maior ou menor | **Ajustes > Tamanho da interface** (85% a 150%), ou `Ctrl +` e `Ctrl -`. |
| Largura e altura do painel | Arraste o canto de cima, à esquerda. |

O tamanho fica gravado no `config.json`.

## Gestos de comando

Segure o gesto por meio segundo:

| Gesto | Comando |
| :--- | :--- |
| Indicador + mínimo levantados | Liga o microfone. |
| Só o mínimo levantado | Abre o chat. |

Altere em `mascot_gesture_commands`. Veja **[[Configuração]]**.

## O que o mascote mostra

- **Mão.** A mão do mascote copia os seus dedos em tempo real.
- **Luz no peito.** Indica o estado dos gestos: movendo, clicando, arrastando ou pausado.
- **Humor.** Ele pensa enquanto o Claude responde, escuta enquanto você fala e pergunta quando há uma aprovação pendente.
- **Balão.** Com o painel minimizado, a resposta aparece num balão ao lado do mascote.
