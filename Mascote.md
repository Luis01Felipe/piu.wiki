# Mascote

O mascote é uma janela no canto da tela com um chat próprio com a IA. Ele também é o painel dos gestos, e é quem os gestos comandam.

<p align="center">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/piu/main/docs/img/inicio.png" alt="Tela inicial" width="270">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/piu/main/docs/img/conversas.png" alt="Lista de conversas" width="270">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/piu/main/docs/img/minimizado.png" alt="Mascote minimizado com balão" width="230">
</p>

## Abrir e fechar

| Ação | Como |
| :--- | :--- |
| Abrir | Atalho **Piu**, no menu Iniciar ou na área de trabalho. Ou peça ao Claude do app para ligar os gestos. |
| Fixar na barra de tarefas | Clique com o botão direito no atalho **Piu** e escolha fixar na barra de tarefas. |
| Abrir com o Windows | Ligue **Ajustes > Abrir com o Windows**. O mascote abre minimizado. |
| Minimizar | Botão `—`, tecla `Esc` ou um clique no mascote. Fica só o bichinho. |
| Abrir de novo | Um clique no mascote ou `Ctrl+Alt+F8`. Ou abra o atalho **Piu** outra vez: o mascote vem para o monitor onde está o mouse, passa para a frente e abre o painel. |
| Mover | Arraste o mascote ou o cabeçalho do painel. |
| Mudar de tela | Com os gestos ligados, passe a mão aberta para o lado. Veja **[[Gestos]]**. |
| Fechar | Botão `✕`. Desliga também os gestos. Se a IA dele estiver numa tela invisível, o mascote pergunta antes. |
| Menu rápido | Botão direito no mascote. |

## O painel

O topo tem cinco botões:

| Botão | Função |
| :--- | :--- |
| `☰` | Lista as conversas guardadas e abre as **[[Tarefas]]**. |
| Nova conversa | Começa uma conversa do zero. |
| Ajustes | Nome, gestos, câmera, voz, skills, telas invisíveis, contas do Piu, pausa, tamanho da interface, atualização e a lista de comandos. |
| `—` | Minimiza. |
| `✕` | Fecha o mascote. |

Embaixo fica o campo de texto. O `+` à esquerda anexa algo da tela e abre as skills. À direita ficam o botão do modelo, o microfone e o botão de enviar.

Pare o mouse sobre um botão para ver o que ele faz e o atalho dele.

## Conversar

- **Texto.** Escreva e pressione `Enter`. `Shift+Enter` quebra a linha.
- **Resposta ao vivo.** O texto aparece enquanto a IA escreve. O botão de enviar vira um botão de parar.
- **Respostas formatadas.** Títulos, listas, tabelas, tarefas (☑ feita, ☐ a fazer), citações e links aparecem formatados. Cada bloco de código mostra a linguagem e tem o botão **Copiar**. Código largo rola para o lado.
- **Copiar a resposta.** Quando a resposta termina, o botão **Copiar** embaixo dela copia o texto todo, com a formatação.
- **Ações agrupadas.** O que a IA faz aparece numa linha só, por exemplo "3 ações: Ver a tela". Clique nela para ver todas.
- **Conversa separada.** O chat do mascote não é o mesmo do app do Claude. Cada um tem a sua conversa.

## IA, modelo e inteligência

O botão do modelo, no campo de texto, lista os modelos que a sua conta ou a sua máquina têm. No fim da lista:

| Linha | O que troca |
| :--- | :--- |
| **Inteligência** | O nível de raciocínio do modelo. |
| **Permissões** | Perguntar antes ou modo automático. Veja **Modo automático**, abaixo. |
| **IA** | A IA do chat: Claude, Codex, Ollama ou LM Studio. Aparecem só as instaladas. |
| **Mais modelos** | Os modelos menos usados. |

Trocar de IA no meio de uma conversa abre uma conversa nova.

No Claude, a lista vem do próprio Claude Code e segue o seu plano. O padrão é o Opus 5.6, e o Sonnet 5.6 também aparece. Alguns modelos, como o Fable, podem aparecer sem que a sua conta tenha acesso. Se você escolher um deles, o mascote:

1. Avisa que a sua conta não tem esse modelo.
2. Volta para o modelo padrão.
3. Tira o modelo da lista por 7 dias, só nessa conta.

Envie a mensagem de novo. Se o seu plano mudar, o modelo volta à lista depois desses 7 dias.

## Skills

1. Digite `/` no campo de texto. Ou use **+ > Skills**.
2. Escolha com as setas ou continue digitando para filtrar.
3. Confirme com `Enter` e complete o pedido.

A lista mostra as skills e os comandos da IA em uso. Desligue em **Ajustes > Usar skills**.

