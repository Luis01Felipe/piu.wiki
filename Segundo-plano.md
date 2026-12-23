# Segundo plano

A IA trabalha no mesmo computador que você, ao mesmo tempo, sem disputar o mouse.

Ela faz isso de quatro jeitos:

| Jeito | Quando ela usa |
| :--- | :--- |
| **Nas suas janelas, por trás** | A tarefa usa um programa aberto, um arquivo seu ou uma conta sua. |
| **Numa tela invisível** | A tarefa não depende das suas contas: pesquisar, comparar sites, usar um programa à parte. |
| **Nas contas do Piu** | O site pede login, e a tarefa é longa ou a sua aba está em uso. Veja **[[Contas do Piu|Contas-do-Piu]]**. |
| **Com ajudantes** | A tarefa tem partes independentes, e cada uma leva várias etapas. |

Você não precisa escolher. Se quiser, diga no pedido: "faça em segundo plano", "faça na minha frente" ou "divida entre ajudantes".

## Nas suas janelas, por trás

A IA clica, digita e lê numa janela sem trazê-la para a frente. O seu mouse não se move, e o que você digita continua na sua janela.

- **Sites em abas.** WhatsApp Web, Google Chat e outros sites costumam estar numa aba do navegador. A IA acha a aba pelo nome, abre-a na janela do navegador e trabalha nela sem trazer a janela para a frente. Se você estiver usando outra aba dessa mesma janela, ela não troca a sua página: usa as contas do Piu ou pergunta antes.
- Alguns programas só aceitam o mouse de verdade. Nesse caso, a IA usa o seu e avisa no relatório.
- Para voltar ao jeito antigo, desligue **Ajustes > Trabalhar sem o meu mouse**. Com a mão: **Modelo e permissões > Permissões**.
- Quando a IA abre um programa novo na sua tela, ele aparece na frente, porque foi você quem pediu.

## Telas invisíveis

Uma tela invisível é uma área de trabalho separada do Windows. Ela não aparece em nenhum monitor. As janelas dela não cobrem as suas nem tomam o teclado.

**Como acompanhar**

1. Quando a IA abre uma tela, uma linha aparece acima do campo de texto do mascote.
2. Clique na linha. Uma janela mostra as telas ao vivo, até quatro lado a lado.
3. Clique numa imagem para ampliá-la. Aperte `Esc` para voltar a todas.

- A borda acesa mostra a tela em que a IA está trabalhando. Embaixo de cada uma está o passo de agora.
- Um anel azul mostra onde a IA acabou de clicar ou digitar.
- A janela é só para assistir. Fechá-la não para a IA.
- A imagem só é renovada enquanto você olha. Ela não passa pela IA e não gasta tokens.
- Se uma tela fechar enquanto você assiste, a última imagem dela continua na janela.

As telas ficam sempre em **Ajustes > Telas invisíveis** e no menu do botão direito do mascote. Com o painel minimizado, um balão avisa quando a IA abre uma. Se a IA não abriu nenhuma, a janela diz isso.

Você também pode pedir à IA: "me mostra as telas". Com a mão, abra o menu de gestos e escolha **Telas invisíveis** > **Assistir**.

**Como mexer numa tela**

1. Na janela das telas, clique em **Mexer** na tela que você quer.
2. Clique, digite e role na imagem. O que você faz vai para a tela invisível. A IA espera.
3. Clique em **Devolver** quando terminar. A IA é avisada de que algo mudou e olha a tela de novo.

- Use isso para passar por um login, um "não sou um robô" ou uma escolha que é sua.
- O que você digita vai direto para a tela. Não passa pela IA nem fica em registro.
- Fechar a janela também devolve a tela.

**Para não fechar sem querer**

Fechar uma tela interrompe a tarefa da IA. Por isso o Piu sempre pergunta antes:

| Ação | O que o Piu faz |
| :--- | :--- |
| **Fechar tela** ou **Fechar todas** | Pergunta e diz o que se perde. `Esc` ou um clique fora da pergunta mantém a tela aberta. |
| Fechar uma tela com a mão | Abre uma página de confirmação. **Manter aberta** vem primeiro. |
| Fechar o mascote com a IA dele numa tela | Avisa que a tela fecha junto e pergunta. |
| Fechar a janela de assistir | Fecha só a janela. As telas continuam. |

**Quando elas fecham**

| Situação | O que acontece |
| :--- | :--- |
| A tarefa terminou | A IA fecha a tela. |
| A IA terminou de responder e esqueceu uma aberta | O Piu fecha 20 segundos depois. Vale para o chat do mascote. |
| A tela ficou parada | O Piu fecha depois de 5 minutos. O tempo fica em `screen_idle_minutes`. |
| O servidor fechou ou caiu | O Windows encerra tudo o que estava aberto nela. |

**Limites**

- Cabem até quatro telas ao mesmo tempo. Cada navegador usa cerca de 0,5 GB de memória. Com pouca memória livre, o Piu não abre outra.
- Num computador lento ou ocupado, a primeira página demora mais. O Piu espera a página carregar por até 30 segundos.
- O navegador é novo e vazio, sem as suas contas. O que exige login é feito nas suas janelas ou nas **[[Contas do Piu|Contas-do-Piu]]**.
- Programas da Microsoft Store, pastas, configurações do Windows e terminais não abrem lá.
- Copiar e colar não funciona lá, porque a área de transferência é a sua.

## Ajudantes

No Claude, a IA pode chamar o agente `ajudante`, que vem com o Piu. Cada ajudante recebe uma parte da tarefa, trabalha na própria tela invisível e devolve um resumo curto com os valores que encontrou.

- Os ajudantes usam o Haiku, um modelo mais barato.
- A IA principal confere o resultado e responde a você.
- O que é difícil de desfazer, como enviar ou comprar, fica com a IA principal, depois do seu sim.

O Ollama e o LM Studio usam os subagentes do próprio mascote. O Codex abre as telas ele mesmo.

## Quanto isso gasta

O Piu evita gasto assim:

- O texto da janela vale mais que uma imagem. A imagem só vem quando algo falha ou quando o texto não conta o resultado.
- A sequência inteira vai numa chamada só.
- O ajudante guarda as páginas na conversa dele. A conversa principal recebe só o resumo.

Medimos uma tarefa em 23/12/2026: achar o preço com frete de um produto em três lojas de teste, com o Opus 5.6. Foi uma execução de cada jeito, então os números são um exemplo, não uma média.

| | Sem ajudantes | Com três ajudantes |
| :--- | :--- | :--- |
| Tempo | 33 s | 32 s |
| Custo calculado pelo Claude Code | US$ 0,174 | US$ 0,160 |
| Parte dos ajudantes no custo | – | US$ 0,006 |

Numa tarefa curta, a diferença é pequena. A vantagem dos ajudantes deve crescer com o tamanho de cada parte, mas isso ainda não foi medido.
