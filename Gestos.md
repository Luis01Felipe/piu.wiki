# Gestos

Com os gestos ligados, a sua mão comanda o mascote pela webcam. Os gestos não movem o mouse, não clicam e não digitam. O reconhecimento roda no seu computador, com o MediaPipe. O vídeo não é gravado nem enviado.

<p align="center">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/piu/main/docs/img/gestos.png" alt="Painel com a câmera e a mão reconhecida" width="270">
</p>

## Ligar e desligar

| Como | Onde |
| :--- | :--- |
| `Ctrl+Alt+F11` | Em qualquer lugar. Um bipe confirma. |
| **Ajustes > Gestos pela webcam** | No painel do mascote. |
| "Ligue os gestos" | Pedindo ao Claude. |

No menu de ajustes você também escolhe a câmera e se ela aparece no painel.

### Escolher a câmera

Com mais de uma webcam, escolha qual os gestos usam:

- No painel: **Ajustes > Câmera**. A lista mostra cada câmera pelo nome.
- Sem mouse: menu de gestos > **Ajustes > Câmera**, e escolha com os dedos.

A troca vale na hora, mesmo com os gestos ligados, e fica gravada. Se a câmera escolhida não abrir, o mascote avisa e continua com a anterior.

## Gestos do copiloto

| Gesto | O que faz |
| :--- | :--- |
| 🖼️ Moldura com as duas mãos | Abre a marcação da tela em que o mascote está. Com ela aberta, escolhe a região. |
| 👋 Passar a mão aberta para um lado | Leva o mascote para a tela desse lado. |
| ✋ Mão aberta parada | Abre o menu de gestos. Com ele aberto, os dedos escolhem a opção. |
| 🤘 Indicador + mínimo | Liga o microfone. |
| Só o mínimo | Abre o chat. |

Com esses gestos e a voz, você usa o mascote sem tocar no mouse nem no teclado.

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

### Mão aberta: o menu de gestos

O menu de gestos alcança o que não tem um gesto próprio: parar ou pausar a IA, começar uma conversa, trocar o modelo e as permissões, abrir uma conversa antiga, usar uma skill, mudar os ajustes, anexar o texto ou os arquivos selecionados e ligar o modo conversa.

**Abrir o menu**

1. Mostre uma mão aberta para a câmera.
2. Segure a mão parada por pouco mais de um segundo. Mão que só gesticula não abre o menu.
3. O menu aparece sempre no mesmo lugar: no alto da tela do mascote, no canto do lado em que ele está. Ele tem até quatro opções numeradas.

**Escolher**

| Gesto | O que faz no menu |
| :--- | :--- |
| ☝️ Um dedo (indicador) | Escolhe a opção 1. |
| ✌️ Dois dedos | Escolhe a opção 2. |
| Três dedos | Escolhe a opção 3. |
| Quatro dedos ou mão aberta | Escolhe a opção 4. |
| 👎 Polegar para baixo | Volta para a página anterior. Na primeira página, fecha o menu. |

- Segure o gesto por cerca de um segundo. A opção enche enquanto você segura.
- Cada gesto vale uma vez. Para escolher o mesmo número de novo, baixe a mão e mostre outra vez.
- A mão aberta que abriu o menu não escolhe a opção 4. Baixe a mão antes.
- Quando há mais de quatro opções, a opção 4 é **Mais opções** e mostra as seguintes.
- Sem resposta da mão por 3 segundos, o menu fecha sozinho. A linha azul embaixo dele mostra o tempo que falta. Enquanto você mostra os dedos, o tempo recomeça.
- O menu não pega o foco: o programa que você está usando continua com o teclado. As opções também aceitam o clique.

**O que o menu tem**

| Opção | O que faz |
| :--- | :--- |
| Parar a resposta | Interrompe a IA enquanto ela responde. Com a IA parada, a opção vira **Pausar a IA** ou **Liberar a IA**. Se a IA parou no limite de passos de uma tarefa longa, vira **Continuar a tarefa**. Se o login do Claude Code venceu, vira **Entrar no Claude** e abre o login num terminal. |
| Telas invisíveis | Só aparece quando a IA tem uma aberta. Abre a janela para assistir, inclusive em tela cheia, e fecha a que você escolher, com confirmação. |
| Nova conversa | Começa uma conversa. Faça o gesto do microfone em seguida para falar. |
| Modelo e permissões | Troca o modelo, a inteligência, o modo de permissões e a IA. Em **Permissões** fica também **Trabalhar sem o meu mouse**. |
| Conversas e tarefas | Abre uma das 9 conversas mais recentes. Em **Tarefas**, roda, para, liga ou desliga uma tarefa e mostra os resultados. Veja **[[Tarefas]]**. |
| Skills | Põe uma das 9 primeiras skills no começo da mensagem. Dite o pedido em seguida. |
| Minimizar o painel | Minimiza ou abre o painel do chat. |
| Ajustes | Voz, câmera, tamanho da interface, skills, MCPs dos modelos locais, abrir com o Windows, atualização, comandos, desligar os gestos, navegador do Chrome, contas do Piu, nome, ouvir "Oi Piu", aparência e fechar o mascote. |
| Anexar a seleção | Anexa o texto ou os arquivos selecionados no programa em uso. |
| Modo conversa | Liga ou desliga o modo conversa. Ao ligar, o microfone abre em seguida. Veja **[[Mascote]]**. |

