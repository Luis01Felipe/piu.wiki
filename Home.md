<h1 align="center">Piu</h1>

<p align="center">
  <b>Um copiloto de mesa.</b><br>
  Converse por texto ou voz, aponte coisas na tela e comande o mascote com gestos de mão.
</p>

<p align="center">
  <a href="https://github.com/Luis01Felipe/piu/actions/workflows/ci.yml"><img src="https://github.com/Luis01Felipe/piu/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/licen%C3%A7a-Apache%202.0-blue.svg" alt="Licença Apache 2.0">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6.svg" alt="Windows 10 e 11">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB.svg" alt="Python 3.12">
</p>

https://github.com/user-attachments/assets/fb9287b0-f320-4a0f-aa58-fcc9493cafab

<p align="center"><em>O Piu em 30 segundos. Se o player não aparecer, <a href="https://github.com/Luis01Felipe/piu/raw/main/docs/video/piu.mp4">baixe o vídeo</a>.</em></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/piu/main/docs/img/piu.png" alt="O Piu, nos oito modelos que você pode escolher" width="720">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/piu/main/docs/img/chat.png" alt="Conversa com o mascote" width="270">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/piu/main/docs/img/aprovacao.png" alt="Pedido de aprovação" width="270">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/piu/main/docs/img/tarefas.png" alt="Tarefas agendadas" width="270">
  <img src="https://raw.githubusercontent.com/Luis01Felipe/piu/main/docs/img/gestos.png" alt="Gestos pela webcam" width="270">
</p>

<p align="center"><sub>Imagens geradas com conversa e mão simuladas.</sub></p>

---

## O que é

O Piu é um mascote que fica no canto da sua tela. Ele é a porta de entrada para um Claude que enxerga o que você está fazendo e age no computador junto com você.

O projeto tem duas peças. Elas funcionam juntas ou separadas.

| Peça | O que faz |
| :--- | :--- |
| 🧡 **Mascote** | Janela com chat próprio, microfone, voz, marcações na tela, histórico de conversas e o painel dos gestos. |
| 🔌 **Servidor MCP `piu`** | Dá ao app do Claude e ao Claude Code 48 ferramentas: tela, mouse, teclado, janelas, telas invisíveis, tarefas agendadas, arquivos, processos, webcam, voz, gestos e leitura das outras conversas. Vem com onze skills e um ajudante. |

## Destaques

| | |
| :--- | :--- |
| 💬 **Chat no canto da tela** | Respostas ao vivo e histórico de conversas. O Claude retoma uma conversa antiga com a memória dela. |
| 🎤 **Voz** | Fale e a mensagem é enviada quando você para de falar. A transcrição roda no seu computador. O mascote lê a resposta em voz alta, frase a frase. |
| 👋 **"Oi Piu"** | Chame o mascote pela voz, como "Ok Google". Ele vem para a sua tela e ouve o pedido. Desligado até você ligar. |
| 🗣️ **Modo conversa** | Fale e ouça em sequência, sem tocar em nada. Fale por cima da voz para interromper. A conversa curta vai para um modelo mais rápido. |
| ✏️ **Apontar na tela** | Marque regiões da tela e comente cada uma. Ou selecione um texto em qualquer programa e mande para o chat. |
| 🖱️ **Agir no computador** | O Claude vê a tela, clica, digita, abre programas, roda comandos e edita arquivos. |
| ⏩ **Ações em sequência** | A IA planeja e manda vários passos de uma vez. Cada passo espera o botão ou o campo aparecer. |
| 🫥 **Trabalha sem te atrapalhar** | A IA age nas janelas sem mover o seu mouse, e abre telas invisíveis para pesquisar enquanto você faz outra coisa. Fecha todas quando termina. |
| ⏰ **Tarefas agendadas** | O Piu trabalha sozinho num horário, quando chega uma mensagem ou quando uma janela muda. Antes de enviar algo, ele pede o seu sim. |
| 🔑 **Contas do Piu** | Um navegador só dele, com as contas que você escolher. Se você ligar, ele entra sozinho e preenche o código que chegou, sem a IA ver a senha. |
| 🤝 **Ajudantes** | A IA divide a tarefa entre ajudantes, que trabalham ao mesmo tempo num modelo mais barato. |
| 🎯 **Volta ao campo certo** | Clique em outra janela enquanto a IA pensa. Antes de digitar, ela volta ao campo certo. Se não conseguir voltar, não digita. |
| 📚 **Skills incluídas** | Onze skills ensinam a IA a trabalhar no Windows e a conferir o que fez. Elas chegam junto com as ferramentas, na instalação. |
| ✋ **Gestos** | Comandam só o mascote, nunca o mouse. Moldura com as duas mãos abre a marcação da tela: você escolhe a região e dita o comentário sem mouse nem teclado. Passar a mão aberta leva o mascote para a outra tela. A mão aberta parada abre o menu de gestos, em que os dedos escolhem a opção. Responda ao Claude com joinha ou polegar para baixo, ou com 1 ou 2 dedos numa escolha entre duas opções. |
| ⚡ **Modo automático** | A IA age sem perguntar a cada passo. O que é arriscado é barrado ou ainda pede a sua confirmação. |
| 🔄 **Atualização automática** | Ao abrir, o mascote confere as releases do GitHub, instala a versão nova e reabre. O servidor MCP é atualizado junto. |
| 🧭 **Contexto do sistema** | A IA sabe que roda integrada ao Windows, em que monitor está e qual janela você estava usando. |
| 🛑 **Você no controle** | O que altera algo pede a sua aprovação. `Ctrl+Alt+F12` pausa o Claude na hora. |

