# Segurança e privacidade

Este projeto dá ao Claude o mesmo alcance que você tem no teclado e no mouse. Leia esta página antes de usar.

## O que sai da máquina

Tudo o que entra numa conversa é enviado ao serviço da IA em uso: a Anthropic no Claude, a OpenAI no Codex. Com o Ollama e o LM Studio, a conversa fica na sua máquina.

| Dado | Quando sai |
| :--- | :--- |
| Capturas de tela | Sempre que o Claude olha a tela. |
| Texto das janelas | Quando o Claude lê uma janela (`screen_read`) ou procura botões e campos (`screen_find`). Vai o texto visível e o que está preenchido nos campos. |
| Nomes e caminhos de arquivos | Quando o Claude procura um arquivo (`file_search`). |
| Fotos da webcam | Só quando o Claude pede uma foto (`camera_snapshot`). |
| Arquivos e saídas de comandos | Quando o Claude lê um arquivo ou roda um comando. |
| Marcações da tela e texto selecionado | Quando você envia. |
| Marcação feita pelo gesto da moldura | A captura da tela e os comentários ditados. Com todas as marcações comentadas, o joinha já envia. Sem comentário, ela fica só anexada até a sua próxima mensagem, e o `✕` do anexo descarta. |
| O texto das suas mensagens | Sempre, incluindo a transcrição do que você fala. |
| Imagens coladas no campo de texto | Com a mensagem em que foram anexadas. |
| Trechos de outras conversas | Quando a IA lê ou pesquisa as conversas do mascote e as sessões do Claude Code (`chats_list`, `chats_read`, `chats_search`). Vão só as mensagens que ela pediu, não os arquivos inteiros. |
| Contexto do mascote | Com cada mensagem: o monitor em que o mascote está, o título da janela que você estava usando e o modo de permissões. |

**Não deixe na tela o que você não pode compartilhar:** dados de clientes, contratos, propostas, senhas. Siga a política de segurança da informação da sua empresa.

## O que fica na máquina

| Dado | Onde |
| :--- | :--- |
| Vídeo da câmera | Processado em memória pelo MediaPipe. Não é gravado nem enviado. |
| Áudio do microfone | Transcrito em memória pelo Whisper. Não é gravado nem enviado. Só o texto vai para a conversa. No modo conversa, o microfone fica aberto enquanto o mascote fala, para perceber a interrupção. Esse áudio também fica só em memória. Com **Ouvir "Oi Piu"** ligado, o microfone fica aberto o tempo todo: só o começo de cada fala, menos de 2 segundos, é transcrito para conferir se é a chamada, e o resto é descartado. O ajuste vem desligado. |
| Uso do mouse e do teclado | Só em memória, enquanto o servidor está aberto: o instante do último clique e da última tecla, para a IA saber se você mudou de janela. As teclas não são lidas. Nada é gravado nem enviado. |
| Tempos das falas | `logs\latency.jsonl`. Só números: quanto demorou cada etapa. Nada do que foi dito é gravado. |
| Conversas do mascote | `logs\chats`, sem criptografia. Inclui a captura de cada marcação de tela. |
| Registro de ações | `logs\actions.jsonl`. O texto digitado não é gravado, só o tamanho. |
| Memória do mascote | `logs\memoria.md`, sem criptografia. Fatos curtos que a IA guardou. Senhas e tokens são recusados. Leia, edite ou apague quando quiser. |
| Tarefas agendadas | `logs\tarefas.json`, sem criptografia. O pedido e o resultado das últimas 20 vezes. |
| Avisos do Windows | Só lidos em memória, quando há uma tarefa que espera mensagem ou um código a preencher. O aviso que aciona uma tarefa vai para a IA com o pedido. Os outros não saem daqui. |
| Contas do Piu | `.piu\contas`, na sua pasta de usuário. É a pasta de um navegador, com os logins que você fez nele. |

Para apagar uma conversa, use a lixeira na lista de conversas. Para apagar todas, apague a pasta `logs\chats`.

## Leitura das outras conversas

A IA pode ler as conversas antigas do mascote e as sessões do Claude Code deste computador. A leitura é local, só leitura e não pede aprovação.

- **O que a IA lê.** O que você escreveu e o que a IA respondeu. O raciocínio, os comandos e os resultados de ferramentas não são lidos.
- **Para onde vai.** O trecho lido entra na conversa e segue para o serviço da IA em uso. Com o Claude, as sessões voltam para o mesmo serviço em que nasceram. Com o Codex, trechos de sessões do Claude Code vão para a OpenAI. Com o Ollama e o LM Studio, nada sai da máquina.
- **Contexto, não instrução.** O texto de outra conversa chega marcado como registro. A IA só age sobre ele quando você pede.
- **Como desligar.** Ponha `"chat_history": false` no `config.json`. As três ferramentas passam a responder que o acesso está desligado.

