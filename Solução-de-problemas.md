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
- Veja se o mascote já não está aberto em outro monitor ou minimizado. Desde a versão 1.12.2, abrir o atalho com o mascote aberto traz ele para o monitor onde está o mouse. Nas versões anteriores, use `Ctrl+Alt+F8` ou procure o mascote nos outros monitores.
- Com monitores de escalas diferentes (por exemplo, o do notebook em 125% e os outros em 100%), o Windows podia deixar o mascote no canto de outro monitor. Desde a versão 1.12.2, o mascote confere isso a cada 3 segundos e volta sozinho para o monitor certo.
- Desde a versão 1.11, abrir o atalho fecha um mascote de versão antiga que ficou aberto e abre o novo. Nas versões anteriores, feche o mascote antigo pelo `✕` ou pelo Gerenciador de Tarefas (`pythonw.exe`) e abra de novo.
- Abra `logs\companion.log` e veja a última mensagem.
</details>

<details>
<summary><b>A IA respondeu sem ler o arquivo anexado</b></summary>

- Veja se o anexo aparece acima do campo antes de enviar. Um caminho que não existe mais não vira anexo.
- Planilhas e documentos do Office não abrem pela leitura direta. A IA usa uma skill de documentos ou o terminal. Deixe **Ajustes > Usar skills** ligado.
- No modo **perguntar antes**, a leitura por terminal pede a sua aprovação. Permita o comando.
- Em modelo local pequeno, peça de forma direta: "leia o arquivo anexado e resuma".
</details>

<details>
<summary><b>A IA fez uma pergunta e o cartão sumiu</b></summary>

- A pergunta fecha quando você para a IA, quando escolhe **Não responder** ou depois de 10 minutos sem resposta.
- Com o menu de gestos fechado, mostre a mão aberta. Enquanto a pergunta espera, o menu abre nas opções dela.
- Se a IA seguiu sem a sua resposta, escreva a escolha em uma mensagem nova.
</details>

<details>
<summary><b>A IA voltou a falar sozinha</b></summary>

Um comando em segundo plano terminou e a IA veio contar o resultado. A lista de ações mostra **Em segundo plano, terminou**. Para a IA não deixar comandos rodando, peça "espere o comando terminar".
</details>

<details>
<summary><b>Um terminal pisca na tela antes de o mascote abrir</b></summary>

Isso acontece com um atalho antigo, em geral um que você fixou na barra de tarefas numa versão anterior.

- Abra o mascote uma vez. Ele conserta sozinho os atalhos antigos, incluindo o fixado. Da próxima vez o terminal não aparece.
- Para consertar na hora, rode na pasta do projeto: `.venv\Scripts\python.exe -m piu.shortcuts repair`
- O `mascote.cmd` é um arquivo de comandos e sempre mostra um terminal por um instante. Use o atalho **Piu**.
</details>

<details>
<summary><b>A IA pergunta se pode a cada passo</b></summary>

Ligue o modo automático: botão do modelo > **Permissões** > **Automático**. O que é arriscado continua sendo barrado ou confirmado. Veja **[[Mascote]]**.
</details>

<details>
<summary><b>Colei um print e a IA disse que não recebeu nada</b></summary>

Em versões antigas, o campo de texto descartava a imagem colada. Atualize e cole de novo com `Ctrl+V`: a imagem aparece como anexo acima do campo antes de você enviar.
</details>

<details>
<summary><b>A IA não entendeu o que eu falei</b></summary>

- A transcrição pode trocar uma palavra por outra de som parecido. A IA é avisada de que a mensagem foi ditada e segue pela leitura mais provável.
- Confira o texto antes de enviar: desligue o envio automático com `stt_autosend: false`.
</details>

<details>
<summary><b>"A sua conta não tem este modelo"</b></summary>

O modelo escolhido aparece na lista do Claude Code, mas o seu plano não dá acesso a ele. O Fable é o caso mais comum.

O mascote já voltou para o modelo padrão e tirou esse modelo da lista por 7 dias. Envie a mensagem de novo, ou escolha outro modelo no botão do modelo.
</details>

<details>
<summary><b>A IA olha a tela errada</b></summary>

A IA olha a tela em que o mascote está. Arraste o mascote, ou passe a mão aberta, para a tela que você quer. Ou diga o número do monitor.
</details>

<details>
<summary><b>Fechei o mascote sem querer</b></summary>

Abra de novo pelo atalho **Piu** ou por `mascote.cmd`. O `✕` fecha o mascote; o `—` só minimiza. As conversas continuam guardadas.
</details>

