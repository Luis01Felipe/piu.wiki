# Desenvolvimento

## Arquitetura

```mermaid
flowchart LR
    U([Você]) -->|texto, voz, marcações| M
    U -->|mão na webcam| M
    subgraph PC[Seu computador]
        M["Mascote<br/>companion.py"]
        S1["Servidor MCP<br/>app do Claude"]
        S2["Servidor MCP<br/>Claude Code"]
        W["Windows<br/>tela, mouse, teclado"]
        M <-->|named pipe local| S1
        M <-->|named pipe local| S2
        M --> W
        S1 --> W
        S2 --> W
    end
    M -->|"chat (Claude Agent SDK)"| C([Claude])
    S1 <--> C
    S2 <--> C
```

- **Mascote.** Processo próprio (`piu.companion`), feito em Qt. Enquanto está aberto, é o único dono da câmera e do motor de gestos.
- **Servidores MCP.** O app do Claude e o Claude Code abrem cada um a sua instância, por stdio. As ferramentas de gestos são encaminhadas ao mascote por um named pipe local, com chave em `logs\companion.json`.
- **Chat do mascote.** Usa o Claude Code embutido no pacote `claude-agent-sdk`, com o login do usuário. O Claude do chat recebe as ferramentas deste servidor, o terminal, os arquivos e a web.
- **Pausa.** Fica no arquivo `logs\PAUSED`, que todas as instâncias consultam.

## Módulos

| Arquivo | Responsabilidade |
| :--- | :--- |
| `server.py` | Ferramentas MCP e instruções para o Claude. |
| `control.py` | Ações no Windows: janela, clique, digitação, leitura e a execução das sequências (`run`). |
| `steps.py` | Os passos de uma sequência: formato, nomes aceitos, resumo para a aprovação e o que é só consulta. |
| `focus.py` | O foco do teclado: onde a IA estava digitando (`Anchor`), se o usuário mexeu (`UserWatch`), como voltar (`claim`) e como devolver a janela dele (`give_back`). |
| `hands.py` | Mouse e teclado próprios da IA: mensagens direto para a janela, sem `SendInput`. Também tira a imagem de uma janela coberta. |
| `quiet.py` | As ações de `control.py` em segundo plano. Tenta a interface (`uia.py`), depois `hands.py`, e recusa com `NeedsFront` antes de tentar o que não dá. |
| `desktops.py` | Área de trabalho invisível do Windows. Um Job Object encerra tudo o que nasceu nela. |
| `desks.py` | As telas invisíveis do servidor: abrir, limite, uso em paralelo, aviso ao mascote e fechamento. |
| `desk_worker.py` | O processo que trabalha dentro de uma tela invisível. Conversa com o servidor por linhas de JSON e renova a imagem enquanto alguém assiste. |
| `viewer.py` | A janela em que o usuário assiste às telas invisíveis e mexe nelas. |
| `takeover.py` | O canal que leva os cliques e as teclas do usuário para uma tela invisível (`Grip` no mascote, `Reins` na tela). |
| `accounts.py` | As contas do Piu: a pasta do navegador, quem está com ele e os endereços de banco, que ficam de fora. |
| `signin.py` | Entrar com a senha que o navegador guardou e preencher o código temporário. Nada disso passa pela IA. |
| `notices.py` | Os avisos do Windows, lidos como texto. |
| `tasks.py` | Tarefas agendadas, em lógica pura: horários, gatilhos (`Watcher`), o pedido que vai para a IA e o arquivo (`Store`). |
| `taskrunner.py` | Roda as tarefas numa conversa à parte (`TaskSession`) e decide o que pede o sim do usuário. |
| `taskpage.py` | A página Tarefas do painel. |
| `finder.py` | Procura de janelas, programas, elementos e arquivos pelo nome, com notas de semelhança. |
| `uia.py` | Leitura da interface do Windows pela UI Automation: botões, campos e textos. |
| `forgive.py` | Aceita pequenas trocas de nome nos argumentos das ferramentas, em vez de gastar uma ida e volta com o erro. |
| `guides.py` | As skills de `plugin\skills` como guias, na ferramenta `guide` e nos recursos MCP. |
| `plugin.py`, `registration.py` | Registro do plugin no Claude Code e das entradas do servidor nos outros programas. |
| `companion.py` | Janela do mascote: painel, chat, aprovações, menus. |
| `chat.py` | Sessão de chat pelo Agent SDK, permissões e retomada de conversas. |
| `chats.py` | Conversas guardadas em `logs\chats`. |
| `history.py` | Leitura das outras conversas para a IA: as do mascote e as sessões do Claude Code. Só leitura, sem carregar o arquivo inteiro. |
| `stt.py` | Microfone, detecção de fim de fala e transcrição com Whisper. No modo conversa, o `Recorder` vigia a voz do mascote antes de ouvir. |
| `talk.py` | Modo conversa, em lógica pura: corte da resposta em frases (`Sentences`), interrupção pela voz (`BargeIn`), escolha do modelo rápido (`quick_turn`) e tempos de cada etapa (`Stopwatch`). |
| `wake.py` | "Oi {nome}": `wake_match` reconhece a chamada no texto, e `WakeListener` escuta o microfone, separa as falas e manda só o começo de cada uma ao Whisper. |
| `annotate.py` | Marcar e comentar regiões da tela, com o mouse ou com as mãos. |
| `mascot.py`, `ui.py` | Desenho do mascote, tema com escala e ícones. |
| `gesture_logic.py` | Gestos do copiloto: moldura, passar a mão, poses, a marcação da tela pelas mãos (`frame_region`, `HandMarker`) e o menu de gestos (`PalmHold`, `FingerMenu`). Lógica pura, sem câmera. |
| `gestures.py` | Câmera, MediaPipe, lógica e eventos para o mascote. Não usa o mouse nem o teclado. |
| `shortcuts.py`, `launch.py` | Atalhos do Windows e abertura sem terminal. Consertam também os atalhos fixados. |
| `updater.py` | Atualização pelas releases do GitHub: confere, baixa, troca os arquivos, roda o `uv sync` e desfaz se falhar. Só biblioteca padrão. |
| `win32_input.py` | Mouse e teclado via `SendInput`. |
| `screen.py` | Capturas e conversão de coordenadas entre monitores. |
| `system.py` | Janelas, processos, programas e área de transferência. |
| `safety.py` | Pausa, prioridade do Claude, registro de ações e atalhos globais. |
| `ipc.py` | Canal local entre os servidores e o mascote. |
| `speech.py` | Voz pelas vozes do Windows (SAPI), com fila de frases, pausa e retomada. |
| `config.py` | Padrões e leitura do `config.json`. |

