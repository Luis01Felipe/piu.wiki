# Estudo do NOCA e do Skydive

Esta página guarda o que estudamos em 23/12/2026, o plano de integração e o que ainda falta. O primeiro estudo olhou a arquitetura e virou a versão 1.15.0. O segundo olhou como o NOCA trabalha dentro de uma tarefa e virou a 1.17.0. Usamos as ideias. Nenhum código foi copiado.

## O que é cada um

- **NOCA.** O "NVIDIA-Labs Open Computer Agent" é um projeto de pesquisa aberto da NVIDIA. Um agente planeja, executores fazem cada etapa e um avaliador confere. Veja a [documentação](https://docs.nvidia.com/noca/docs/overview) e o [código](https://github.com/NVIDIA/NOCA).
- **Skydive.** É o agente de computador da OpenAI, [anunciado em 14/12/2026](https://openai.com/blog/meet-skydive). Não é aberto: só conhecemos o que foi publicado.

## O mouse próprio

O NOCA **não** tem um segundo mouse no seu computador. No Windows, ele usa o mouse e o teclado comuns da máquina em que roda, ou aciona os botões direto pela interface. Ele não atrapalha porque costuma trabalhar em **outra máquina**: uma máquina virtual ou um computador remoto, um para cada tarefa paralela. Isso está na [arquitetura](https://docs.nvidia.com/noca/latest/docs/architecture.md) e no [controle do computador](https://docs.nvidia.com/noca/latest/docs/how-it-works/controllers/computer.md).

O Skydive dá prioridade ao usuário: mexer no mouse devolve o controle. Não achamos fonte que descreva um mouse à parte. Os cursores paralelos são do [Codex no macOS](https://www.macstories.net/notes/openais-new-codex-app-has-the-best-computer-use-feature-ive-ever-tested/).

O Piu faz diferente: entrega os cliques e as teclas direto à janela e usa áreas de trabalho invisíveis do próprio Windows. Funciona no mesmo computador, sem máquina virtual. Em troca, a separação é menor: os programas rodam com o seu usuário.

## O plano de integração

| Tática | De onde vem | Como ficou no Piu | Situação |
| :--- | :--- | :--- | :--- |
| Trabalhar sem disputar o mouse | Objetivo dos dois | Mouse e teclado próprios nas janelas (`hands.py`, `quiet.py`) | Feito na 1.15.0 |
| Um ambiente para cada tarefa | NOCA, com máquinas virtuais | Telas invisíveis no mesmo computador (`desks.py`) | Feito na 1.15.0 |
| Etapas independentes ao mesmo tempo | NOCA | Até quatro telas em paralelo | Feito na 1.15.0 |
| Executores mais baratos | NOCA | Agente `ajudante`, no Haiku | Feito na 1.15.0 |
| Menor plano que resolve | NOCA | Skill `trabalhar-em-segundo-plano` | Feito na 1.15.0 |
| "Plano cumprido não é prova" | NOCA | A IA confere cada item depois da última mudança, sem alterar nada | Feito na 1.15.0 |
| Não repetir o que pode ter acontecido | NOCA | Relatório avisa quando o resultado é incerto, e a skill manda conferir antes | Feito na 1.15.0 |
| Resumo curto entre agentes | NOCA | Resposta do ajudante: resultado, fatos e estado | Feito na 1.15.0 |
| Preferir arquivo e comando à tela | NOCA | Já existia. A skill nova reforça | Feito |
| Sempre limpar o ambiente | NOCA | Fechamento em quatro situações, incluindo queda | Feito na 1.15.0 |
| Usuário acima do agente | Skydive | Linha no painel, pausa e, desde a 1.16.0, janela para assistir ao vivo | Feito |
| Tela acompanhada ao vivo, em vez de foto a foto | Skydive | O Piu lê a interface como texto e espera o resultado (`wait_for`) | Parcial |
| Avaliador separado, num segundo modelo | NOCA | A própria IA confere | Não feito |
| Tarefas de teste com nota | NOCA, com o OSWorld | Uma tarefa de três lojas | Só o começo |

## O segundo estudo: como trabalhar melhor

Desta vez lemos as instruções que o NOCA dá aos agentes dele. As fontes são o [planejamento e a conclusão](https://docs.nvidia.com/noca/latest/docs/how-it-works/agent/planning-and-completion.md), os [limites, novas tentativas e registro](https://docs.nvidia.com/noca/latest/docs/how-it-works/agent/limits-retries-and-audit.md), o [estado e a recuperação](https://docs.nvidia.com/noca/latest/docs/how-it-works/agent/state-and-recovery.md) e o [código](https://github.com/NVIDIA/NOCA).

| Lição | Como ficou no Piu |
| :--- | :--- |
| Cada skill diz como verificar o resultado | Toda skill termina com **Conferir**, e o teste recusa uma sem isso. |
| Uma ação de resultado incerto não se repete | As skills mandam procurar o resultado antes de clicar outra vez. O segundo clique pode ser a segunda compra. |
| Texto cortado com "…" não é o valor | A IA abre o item e lê o valor inteiro. |
| A correção automática muda o que foi digitado | A IA lê o texto de volta depois de escrever. |
| Conferir não pode mudar nada | A verificação só lê. |
| A credencial não chega ao agente | A IA pede para entrar e recebe só o resultado. Veja **[[Contas do Piu\|Contas-do-Piu]]**. |

As tarefas agendadas e os gatilhos não vêm do NOCA. São um pedido de quem usa o Piu.

**A prova.** Rodamos duas tarefas de verdade, com o Haiku, em sites públicos de teste. Elas mostraram quatro falhas que os testes simulados não pegavam: a tarefa preferia o terminal, que pede o seu sim; uma falha escrita como "Nada a fazer até…" não virava aviso; a tarefa parava antes do envio sem perguntar; e o pedido de aprovação mostrava só o último campo preenchido. As quatro foram corrigidas. Depois disso, uma leu o preço e o estoque certos em 22 s. A outra preencheu um formulário e pediu o sim antes de enviar, em 20 s. Foi uma execução de cada, então é um exemplo, não uma média. No formulário, a data não chegou ao site, e a própria tarefa percebeu e avisou.

## O que falta

1. **Medir com mais tarefas.** Repetir cada uma várias vezes, com e sem ajudantes, e guardar tempo, custo e acertos.
2. **Avaliador separado.** Só vale a pena se a medição mostrar erros que a IA principal não percebe.
3. **Campos de data.** Alguns sites mostram a data digitada, mas não a aceitam no envio. A IA percebe depois. Falta acertar de primeira.
4. **Mais programas.** O segundo plano foi testado com navegadores e com um programa Qt. Faltam programas da Microsoft Store, WPF, o LibreOffice e a janela de escolher arquivo.
5. **Isolamento de dados.** Quem precisa separar também os arquivos deve usar uma máquina virtual. O Piu não faz isso hoje.
