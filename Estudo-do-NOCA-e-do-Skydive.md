# Estudo do NOCA e do Skydive

Esta página guarda o que estudamos em 23/12/2026, o plano de integração e o que ainda falta. Usamos as ideias. Nenhum código foi copiado.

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

## O que falta

1. **Medir com mais tarefas.** Repetir cada uma várias vezes, com e sem ajudantes, e guardar tempo, custo e acertos.
2. **Avaliador separado.** Só vale a pena se a medição mostrar erros que a IA principal não percebe.
3. **Mais programas.** O segundo plano foi testado com navegadores e com um programa Qt. Faltam programas da Microsoft Store, WPF, o LibreOffice e a janela de escolher arquivo.
4. **Isolamento de dados.** Quem precisa separar também os arquivos deve usar uma máquina virtual. O Piu não faz isso hoje.