## Comece em 3 passos

**1.** Clone o repositório.

```powershell
git clone https://github.com/Luis01Felipe/piu.git
```

**2.** Rode o instalador dentro da pasta.

```powershell
.\instalar.cmd
```

**3.** Abra o mascote pelo atalho **Piu**, no menu Iniciar ou na área de trabalho.

Requisitos, registro no app do Claude e detalhes estão em **[[Instalação]]**.

## Atalhos

| Atalho | Efeito |
| :--- | :--- |
| `Ctrl+Alt+F10` | Liga o microfone. |
| `Ctrl+Alt+F9` | Abre o chat. |
| `Ctrl+Alt+F8` | Mostra ou minimiza o mascote. |
| `Ctrl+Alt+F7` | Marca a tela. |
| `Ctrl+Alt+F6` | Leva o texto selecionado para o chat. |
| `Ctrl+Alt+F11` | Liga ou desliga os gestos. |
| `Ctrl+Alt+F12` | Pausa ou libera o controle do Claude. |

## Guia

| Página | Conteúdo |
| :--- | :--- |
| 📦 **[[Instalação]]** | Requisitos, instalador, plugin do Claude Code e registro no app do Claude. |
| 🧡 **[[Mascote]]** | Chat, voz, marcações, conversas, tamanho da interface e aprovações. |
| ✋ **[[Gestos]]** | Tabela de gestos e dicas de uso. |
| 🫥 **[[Segundo plano\|Segundo-plano]]** | A IA trabalha sem o seu mouse, as telas invisíveis e os ajudantes. |
| ⏰ **[[Tarefas]]** | O que o Piu faz sozinho, num horário ou quando algo acontece. |
| 🔑 **[[Contas do Piu\|Contas-do-Piu]]** | O navegador do Piu, a entrada sozinha e os códigos temporários. |
| 🔌 **[[Ferramentas MCP]]** | As 48 ferramentas, as sequências, as skills e como o Claude as usa. |
| ⚙️ **[[Configuração]]** | Todas as chaves do `config.json`. |
| 🔒 **[[Segurança e privacidade]]** | O que sai da máquina, o que fica e como parar o Claude. |
| 🩺 **[[Solução de problemas]]** | Os problemas mais comuns e como resolver. |
| 🛠️ **[[Desenvolvimento]]** | Arquitetura, testes e CI. |
| 🔭 **[[Estudo do NOCA e do Skydive\|Estudo-do-NOCA-e-do-Skydive]]** | O que aprendemos com os dois, o plano de integração e o que falta. |

---

<p align="center"><sub>Projeto independente, sem vínculo com a Anthropic. Leia <b>Segurança e privacidade</b> antes de usar.</sub></p>