Para desligar o menu, use **Ajustes > Menu pela mão aberta**, ou `mascot_gesture_menu: false` no `config.json`.

### Poses seguradas

Segure a pose por meio segundo:

| Pose | Comando |
| :--- | :--- |
| 🤘 Indicador + mínimo levantados | Liga o microfone do mascote. |
| Só o mínimo levantado | Abre o chat. |

Altere em `mascot_gesture_commands`. Veja **[[Configuração]]**.

O comando `talk` liga e desliga o modo conversa. Nenhuma pose vem ligada a ele. Para usar, associe uma pose em `mascot_gesture_commands`.

Com o microfone aberto, o gesto do microfone de novo **encerra a fala e envia** na hora, sem esperar o silêncio.

No modo conversa, o gesto do microfone no meio de uma resposta para a voz e abre o microfone na hora.

## Responder à IA com a mão

Segure o gesto por meio segundo:

| Gesto | Resposta |
| :--- | :--- |
| 👍 Joinha | Sim, permitir. |
| 👎 Polegar para baixo | Não, negar. |
| ✋ Mão aberta | Parar. |

### Perguntas de sim ou não

Quando a resposta da IA termina numa pergunta de sim ou não, o joinha manda **"Sim"** no chat e o polegar para baixo manda **"Não"**, como se você tivesse escrito. Exemplos: "Posso enviar o rascunho?", "Quer que eu abra o calendário?", "Apago os três arquivos?".

- O painel mostra a dica "Joinha responde sim; polegar para baixo, não." quando a pergunta vale.
- Vale também quando a pergunta deixa uma saída aberta: em "Posso enviar assim, ou você quer mudar algo?", o joinha manda "Sim".
- 1 dedo também manda "Sim", e 2 dedos mandam "Não".
- Pergunta aberta ("Qual pasta você prefere?") não responde ao joinha. Dite a resposta.
- Num pedido de permissão, o joinha continua permitindo e o polegar negando.

### Escolha entre duas opções

Quando a resposta termina numa escolha entre duas opções, a mão escolhe uma delas e o mascote manda a opção no chat.

| Gesto | Manda |
|---|---|
| 👍 Joinha ou ☝️ 1 dedo | A primeira opção. |
| 👎 Polegar para baixo ou ✌️ 2 dedos | A segunda opção. |

Exemplos:

- "Envio agora ou depois?": joinha manda "Agora"; 2 dedos mandam "Depois".
- "Prefere o rascunho curto ou o longo?": 1 dedo manda "O rascunho curto".
- "Qual prefere, o azul ou o verde?": polegar para baixo manda "O verde".

O painel mostra a dica com as duas opções, por exemplo: Joinha ou 1 dedo: "Agora". Polegar para baixo ou 2 dedos: "Depois".

- Com três opções ou mais ("PDF, Word ou texto?"), a mão não responde. Dite a resposta.
- Uma opção muito comprida (mais de seis palavras) também não conta.
- Se você ligou um comando a 1 ou 2 dedos em `mascot_gesture_commands`, o comando vale e a mão não responde à pergunta.

O Claude pode perguntar algo por gesto quando você está longe do teclado. Os pedidos de aprovação do mascote também aceitam essa resposta. Enquanto há uma pergunta aberta, a moldura, o passar a mão e o menu de gestos não valem.

### Perguntas com opções

Quando a IA do mascote pergunta algo com opções, o menu de gestos abre sozinho com elas.

1. Mostre o número de dedos da opção e segure.
2. Em múltipla escolha, marque cada opção do mesmo jeito. Depois mostre os dedos de **Confirmar**.
3. Para dar outra resposta, faça o gesto do microfone e dite.

O polegar para baixo fecha o menu sem responder. A pergunta continua no painel, e a mão aberta abre as opções de novo.

## Dicas para funcionar bem

- Deixe as mãos a uma distância em que elas apareçam inteiras no quadro da câmera.
- Ilumine as mãos de frente. Contraluz atrapalha o reconhecimento.
- Na moldura, deixe um espaço entre as duas mãos. Uma mão na frente da outra não conta.
- Na marcação, olhe a câmera no canto de baixo. Se a moldura não aparece nela, as mãos saíram do quadro.
- Não passe a mão rápido demais: a imagem borra e a câmera perde a mão.
- Se várias mãos aparecerem, a pose que vale é a da maior, que é a mais próxima da câmera.

## Testar os gestos sem o mascote

```powershell
.venv\Scripts\python.exe -m piu.standalone
```

O comando mostra a câmera, a pose reconhecida e os avisos de moldura e de passar a mão. `Ctrl+C` encerra.