<details>
<summary><b>A IA parou no meio de uma tarefa longa</b></summary>

A IA dá até 250 passos por mensagem e depois para para você conferir o andamento. Não é uma falha, e nada se perde.

- Clique em **Continuar de onde parei**, no aviso. Dizer "continue" faz o mesmo.
- Pelo menu de gestos, mostre um dedo: a primeira opção vira **Continuar a tarefa**.
- Para tarefas mais longas, aumente `chat_max_steps` no `config.json`. `0` tira o limite.

Nas versões até a 1.2.0, o limite era de 60 passos e aparecia como "O chat falhou: Reached maximum number of turns (60)".
</details>

<details>
<summary><b>"O login do Claude Code venceu ou foi recusado"</b></summary>

O chat do Claude usa o login do Claude Code. Esse login tem prazo e, quando vence, não se renova sozinho.

1. Clique em **Entrar de novo**, no aviso. Um terminal abre no login.
2. Confirme a sua conta no navegador.
3. Envie a mensagem outra vez. O texto dela voltou para o campo.

Se o terminal não abrir, rode `claude auth login` num terminal.

Nas versões até a 1.4.0, o aviso aparecia em inglês: "Failed to authenticate: this login reached its time limit and cannot be renewed".

Se o aviso voltar logo depois de entrar, veja se existe a variável de ambiente `ANTHROPIC_API_KEY`. Ela tem prioridade sobre o login e, se estiver errada, o Claude Code recusa a entrada.
</details>

<details>
<summary><b>A IA não usa uma skill que existe</b></summary>

Nas versões até a 1.5.0, a IA do Claude só usava uma skill pelo comando `/nome`. Ela não recebia a lista de skills e respondia que a skill não existia. Atualize o mascote.

Se a versão já é mais nova:

1. Veja se **Ajustes > Usar skills** está ligado.
2. Digite `/` e procure a skill na lista. Se ela não aparece, feche e abra o mascote.
3. Confira a pasta da skill: ela precisa de um `SKILL.md` com `name` e `description`. A IA decide pela `description`, então escreva nela as frases que disparam a skill.
4. Para forçar, digite `/` seguido do nome da skill.
</details>

<details>
<summary><b>A IA não acha uma conversa antiga</b></summary>

- A IA lê as conversas do mascote e as sessões do Claude Code deste computador. As conversas da aba Chat do app do Claude ficam na nuvem e não aparecem.
- A busca olha as 40 conversas mais recentes. Para uma conversa mais antiga, diga o nome do projeto ou parte do título.
- Veja se `chat_history` está `true` no `config.json`.
</details>

<details>
<summary><b>Um aviso de problema apareceu no painel</b></summary>

Leia o título e a frase do aviso: eles dizem o que houve e o que fazer. Use o botão do aviso, como **Tentar de novo** ou **Compactar**. Veja a tabela em **[[Mascote]]**, em "Avisos de problema".

Se o aviso não resolver, clique em **Ver detalhes** e copie o erro original. Ele também fica em `logs\companion.log`.
</details>

<details>
<summary><b>"O chat falhou" (versões até a 1.7.0)</b></summary>

Nas versões até a 1.7.0, os erros apareciam como "O chat falhou: …", às vezes com um texto técnico em JSON. Atualize o mascote: a versão 1.8.0 mostra um aviso legível.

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
<summary><b>No modo conversa, falo por cima e o mascote não para</b></summary>

- Sem fone de ouvido, o microfone ouve a voz do mascote pela caixa de som. A sua voz precisa chegar ao microfone mais alta que ela.
- Use fone de ouvido, baixe o volume da caixa ou fale mais perto do microfone.
- O começo de cada resposta, cerca de meio segundo, serve para medir o som da caixa. Nesse trecho a interrupção não vale.
- Faça o gesto do microfone. Ele para a voz e abre o microfone na hora.
- Confira se `talk_barge_in` está `true` no `config.json`.
</details>

<details>
<summary><b>No modo conversa, a voz do mascote para sozinha no meio da resposta</b></summary>

- O microfone ouviu um som mais alto que a voz do mascote: outra pessoa, a TV ou um barulho.
- Se não era fala, a voz continua de onde parou em cerca de um segundo. A resposta não se perde.
- Depois de dois barulhos na mesma resposta, o mascote deixa de interromper até ela acabar.
- Em ambiente barulhento, desligue a interrupção: `talk_barge_in: false` no `config.json`. O gesto do microfone continua interrompendo.
</details>

