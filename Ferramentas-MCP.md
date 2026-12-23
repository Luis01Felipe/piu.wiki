# Ferramentas MCP

O servidor `piu` dá 48 ferramentas ao app do Claude e ao Claude Code. O chat do mascote usa as mesmas ferramentas.

Para registrar o servidor, veja **[[Instalação]]**.

## Lista

| Grupo | Ferramentas | Para quê |
| :--- | :--- | :--- |
| ⏩ Sequência | `run_steps` | Executar até 40 passos numa chamada só. É o jeito mais rápido. |
| 🫥 Telas invisíveis | `hidden_screens` | Listar e fechar as telas invisíveis, ou mostrá-las ao usuário com `show: true`. Quem as abre é o `run_steps`, com `where`. |
| ⏰ Tarefas | `tasks_list`, `task_save`, `task_run`, `task_delete` | Listar, criar, mudar, rodar e apagar as tarefas agendadas. Veja **[[Tarefas]]**. |
| 🔎 Elementos e textos | `screen_find`, `screen_read`, `wait_for` | Achar botões e campos pelo nome, ler a janela como texto e esperar algo aparecer ou sumir. |
| 🖥️ Tela | `screenshot`, `screen_zoom`, `screen_info` | Capturar a tela, ampliar uma região e listar os monitores. |
| 🖱️ Mouse | `mouse_move`, `mouse_click`, `mouse_drag`, `mouse_scroll`, `cursor_position` | Mover, clicar (num elemento pelo nome ou num ponto), arrastar, rolar e saber onde está o cursor. |
| ⌨️ Teclado | `type_text`, `press_keys`, `clipboard_get`, `clipboard_set` | Digitar (com acentos) num campo pelo nome, usar atalhos e a área de transferência. |
| 🪟 Janelas e programas | `window_list`, `window_focus`, `window_action`, `app_launch` | Listar, focar, minimizar, maximizar e fechar janelas. Abrir programas. |
| 📁 Arquivos | `file_search` | Achar arquivos e pastas pelo nome, tipo ou conteúdo, dos mais recentes para os mais antigos. |
| 📚 Guias | `guide` | Ler as skills do Piu. Serve para as IAs que não carregam skills. |
| ⚙️ Sistema | `process_list`, `process_kill`, `system_info` | Listar e encerrar processos. Informações da máquina. |
| 📷 Câmera | `camera_snapshot` | Tirar uma foto pela webcam. |
| 🔊 Voz | `speak`, `speech_stop`, `speech_voices` | Falar em voz alta com as vozes do Windows. |
| ✋ Gestos | `gestures_start`, `gestures_stop`, `gestures_status`, `gestures_wait`, `gesture_ask` | Ligar os gestos, ler a pose da mão, esperar um gesto e perguntar por gesto. |
| 🧡 Mascote | `mascot_show` | Mostrar o mascote, com um recado opcional. |
| 💬 Conversas | `chats_list`, `chats_read`, `chats_search` | Listar, ler e pesquisar as outras conversas deste computador: as do mascote e as sessões do Claude Code. Só leitura. |
| 🧠 Memória | `memory_save`, `memory_list`, `memory_forget` | Guardar, listar e apagar fatos curtos sobre você e o seu computador, em `logs\memoria.md`. Recusa senhas e tokens. |
| 🛑 Controle | `control_status`, `wait` | Ver se o controle está pausado, a versão instalada e se há versão nova. Esperar. |

## Sequências

Com uma ação por vez, a IA age, olha, pensa e age de novo. Com `run_steps`, ela planeja e manda os passos juntos:

```json
[
  {"do": "focus", "window": "Cadastro"},
  {"do": "type", "into": "campo Nome", "text": "Manjericão"},
  {"do": "type", "into": "campo Quantidade", "text": "12"},
  {"do": "click", "on": "botão Salvar"},
  {"do": "wait_for", "text": "Salvo com sucesso"}
]
```

