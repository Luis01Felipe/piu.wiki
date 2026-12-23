# Tarefas

Uma tarefa é um pedido que o Piu faz sozinho, num horário ou quando algo acontece no computador.

<p align="center">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/piu/main/docs/img/tarefas.png" alt="Tela Tarefas, com quatro tarefas de exemplo" width="300">
</p>

## Criar uma tarefa

**Na tela Tarefas**

1. Clique em `☰`, no topo do painel, e em **Tarefas**. Ou clique com o botão direito no mascote e escolha **Tarefas**.
2. Clique em **Nova tarefa**.
3. Dê um nome e escreva o pedido.
4. Escolha quando ela roda.
5. Clique em **Criar tarefa**.
6. Abra a tarefa e clique em **Rodar agora** para testar.

**Pelo chat**

Peça: "todo dia útil às 8, resuma as notícias de tecnologia". A IA cria a tarefa e diz quando ela roda. Isso vale também no app do Claude e no Claude Code.

**Com a mão**

Abra o menu de gestos e escolha **Conversas e tarefas > Tarefas**. Os dedos rodam, param, ligam e desligam uma tarefa. Para criar uma, peça pela voz.

## Quando ela roda

| Opção | Quando |
| :--- | :--- |
| Só quando eu mandar | Só com **Rodar agora**. |
| Uma vez | Num dia e numa hora. |
| De hora em hora | No minuto que você escolher. |
| Todo dia, dias úteis, toda semana | Na hora que você escolher. |
| Quando chegar mensagem | Um programa ou uma aba recebeu uma mensagem. Você pode limitar a uma pessoa ou palavra. |
| Quando algo mudar | O texto de uma janela ou de uma aba mudou. Você pode esperar uma palavra aparecer. |

**Os gatilhos por programa**

- Escreva o nome que aparece no título da janela ou da aba, como "WhatsApp".
- O Piu percebe a mensagem pelos avisos do Windows e pelo número no título, como "(3) WhatsApp".
- Vigiar não passa pela IA e não gasta tokens. A IA só é chamada quando algo acontece.
- A mesma tarefa espera 5 minutos entre duas execuções e junta o que chegou nesse tempo. O limite é de 30 execuções por dia.
- O que a própria tarefa muda na janela não a aciona de novo.
- Uma página com contador ou anúncio muda o tempo todo. Nela, use uma palavra.

## O que uma tarefa pode fazer sozinha

Ela lê, pesquisa, navega em telas invisíveis e prepara textos sem perguntar. Ela nunca usa o seu mouse nem o seu teclado.

Antes de enviar, publicar, gravar um arquivo ou rodar um comando, ela pede o seu sim:

1. O pedido aparece no mascote, com o nome da tarefa e o texto inteiro que vai sair.
2. Clique em **Permitir** ou **Negar**, ou responda com joinha ou polegar para baixo.
3. Sem resposta em 10 minutos, ela não faz o passo e conta o que ficou pronto.

Para uma tarefa em que você confia, ligue **Concluir sem me perguntar**. Só você liga essa opção, na tela **Tarefas**. A IA não consegue. O que é difícil de desfazer, como apagar arquivos, ainda pergunta. Mudar o pedido ou o gatilho desliga a opção.

## Ver o resultado

- Quando a tarefa termina, um balão mostra a primeira linha do resultado.
- Se não havia nada para fazer, o Piu não interrompe você. O registro fica na tarefa.
- A tela da tarefa guarda as últimas 20 vezes. Clique em uma para ler o texto.
- **Continuar no chat** abre a conversa daquela vez, para você pedir mais.

## Para ela rodar mesmo

As tarefas só rodam com o Piu aberto e o computador acordado. Na tela **Tarefas**, ligue:

- **Manter o computador acordado.** O Windows não suspende sozinho enquanto o Piu estiver aberto e houver uma tarefa ligada. A tela pode apagar.
- **Abrir o Piu com o Windows.**

Se o computador estava desligado na hora marcada, a tarefa roda quando o Piu voltar. Várias vezes perdidas viram uma só.

Uma tarefa usa a IA do chat e conta no seu plano, como uma mensagem sua.

## Escrever um bom pedido

A tarefa não viu a sua conversa. Escreva como um bilhete para alguém competente que não conhece o assunto:

- Diga o resultado que você quer, não os cliques.
- Dê os nomes exatos: endereço do site, nome da aba, da pessoa e da pasta.
- Diga o que fazer quando não houver nada.
- Diga o que ela não deve fazer.

> Abra https://exemplo.com/chamados e veja os chamados em aberto. Diga os que estão há mais de 3 dias sem resposta: número, cliente e quantos dias. Se não houver nenhum, nada a fazer. Não responda a ninguém.

## Se algo não funcionar

| Problema | O que fazer |
| :--- | :--- |
| Não rodou | Veja se ela está ligada, se o Piu estava aberto e se o computador não dormiu. |
| Não percebe a mensagem | Confira o nome no título da janela. Libere os avisos em **Configurações do Windows > Privacidade e segurança > Notificações**. |
| Roda demais | Ponha uma palavra no gatilho, ou troque por um horário. |
| Para sempre no mesmo passo | Abra o resultado, clique em **Continuar no chat** e resolva com a IA. Depois corrija o pedido. |