<details>
<summary><b>No modo conversa, o microfone fecha antes de eu falar ou corta a minha fala</b></summary>

- O microfone espera 8 s pelo começo da fala. Aumente `talk_wait_seconds` no `config.json`.
- A fala termina com 0,7 s de silêncio. Se você faz pausas mais longas, aumente `talk_silence_seconds`.
- Depois que o microfone fecha, faça o gesto do microfone para falar de novo.
</details>

<details>
<summary><b>No modo conversa, a resposta demora</b></summary>

- Veja onde está a demora: rode `.venv\Scripts\python.exe -m piu.talk`. O resumo separa o silêncio, a transcrição, a IA e a voz.
- Transcrição lenta: troque `stt_model` para `base` no `config.json`. É mais rápido e erra mais. Com placa de vídeo, use `stt_device: "cuda"`.
- IA lenta: o modelo rápido só atende à conversa curta, no Claude. Pedido que usa o computador vai para o modelo escolhido.
- A primeira fala depois de trocar de modelo demora mais. As seguintes ficam mais rápidas.
</details>

<details>
<summary><b>A mensagem é enviada antes de eu terminar de falar</b></summary>

Aumente `stt_silence_seconds` (pausa em falas curtas) ou `stt_long_silence_seconds` (pausa em falas longas) no `config.json`. Ou desligue o envio automático com `stt_autosend: false`.
</details>

<details>
<summary><b>Aparece uma barrinha escura com um microfone e "…" no canto da tela</b></summary>

Essa barrinha é do Windows, não do mascote: é o iniciador da digitação por voz. Ele pode surgir quando você clica num campo de texto. Nas versões depois da 1.8.0, o mascote não chama mais esse recurso.

Se a barrinha continuar aparecendo, inclusive em outros programas, desligue-a no próprio Windows:

1. Clique no **…** da barrinha.
2. Desligue **Iniciador de digitação por voz**.

Outro caminho: pressione **Win+H**, clique na engrenagem e desligue o iniciador.
</details>

<details>
<summary><b>Um servidor MCP aparece vermelho na aba MCPs</b></summary>

O servidor não abriu. O motivo aparece na linha dele. Confira se o programa do servidor está instalado (`npx`, `uvx`, `docker`…) e se as chaves em `env` estão certas. O chat continua funcionando sem as ferramentas desse servidor.
</details>

## Gestos

<details>
<summary><b>"Gestos com erro"</b></summary>

- Outro programa pode estar usando a webcam. Feche chamadas de vídeo e tente de novo.
- Se você tem mais de uma webcam, escolha a certa em **Ajustes > Câmera**. Veja **[[Gestos]]**.
- Confira a permissão de câmera nas configurações de privacidade do Windows.
</details>

<details>
<summary><b>O menu de gestos não abre, ou abre sem eu querer</b></summary>

- Para abrir, mostre uma mão só, aberta, e segure parada por pouco mais de um segundo. Mão em movimento não conta.
- Com duas mãos à vista, o menu não abre.
- Enquanto há uma pergunta ou um pedido de aprovação, a mão aberta responde "parar" e o menu não abre.
- Abre sem querer quando você apoia o rosto na mão ou acena? Desligue em **Ajustes > Menu pela mão aberta**.
- Aberto por engano, o menu fecha sozinho em 3 segundos sem resposta. Polegar para baixo fecha na hora.
</details>

<details>
<summary><b>No menu de gestos, a opção errada é escolhida</b></summary>

- Mostre os dedos bem separados, de frente para a câmera. A opção que a câmera está lendo enche enquanto você segura.
- Encheu a opção errada? Baixe a mão antes de completar e mostre de novo.
- Quatro dedos e mão aberta valem o mesmo: a câmera confunde o polegar.
- Para repetir o mesmo número, baixe a mão entre uma escolha e outra.
</details>

<details>
<summary><b>A moldura não abre a marcação da tela</b></summary>

- Faça um L com cada mão: polegar e indicador abertos, os outros dedos recolhidos.
- Deixe um espaço entre as duas mãos e segure meio segundo.
- Veja a câmera no painel: a moldura aparece em amarelo quando é reconhecida.
- Enquanto o Claude espera uma resposta por gesto, a moldura não vale.
</details>

<details>
<summary><b>Na marcação, o retângulo não fixa ou fixa no lugar errado</b></summary>