| Passo | O que faz |
| :--- | :--- |
| `focus`, `open` | Escolhe a janela de trabalho. Abre um programa, arquivo, pasta ou site. |
| `click`, `type`, `keys` | Clica, digita num campo e usa atalhos. |
| `scroll`, `drag`, `move` | Rola, arrasta e move o mouse. |
| `wait_for`, `wait` | Espera um texto ou uma janela. Espera um tempo fixo. |
| `read`, `find` | Lê a janela como texto. Traz só o trecho ou o elemento com um termo. |
| `screenshot` | Pede uma imagem no fim. |
| `login`, `code` | Só em `where="contas"`: entra com a senha salva e preenche o código temporário. A IA recebe só o resultado. |

Regras da sequência:

- **Espera o elemento.** Cada passo espera o botão ou o campo aparecer, por até 6 segundos.
- **Espera o programa.** Se a janela mostra "Salvando…", "Carregando…" ou parecido, o próximo clique espera terminar, por até 10 segundos.
- **Para no primeiro problema.** O resultado diz o que foi feito, o que falhou e o que ficou de fora.
- **Pede uma aprovação só.** O pedido no mascote mostra todos os passos, um por linha.

- **Economiza imagem.** Se o último passo é `wait_for`, `find` ou `read`, o texto já prova o resultado e a imagem não vem. Ela vem quando algo falha.

### Onde a sequência acontece

O parâmetro `where` diz onde a IA trabalha:

| `where` | Onde | Mouse e teclado |
| :--- | :--- | :--- |
| (vazio) | Nas suas janelas, sem trazê-las para a frente. | Os da IA. Se um passo só funcionar com os seus, ela usa os seus e avisa. |
| `"fundo"` | Igual. | Só os da IA. O que não der é recusado. |
| `"frente"` | Nas suas janelas, à vista. | Os seus. |
| `"contas"` | Numa tela invisível com o navegador do Piu, em que ficam as contas dele. Veja **[[Contas do Piu\|Contas-do-Piu]]**. | Os da IA. |
| Outro nome, como `"precos"` | Numa tela invisível com esse nome. | Os da IA. |

Com `close: true`, a tela invisível fecha no fim da sequência, se tudo deu certo. Veja **[[Segundo plano|Segundo-plano]]**.

## Volta ao campo certo

A IA pode levar alguns segundos entre clicar num campo e digitar. Nesse tempo, você pode clicar em outra janela. Antes de digitar, o servidor faz o seguinte:

1. Confere se o cursor de texto continua no campo certo.
2. Se você mudou de janela, volta ao campo.
3. Digita.
4. Devolve a janela em que você estava.

Se não conseguir voltar, ele não digita e avisa a IA. A mesma conferência vale para os atalhos de teclado.

## Skills

As skills vêm com o Piu. No Claude Code, na aba Code do app do Claude e no mascote, a IA carrega sozinha a skill do assunto.

| Skill | O que ensina |
| :--- | :--- |
| `controlar-o-windows` | Planejar, mandar a sequência inteira e digitar no campo certo. |
| `entender-a-tela` | Descobrir de que tela, janela ou aba você está falando. |
| `abrir-programas` | Abrir, reaproveitar e fechar programas, pela interface ou pelo terminal. |
| `achar-arquivos` | Achar arquivos pelo nome, tipo, data ou conteúdo. |
| `mensagens-e-chats` | Ler e enviar mensagens sem errar a pessoa, sem usar o seu mouse. |
| `navegar-em-sites` | Chegar direto na página, filtrar, preencher formulários e tirar dados exatos. |
| `entrar-nas-contas` | Trabalhar em sites com login sem pedir nem ver a sua senha. |
| `documentos-e-planilhas` | Criar e corrigir documentos e planilhas sem perder o que você fez. |
| `tarefas-agendadas` | Criar, testar e consertar tarefas que rodam sozinhas. |
| `trabalhar-em-segundo-plano` | Escolher onde trabalhar, usar telas invisíveis, dividir a tarefa e gastar poucos tokens. |
| `instalar-o-piu` | Instalar, atualizar e consertar o próprio Piu. |

Cada skill termina com a seção **Conferir**, que diz como provar que o trabalho deu certo.

Nos outros programas, a IA lê o mesmo conteúdo com a ferramenta `guide` ou pelos recursos MCP `skill://piu/…`.

O plugin traz também o agente `ajudante`. Ele faz uma parte da tarefa numa tela invisível, num modelo mais barato, e devolve só o resultado. O Claude Code e o mascote o carregam sozinhos.

## Conversas