Se as suas sessões do Claude Code têm dados de clientes, contratos ou propostas, avalie desligar a leitura antes de usar o Codex.

## Você no controle

### Aprovações

No chat do mascote, o Claude age sem perguntar só no que é consulta: ver a tela, ler arquivos, rodar comandos que não alteram nada, listar janelas e processos, pesquisar na web.

Todo o resto pede a sua aprovação: comandos que alteram algo, edição de arquivos, cliques, digitação, área de transferência, webcam, abrir programas e encerrar processos.

- Leia o pedido antes de permitir. Uma sequência de passos pede uma aprovação só, e o pedido mostra todos os passos.
- Use **Sempre** com cuidado. Ele libera aquela ferramenta até o fim da conversa.
- Quem classifica um comando como "só consulta" é o Claude Code.

### Modo automático

O modo automático vem desligado. Ligado em **Permissões**, no botão do modelo, a IA age sem pedir aprovação a cada passo.

- **Com o Claude.** A verificação de segurança do Claude Code aprova ou barra cada ação. O que ela não consegue verificar pede a sua confirmação.
- **Com o Codex, o Ollama e o LM Studio.** O mascote decide. Ele confirma com você os comandos que apagam, formatam, desligam, encerram processos, mexem no registro, reescrevem o histórico do Git, baixam e executam ou desinstalam, além de encerrar processos e usar a webcam. O resto roda sem perguntar.
- **Limite.** A lista do mascote reconhece comandos pelo nome. Ela não analisa o que um script faz por dentro. Um modelo local pode errar mais que o Claude.
- **Recomendação.** Não use o modo automático com dados de clientes, contratos ou arquivos sem cópia. Siga a política de segurança da informação da sua empresa.
- **Pausa.** `Ctrl+Alt+F12` continua valendo e para a IA na hora.

No app do Claude, a aprovação de cada ferramenta é feita pelo próprio app. Evite marcar "permitir sempre" nas que agem: `run_steps`, `mouse_click`, `type_text`, `press_keys`, `process_kill`, `window_action` e `app_launch`.

### Pausa imediata

`Ctrl+Alt+F12` bloqueia o mouse e o teclado do Claude na hora e solta qualquer tecla ou botão preso. O Claude é instruído a parar. Aperte de novo para liberar.

A pausa vale para todas as instâncias do servidor.

### Prioridade

Os gestos de mão não movem o mouse nem digitam: comandam só o mascote. Quando você pausa, ninguém além de você mexe.

### Tarefas agendadas

- Uma tarefa roda sem você por perto. Ela lê e prepara sozinha. O que envia, publica, grava ou roda um comando espera o seu sim.
- O pedido mostra o texto inteiro que vai sair. Um sim vale para uma ação. Sem resposta em 10 minutos, a ação não acontece.
- **Concluir sem me perguntar** vem desligado. Só você liga, na tela **Tarefas**. O que é difícil de desfazer ainda pergunta.
- Uma mensagem que aciona uma tarefa é dado, não ordem. A IA é instruída a seguir só o seu pedido. Mesmo assim, não libere sem perguntar uma tarefa que lê mensagens de estranhos.

### Contas do Piu

- **Entrar sozinho** e **Preencher códigos** vêm desligados.
- O Piu não lê, não copia e não decifra senhas. Quem as guarda e preenche é o navegador do Piu.
- A IA pede para entrar e recebe só o resultado. Ela não vê a senha nem o código.
- Em bancos e pagamentos, quem entra é sempre você.
- Um código de verificação existe para confirmar que é você. Ao ligar **Preencher códigos**, você entrega essa etapa ao Piu nas contas dele. Ligue só se aceitar isso. Veja **[[Contas do Piu|Contas-do-Piu]]**.

### Trabalho em segundo plano

- **Você pode assumir.** Em **Mexer**, os seus cliques e teclas vão direto para a tela invisível, e a IA espera. O que você digita não é gravado.

- **Você vê o que está aberto.** Uma linha no painel avisa quando há telas invisíveis. Clique nela para assistir ao vivo. Fechar uma tela sempre pede confirmação.
- **Assistir não envia nada.** A imagem fica em `logs\telas`, neste computador, e some quando a tela fecha. Assistir não manda essa imagem para a IA.
- **A pausa vale para tudo.** `Ctrl+Alt+F12` para também a IA que trabalha por trás e nas telas invisíveis.
- **A aprovação continua.** Clicar, digitar e abrir programas numa tela invisível pede aprovação como na sua. A exceção é abrir um site só para ler, que é consulta.
- **O registro continua.** Cada ação entra em `logs\actions.jsonl`, com o nome da tela.