No Claude, a lista traz os comandos do Claude Code que funcionam sem terminal:

| Comando | O que faz |
| :--- | :--- |
| `/compact` | Resume a conversa para liberar contexto. |
| `/context` | Mostra quanto do contexto está em uso. |
| `/usage` | Mostra o uso do plano nesta sessão. |
| `/recap` | Resume a conversa em uma linha. |
| `/goal` | Define uma meta. A IA trabalha até a condição ser cumprida. |
| `/mcp` | Mostra os servidores MCP ligados. |
| `/reload-skills` | Recarrega as skills criadas ou alteradas com o mascote aberto. |
| `/skill-doctor` | Mostra as skills carregadas que não são usadas. |

A lista também traz `/autocompact`, `/advisor`, `/output-style`, `/rename`, `/usage-credits`, `/list-agents`, `/insights` e `/debug`. As skills que vêm com o Claude Code, como `/deep-research` e `/code-review`, aparecem junto das suas.

Ficam de fora os comandos que pedem um terminal e os que o mascote já faz por botão: trocar o modelo, a inteligência e limpar a conversa.

A IA também usa uma skill sozinha, sem o `/`. Quando a sua mensagem bate com a descrição da skill, ela carrega a skill antes de responder. Isso vale para frases combinadas: se a descrição de uma skill diz que ela roda quando você fala "o papai chegou", basta dizer ou escrever a frase.

No painel, a ação aparece como **Usar a skill** seguida do nome. O que a skill mandar fazer segue o modo de permissões: no modo **perguntar antes**, cada comando ainda pede a sua aprovação.

O Piu já vem com onze skills: controlar o computador, entender a tela, abrir programas, achar arquivos, mensagens, navegar em sites, entrar nas contas, documentos e planilhas, tarefas agendadas, trabalhar em segundo plano e a própria instalação. A lista está em **[[Ferramentas MCP]]**.

Uma skill criada com o mascote aberto pode não aparecer. Use `/reload-skills`, ou feche e abra o mascote.

## Voz

1. Toque no microfone ou use `Ctrl+Alt+F10`.
2. Fale.
3. Pare de falar. O mascote transcreve e envia sozinho.

A pausa que encerra a gravação é de 1 s em comandos curtos. Em falas longas ela cresce até 2 s, para dar tempo de pensar. Uma gravação vai até 5 min.

Para enviar na hora, toque no microfone de novo.

A transcrição roda no seu computador, com o Whisper. O áudio não sai dele.

O mascote também lê as respostas em voz alta, com as vozes do Windows. Ligue e desligue em **Ajustes > Ler as respostas em voz alta**.

O mascote começa a ler quando a primeira frase da resposta fica pronta. Ele não espera a resposta acabar.

## Modo conversa

No modo conversa você fala e ouve em sequência, sem tocar no mouse nem no teclado.

**Ligar**

1. Abra **Ajustes** e ligue **Modo conversa**. Ou abra o menu de gestos e escolha **Modo conversa**, na terceira página.
2. Espere o bipe.
3. Fale.

Ligar o modo conversa liga também a leitura das respostas em voz alta. O ícone do microfone fica em destaque enquanto o modo está ligado.

**Como a conversa anda**

1. Pare de falar. Depois de 0,7 s de silêncio, o mascote transcreve e envia.
2. O mascote responde em voz alta.
3. Quando a voz termina, o microfone abre sozinho e toca o bipe.
4. Fale de novo.

- Se você não falar em 8 s, o microfone fecha. O modo conversa continua ligado. Faça o gesto do microfone para voltar a falar.
- Se a IA fizer uma pergunta, espere o mascote ler a pergunta e responda falando. A fala vale como resposta. Também dá para responder com os dedos ou com um clique: a conversa segue do mesmo jeito.
- Ao abrir a marcação da tela, o microfone passa a servir para ditar os comentários. Ele volta para a conversa quando a marcação fecha.
- Mensagem escrita também funciona no modo conversa. O microfone abre depois da resposta.

**Interromper**

- Fale por cima da voz do mascote. A voz para na hora.
- Se era uma fala, o mascote interrompe a resposta e atende ao que você disse.
- Se era um barulho, a voz continua de onde parou. Depois de dois barulhos na mesma resposta, o mascote deixa de interromper até ela acabar.
- O gesto do microfone também para a voz e abre o microfone na hora. A tarefa em andamento continua.

Use fone de ouvido para a interrupção pela voz funcionar bem. Sem fone, o microfone ouve a voz do mascote pela caixa de som. Nesse caso, fale mais alto que a caixa ou use o gesto do microfone.

**Parar a IA**

Diga "para", "pode parar" ou "chega" enquanto a IA trabalha ou fala. A IA para, e o microfone abre para o próximo pedido.

