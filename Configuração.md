# Configuração

Os ajustes ficam no arquivo `config.json`, na raiz do projeto. Ele é opcional: sem o arquivo, valem os padrões.

Para começar, copie o exemplo:

```powershell
Copy-Item config.example.json config.json
```

Inclua só as chaves que quiser mudar. Reinicie o mascote e o app do Claude para aplicar.

Alguns ajustes são gravados sozinhos: o tamanho da interface, a voz ligada ou desligada, e a IA, o modelo, a inteligência e o modo de permissões escolhidos no chat.

Para usar outro arquivo, aponte a variável de ambiente `PIU_CONFIG` para ele.

## Mascote

| Chave | Padrão | Descrição |
| :--- | :--- | :--- |
| `mascot_enabled` | `true` | Usa o mascote como janela dos gestos. Com `false`, usa uma janela simples de preview. |
| `mascot_name` | `""` | O nome do seu mascote, com até 24 letras. Aparece no painel e a IA atende por ele. Vazio usa "Piu". Veja **[[Mascote]]**. |
| `mascot_design` | `""` | Modelo do mascote: `piu`, `orelhudo`, `orelhinha`, `cacho`, `pinguim`, `asas`, `pelucia` ou `original`. Vazio usa o Piu. Veja **[[Mascote]]**. |
| `mascot_color` | `""` | Cor do corpo do mascote: `azul`, `coral`, `verde`, `lilas`, `mostarda`, `grafite` ou uma cor `#RRGGBB`. Vazio usa azul. Veja **[[Mascote]]**. |
| `mascot_eyes` | `""` | Olhos: `redondos`, `grandes`, `ovais` ou `pontinhos`. Vazio usa redondos. |
| `mascot_accessory` | `""` | Acessório: `oculos`, `bone`, `fone`, `gravata` ou vazio. |
| `mascot_model` | `""` | Modelo do chat do mascote. Vazio usa o padrão do Claude Code. |
| `chat_unavailable_models` | `{}` | Modelos que a sua conta recusou, com a data. O mascote preenche sozinho e os esconde da lista por 7 dias, por IA e por plano. Apague a linha para mostrar um modelo de novo. |
| `mascot_speak_replies` | `true` | O mascote lê as respostas em voz alta. |
| `chat_auto` | `false` | Modo automático: a IA age sem pedir aprovação a cada passo. Veja **[[Mascote]]**. |
| `quiet_first` | `true` | A IA age nas suas janelas sem usar o seu mouse. Com `false`, ela volta a usar o seu mouse e o seu teclado. O ajuste **Trabalhar sem o meu mouse** grava esta chave. Veja **[[Segundo plano|Segundo-plano]]**. |
| `screen_idle_minutes` | `5.0` | Minutos sem uso até uma tela invisível fechar sozinha. |
| `accounts_login` | `false` | A IA pode entrar sozinha num site com a senha salva no navegador do Piu. O ajuste **Entrar sozinho** grava esta chave. Veja **[[Contas do Piu\|Contas-do-Piu]]**. |
| `accounts_codes` | `false` | O Piu preenche o código temporário que chegou por e-mail ou num aviso do Windows. O ajuste **Preencher códigos** grava esta chave. |
| `accounts_mail` | `"gmail"` | Onde procurar o código: `gmail`, `outlook` ou o endereço da sua caixa de entrada na web. |
| `accounts_folder` | `""` | Pasta do navegador do Piu. Vazio usa `.piu\contas`, na sua pasta de usuário. |
| `tasks_awake` | `false` | O Windows não suspende sozinho enquanto o Piu estiver aberto e houver uma tarefa ligada. Veja **[[Tarefas]]**. |
| `chat_browser` | `true` | No Claude, a IA usa o navegador da extensão Claude in Chrome. Veja **[[Mascote]]**. |
| `mcp_config` | `""` | Arquivo dos servidores MCP do mascote, no formato `{"mcpServers": {...}}`. Vazio = `mcp.json` na pasta do mascote. Os servidores colados na aba MCPs ficam nele. |
| `mcp_enabled` | `{}` | Servidores MCP ligados (`"on"`) e desligados (`"off"`), pelo nome. O mascote grava esta chave quando você liga ou desliga um servidor. |
| `chat_max_steps` | `250` | Passos que a IA dá por mensagem antes de parar para você conferir. "Continue" segue de onde parou. `0` tira o limite. |
| `chat_history` | `true` | A IA pode ler as outras conversas deste computador: as do mascote e as sessões do Claude Code. `false` desliga as ferramentas `chats_list`, `chats_read` e `chats_search`. |
| `mascot_scale` | `1.0` | Tamanho da interface, de 0.8 a 1.6. |
| `mascot_panel_width` | `400` | Largura do painel, em pixels na escala 1. |
| `mascot_panel_height` | `620` | Altura do painel, em pixels na escala 1. |
| `mascot_position` | `[]` | Onde o mascote estava ao fechar: o canto de baixo, à direita, em pixels da área de trabalho. Vazio usa o canto do monitor principal. |
| `mascot_panel_open` | `true` | O painel estava aberto ao fechar. Com `false`, abre só o mascote. |
| `mascot_gestures_on` | `false` | Os gestos estavam ligados ao fechar. Com `true`, ligam ao abrir. |
| `mascot_gesture_commands` | `{"rock": "mic", "pinky": "chat"}` | Pose segurada e o comando que ela dispara: `mic`, `chat`, `mascot`, `annotate`, `capture` ou `talk` (liga e desliga o modo conversa). `{}` desliga. |
| `mascot_gesture_menu` | `true` | A mão aberta parada abre o menu de gestos. Veja **[[Gestos]]**. |
| `auto_update` | `true` | Ao abrir, o mascote confere a release mais recente no GitHub e se atualiza. Veja **[[Instalação]]**. |