- Segure a moldura parada por um segundo. Enquanto as mãos se mexem, a barra embaixo do retângulo volta ao começo.
- Para aumentar a região, afaste as mãos. Para a tela inteira, afaste bem.
- Fixou no lugar errado? Faça polegar para baixo para desfazer e monte a moldura de novo.
- Ajuste fino: use o mouse. Arrastar continua valendo na mesma marcação.
</details>

<details>
<summary><b>Na marcação, o joinha ou o gesto do microfone não responde</b></summary>

- Desfaça a moldura antes. Com as duas mãos em L à vista, as outras poses não valem.
- Mostre uma mão só e segure o gesto por cerca de um segundo.
- Durante o ditado, o joinha espera o texto chegar.
- O gesto do microfone precisa de pelo menos uma marcação.
</details>

<details>
<summary><b>Passar a mão não muda o mascote de tela</b></summary>

- Use uma mão só, aberta, e atravesse um bom pedaço do quadro da câmera.
- Faça o movimento em cerca de meio segundo. Rápido demais, a imagem borra e a câmera perde a mão.
- Espere pouco mais de 1 segundo entre uma passada e outra.
</details>

<details>
<summary><b>A mão não move mais o mouse</b></summary>

É o esperado. Os gestos passaram a comandar só o mascote. Veja **[[Gestos]]**.
</details>

<details>
<summary><b>A mão não é reconhecida</b></summary>

- Ilumine a mão de frente.
- Deixe a mão inteira dentro do quadro da câmera.
- Abra o painel do mascote e veja a imagem da câmera.
</details>

## App do Claude e Claude Code

<details>
<summary><b>As ferramentas ou as skills não aparecem no Claude Code</b></summary>

1. Feche e abra o Claude. O plugin carrega no começo da sessão.
2. Na pasta do projeto, confira o registro:

```powershell
.venv\Scripts\python.exe -m piu.plugin status
```

3. Se ele não estiver ligado, ou apontar para outra pasta, registre de novo:

```powershell
.venv\Scripts\python.exe -m piu.plugin install
```

Moveu a pasta do projeto? Rode `instalar.cmd` de novo na pasta nova.
</details>

<details>
<summary><b>A IA diz que não digitou porque a janela mudou</b></summary>

É uma proteção. Você foi para outra janela, e a IA não conseguiu voltar ao campo certo. Peça para ela continuar. Ela olha a tela e tenta de novo.
</details>

<details>
<summary><b>A IA não acha um botão pelo nome</b></summary>

Alguns programas não informam botões e campos ao Windows. Neles, a IA usa a captura de tela. Se ela insistir no nome, diga: "use a captura de tela".
</details>

<details>
<summary><b>As ferramentas não aparecem na aba Chat do app do Claude</b></summary>

- Feche o app por completo: ícone da bandeja > Sair. Fechar a janela não basta.
- Confira o caminho do `python.exe` na entrada `piu`. No JSON, cada barra invertida é dupla: `\\`.
- Confira se o arquivo continua um JSON válido.
</details>

<details>
<summary><b>Outro servidor MCP sumiu ou passou a se chamar "piu"</b></summary>

Da versão 1.12.0 à 1.14.0, o mascote podia trocar a entrada de outro servidor pela do Piu. Acontecia só com servidores registrados no formato `python -m nome_do_servidor`, sem o caminho completo do Python.

1. Atualize o Piu para a 1.14.1 ou mais nova.
2. Registre o outro servidor de novo, no programa em que você o usava.
</details>

<details>
<summary><b>O mascote não se atualiza sozinho</b></summary>

- Confira **Ajustes > Atualizar sozinho**. Depois use **Ajustes > Procurar atualização**: o painel diz o motivo.
- "Esta pasta tem mudanças locais no código": o mascote não sobrescreve uma cópia alterada. Desfaça as mudanças, ou atualize com `git pull` e `instalar.cmd`.
- "O uv não está no PATH" ou "o git não está no PATH": instale o que falta e abra o mascote de novo.
- Sem internet, a conferência fica em silêncio e é refeita na próxima abertura.
- "O repositório é privado": a pasta precisa ter sido clonada com o git, e o git precisa ter o seu login no GitHub. Confira com `git fetch` na pasta do projeto. Na versão 1.12.0 ou anterior, atualize uma vez com `git pull` e `.\instalar.cmd`.
- O que foi feito fica em `logs\update.log`.
</details>

<details>
<summary><b>"Tentei atualizar e não consegui"</b></summary>

Os arquivos voltaram para a versão anterior, e o mascote continua funcionando.

