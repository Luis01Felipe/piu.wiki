# Gestos

Com os gestos ligados, a sua mão controla o mouse pela webcam. O reconhecimento roda no seu computador, com o MediaPipe. O vídeo não é gravado nem enviado.

<p align="center">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/claude-copilot/main/docs/img/gestos.png" alt="Painel com a câmera e a mão reconhecida" width="270">
</p>

## Ligar e desligar

| Como | Onde |
| :--- | :--- |
| `Ctrl+Alt+F11` | Em qualquer lugar. Um bipe confirma. |
| **Ajustes > Gestos** | No painel do mascote. |
| "Ligue os gestos" | Pedindo ao Claude. |

No menu de ajustes você também escolhe se os gestos movem o mouse ou só observam, e se a câmera aparece no painel.

## Gestos do mouse

| Gesto | Ação |
| :--- | :--- |
| ✋ Mão aberta | Move o cursor. O cursor segue a ponta do indicador. |
| 🤏 Médio + polegar | Clique esquerdo. Mantenha a mão parada. |
| 🤏 Anelar + polegar | Clique direito. |
| ✊ Punho fechado | Segura o botão esquerdo e arrasta. Abra a mão para soltar. |
| 👌 Pinça (indicador + polegar), aproximando ou afastando a mão da câmera | Roda do mouse: rolagem ou zoom. |
| 👍 Polegar para o lado, mão fechada, por 1 segundo | Alterna o botão do punho entre esquerdo e do meio. |

Se várias mãos aparecerem, comanda a maior, que é a mais próxima da câmera.

## Responder ao Claude com a mão

Segure o gesto por meio segundo:

| Gesto | Resposta |
| :--- | :--- |
| 👍 Joinha | Sim, permitir. |
| 👎 Polegar para baixo | Não, negar. |
| ✋ Mão aberta | Parar. |

O Claude pode perguntar algo por gesto quando você está longe do teclado. Os pedidos de aprovação do mascote também aceitam essa resposta.

## Gestos de comando

| Gesto | Comando |
| :--- | :--- |
| 🤘 Indicador + mínimo | Liga o microfone do mascote. |
| Só o mínimo | Abre o chat. |

## Trabalhando junto com o Claude

- **Prioridade.** Quando o Claude usa o mouse ou o teclado, os gestos soltam o mouse e esperam 1,5 s. Vocês não disputam o cursor.
- **Apontar.** As capturas de tela marcam o cursor com um anel rosa. Aponte com a mão e pergunte "o que é isto?".
- **Pausa.** `Ctrl+Alt+F12` bloqueia o Claude e solta qualquer tecla ou botão preso.

## Dicas para funcionar bem

- Deixe a mão a uma distância em que ela apareça inteira no quadro da câmera.
- Ilumine a mão de frente. Contraluz atrapalha o reconhecimento.
- Para clicar, pare a mão antes de encostar os dedos.
- A borda do quadro da câmera é ignorada (12% por padrão). Assim os cantos da tela ficam alcançáveis sem a mão sair do quadro.

## Calibrar

Peça ao Claude: **"ajuste os gestos"**. Ele mede a sua mão, altera os valores com o motor ligado e grava o resultado no `config.json`.

Para ajustar na mão, estas são as chaves mais úteis:

| Sintoma | Chave | Ajuste |
| :--- | :--- | :--- |
| Cursor treme | `gesture_smoothing` | Aumente. |
| Cursor lento | `gesture_smoothing` | Diminua. |
| Clique difícil de acertar | `gesture_click_ratio` | Aumente. |
| Cliques sem querer | `gesture_click_ratio` | Diminua. |
| Rolagem rápida demais | `gesture_wheel_gain` | Diminua. |
| Arrasto solta sozinho | `gesture_fist_release_frames` | Aumente. |
| Cantos da tela difíceis de alcançar | `gesture_frame_margin` | Aumente. |

A lista completa está em **[[Configuração]]**.

## Testar os gestos sem o Claude

```powershell
.venv\Scripts\python.exe -m claude_gesture_mcp.standalone
```

Com `--observe`, mostra as poses sem mover o mouse.