## Voz

| Chave | Padrão | Descrição |
| :--- | :--- | :--- |
| `stt_model` | `"small"` | Modelo do Whisper: `tiny`, `base`, `small` ou `medium`. Os menores são mais rápidos e erram mais. |
| `stt_device` | `"cpu"` | `cuda` usa a placa de vídeo, se as bibliotecas cuDNN e cuBLAS estiverem instaladas. |
| `stt_language` | `"pt"` | Idioma da fala. Vazio detecta sozinho. |
| `stt_silence_seconds` | `1.0` | Silêncio, depois da fala, que encerra a gravação. |
| `stt_long_silence_seconds` | `2.0` | Em falas longas, a pausa tolerada cresce até este valor. |
| `stt_max_seconds` | `300.0` | Duração máxima de uma gravação, em segundos. |
| `stt_autosend` | `true` | Envia a mensagem falada sem esperar o Enter. |
| `tts_voice` | `""` | Trecho do nome da voz do Windows. Vazio usa a primeira voz em português do Brasil. |

## Modo conversa

Veja como usar em **[[Mascote]]**.

| Chave | Padrão | Descrição |
| :--- | :--- | :--- |
| `talk_mode` | `false` | Liga o modo conversa: depois de responder, o mascote ouve de novo. O ajuste **Modo conversa** grava esta chave. |
| `wake_word` | `false` | Dizer "Oi" e o nome do mascote abre o mascote e o microfone. O microfone fica aberto o tempo todo, e o áudio não sai do computador. O ajuste **Ouvir "Oi Piu"** grava esta chave. Veja **[[Mascote]]**. |
| `talk_barge_in` | `true` | Falar por cima da voz do mascote interrompe a resposta. Com `false`, o microfone fica fechado enquanto o mascote fala. |
| `talk_silence_seconds` | `0.7` | Silêncio que encerra a fala no modo conversa. O ditado comum usa `stt_silence_seconds`. |
| `talk_wait_seconds` | `8.0` | Depois da resposta, tempo que o microfone espera você começar a falar antes de fechar. |
| `talk_model` | `"haiku"` | Claude: modelo das falas curtas que não pedem nada ao computador. Vazio usa sempre o modelo escolhido. |
| `talk_effort` | `"medium"` | Claude: inteligência usada com o `talk_model`. Níveis: `low`, `medium`, `high`. |

## Atalhos

| Chave | Padrão | Efeito |
| :--- | :--- | :--- |
| `hotkey_mic` | `ctrl+alt+f10` | Liga o microfone. |
| `hotkey_chat` | `ctrl+alt+f9` | Abre o chat. |
| `hotkey_mascot` | `ctrl+alt+f8` | Mostra ou minimiza o mascote. |
| `hotkey_annotate` | `ctrl+alt+f7` | Marca a tela. |
| `hotkey_selection` | `ctrl+alt+f6` | Leva o texto selecionado para o chat. |
| `hotkey_toggle_gestures` | `ctrl+alt+f11` | Liga ou desliga os gestos. |
| `hotkey_pause_claude` | `ctrl+alt+f12` | Pausa ou libera o controle do Claude. |

Os padrões usam teclas F porque `Ctrl+Alt+letra` equivale a `AltGr+letra` no teclado ABNT2.

## Gestos

Os gestos comandam só o mascote. Não há calibração: a moldura e o passar a mão não dependem do tamanho da mão, e a região marcada pela moldura não depende da distância até a câmera.

| Chave | Padrão | Descrição |
| :--- | :--- | :--- |
| `gesture_autostart` | `false` | Liga os gestos assim que o servidor inicia. |
| `gesture_show_preview` | `true` | Mostra a câmera no painel do mascote. |
| `gesture_preview_width` | `360` | Largura da imagem da câmera, em pixels. |
| `gesture_confidence` | `0.7` | Confiança mínima para reconhecer uma mão, de 0 a 1. Diminua se a mão some com pouca luz. |

As poses que disparam comandos ficam em `mascot_gesture_commands`, na tabela do mascote. Veja **[[Gestos]]**.

As chaves antigas de mouse por gesto (`gesture_smoothing`, `gesture_click_ratio` e as outras) não existem mais. Se ainda estiverem no seu `config.json`, o mascote só avisa e segue.

## Geral

| Chave | Padrão | Descrição |
| :--- | :--- | :--- |
| `claude_priority_seconds` | `1.5` | Tempo em que o Claude é considerado no controle depois de uma ação dele. |
| `screenshot_max_edge` | `1568` | Maior lado das capturas enviadas ao Claude. |
| `camera_index` | `0` | Qual webcam usar, começando em 0. Mais fácil em **Ajustes > Câmera**, que mostra o nome de cada uma. |

## Onde ficam os dados

| Caminho | Conteúdo |
| :--- | :--- |
| `config.json` | Os seus ajustes. |
| `logs\chats` | Conversas do mascote. |
| `logs\actions.jsonl` | Registro de cada ação do Claude. |
| `logs\telas` | Nome, imagem mais recente e situação de cada tela invisível aberta. Some quando ela fecha. |
| `logs\telas.log` | Registro de erros das telas invisíveis. |
| `logs\tarefas.json` | As tarefas agendadas e o resultado das últimas 20 vezes de cada uma. |
| `.piu\contas`, na sua pasta de usuário | O navegador do Piu, com as contas em que você entrou nele. |
| `logs\companion.log` | Registro de erros do mascote. |
| `logs\latency.jsonl` | Tempo de cada etapa das falas. Só números. |
| `models\whisper-small` | Modelo de voz. |

Nada disso vai para o Git.