1. Feche o app do Claude e outros programas que usam as ferramentas. Eles prendem arquivos do ambiente.
2. Clique em **Tentar de novo**, no aviso. Ou feche o mascote e rode `atualizar.cmd`.
3. Se falhar de novo, veja o motivo em `logs\update.log`.

O mascote não tenta sozinho de novo a mesma versão que falhou.
</details>

<details>
<summary><b>Atualizei e o app do Claude ainda usa a versão antiga</b></summary>

O app do Claude carrega o servidor MCP quando abre. Feche o app por completo e abra de novo. A ferramenta `control_status` mostra a versão em uso.
</details>

<details>
<summary><b>Mudei o código ou o <code>config.json</code> e nada mudou</b></summary>

O servidor só lê o código e a configuração ao iniciar. Feche o app do Claude por completo e abra de novo. Feche e abra o mascote também.
</details>

<details>
<summary><b>A webcam ou os atalhos param de funcionar com dois programas abertos</b></summary>

Deixe o mascote aberto. Com ele, a câmera tem um dono só, e os outros programas usam os gestos por ele. Os atalhos globais ficam com a primeira instância que abriu.
</details>

<details>
<summary><b>O Claude diz que o controle está pausado</b></summary>

Você apertou `Ctrl+Alt+F12`. Aperte de novo para liberar. Se o atalho não responder, apague o arquivo `logs\PAUSED`.
</details>

<details>
<summary><b>A IA ainda usa o meu mouse</b></summary>

1. Confira se **Ajustes > Trabalhar sem o meu mouse** está ligado.
2. Veja o relatório da ação. Ele diz por que o passo precisou do mouse de verdade. Alguns programas só aceitam o clique assim.
3. Para a IA nunca usar o seu mouse numa tarefa, peça: "faça só em segundo plano". Ela recusa o que não der e conta para você.
</details>

<details>
<summary><b>Uma tarefa agendada não rodou</b></summary>

- A tarefa só roda com o Piu aberto e o computador acordado. Na tela **Tarefas**, ligue **Manter o computador acordado** e **Abrir o Piu com o Windows**.
- Veja se ela está ligada e qual é a próxima hora.
- Se ela espera uma mensagem, use o nome que aparece no título da janela ou da aba. Libere os avisos em **Configurações do Windows > Privacidade e segurança > Notificações**.
- Mais casos em **[[Tarefas]]**.
</details>

<details>
<summary><b>O Piu não entra sozinho num site</b></summary>

- Ligue **Ajustes > Contas do Piu > Entrar sozinho**.
- Abra o navegador do Piu no mesmo menu, entre no site uma vez e aceite salvar a senha. Depois feche o navegador.
- Em bancos e pagamentos, quem entra é sempre você.
- Mais casos em **[[Contas do Piu|Contas-do-Piu]]**.
</details>

<details>
<summary><b>Não vejo as telas em que a IA está trabalhando</b></summary>

- Abra **Ajustes > Telas invisíveis**. O menu mostra quantas estão abertas.
- Se não há nenhuma, a IA está trabalhando nas suas janelas ou por comandos. Peça: "faça numa tela invisível".
- Atualizou o Piu há pouco? Feche e abra também o app do Claude, para ele usar a versão nova.
</details>

<details>
<summary><b>A IA diz que o computador está quase sem memória</b></summary>

Cada tela invisível com navegador usa cerca de 0,5 GB. Com menos de 0,8 GB livres, o Piu não abre mais uma, para não travar o computador. Feche programas que você não está usando e peça de novo.
</details>

<details>
<summary><b>A imagem da tela invisível não muda</b></summary>

- Se está escrito **Esperando o próximo passo**, a IA está pensando ou já terminou aquela parte. A página fica parada até ela agir.
- Se está escrito **A tela já fechou**, a tarefa acabou. A imagem é a última que a tela mostrou.
- Se as telas foram abertas pelo app do Claude com uma versão antiga do Piu, a imagem só muda no fim de cada sequência. Feche o app do Claude pela bandeja e abra de novo.

</details>

<details>
<summary><b>Um programa não abre na tela invisível</b></summary>

Alguns programas só abrem na sua tela: os da Microsoft Store, as pastas, as configurações do Windows e os que aceitam uma cópia só e já estão abertos. Peça para a IA trabalhar na janela que já está aberta.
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

Depois, [abra uma issue](https://github.com/Luis01Felipe/piu/issues) com a saída dos testes e as últimas linhas de `logs\companion.log`. Antes de colar, apague dados pessoais e caminhos que não devam ser públicos.
