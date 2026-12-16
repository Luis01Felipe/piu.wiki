# Gestos

Com os gestos ligados, a sua mão comanda o mascote pela webcam. Os gestos não movem o mouse, não clicam e não digitam. O reconhecimento roda no seu computador, com o MediaPipe. O vídeo não é gravado nem enviado.

<p align="center">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/claude-copilot/main/docs/img/gestos.png" alt="Painel com a câmera e a mão reconhecida" width="270">
</p>

## Ligar e desligar

| Como | Onde |
| :--- | :--- |
| `Ctrl+Alt+F11` | Em qualquer lugar. Um bipe confirma. |
| **Ajustes > Gestos pela webcam** | No painel do mascote. |
| "Ligue os gestos" | Pedindo ao Claude. |

No menu de ajustes você também escolhe se a câmera aparece no painel.

## Gestos do copiloto

| Gesto | O que faz |
| :--- | :--- |
| 🖼️ Moldura com as duas mãos | Abre a marcação da tela em que o mascote está. Com ela aberta, escolhe a região. |
| 👋 Passar a mão aberta para um lado | Leva o mascote para a tela desse lado. |
| 🤘 Indicador + mínimo | Liga o microfone. |
| Só o mínimo | Abre o chat. |

### Moldura: marcar a tela só com as mãos

A moldura abre a marcação da tela. Dentro dela, você escolhe as regiões, dita os comentários e envia, sem tocar no mouse nem no teclado.

**Abrir a marcação**

1. Faça um L com cada mão: polegar e indicador abertos, os outros dedos recolhidos.
2. Junte as duas mãos à frente da câmera, como quem enquadra uma foto.
3. Segure meio segundo. No painel, a moldura aparece em amarelo e fica verde quando a marcação abre.

A tela em que o mascote está congela. O mascote some, para não sair na imagem. A câmera aparece no canto de baixo, para você ver as suas mãos.

**Escolher a região**

1. Mantenha a moldura. Um retângulo tracejado aparece na tela.
2. Mova as mãos para levar o retângulo. Ele segue as mãos como um espelho.
3. Afaste as mãos para aumentar o retângulo. Aproxime para diminuir.
4. Segure a moldura parada por um segundo. A barra embaixo do retângulo enche e a marcação ganha um número.

Para marcar outra região, desfaça a moldura e monte de novo. O limite é de 8 marcações.

**Comentar, enviar e desfazer**

| Gesto | O que faz na marcação |
| :--- | :--- |
| 🤘 Indicador + mínimo | Dita o comentário da última marcação. Fale e pare: o texto entra sozinho. |
| 👍 Joinha | Envia as marcações ao chat. Sem nenhuma marcação, envia a tela inteira. |
| 👎 Polegar para baixo | Desfaz a última marcação. Durante o ditado, desiste do comentário. Sem nenhuma marcação, fecha. |

- Segure cada gesto por cerca de um segundo. Cada gesto vale uma vez: para repetir, solte e faça de novo.
- Quando todas as marcações têm comentário, o joinha já envia a mensagem para a IA.
- Uma marcação sem comentário fica anexada. Faça o gesto do microfone em seguida para dizer o pedido.
- O mouse e o teclado continuam valendo. O botão **Ditar comentário**, na barra de cima, faz o mesmo que o gesto do microfone.

O tamanho da região depende do quanto você afasta as mãos, medido em "mãos". Por isso a distância até a câmera não muda o resultado.

### Passar a mão: mudar o mascote de tela

1. Abra a mão, com os dedos esticados.
2. Passe a mão para a esquerda ou para a direita, de uma vez, em cerca de meio segundo.

O mascote vai para a tela desse lado e fica no mesmo canto. Na última tela, ele dá a volta para a primeira. Com uma tela só, ele vai para o canto desse lado.

Use uma mão só. Levantar ou abaixar a mão não conta. Depois de uma passada, o mascote espera pouco mais de 1 segundo antes de aceitar outra, para a volta da mão não desfazer o gesto.

### Poses seguradas

Segure a pose por meio segundo:

| Pose | Comando |
| :--- | :--- |
| 🤘 Indicador + mínimo levantados | Liga o microfone do mascote. |
| Só o mínimo levantado | Abre o chat. |

Altere em `mascot_gesture_commands`. Veja **[[Configuração]]**.

## Responder ao Claude com a mão

Segure o gesto por meio segundo:

| Gesto | Resposta |
| :--- | :--- |
| 👍 Joinha | Sim, permitir. |
| 👎 Polegar para baixo | Não, negar. |
| ✋ Mão aberta | Parar. |

O Claude pode perguntar algo por gesto quando você está longe do teclado. Os pedidos de aprovação do mascote também aceitam essa resposta. Enquanto há uma pergunta aberta, a moldura e o passar a mão não valem.

## Dicas para funcionar bem

- Deixe as mãos a uma distância em que elas apareçam inteiras no quadro da câmera.
- Ilumine as mãos de frente. Contraluz atrapalha o reconhecimento.
- Na moldura, deixe um espaço entre as duas mãos. Uma mão na frente da outra não conta.
- Na marcação, olhe a câmera no canto de baixo. Se a moldura não aparece nela, as mãos saíram do quadro.
- Não passe a mão rápido demais: a imagem borra e a câmera perde a mão.
- Se várias mãos aparecerem, a pose que vale é a da maior, que é a mais próxima da câmera.

## Testar os gestos sem o mascote

```powershell
.venv\Scripts\python.exe -m claude_gesture_mcp.standalone
```

O comando mostra a câmera, a pose reconhecida e os avisos de moldura e de passar a mão. `Ctrl+C` encerra.