Enquanto o mascote fala, basta falar por cima. Se ele estiver trabalhando calado, faça antes o gesto do microfone.

**Parar de ouvir**

Diga "tchau", "era só isso" ou "encerrar conversa". A fala não vai para a IA e o microfone fecha. Se a IA estiver no meio de uma tarefa, a tarefa continua.

Com uma pergunta da IA na tela, qualquer fala vale como resposta, inclusive "só isso".

Para desligar o modo conversa, desligue **Ajustes > Modo conversa** ou escolha **Modo conversa** de novo no menu de gestos.

**Modelo rápido**

No Claude, o modo conversa usa dois modelos na mesma conversa:

| Fala | Modelo |
| :--- | :--- |
| Curta e sem pedir nada ao computador. Exemplo: "qual a diferença entre concreto e argamassa?" | Haiku 5.5, na inteligência média. |
| Pedido que usa o computador, fala longa, mensagem com anexo, comando `/` ou continuação de uma tarefa. | O modelo e a inteligência que você escolheu. |

- O mascote troca de modelo na conexão aberta, em centésimos de segundo. A conversa e a memória dela são as mesmas.
- O modelo rápido atende perguntas, respostas e cumprimentos. Uma ordem, como "desliga o computador" ou "aumenta o volume", vai para o modelo escolhido.
- Na dúvida, o mascote usa o modelo escolhido.
- A IA é avisada de que a resposta será ouvida. Ela responde em uma ou duas frases.
- Mensagem escrita vai sempre para o modelo escolhido.
- Se você já escolheu o Haiku 5.5 no botão do modelo, vale a sua escolha, com a inteligência que você definiu.
- Para usar sempre o modelo escolhido, deixe `talk_model` vazio no `config.json`. Veja **[[Configuração]]**.
- No Codex, no Ollama e no LM Studio o modo conversa funciona sem a troca de modelo.

**Tempo de resposta**

O mascote mede cada fala em quatro etapas: o silêncio que encerra a gravação, a transcrição, a IA até a primeira palavra e a voz até começar a sair.

- A linha **Modo conversa**, em **Ajustes**, mostra o tempo da última fala.
- Os tempos ficam em `logs\latency.jsonl`. O arquivo guarda só números. Nada do que foi dito é gravado.
- Para ver a média das últimas falas, rode:

```powershell
.venv\Scripts\python.exe -m piu.talk
```

Medição de 17/12/2026 na máquina de desenvolvimento, com o Whisper `small` no processador:

| Etapa | Tempo medido |
| :--- | :--- |
| Silêncio que encerra a fala | 0,7 s (configurável). |
| Transcrição de uma fala de 5 a 7 s | 1,5 a 1,7 s. |
| IA até a primeira palavra, no Haiku 5.5 | 0,4 a 0,6 s. Na primeira troca de modelo da conversa, 1,9 s. |
| IA até a primeira palavra, no modelo padrão | 1,0 a 2,5 s. |
| Voz até começar a sair | 0,2 a 0,3 s. |

Os tempos mudam com a máquina, a rede e o tamanho da conversa.

## Chamar com "Oi Piu"

Diga **"Oi Piu"** e o mascote vem para a sua tela, abre o painel e ouve o seu pedido, como "Ok Google" e "E aí, Siri". Se você deu outro nome a ele, use esse nome: "Oi Bia".

**Ligar**

1. Abra **Ajustes** e ligue **Ouvir "Oi Piu"**. Sem mouse, abra o menu de gestos e escolha **Ajustes > Ouvir "Oi Piu"**, na última página.
2. Diga "Oi Piu". Depois do bipe, fale o pedido.

**Pedido na mesma frase**

Diga tudo de uma vez: "Oi Piu, abre o bloco de notas". O pedido vai direto para o chat, sem esperar o bipe.

**O que vale como chamada**

- "Oi", "Olá", "Ei" ou "E aí", seguido do nome: "Oi Piu", "Olá, Piu", "E aí, Piu".
- O nome sozinho, numa fala curta: "Piu!".
- Uma letra trocada passa, porque o Whisper às vezes ouve "Pio" no lugar de "Piu".

Uma frase que só cita o nome não chama: "eu falei com o Piu ontem".

**Privacidade**

Com o ajuste ligado, o microfone fica aberto o tempo todo. O áudio não sai do computador e não é gravado. Só o começo de cada fala, menos de 2 segundos, passa pelo Whisper para conferir se é "Oi Piu". O resto é descartado. Veja **[[Segurança-e-privacidade]]**.

Enquanto o mascote grava ou fala, a escuta solta o microfone.

O ajuste vem desligado. Para desligar, desligue **Ajustes > Ouvir "Oi Piu"**.

