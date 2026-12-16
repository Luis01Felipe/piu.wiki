# Segurança e privacidade

Este projeto dá ao Claude o mesmo alcance que você tem no teclado e no mouse. Leia esta página antes de usar.

## O que sai da máquina

Tudo o que entra numa conversa é enviado ao serviço da IA em uso: a Anthropic no Claude, a OpenAI no Codex. Com o Ollama e o LM Studio, a conversa fica na sua máquina.

| Dado | Quando sai |
| :--- | :--- |
| Capturas de tela | Sempre que o Claude olha a tela. |
| Fotos da webcam | Só quando o Claude pede uma foto (`camera_snapshot`). |
| Arquivos e saídas de comandos | Quando o Claude lê um arquivo ou roda um comando. |
| Marcações da tela e texto selecionado | Quando você envia. |
| Captura feita pelo gesto da moldura | Com a sua próxima mensagem. Até lá ela fica só anexada, e o `✕` do anexo descarta. |
| O texto das suas mensagens | Sempre, incluindo a transcrição do que você fala. |

**Não deixe na tela o que você não pode compartilhar:** dados de clientes, contratos, propostas, senhas. Siga a política de segurança da informação da sua empresa.

## O que fica na máquina

| Dado | Onde |
| :--- | :--- |
| Vídeo da câmera | Processado em memória pelo MediaPipe. Não é gravado nem enviado. |
| Áudio do microfone | Transcrito em memória pelo Whisper. Não é gravado nem enviado. Só o texto vai para a conversa. |
| Conversas do mascote | `logs\chats`, sem criptografia. Inclui a captura de cada marcação de tela. |
| Registro de ações | `logs\actions.jsonl`. O texto digitado não é gravado, só o tamanho. |

Para apagar uma conversa, use a lixeira na lista de conversas. Para apagar todas, apague a pasta `logs\chats`.

## Você no controle

### Aprovações

No chat do mascote, o Claude age sem perguntar só no que é consulta: ver a tela, ler arquivos, rodar comandos que não alteram nada, listar janelas e processos, pesquisar na web.

Todo o resto pede a sua aprovação: comandos que alteram algo, edição de arquivos, cliques, digitação, área de transferência, webcam, abrir programas e encerrar processos.

- Leia o pedido antes de permitir.
- Use **Sempre** com cuidado. Ele libera aquela ferramenta até o fim da conversa.
- Quem classifica um comando como "só consulta" é o Claude Code.

No app do Claude, a aprovação de cada ferramenta é feita pelo próprio app. Evite marcar "permitir sempre" nas que agem: `mouse_click`, `type_text`, `press_keys`, `process_kill`, `window_action` e `app_launch`.

### Pausa imediata

`Ctrl+Alt+F12` bloqueia o mouse e o teclado do Claude na hora e solta qualquer tecla ou botão preso. O Claude é instruído a parar. Aperte de novo para liberar.

A pausa vale para todas as instâncias do servidor.

### Prioridade

Os gestos de mão não movem o mouse nem digitam: comandam só o mascote. Quando você pausa, ninguém além de você mexe.

## Proteções do sistema

- **Senhas.** O Claude é instruído a não digitar senhas nem dados de pagamento. Digite você.
- **Processos protegidos.** `process_kill` recusa processos críticos do Windows e o próprio app que hospeda o servidor.
- **Janelas protegidas.** A entrada simulada não chega a janelas de administrador, ao prompt do UAC nem à tela de bloqueio. É um limite do Windows.
- **Canal local.** O mascote e os servidores conversam por um named pipe local, com uma chave gerada a cada abertura.

## Riscos que continuam existindo

- **Texto na tela pode tentar dar ordens ao Claude.** Uma página, um e-mail ou um documento pode conter instruções escritas para enganar o modelo. O servidor instrui o Claude a tratar o que vê como dado, não como ordem. Mesmo assim, acompanhe as ações sensíveis.
- **O Claude pode errar.** Ele pode clicar no lugar errado ou entender mal um pedido. As aprovações existem para isso.
- **Quem usa o seu computador vê as conversas.** Elas ficam em texto simples em `logs\chats`.

## Uso em empresa

Antes de usar no trabalho, confirme com a área de segurança da informação da sua empresa se o envio de capturas de tela e de arquivos ao Claude é permitido para os dados com que você lida.

## Projeto independente

Este projeto não é feito nem mantido pela Anthropic. Ele usa o Claude pelo seu login do Claude Code, e valem os termos e as políticas da sua conta.
