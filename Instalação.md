# Instalação

## Requisitos

| Item | Para quê |
| :--- | :--- |
| Windows 10 ou 11 | O projeto usa recursos do Windows para mouse, teclado, janelas e voz. |
| [uv](https://docs.astral.sh/uv/getting-started/installation/) | Instala o Python 3.12 e as dependências. Você não precisa ter Python instalado. |
| [Git](https://git-scm.com/download/win) | Baixar o projeto. |
| [Claude Code](https://claude.com/claude-code) com login feito | O chat do mascote usa esse login. O uso conta no seu plano. |
| Webcam | Gestos. Opcional. |
| Microfone | Voz. Opcional. |
| Cerca de 2 GB de disco | Dependências e modelo de voz. |

Para instalar o uv:

```powershell
winget install --id=astral-sh.uv -e
```

## Passo 1: baixe o projeto

```powershell
git clone https://github.com/Luis01Felipe/piu.git
```

```powershell
cd piu
```

Escolha uma pasta definitiva. O registro no Claude aponta para ela.

Já usa o Claude Code? Peça a ele: "instale o Piu de https://github.com/Luis01Felipe/piu". Ele segue os passos desta página.

## Passo 2: rode o instalador

```powershell
.\instalar.cmd
```

O instalador faz cinco coisas:

1. Cria o ambiente em `.venv` com Python 3.12.
2. Instala as dependências nas versões do `uv.lock`.
3. Baixa o modelo de voz (Whisper `small`, cerca de 480 MB) para `models\whisper-small`.
4. Roda uma verificação rápida.
5. Registra o Piu como plugin do Claude Code, com as ferramentas e as skills.

Fora da pasta do projeto, ele cria dois atalhos (menu Iniciar e área de trabalho) e registra o plugin na sua conta do Claude Code. No final, mostra a entrada pronta para o passo 4.

Opções:

| Opção | Efeito |
| :--- | :--- |
| `-SemVoz` | Não baixa o modelo de voz agora. Ele é baixado no primeiro uso do microfone. |
| `-SemTestes` | Pula a verificação rápida. |
| `-SemAtalhos` | Não cria os atalhos. |
| `-SemPlugin` | Não registra o plugin no Claude Code. |

Exemplo:

```powershell
.\instalar.cmd -SemVoz
```

## Passo 3: abra o mascote

Abra o atalho **Piu**, no menu Iniciar ou na área de trabalho. O mascote aparece no canto inferior direito da tela. O arquivo `mascote.cmd`, na pasta do projeto, faz o mesmo.

Para o mascote abrir junto com o Windows, ligue **Ajustes > Abrir com o Windows**. Ele abre minimizado.

Para remover os atalhos, rode na pasta do projeto: `.venv\Scripts\python.exe -m piu.shortcuts remove`.

Ele já funciona sozinho, sem o app do Claude aberto. Veja **[[Mascote]]**.

## Passo 4: use no Claude (opcional)

### No Claude Code e na aba Code do app do Claude

O instalador já registrou o plugin. Feche e abra o Claude: as 44 ferramentas e as sete skills aparecem juntas.

Para conferir:

```powershell
.venv\Scripts\python.exe -m piu.plugin status
```

Para registrar depois, se você usou `-SemPlugin`:

```powershell
.venv\Scripts\python.exe -m piu.plugin install
```

Se você já tinha registrado o servidor à mão, o instalador ajusta essa entrada. No terminal, as ferramentas aparecem uma vez só.

Na aba Code do app, elas aparecem duas vezes se você também registrou o servidor para a aba Chat: uma pelo plugin e outra pelo app. As duas funcionam do mesmo jeito. Para ver uma vez só, remova a entrada `piu` do `claude_desktop_config.json`. A aba Chat fica sem as ferramentas.

### Na aba Chat do app do Claude

A aba Chat não lê os plugins do Claude Code. Registre o servidor:

1. Abra **Configurações > Desenvolvedor > Editar configuração**. O app abre o arquivo `claude_desktop_config.json`.
2. Adicione a entrada abaixo dentro de `mcpServers`. Troque o caminho pela pasta onde você clonou o projeto. O instalador mostra a entrada com o caminho certo.
3. Feche o app por completo (ícone da bandeja > Sair) e abra de novo.

```json
{
  "mcpServers": {
    "piu": {
      "command": "C:\\caminho\\para\\piu\\.venv\\Scripts\\python.exe",
      "args": ["-m", "piu"]
    }
  }
}
```

Se o arquivo já tiver outras chaves, mantenha todas. Altere só `mcpServers`.

Na aba Chat, a IA lê as skills pela ferramenta `guide`.

## Atualizar

O mascote se atualiza sozinho. Ao abrir, ele confere a release mais recente no GitHub. Se saiu uma versão nova:

1. O mascote avisa "Atualizando para a versão X" e fecha.
2. Os arquivos da pasta são trocados pelos da release.
3. As dependências são atualizadas com o `uv`.
4. O mascote abre de novo e conta que atualizou.

Leva de alguns segundos a alguns minutos. O servidor MCP e os atalhos usam a mesma pasta e passam a usar a versão nova. Reinicie o app do Claude para ele carregar o servidor atualizado.

O seu `config.json`, os registros, as conversas e o modelo de voz não são alterados.

**Vindo da versão 1.13 ou anterior**

Na 1.14 o Piu passou a ser também um plugin do Claude Code. Se o servidor desta pasta já estava registrado no Claude, o mascote registra o plugin sozinho, uma vez, ao abrir. Depois, feche e abra o Claude para as skills aparecerem. Se você remover o plugin, ele não volta sozinho.

**Vindo da versão 1.11 ou anterior**

Na 1.12 o pacote e o servidor MCP passaram a se chamar `piu`. Ao abrir, o mascote corrige sozinho os atalhos e a entrada do servidor no app do Claude, no Claude Code e no LM Studio. Depois, feche e abra esses programas.

Se o mascote não abrir sozinho depois de atualizar, abra uma vez pelo `mascote.cmd`, na pasta do projeto. Ou rode `.\instalar.cmd`.

**Repositório privado**

Desde a 1.12.1, uma pasta clonada com o git lê as versões pelo próprio git, com o seu login no GitHub. Assim ela se atualiza mesmo com o repositório privado.

A versão 1.12.0 e as anteriores só consultam o GitHub sem login. Com o repositório privado, elas não enxergam a versão nova. Atualize essas instalações uma vez, à mão, na pasta do projeto:

```powershell
git pull
```

```powershell
.\instalar.cmd
```

Uma pasta baixada como zip, sem o git, não consegue ver as versões de um repositório privado. Clone a pasta com o git para ela se atualizar.

**Atualizar sem o mascote**

Dê dois cliques em `atualizar.cmd`, na pasta do projeto. Ou rode:

```powershell
.\atualizar.cmd
```

Para só conferir, sem instalar:

```powershell
.\atualizar.cmd --check
```

**Desligar a atualização automática**

Desligue **Ajustes > Atualizar sozinho**, ou use `"auto_update": false` no `config.json`. O mascote deixa de conferir sozinho. **Ajustes > Procurar atualização** continua valendo.

**Quando o mascote não atualiza sozinho**

- A pasta tem mudanças locais no código, ou commits próprios. É uma cópia de desenvolvimento, e o mascote nunca a sobrescreve.
- A pasta foi clonada de outro repositório. Uma pasta clonada com um nome antigo deste repositório continua se atualizando: o GitHub diz o nome atual.
- O repositório é privado e a pasta não usa o git, ou o git não tem o seu login no GitHub.
- O `uv` ou o `git` não está no PATH.

Nesses casos o mascote avisa o motivo no painel. Se a atualização das dependências falhar, os arquivos voltam para a versão anterior.

## Desinstalar

1. Feche o mascote (botão `✕`).
2. Remova o plugin do Claude Code: `.venv\Scripts\python.exe -m piu.plugin uninstall`, na pasta do projeto.
3. Remova a entrada `piu` do `claude_desktop_config.json`, se você a adicionou.
4. Apague a pasta do projeto. As conversas guardadas ficam nela, em `logs\chats`.

Algo deu errado? Veja **[[Solução de problemas]]**.