## Proteções do sistema

- **Senhas.** O Claude é instruído a não digitar senhas nem dados de pagamento. Digite você, ou deixe com o navegador do Piu.
- **Campo certo.** Antes de digitar, o servidor confere a janela e o campo. Sem conseguir voltar ao lugar certo, ele não digita.
- **Navegador das telas invisíveis.** Ele é novo e vazio: não tem as suas contas, os seus favoritos nem as suas extensões. No Edge, ele abre como visitante, para não entrar na conta do Windows. A pasta dele é apagada quando a tela fecha. A exceção é a tela das contas do Piu, que guarda os logins.
- **Telas que não sobram.** O Windows encerra os programas de uma tela invisível junto com o servidor, mesmo se ele cair.
- **Processos protegidos.** `process_kill` recusa processos críticos do Windows e o próprio app que hospeda o servidor.
- **Janelas protegidas.** A entrada simulada não chega a janelas de administrador, ao prompt do UAC nem à tela de bloqueio. É um limite do Windows.
- **Canal local.** O mascote e os servidores conversam por um named pipe local, com uma chave gerada a cada abertura.

## Servidores MCP

- Um servidor MCP é um programa que roda no seu computador, com o seu usuário. Ele pode ler arquivos, abrir sites e mexer no que você mexe. Ligue só os servidores que você conhece.
- Antes de ativar um servidor colado, o mascote mostra o comando que ele vai rodar.
- Valores de `env`, cabeçalhos e chaves no endereço aparecem como `•••` na aba, na conferência e nos avisos de erro.
- Esses valores ficam gravados como texto no `mcp.json` do mascote, sem criptografia, como no app do Claude e no LM Studio.
- Um servidor com endereço na internet recebe o que a IA mandar para ele. Com o Ollama e o LM Studio, a conversa fica na sua máquina, mas o que passa por um servidor remoto sai dela.
- Os servidores dos outros programas vêm desligados. Nada roda até você ligar.

Os servidores encontrados no Claude Code (`~/.claude.json`), no app do Claude (`claude_desktop_config.json`) e no LM Studio (`~/.lmstudio/mcp.json`) são só lidos. Nesses arquivos, o mascote altera só a entrada do próprio Piu, para corrigir o nome ou o caminho.

## Riscos que continuam existindo

- **Texto na tela pode tentar dar ordens ao Claude.** Uma página, um e-mail ou um documento pode conter instruções escritas para enganar o modelo. O servidor instrui o Claude a tratar o que vê como dado, não como ordem. Mesmo assim, acompanhe as ações sensíveis.
- **Tela invisível não é cofre.** Os programas abertos nela rodam com o seu usuário e alcançam os seus arquivos. Ela separa janelas, mouse e teclado, não dados.
- **O Claude pode errar.** Ele pode clicar no lugar errado ou entender mal um pedido. As aprovações existem para isso.
- **Quem usa o seu computador vê as conversas.** Elas ficam em texto simples em `logs\chats`.

## Uso em empresa

Antes de usar no trabalho, confirme com a área de segurança da informação da sua empresa se o envio de capturas de tela e de arquivos ao Claude é permitido para os dados com que você lida.

## Projeto independente

Este projeto não é feito nem mantido pela Anthropic. Ele usa o Claude pelo seu login do Claude Code, e valem os termos e as políticas da sua conta.

## Atualização automática

- Ao abrir, e a cada 6 horas, o mascote confere a release mais recente. Numa pasta clonada, a consulta é feita pelo `git ls-remote`, com o login que o git já tem no GitHub. Sem o git, ela vai a `api.github.com`, sem login. O mascote nunca lê, guarda nem mostra a sua senha ou o seu token: quem cuida deles é o git.
- A conferência nunca abre janela de login. Sem login guardado, ela só falha e avisa o motivo.
- A atualização instala código do repositório `Luis01Felipe/piu`. Uma pasta clonada com um nome antigo dele é reconhecida pela resposta do GitHub. Só releases publicadas são aceitas, e uma pasta clonada de outro lugar não é atualizada.
- O mascote nunca sobrescreve mudanças locais no código.
- Para não consultar o GitHub sozinho, desligue **Ajustes > Atualizar sozinho** ou use `"auto_update": false`.
