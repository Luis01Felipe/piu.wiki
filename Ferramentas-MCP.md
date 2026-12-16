# Ferramentas MCP

O servidor `claude-gesture` dá 31 ferramentas ao app do Claude e ao Claude Code. O chat do mascote usa as mesmas ferramentas.

Para registrar o servidor, veja **[[Instalação]]**.

## Lista

| Grupo | Ferramentas | Para quê |
| :--- | :--- | :--- |
| 🖥️ Tela | `screenshot`, `screen_zoom`, `screen_info` | Capturar a tela, ampliar uma região e listar os monitores. |
| 🖱️ Mouse | `mouse_move`, `mouse_click`, `mouse_drag`, `mouse_scroll`, `cursor_position` | Mover, clicar, arrastar, rolar e saber onde está o cursor. |
| ⌨️ Teclado | `type_text`, `press_keys`, `clipboard_get`, `clipboard_set` | Digitar (com acentos), usar atalhos e a área de transferência. |
| 🪟 Janelas e programas | `window_list`, `window_focus`, `window_action`, `app_launch` | Listar, focar, minimizar, maximizar e fechar janelas. Abrir programas. |
| ⚙️ Sistema | `process_list`, `process_kill`, `system_info` | Listar e encerrar processos. Informações da máquina. |
| 📷 Câmera | `camera_snapshot` | Tirar uma foto pela webcam. |
| 🔊 Voz | `speak`, `speech_stop`, `speech_voices` | Falar em voz alta com as vozes do Windows. |
| ✋ Gestos | `gestures_start`, `gestures_stop`, `gestures_status`, `gestures_wait`, `gesture_ask` | Ligar os gestos, ler a pose da mão, esperar um gesto e perguntar por gesto. |
| 🧡 Mascote | `mascot_show` | Mostrar o mascote, com um recado opcional. |
| 🛑 Controle | `control_status`, `wait` | Ver se o controle está pausado, a versão instalada e se há versão nova. Esperar. |

## Como o Claude usa

- **Ver antes de agir.** O Claude captura a tela antes de clicar. As coordenadas das ferramentas de mouse são pixels da última captura. O servidor converte para o monitor certo.
- **Vários monitores.** `screen_info` lista todos e marca o monitor em que o mascote está. `screenshot` escolhe um pelo índice. Sem índice, captura o primário. No chat do mascote, captura a tela em que o mascote está.
- **Cursor visível.** As capturas marcam o cursor com um anel rosa.
- **Conferir o resultado.** Depois de agir, o Claude captura de novo para ver o que aconteceu.
- **Gestos são do mascote.** Os gestos não movem o mouse. `gestures_wait` avisa o Claude de quatro eventos: `pose` (pose segurada), `palm` (mão aberta parada, que abre o menu de gestos no mascote), `frame` (moldura com as duas mãos, que abre a marcação da tela no mascote) e `swipe` (mão passando para um lado).

## Exemplos de pedidos

- "Ligue os gestos e me avise por voz quando estiver pronto."
- "Abra o Bloco de Notas e escreva um resumo do que está na tela."
- "Quais processos estão usando mais memória?"
- "Antes de fechar essa janela, me pergunte por gesto se pode."

## Limites

- **Só Windows.** Mouse, teclado e janelas usam recursos do Windows.
- **Janelas protegidas.** A entrada simulada não chega a janelas de administrador, ao prompt do UAC nem à tela de bloqueio.
- **Processos protegidos.** `process_kill` recusa processos críticos do Windows e o próprio app que hospeda o servidor.
- **Pausa.** Com o controle pausado (`Ctrl+Alt+F12`), toda ferramenta de mouse e teclado falha na hora e o Claude é instruído a parar.

## Mascote e servidor juntos

Com o mascote aberto, ele é o único dono da câmera e dos gestos. Os servidores MCP encaminham as ferramentas de gestos para ele por um canal local. Assim o app do Claude, o Claude Code e o mascote não disputam a webcam.

O app do Claude abre uma instância do servidor para o chat e outra para a aba Code. Só a primeira registra os atalhos globais, mas a pausa vale para todas.

Mais detalhes em **[[Desenvolvimento]]**.