## Apontar coisas na tela

### Marcar a tela

1. Use `Ctrl+Alt+F7` ou o `+` do campo de texto.
2. A tela do monitor onde está o cursor congela.
3. Arraste sobre o que interessa, ou clique num ponto.
4. Escreva um comentário para cada marcação. Ou clique em **Ditar comentário** e fale.
5. Envie com `Ctrl+Enter`. `Esc` cancela.

O Claude recebe a captura com as marcações numeradas, um recorte de cada região e os seus comentários. Uma marcação sem comentário fica anexada à próxima mensagem que você escrever.

### Marcar a tela só com as mãos

Com os gestos ligados, você faz tudo isso sem mouse nem teclado:

1. Faça uma moldura com as duas mãos e segure meio segundo. A marcação abre na tela em que o mascote está.
2. Mantenha a moldura. Mova as mãos para levar o retângulo e afaste-as para aumentá-lo.
3. Segure a moldura parada por um segundo para fixar a marcação.
4. Faça o gesto do microfone (indicador + mínimo) e dite o comentário.
5. Faça joinha para enviar. Polegar para baixo desfaz a última marcação.

Joinha sem nenhuma marcação envia a tela inteira. Veja **[[Gestos]]**.

### Colar um print

Copie uma imagem ou tire um print (`Win+Shift+S`) e cole no campo de texto com `Ctrl+V`. A imagem fica anexada à mensagem. Você também pode arrastar um arquivo de imagem para o campo.

### Anexar arquivos

Anexe PDF, planilha, documento, imagem ou uma pasta inteira. Escolha um dos caminhos:

- Clique em **+ > Anexar arquivo** e escolha os arquivos.
- Arraste os arquivos ou a pasta para o campo de texto.
- Copie os arquivos no Explorador de Arquivos e cole no campo com `Ctrl+V`.
- Selecione os arquivos no Explorador de Arquivos e use `Ctrl+Alt+F6`.

Cada anexo aparece acima do campo, com o nome do arquivo. Clique no anexo para remover.

A IA recebe o caminho do arquivo e lê o conteúdo por ele. Um arquivo de texto pequeno já vai inteiro na mensagem. Planilhas e documentos do Office são abertos por uma skill de documentos ou pelo terminal.

O mascote anexa até 10 arquivos por vez. Para mais que isso, anexe a pasta.

### Texto ou arquivos selecionados

Selecione um texto em qualquer programa e use `Ctrl+Alt+F6`. O texto fica anexado à próxima mensagem.

No Explorador de Arquivos, o mesmo atalho anexa os arquivos e as pastas selecionados. Sem mouse nem teclado, use **Anexar a seleção**, no menu de gestos.

## Conversas guardadas

- O botão `☰` mostra as conversas, agrupadas por dia, da mais recente para a mais antiga.
- Clique numa conversa para continuar de onde parou. O Claude retoma com a memória dela.
- A lixeira apaga a conversa. Ela pede confirmação: clique na lixeira e depois em **Apagar?**.
- **Voltar** retorna para a conversa aberta.

As conversas ficam em `logs\chats`, só no seu computador.

## Outras conversas como contexto

A IA do mascote lê as outras conversas deste computador para entender do que você está falando.

| Conversa | A IA lê? |
| :--- | :--- |
| Conversas antigas do mascote | Sim. |
| Sessões do Claude Code, no terminal ou na aba Code do app do Claude | Sim. |
| Conversas da aba Chat do app do Claude | Não. Elas ficam na nuvem. A IA só as vê pela tela. |

Peça do jeito que você falaria:

- "Faça o que o Claude está pedindo no outro chat."
- "O que combinamos ontem sobre a medição?"
- "Em qual conversa eu falei do orquestrador?"

A IA lista as conversas, lê as últimas mensagens e procura um assunto dentro de todas. Ela lê só o que você escreveu e o que a IA respondeu. Raciocínio, comandos e resultados de ferramentas ficam de fora.

Para responder num chat do app do Claude, a IA usa a janela do app: traz a janela para a frente e digita no campo de mensagem. Ela diz o que vai enviar antes de enviar.

A leitura não pede aprovação. Para desligar, ponha `"chat_history": false` no `config.json`. Veja **[[Segurança e privacidade]]**.

## Dar um nome ao mascote

Cada mascote pode ter o seu nome. Sem nome, ele se chama Piu.

Escolha um destes caminhos:

- **Ajustes > Nome.** Escreva o nome e pressione `Enter`. Campo vazio volta para Piu.
- **Tela vazia.** Clique em **Dar um nome para mim**. A linha some quando o mascote já tem nome.
- **Pela conversa.** Escreva ou diga "vou te chamar de Eric Jr", "seu nome agora é Bia" ou "mude seu nome para Tobias". O nome muda na hora e a mensagem segue para a IA. O nome precisa começar com letra maiúscula: "vou te chamar de novo" não muda nada.
- **Sem mouse nem teclado.** Abra o menu de gestos, vá em **Ajustes > Nome** e diga o nome.

