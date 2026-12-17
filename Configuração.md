# Configuração

Os ajustes ficam no arquivo `config.json`, na raiz do projeto. Ele é opcional: sem o arquivo, valem os padrões.

Para começar, copie o exemplo:

```powershell
Copy-Item config.example.json config.json
```

Inclua só as chaves que quiser mudar. Reinicie o mascote e o app do Claude para aplicar.

Alguns ajustes são gravados sozinhos: o tamanho da interface, a voz ligada ou desligada, e a IA, o modelo, a inteligência e o modo de permissões escolhidos no chat.

Para usar outro arquivo, aponte a variável de ambiente `CLAUDE_GESTURE_CONFIG` para ele.

## Mascote

| Chave | Padrão | Descrição |
| :--- | :--- | :--- |
| `mascot_enabled` | `true` | Usa o mascote como janela dos gestos. Com `false`, usa uma janela simples de preview. |
| `mascot_model` | `""` | Modelo do chat do mascote. Vazio usa o padrão do Claude Code. |
| `mascot_speak_replies` | `true` | O mascote lê as respostas em voz alta. |
| `chat_auto` | `false` | Modo automático: a IA age sem pedir aprovação a cada passo. Veja **[[Mascote]]**. |
| `chat_max_steps` | `250` | Passos que a IA dá por mensagem antes de parar para você conferir. "Continue" segue de onde parou. `0` tira o limite. |
| `chat_history` | `true` | A IA pode ler as outras conversas deste computador: as do mascote e as sessões do Claude Code. `false` desliga as ferramentas `chats_list`, `chats_read` e `chats_search`. |
| `mascot_scale` | `1.0` | Tamanho da interface, de 0.8 a 1.6. |
| `mascot_panel_width` | `400` | Largura do painel, em pixels na escala 1. |
| `mascot_panel_height` | `620` | Altura do painel, em pixels na escala 1. |
| `mascot_gesture_commands` | `{"rock": "mic", "pinky": "chat"}` | Pose segurada e o comando que ela dispara: `mic`, `chat`, `mascot`, `annotate` ou `capture`. `{}` desliga. |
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
| `camera_index` | `0` | Qual webcam usar. |

## Onde ficam os dados

| Caminho | Conteúdo |
| :--- | :--- |
| `config.json` | Os seus ajustes. |
| `logs\chats` | Conversas do mascote. |
| `logs\actions.jsonl` | Registro de cada ação do Claude. |
| `logs\companion.log` | Registro de erros do mascote. |
| `models\whisper-small` | Modelo de voz. |

Nada disso vai para o Git.
