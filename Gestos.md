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
| 🖼️ Moldura com as duas mãos | Captura a tela em que o mascote está e anexa ao chat. |
| 👋 Passar a mão aberta para um lado | Leva o mascote para a tela desse lado. |
| 🤘 Indicador + mínimo | Liga o microfone. |
| Só o mínimo | Abre o chat. |

### Moldura: capturar a tela

1. Faça um L com cada mão: polegar e indicador abertos, os outros dedos recolhidos.
2. Junte as duas mãos à frente da câmera, como quem enquadra uma foto.
3. Segure meio segundo. No painel, a moldura aparece em amarelo e fica verde quando captura.

O mascote some da tela durante a captura, para não sair na imagem. A captura fica anexada ao campo de texto e vai com a sua próxima mensagem. Faça o gesto do microfone em seguida para perguntar em voz alta.

Para capturar de novo, desfaça a moldura e monte outra vez.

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
- Não passe a mão rápido demais: a imagem borra e a câmera perde a mão.
- Se várias mãos aparecerem, a pose que vale é a da maior, que é a mais próxima da câmera.

## Testar os gestos sem o mascote

```powershell
.venv\Scripts\python.exe -m claude_gesture_mcp.standalone
```

O comando mostra a câmera, a pose reconhecida e os avisos de moldura e de passar a mão. `Ctrl+C` encerra.