O nome aparece no título do painel, no cumprimento, no campo de texto ("Fale com Eric Jr…") e nos pedidos ("Eric Jr quer:"). A IA recebe o nome a cada mensagem e atende por ele. O nome fica em `mascot_name`, no `config.json`. Veja **[[Configuração]]**.

## Aparência do mascote

Escolha como o mascote se parece em **Ajustes > Aparência**. A prévia mostra cada escolha na hora, e ela já fica gravada.

| O que | Opções |
| :--- | :--- |
| Modelo | Piu (o padrão), Orelhudo, Orelhinha, Cacho, Pinguim, Asas, Pelúcia ou Original (o desenho até a versão 1.9). Cada miniatura mostra o modelo com as suas cores. |
| Tema | Clássico, Estudioso, Esportivo, DJ e Formal. Cada tema combina cor, olhos e acessório, sem trocar o modelo. |
| Cor do corpo | Azul (o padrão), coral, verde, lilás, mostarda ou grafite. |
| Olhos | Redondos, grandes, ovais ou pontinhos. |
| Acessório | Nenhum, óculos, boné, fone ou gravata-borboleta. |

- **Sem mouse.** Pelo menu de gestos, vá em **Ajustes > Aparência** e escolha com os dedos. O Modelo vem primeiro. O menu fica aberto para você comparar.
- **Por voz.** Diga ou escreva um pedido curto: "modelo pinguim", "vira o original", "fica azul", "põe óculos", "tira o boné", "olhos grandes", "tema DJ". A mudança vale só quando a mensagem inteira é o pedido. O nome do mascote sozinho não troca o modelo.
- A aparência vale também no rosto dos avisos de problema e no ícone da janela.
- **Ícone na barra de tarefas.** Um instante depois da escolha, o ícone do menu Iniciar, da área de trabalho e do atalho fixado na barra de tarefas passa a mostrar a aparência escolhida. O ícone fica na pasta de dados, em `logs\icones`.
- A luz do peito não muda: ela mostra o estado dos gestos.
- Com uma cor clara, o rosto ganha um contorno para continuar legível.
- Uma cor própria vai no `config.json`, em `mascot_color`, no formato `#RRGGBB`. Veja **[[Configuração]]**.

## MCPs dos modelos locais

Com o Ollama ou o LM Studio, o mascote pode usar os servidores MCP que você já tem.

**Onde fica.** Abra **Ajustes > MCPs dos modelos locais**. A linha aparece quando a IA em uso é o Ollama, o LM Studio ou o Codex.

**O que aparece.** A aba lista os servidores encontrados neste computador:

- os que você colou no mascote;
- os do Claude Code, os seus e os de cada projeto;
- os do app do Claude;
- os do LM Studio.

Cada linha mostra o nome, o comando ou o endereço, de onde o servidor veio e o estado. A luz ao lado do nome indica o estado:

- azul: conectado, com o número de ferramentas;
- vermelha: erro, com o motivo;
- apagada: desligado.

**Ligar e desligar.** Clique na linha. Os servidores do mascote vêm ligados. Os dos outros programas vêm desligados até você ligar. Um servidor que não abre não derruba o chat: ele fica vermelho com o motivo, e a conversa segue sem as ferramentas dele.

**Colar um servidor novo.** Cole o JSON no campo e clique em **Conferir**. O mascote aceita:

- `{"mcpServers": {"nome": {...}}}`, o formato do app do Claude e do LM Studio;
- `{"nome": {...}}`, um servidor com nome;
- `{"command": "npx", "args": [...]}`, um servidor sem nome, que ganha o nome do pacote;
- o comando `claude mcp add-json nome '{...}'`.

Servidores por programa (`command`) e por endereço (`url`, HTTP ou SSE) funcionam. Se o JSON tiver erro, a aba diz o que falta e onde, em português. A conferência mostra o comando que o servidor vai rodar, com os segredos mascarados. Clique em **Ativar** para gravar e ligar, ou em **Cancelar** para descartar.

**Remover.** Os servidores colados têm uma lixeira. Clique uma vez para armar e outra para remover. Os servidores dos outros programas não têm lixeira: para tirar um da lista, remova no programa de origem.

**Sem mouse.** Abra o menu de gestos com a mão aberta parada e vá em **Ajustes > MCPs dos modelos locais**. Cada dedo escolhe um servidor, que liga ou desliga na hora; o menu continua aberto. A última opção, **Abrir a aba MCPs**, mostra a aba no painel. Colar um servidor novo exige teclado.