## O plugin e as skills

- O arquivo `.claude-plugin\marketplace.json`, na raiz, apresenta o plugin ao Claude Code.
- O plugin fica em `plugin\`: o `plugin.json` registra o servidor MCP, e `plugin\skills` tem uma pasta por skill.
- O plugin fica numa subpasta de propósito. O Claude Code guarda uma cópia da pasta do plugin a cada versão, e a raiz tem o ambiente Python e os modelos.
- `plugin\agents` tem o agente `ajudante`. As ferramentas dele aparecem com dois nomes, porque o servidor se chama `plugin_piu_piu` no Claude Code e `piu` no mascote.
- O número de versão do `plugin.json` acompanha o do projeto.
- O comando do servidor é `plugin\..\.venv\Scripts\python.exe`. As outras entradas usam o mesmo texto. Assim o Claude Code reconhece que é o mesmo servidor e não mostra as ferramentas em dobro. Isso não vale para a aba Code do app do Claude: o app entrega os servidores do `claude_desktop_config.json` por conta própria, e as ferramentas aparecem duas vezes.

Para conferir o plugin depois de mudar uma skill:

```powershell
claude plugin validate --strict plugin
```

Termine cada skill com a seção **Conferir**: o que prova que deu certo, sem alterar nada. O teste recusa uma skill sem ela.

Escreva as skills com exemplos genéricos. Não use dados de clientes nem conversas reais.

## Ambiente

```powershell
uv sync --locked
```

Depois de mudar o código, feche e abra o mascote. O app do Claude também precisa ser fechado por completo para recarregar o servidor.

## Testes

```powershell
.venv\Scripts\python.exe tests\run_all.py
```

| Suíte | O que cobre | Mexe em quê |
| :--- | :--- | :--- |
| `test_units.py` | Conversas guardadas, tema, fim de fala, configuração, canal local, comandos arriscados do modo automático e o bloco de contexto. Memória do mascote, pergunta de sim ou não, escolha entre duas opções, prompt (ordem das ferramentas, navegador) e a área de trabalho oculta. Modo conversa: frases, interrupção pela voz, modelo rápido, tempos e a gravação com microfone simulado. Pausa e fila da voz do Windows, em volume zero. "Oi {nome}": variações da chamada, falsos positivos e a escuta com microfone e Whisper simulados. | Nada. |
| `test_control.py` | Controle do Windows com janelas simuladas: sequências, volta ao campo certo, espera do "Salvando…", busca pelo nome, aprovações e o registro do plugin. Confere também as skills. | Nada. |
| `test_desks.py` | Segundo plano e telas invisíveis, com um navegador e uma janela Qt de verdade: preencher, avisos da página, telas em paralelo, limite, pouca memória, ajudante esquecido, servidor que cai e se tudo fecha. | Abre programas em áreas de trabalho ocultas. |
| `test_accounts.py` | Contas do Piu, com um navegador e um site de teste neste computador: entrar com a senha salva, código por e-mail e por aviso, uma tentativa só, bancos de fora. | Abre um navegador numa área de trabalho oculta. |
| `test_tasks.py` | Tarefas agendadas: horários, gatilhos, o que pede o sim, o que não vira aviso, ferramentas e a página do painel. | Abre janelas na área de trabalho oculta. |
| `test_logic.py` | Moldura, passar a mão, poses, a marcação pelas mãos (região, tempo parado, comandos) e o menu de gestos (mão aberta parada, escolha pelos dedos), com mãos sintéticas e com pontos de mãos gravados em `tests\data`. Teclas e coordenadas. | Nada. |
| `test_engine.py` | Laço completo dos gestos com câmera e mãos simuladas: eventos de moldura, de passar a mão, de pose e a pergunta por gesto. | Nada. |
| `test_mascot.py` | Janela do mascote, chat, conversas, aprovações, tamanho, captura por gesto, mudança de tela, modo conversa (voz frase a frase, microfone depois da resposta, interrupção e modelo rápido) e canal com o servidor. Joinha, polegar e 1 ou 2 dedos em perguntas de sim ou não e de escolha, gesto do microfone que envia, e o estado guardado ao fechar. Câmera, mão, chat, voz e microfone simulados. | Abre janelas na área de trabalho oculta. |
| `test_providers.py` | Claude, Codex, Ollama e LM Studio simulados, incluindo a troca para o modelo rápido do modo conversa. Atalhos do Windows, incluindo os fixados na barra de tarefas. | Nada. |
| `test_shared_state.py` | Pausa e prioridade entre duas instâncias do servidor. | Nada. |
| `smoke_mcp.py --no-input` | Ferramentas pelo protocolo MCP. | Nada: usa uma tela inventada. |
| `smoke_mcp.py` | Ferramentas de mouse e teclado numa janela de teste. | Move o mouse e digita. |
| `test_input.py` | Sequências e volta ao campo certo com mouse e teclado de verdade, em janelas de teste. Também a IA agindo numa janela coberta enquanto o usuário digita em outra: confere que o mouse e a janela da frente não mudam. | Move o mouse e digita. |
| `smoke_mcp.py --camera` | Webcam e gestos de verdade. | Liga a webcam. |

As onze primeiras rodam por padrão. As outras entram com as opções:

```powershell
.venv\Scripts\python.exe tests\run_all.py --input
```

```powershell
.venv\Scripts\python.exe tests\run_all.py --camera
```

Não toque no mouse enquanto as suítes com `--input` rodam.

Não rode uma suíte direto (`python tests\test_x.py`) no computador em uso. Ela pode agir nas janelas abertas. `hidden_desktop.protect()` transforma qualquer clique ou tecla na sua tela em erro do teste, mas o caminho certo é o `run_all.py`.

### Área de trabalho oculta

As suítes padrão rodam numa área de trabalho oculta do Windows, criada só para o teste. As janelas do mascote abrem lá, e nada pisca na sua tela. Você pode continuar usando o computador.

- O `tests\hidden_desktop.py` cria a área de trabalho e roda cada suíte dentro dela. Um Job Object do Windows encerra a suíte se o tempo esgotar.
- Lá não dá para capturar a tela. Por isso o `PIU_FAKE_SCREEN=1` faz a captura devolver uma imagem inventada.
- As suítes de `--input` e `--camera` rodam na sua tela. O Windows só aceita mouse e teclado simulados na área de trabalho em uso.
- Para ver as janelas das suítes padrão, rode com `--visible`.

```powershell
.venv\Scripts\python.exe tests\run_all.py --visible
```

Nenhuma suíte chama o Claude de verdade. O chat é simulado.

A troca para o modelo rápido do modo conversa usa dois pedidos de controle do Claude Code que o Agent SDK em Python ainda não expõe como método: `apply_flag_settings` e `get_settings`. O `test_providers.py` cobre a troca, a volta e as recusas com um cliente simulado. Ao atualizar o `claude-agent-sdk`, confira a troca com uma conversa real.

## CI

O GitHub Actions roda a cada envio à `main` e a cada pull request, em duas máquinas Windows:

1. Instala as dependências nas versões do `uv.lock`.
2. Verifica o código com o `ruff`.
3. Na primeira, roda `tests\run_all.py` (as suítes que não mexem no mouse nem na câmera).
4. Na segunda, roda `tests\run_all.py --only-input` (as suítes que movem o mouse e digitam).

O arquivo é `.github/workflows/ci.yml`.

Antes de enviar, rode localmente:

```powershell
uvx ruff check src tests
```

## Publicar uma versão

As instalações só se atualizam quando existe uma **release** no GitHub. Um commit na `main` sem release não chega a ninguém.

1. Suba a versão em `pyproject.toml`, em `src/piu/__init__.py`, em `plugin/.claude-plugin/plugin.json` e no `uv.lock`. Os quatro precisam ter o mesmo número.
2. Faça o merge na `main`.
3. Crie a release com a etiqueta `vX.Y.Z` no commit da `main`:

```powershell
gh release create vX.Y.Z --target main --title "Piu X.Y.Z" --generate-notes
```

Como o atualizador descobre a versão nova:

- Numa pasta clonada, ele lê as etiquetas com `git ls-remote`, usando o login que o git já tem no GitHub. Assim, o repositório pode ser privado.
- Sem o git, ou se o git falhar, ele consulta a API do GitHub sem login. Essa consulta só enxerga repositório público.
- Quando o repositório é privado e a API não o vê, a conferência avisa o motivo. Ela não diz "Você já tem a versão mais recente".

Regras que o atualizador segue:

- Só instala release publicada. Rascunho e pré-lançamento são ignorados. Pelo git, a release é a etiqueta `vX.Y.Z`: rascunho não cria etiqueta, e pré-lançamento precisa de sufixo (`v1.4.0-rc1`).
- A etiqueta precisa ser uma versão simples (`v1.4.0`). O número do código precisa ser igual ou maior que o da etiqueta.
- Numa pasta clonada, só avança (`git merge --ff-only`). A etiqueta precisa descender do commit instalado: não reescreva o histórico da `main`.
- Numa pasta sem `.git`, baixa o zip da release e troca os arquivos.

Uma cópia de desenvolvimento (com mudanças locais ou commits próprios) nunca é atualizada sozinha.

Quando o repositório muda de nome, o GitHub redireciona o endereço antigo. O atualizador pergunta ao GitHub o nome atual do repositório do `origin`: se for o `REPO`, aceita a pasta e troca o `origin` pelo endereço novo. O código não guarda nomes antigos.

Se o repositório é privado, a API não responde sem login. Então o git compara os dois endereços: se o antigo e o do `REPO` servem as mesmas referências, incluindo as dos pull requests, que só o repositório original tem, a pasta é aceita.

Pelo mesmo motivo, os atalhos e o registro do servidor são achados pela pasta da instalação, não pelo nome:

- `shortcuts.repair` troca um atalho desta pasta com outro nome pelo atalho com o nome atual, se ele for o único candidato.
- `registration.migrate` corrige as entradas do app do Claude, do Claude Code e do LM Studio cujo comando é o Python desta pasta. A entrada passa a se chamar `piu` e a abrir `-m piu`. Roda a cada abertura do mascote.

## Imagens da documentação

As imagens de `docs/img` saem do mascote de verdade, com conversa, mão e câmera simuladas:

```powershell
.venv\Scripts\python.exe scripts\docs_images.py
```

O script roda na área de trabalho oculta e não mostra nada na tela. Rode de novo quando o visual do mascote ou do painel mudar.

## Dependências

As versões ficam travadas no `uv.lock`. Para atualizar:

```powershell
uv lock --upgrade
```

Rode todos os testes depois, incluindo os com `--input`.

## Contribuir

1. Abra uma issue descrevendo a mudança.
2. Crie um branch e faça a mudança com testes.
3. Rode `tests\run_all.py` e o `ruff`.
4. Abra um pull request. O CI precisa passar.

Mudanças em ferramentas que agem no computador precisam manter as proteções descritas em **[[Segurança e privacidade]]**.
