# Configuração

Os ajustes ficam no arquivo `config.json`, na raiz do projeto. Ele é opcional: sem o arquivo, valem os padrões.

Para começar, copie o exemplo:

```powershell
Copy-Item config.example.json config.json
```

Inclua só as chaves que quiser mudar. Reinicie o mascote e o app do Claude para aplicar.

Alguns ajustes são gravados sozinhos: o tamanho da interface, a voz ligada ou desligada e a calibração dos gestos feita pelo Claude.

Para usar outro arquivo, aponte a variável de ambiente `CLAUDE_GESTURE_CONFIG` para ele.

## Mascote

| Chave | Padrão | Descrição |
| :--- | :--- | :--- |
| `mascot_enabled` | `true` | Usa o mascote como janela dos gestos. Com `false`, usa uma janela simples de preview. |
| `mascot_model` | `""` | Modelo do chat do mascote. Vazio usa o padrão do Claude Code. |
| `mascot_speak_replies` | `true` | O mascote lê as respostas em voz alta. |
| `mascot_scale` | `1.0` | Tamanho da interface, de 0.8 a 1.6. |
| `mascot_panel_width` | `400` | Largura do painel, em pixels na escala 1. |
| `mascot_panel_height` | `620` | Altura do painel, em pixels na escala 1. |
| `mascot_gesture_commands` | `{"rock": "mic", "pinky": "chat"}` | Pose segurada e o comando que ela dispara. `{}` desliga. |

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

| Chave | Padrão | Descrição |
| :--- | :--- | :--- |
| `gesture_autostart` | `false` | Liga os gestos assim que o servidor inicia. |
| `gesture_monitor` | `0` | Monitor controlado pelos gestos. 0 é o primário. |
| `gesture_smoothing` | `4.0` | Suavização do cursor. Maior é mais estável e mais lento. |
| `gesture_frame_margin` | `0.12` | Borda do quadro da câmera ignorada. |
| `gesture_fist_button` | `"left"` | Botão do punho fechado. |
| `gesture_fist_alt_button` | `"middle"` | Botão do punho no modo alternativo. |
| `gesture_wheel_gain` | `8000` | Sensibilidade da rolagem por pinça. |
| `gesture_wheel_deadzone` | `0.002` | Variação mínima de profundidade que conta como rolagem. |
| `gesture_pinch_freeze` | `true` | Cursor parado enquanto a pinça rola. |
| `gesture_click_ratio` | `0.4` | Quão perto o dedo precisa chegar do polegar para clicar. Maior é mais fácil. |
| `gesture_wrist_stable` | `0.008` | Movimento máximo do pulso por quadro para aceitar o clique. |
| `gesture_click_cooldown` | `25` | Quadros de espera entre cliques. |
| `gesture_fist_release_frames` | `5` | Quadros sem punho para soltar um arrasto. |

Para calibrar sem editar o arquivo, peça ao Claude "ajuste os gestos". Veja **[[Gestos]]**.

## Geral

| Chave | Padrão | Descrição |
| :--- | :--- | :--- |
| `claude_priority_seconds` | `1.5` | Tempo que os gestos esperam depois de uma ação do Claude. |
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