Veja também **[[Segurança e privacidade]]**.

## Avisos de problema

Quando algo dá errado, o painel mostra um aviso no lugar do erro técnico. O aviso tem:

- o rosto do mascote, com a expressão do caso;
- um título que diz o que houve;
- uma frase que diz o que fazer;
- um botão que resolve, quando existe.

| Aviso | Botões |
| :--- | :--- |
| Servidores cheios, falha do servidor, rede caiu | **Tentar de novo**: manda a mesma mensagem outra vez, com os anexos. |
| Limite do plano acabou | **Trocar de modelo**. O aviso diz a hora em que o limite renova, quando a IA informa. |
| Conversa longa demais | **Compactar** ou **Nova conversa**. |
| Login do Claude Code vencido | **Entrar de novo**. |
| Parei para você conferir | **Continuar**. Veja [Tarefas longas](#tarefas-longas). |
| Microfone não abriu | **Configurações do microfone**. |
| Atualização não terminou | **Tentar de novo**. |

**Ver detalhes** mostra o erro original, para copiar e mandar para quem dá suporte.

Sem mouse: depois de uma falha, a primeira opção do menu de gestos vira **Tentar de novo**.

Conversas guardadas antes da versão 1.8.0 com "O chat falhou: …" também aparecem como aviso.

## Login do Claude Code vencido

O chat do Claude usa o login do Claude Code. Esse login tem prazo.

Quando o login vence, o painel mostra o aviso **O login do Claude Code venceu ou foi recusado**. A IA não recebeu a mensagem, e o texto dela volta para o campo.

1. Clique em **Entrar de novo**, no aviso. Um terminal abre no login do Claude Code.
2. Confirme a sua conta no navegador.
3. Envie a mensagem outra vez.

Sem mouse: abra o menu de gestos e mostre um dedo. Com o login vencido, a primeira opção vira **Entrar no Claude**. A confirmação da conta no navegador é sua: o mascote nunca digita senhas.

## Aprovações

<p align="center">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/piu/main/docs/img/aprovacao.png" alt="Pedido de aprovação" width="270">
</p>

| O Claude faz sem perguntar | O Claude pede aprovação |
| :--- | :--- |
| Ver a tela | Rodar comandos que alteram algo |
| Ler arquivos | Editar e gravar arquivos |
| Rodar comandos que só consultam | Clicar, digitar e usar atalhos |
| Listar janelas e processos | Usar a área de transferência e a webcam |
| Pesquisar na web | Abrir programas e encerrar processos |

Em cada pedido você escolhe:

| Botão | Efeito |
| :--- | :--- |
| **Permitir** | Libera só esta ação. |
| **Sempre** | Libera esta ferramenta até o fim da conversa. Use com cuidado. |
| **Negar** | Não executa. O Claude é avisado. |

Com os gestos ligados, você também responde com a mão: joinha permite, polegar para baixo nega.

Quando a IA manda vários passos de uma vez, o pedido mostra a lista inteira, um passo por linha. Se a lista for longa, role para ler tudo. O **Permitir** vale para todos os passos dela.

Quem decide se um comando "só consulta" é o Claude Code. Leia o comando antes de permitir.

## Perguntas da IA

Quando a IA precisa que você escolha, ela mostra a pergunta no painel, com uma opção por botão. Escolha um dos caminhos:

- Clique na opção.
- Com os gestos ligados, mostre o número de dedos da opção. O menu de gestos abre sozinho com as opções.
- Escreva ou dite outra resposta no campo de texto. Ela vale como resposta à pergunta.

Em pergunta de múltipla escolha, marque as opções e use **Confirmar**. Com os dedos, **Confirmar** é a última opção do menu.

**Não responder** avisa a IA de que não houve resposta. Ela segue pela opção mais segura. Parar a IA também fecha a pergunta.

Se o menu de gestos fechar, mostre a mão aberta. Enquanto houver pergunta esperando, a mão aberta abre as opções dela.

As perguntas com opções valem no Claude e nos modelos locais (Ollama e LM Studio). O Codex pergunta em texto.

## Modo automático

No modo automático, a IA age sem pedir aprovação a cada passo.

1. Clique no botão do modelo, no campo de texto.
2. Abra **Permissões**.
3. Escolha **Automático**. Para voltar, escolha **Perguntar antes**.

O botão do modelo mostra **Auto** enquanto o modo está ligado. A escolha fica gravada no `config.json`.

Quem decide o que roda depende da IA:

| IA | Quem verifica cada ação |
| :--- | :--- |
| Claude | A verificação de segurança do Claude Code. Ela aprova ou barra cada ação. O que ela não consegue verificar pede a sua confirmação. |
| Codex, Ollama e LM Studio | O mascote. Ele deixa passar o que é comum e pede a sua confirmação no que é difícil de desfazer. |

O mascote confirma com você, mesmo no modo automático:

- Comandos que apagam, formatam, desligam, encerram processos, mexem no registro, reescrevem o histórico do Git, baixam e executam, ou desinstalam.
- Encerrar um processo e tirar uma foto pela webcam.

Essa lista é curta e reconhece os comandos pelo nome. Ela não analisa o que um script faz por dentro.

- Se a sua conta ou o modelo não tiver o modo automático do Claude, o mascote avisa e passa a decidir pela lista acima.
- `Ctrl+Alt+F12` pausa a IA na hora, em qualquer modo.

Use o modo automático em tarefas que você conhece. Em tarefas com dados de clientes ou arquivos sem cópia, prefira perguntar antes.

## Tarefas longas

A IA dá até 250 passos por mensagem. Um passo é uma resposta da IA, com as ações que ela pediu.

Ao chegar no limite, a IA para e o painel mostra o aviso **Parei depois de 250 passos, para você conferir o andamento**. Nada se perde: a conversa guarda o que já foi feito.

Para a IA seguir de onde parou, escolha um dos caminhos:

- Clique em **Continuar de onde parei**, no aviso.
- Diga ou escreva "continue".
- Abra o menu de gestos e mostre um dedo: a primeira opção vira **Continuar a tarefa**.

A parada existe para a IA não trabalhar sem fim com você longe da tela. Mude o limite em `chat_max_steps`, no `config.json`. `0` tira o limite. Veja **[[Configuração]]**.

## Comandos em segundo plano

No Claude, a IA deixa um comando demorado rodando e devolve a conversa para você. Serve para instalação, download grande e servidor de teste.

1. Peça a tarefa. A IA inicia o comando e responde na hora.
2. Continue conversando, ou espere.
3. Quando o comando termina, a IA volta sozinha e conta o resultado. A lista de ações mostra **Em segundo plano, terminou**.

Se você mandar uma mensagem enquanto a IA conta o resultado, a mensagem espera a IA terminar e é respondida em seguida.

A IA também acompanha a saída de um comando e para uma tarefa que ela iniciou. Peça "pare o servidor que você subiu".

Os comandos em segundo plano pertencem à conversa aberta. Com o mascote fechado, a IA não acompanha mais esses comandos.

## Atualização automática

Ao abrir, o mascote confere se saiu uma versão nova no GitHub. Se saiu, ele fecha, instala e abre de novo. Com o mascote já em uso, ele só avisa no painel: clique em **Atualizar agora** quando quiser.

| Onde | O que faz |
| :--- | :--- |
| **Ajustes > Atualizar sozinho** | Liga ou desliga a conferência automática. Mostra a versão instalada. |
| **Ajustes > Procurar atualização** | Confere na hora. Com uma versão pronta, vira **Atualizar para a X**. |
| Menu de gestos > Ajustes > Atualização | As mesmas duas opções, pela mão. |

O mascote não atualiza no meio de uma resposta da IA. Detalhes e limites em **[[Instalação]]**.

## O que a IA sabe sobre onde está

A IA do chat sabe que roda dentro do mascote, integrada ao Windows. Cada mensagem leva um bloco de contexto, que não aparece na conversa:

| Informação | Para quê |
| :--- | :--- |
| Monitor em que o mascote está | "Esta tela" e "aqui" se referem a esse monitor. A captura de tela sem monitor indicado é a dele. |
| Janela que você estava usando | A IA sabe sobre o que você provavelmente está falando. |
| Modo de permissões | A IA sabe se age sozinha ou se pede aprovação. |
| Mensagem ditada por voz | A IA interpreta pelo sentido e segue, em vez de parar em cada palavra trocada. |
| Gestos e voz ligados ou desligados | A IA sabe como você está interagindo. |
| Memória | Os fatos que a IA guardou nas conversas anteriores. Veja **Memória** abaixo. |

Leve o mascote para outra tela (arrastando ou passando a mão aberta) para ele passar a olhar essa tela.

### Como a IA escolhe o caminho

A IA tenta primeiro o caminho mais direto e deixa a tela por último:

1. Linha de comando, API ou arquivo. Por exemplo, `curl` em vez do Postman e `scp` em vez do WinSCP.
2. As outras conversas guardadas.
3. Páginas públicas, lidas como texto.
4. Páginas com login, pelo navegador do Chrome (abaixo).
5. Abrir programas e endereços direto, sem digitar na barra.
6. Botões, campos e textos pelo nome, em sequência numa chamada só.
7. Captura de tela e clique por coordenada, quando o programa não informa os nomes.

Ela também olha antes de perguntar, entende "fala com o Gabriel" como pedido para responder, e troca de caminho depois de duas falhas iguais. Ela não digita no próprio mascote: se o foco estiver nele, a digitação é recusada e a IA traz a janela certa antes.

### Você continua usando o computador

A IA trabalha nas janelas sem mover o seu mouse, sem usar o seu teclado e sem trazê-las para a frente. Para o que não depende das suas contas, ela abre uma tela invisível. Os detalhes estão em **[[Segundo plano|Segundo-plano]]**.

Para sites com login, ela pode usar um navegador só do Piu. Veja **[[Contas do Piu|Contas-do-Piu]]**. Para o que se repete, crie uma tarefa. Veja **[[Tarefas]]**.

Quando um passo só funciona com o mouse de verdade, a IA usa o seu e avisa. Nesse caso, você ainda pode clicar em outra janela enquanto ela pensa. Antes de digitar, ela confere o campo, volta a ele e depois devolve a sua janela. Se não conseguir voltar, ela não digita e olha a tela de novo.

Se vocês dois digitarem ao mesmo tempo, espere a IA terminar o passo. Para interromper, use `Ctrl+Alt+F12`.

### Navegador do Chrome

No Claude, a IA usa a extensão [Claude in Chrome](https://code.claude.com/docs/en/chrome) para ler e usar páginas no seu Chrome, com as contas já abertas. Ela lê a página como texto, em vez de tirar prints e rolar.

- Ler a página, ver as abas e procurar na página não pedem aprovação. Clicar, digitar e navegar pedem.
- Precisa da extensão instalada no Chrome e de login num plano pago do Claude.
- Se a extensão não responder, a IA segue pela tela e avisa.
- Desligue em **Chat > Navegador do Chrome** ou, pelo menu de gestos, em **Ajustes > Navegador do Chrome**. A chave é `chat_browser`.

### Memória

A IA guarda fatos curtos que valem para as próximas conversas: o navegador que você usa, o que fica em cada monitor, que um servidor exige VPN, o nome de um site salvo, cada correção sua.

- A memória fica em `logs\memoria.md`. É um texto que você pode ler e editar.
- Cada fato leva a data em que foi guardado. A memória guarda até 60 fatos; os mais antigos saem primeiro.
- Peça "esqueça que…" ou "o que você lembra de mim?". A IA apaga ou lista os fatos.
- Senhas, tokens, chaves e números de cartão são recusados.

## Abre como estava

Ao fechar, o mascote guarda como estava. Ao abrir, volta igual:

| O que | Chave |
| :--- | :--- |
| Lugar na tela | `mascot_position`. Se aquele monitor não existir mais, ele vai para o canto do monitor principal. |
| Painel aberto ou só o mascote | `mascot_panel_open` |
| Gestos ligados | `mascot_gestures_on` |
| Câmera no painel | `gesture_show_preview` |

A IA, o modelo, a inteligência, as permissões, a voz, o modo conversa, o tamanho e o nome também ficam guardados.

## Tamanho da interface

| Ajuste | Como |
| :--- | :--- |
| Tudo maior ou menor | **Ajustes > Tamanho da interface** (85% a 150%), ou `Ctrl +` e `Ctrl -`. |
| Largura e altura do painel | Arraste o canto de cima, à esquerda. O mascote não sai do lugar. |

O tamanho fica gravado no `config.json`.

## Gestos

Com os gestos ligados (`Ctrl+Alt+F11`), a sua mão comanda o mascote:

| Gesto | Comando |
| :--- | :--- |
| Moldura com as duas mãos | Abre a marcação da tela. Com ela aberta, escolhe a região. |
| Passar a mão aberta para um lado | Leva o mascote para a tela desse lado. |
| Mão aberta parada | Abre o menu de gestos. Os dedos escolhem a opção. |
| Indicador + mínimo levantados | Liga o microfone. |
| Só o mínimo levantado | Abre o chat. |

O menu de gestos traz o resto: parar ou pausar a IA, nova conversa, modelo e permissões, conversas, skills, painel, ajustes e anexar a seleção. Quando a IA faz uma pergunta com opções, o menu abre com as opções dela.

Os gestos não movem o mouse. Detalhes e dicas em **[[Gestos]]**.

## O que o mascote mostra

- **Mão.** A mão do mascote copia os seus dedos em tempo real.
- **Luz no peito.** Indica o estado dos gestos: mão à vista, moldura armando, marcação aberta, mudança de tela ou pergunta aberta.
- **Humor.** Ele pensa enquanto o Claude responde, escuta enquanto você fala e pergunta quando há uma aprovação pendente.
- **Balão.** Com o painel minimizado, a resposta aparece num balão ao lado do mascote.