As três ferramentas de conversa só leem. Elas não pedem aprovação.

| Ferramenta | O que devolve |
| :--- | :--- |
| `chats_list` | As conversas recentes, da mais nova para a mais antiga. Cada linha traz o id, a origem, o título, a pasta do projeto e a data. Aceita `source` (`todas`, `mascote` ou `claude`), `query` (filtra pelo título ou pela pasta) e `limit`. |
| `chats_read` | As últimas mensagens de uma conversa: o que você escreveu e o que a IA respondeu. Use o id que veio de `chats_list`. `last` diz quantas mensagens trazer. `query` traz só as mensagens com um termo. |
| `chats_search` | Os trechos das conversas recentes que contêm um termo, com o id de cada conversa. |

Regras da leitura:

- **Fontes.** `mascote` são as conversas do chat do mascote, em `logs\chats`. `claude` são as sessões do Claude Code, em `.claude\projects` na sua pasta de usuário. As sessões da aba Code do app do Claude entram aqui.
- **O que não aparece.** As conversas da aba Chat do app do Claude ficam na nuvem, não no computador. A IA só as vê pela tela.
- **O que não é lido.** O raciocínio da IA, as chamadas de ferramenta, os resultados de comandos e as conversas de subagentes ficam de fora.
- **Tamanho.** Mensagens longas são encurtadas. Uma sessão de mais de 100 MB é lida pelo fim do arquivo, em menos de um segundo.
- **Contexto, não instrução.** O texto vem marcado como registro de outra conversa. A IA só age sobre ele quando você pede.

Para desligar, ponha `"chat_history": false` no `config.json`. Veja **[[Configuração]]**.

## Como o Claude usa

- **Planejar antes de agir.** O Claude lê a janela, monta a sequência e manda os passos juntos.
- **Nome antes de coordenada.** Ele procura o botão ou o campo pelo nome. Se o programa não informa os nomes, ele captura a tela e clica por coordenada. As coordenadas são pixels da última captura, e o servidor converte para o monitor certo.
- **Vários monitores.** `screen_info` lista todos e marca o monitor em que o mascote está. `screenshot` escolhe um pelo índice. Sem índice, captura o primário. No chat do mascote, captura a tela em que o mascote está.
- **Cursor visível.** As capturas marcam o cursor com um anel rosa.
- **Conferir o resultado.** Depois de agir, o Claude lê a janela ou captura de novo para ver o que aconteceu.
- **Gestos são do mascote.** Os gestos não movem o mouse. `gestures_wait` avisa o Claude de quatro eventos: `pose` (pose segurada), `palm` (mão aberta parada, que abre o menu de gestos no mascote), `frame` (moldura com as duas mãos, que abre a marcação da tela no mascote) e `swipe` (mão passando para um lado).

## Exemplos de pedidos

- "Ligue os gestos e me avise por voz quando estiver pronto."
- "Abra o Bloco de Notas e escreva um resumo do que está na tela."
- "Compare o preço deste livro em três lojas enquanto eu termino a planilha."
- "Quais processos estão usando mais memória?"
- "Antes de fechar essa janela, me pergunte por gesto se pode."

## Limites

- **Só Windows.** Mouse, teclado e janelas usam recursos do Windows.
- **Programas sem nomes na interface.** Alguns jogos e programas antigos não informam botões e campos ao Windows. Neles, a IA usa a captura de tela.
- **Janelas protegidas.** A entrada simulada não chega a janelas de administrador, ao prompt do UAC nem à tela de bloqueio.
- **Processos protegidos.** `process_kill` recusa processos críticos do Windows e o próprio app que hospeda o servidor.
- **Pausa.** Com o controle pausado (`Ctrl+Alt+F12`), toda ferramenta de mouse e teclado falha na hora e o Claude é instruído a parar.

## Mascote e servidor juntos

Com o mascote aberto, ele é o único dono da câmera e dos gestos. Os servidores MCP encaminham as ferramentas de gestos para ele por um canal local. Assim o app do Claude, o Claude Code e o mascote não disputam a webcam.

O app do Claude abre uma instância do servidor para o chat e outra para a aba Code. Só a primeira registra os atalhos globais, mas a pausa vale para todas.

Mais detalhes em **[[Desenvolvimento]]**.
