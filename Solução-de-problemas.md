# Solução de problemas

Antes de tudo, veja os registros. Eles costumam dizer o motivo:

| Arquivo | Conteúdo |
| :--- | :--- |
| `logs\companion.log` | Erros do mascote. |
| `logs\actions.jsonl` | Cada ação que o Claude executou. |

## Instalação

<details>
<summary><b>"O uv não está instalado"</b></summary>

Instale o uv e rode `instalar.cmd` de novo:

```powershell
winget install --id=astral-sh.uv -e
```

Feche e abra o terminal depois de instalar.
</details>

<details>
<summary><b>A instalação das dependências falha</b></summary>

- Confira a conexão com a internet. São mais de 1 GB de pacotes.
- Não use o Python do sistema. O projeto precisa do Python 3.12, que o uv instala sozinho. O MediaPipe não roda em versões mais novas.
- Rode `uv sync --locked` na pasta do projeto para ver a mensagem completa.
</details>

<details>
<summary><b>O modelo de voz não baixou</b></summary>

Não é um problema. O mascote baixa o modelo no primeiro uso do microfone. Para tentar de novo agora, rode `instalar.cmd`.
</details>

## Mascote

<details>
<summary><b>Abro o atalho (ou <code>mascote.cmd</code>) e nada aparece</b></summary>

- Rode `instalar.cmd` antes. O `mascote.cmd` avisa quando o ambiente não existe.
- Veja se o mascote já não está aberto e minimizado. Use `Ctrl+Alt+F8`.
- Abra `logs\companion.log` e veja a última mensagem.
</details>

<details>
<summary><b>Fechei o mascote sem querer</b></summary>

Abra de novo pelo atalho **Claude Copilot** ou por `mascote.cmd`. O `✕` fecha o mascote; o `—` só minimiza. As conversas continuam guardadas.
</details>

<details>
<summary><b>"O chat falhou"</b></summary>

O chat usa o login do Claude Code.

1. Abra um terminal e rode `claude`.
2. Entre na sua conta.
3. Feche e abra o mascote.

Se o login estiver certo, veja o motivo em `logs\companion.log`.
</details>

<details>
<summary><b>Os atalhos não funcionam</b></summary>

- Outro programa pode estar usando o mesmo atalho. O mascote avisa no chat: "Atalhos em uso por outro programa".
- Troque o atalho no `config.json`. Veja **[[Configuração]]**.
- Evite `Ctrl+Alt+letra`. No teclado ABNT2 ele equivale a `AltGr+letra`.
</details>

<details>
<summary><b>O microfone não grava</b></summary>

- Abra **Configurações do Windows > Privacidade e segurança > Microfone** e libere o acesso para aplicativos da área de trabalho.
- Confira se o microfone certo é o dispositivo padrão do Windows.
- Na primeira vez, espere o modelo de voz terminar de baixar.
</details>

<details>
<summary><b>A voz transcreve errado</b></summary>

- Fale mais perto do microfone.
- Troque `stt_model` para `medium` no `config.json`. É mais lento e acerta mais.
- Se você fala outro idioma, ajuste `stt_language`.
</details>

<details>
<summary><b>A mensagem é enviada antes de eu terminar de falar</b></summary>

Aumente `stt_silence_seconds` (pausa em falas curtas) ou `stt_long_silence_seconds` (pausa em falas longas) no `config.json`. Ou desligue o envio automático com `stt_autosend: false`.
</details>

## Gestos

<details>
<summary><b>"Gestos com erro"</b></summary>

- Outro programa pode estar usando a webcam. Feche chamadas de vídeo e tente de novo.
- Se você tem mais de uma webcam, ajuste `camera_index` no `config.json`.
- Confira a permissão de câmera nas configurações de privacidade do Windows.
</details>

<details>
<summary><b>O cursor treme, o clique falha ou a rolagem é rápida demais</b></summary>

Peça ao Claude: "ajuste os gestos". Ele mede a sua mão e calibra. A tabela de ajustes manuais está em **[[Gestos]]**.
</details>

<details>
<summary><b>A mão não é reconhecida</b></summary>

- Ilumine a mão de frente.
- Deixe a mão inteira dentro do quadro da câmera.
- Abra o painel do mascote e veja a imagem da câmera.
</details>

## App do Claude e Claude Code

<details>
<summary><b>As ferramentas não aparecem no app do Claude</b></summary>

- Feche o app por completo: ícone da bandeja > Sair. Fechar a janela não basta.
- Confira o caminho do `python.exe` na entrada `claude-gesture`. No JSON, cada barra invertida é dupla: `\\`.
- Confira se o arquivo continua um JSON válido.
</details>

<details>
<summary><b>Mudei o código ou o <code>config.json</code> e nada mudou</b></summary>

O servidor só lê o código e a configuração ao iniciar. Feche o app do Claude por completo e abra de novo. Feche e abra o mascote também.
</details>

<details>
<summary><b>A webcam ou os atalhos param de funcionar com dois programas abertos</b></summary>

Registre o servidor em um lugar só: no app do Claude ou no Claude Code. Duas instâncias disputam a webcam e os atalhos globais.
</details>

<details>
<summary><b>O Claude diz que o controle está pausado</b></summary>

Você apertou `Ctrl+Alt+F12`. Aperte de novo para liberar. Se o atalho não responder, apague o arquivo `logs\PAUSED`.
</details>

<details>
<summary><b>O Claude não consegue clicar numa janela</b></summary>

O Windows não aceita entrada simulada em janelas de administrador, no prompt do UAC nem na tela de bloqueio. Faça esse passo você.
</details>

## Ainda com problema?

Rode os testes. Eles mostram qual parte falha:

```powershell
.venv\Scripts\python.exe tests\run_all.py
```

Depois, [abra uma issue](https://github.com/Luis01Felipe/claude-copilot/issues) com a saída dos testes e as últimas linhas de `logs\companion.log`. Antes de colar, apague dados pessoais e caminhos que não devam ser públicos.
