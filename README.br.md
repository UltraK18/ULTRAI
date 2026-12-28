<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**Um único app de desktop para trabalhar com IA — chat, código, design e mídia —<br>com as assinaturas que você já tem.**

[Baixar](https://github.com/UltraK18/ULTRAI/releases) · [Problemas](https://github.com/UltraK18/ULTRAI/issues) · [Idiomas](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI Studio: two canvases side by side with the chat" width="100%">
  </picture>
</p>

O ULTRAI reúne quatro tipos de trabalho com IA em uma única janela: conversa, programação em uma pasta de projeto real, design de páginas e interfaces ao lado de uma prévia ao vivo, e geração de imagens e vídeos em um canvas. Ele faz login com as assinaturas que você já paga — Claude, ChatGPT, Google AI, GitHub Copilot, Grok — ou usa chaves de API.

O app e suas conversas ficam no seu computador. As solicitações vão direto para o provedor que você conectou; não há nenhum servidor do ULTRAI no meio do caminho.

## Download

| Sistema | Pacote | |
| :--- | :--- | :--- |
| Windows 11 (x64) | `.msi` | Atualização automática |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | O app avisa quando sai uma nova versão |
| macOS (Apple silicon · Intel) | `.dmg` | Sem notarização — na primeira abertura, autorize em Privacidade e Segurança › Abrir Mesmo Assim |
| Android 11 ou mais recente | `.apk` | Para continuar no celular com o ULTRAI do seu computador, clique no botão de celular, no fim da barra lateral, e escaneie o código QR |

Disponível em **[Versões](https://github.com/UltraK18/ULTRAI/releases)**. Toda versão sai para Windows e Android; as builds para Linux e macOS acompanham as versões maiores, então escolha a versão mais recente que tenha um pacote para o seu sistema.

## Quatro abas

- **Chat** — Conversa com qualquer modelo conectado. Cada chat tem sua própria pasta de trabalho, então o assistente pode escrever e executar o que precisar sem mexer nos seus arquivos. Projetos, memória e pesquisa aprofundada ficam aqui.
- **Code** — Trabalho em uma pasta de projeto real. O assistente lê e edita os próprios arquivos, e um mapa do projeto mostra onde ele está trabalhando e o que mudou.
- **Design** — Páginas e interfaces, construídas ao lado de uma prévia ao vivo.
- **Studio** — Imagens e vídeos em um canvas infinito. Gerar, posicionar, editar em camadas e abrir até quatro canvas lado a lado.

As abas compartilham configurações, modelos e ferramentas conectadas. Trocar de aba nunca interrompe o trabalho em andamento em outra.

<!-- shots:modes -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/chat-dark.png">
    <img src="./assets/chat-light.png" alt="Chat" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/code-dark.png">
    <img src="./assets/code-light.png" alt="Code" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/design-dark.png">
    <img src="./assets/design-light.png" alt="Design" width="32%">
  </picture>
</p>
<!-- /shots:modes -->

## Funciona com as assinaturas que você tem

| Você tem | O ULTRAI se conecta via |
| :--- | :--- |
| Claude Pro / Max | Claude Code no seu PC |
| ChatGPT Plus / Pro | Login no ChatGPT |
| Conta do Google, gratuita ou com uma assinatura do Google AI | Antigravity CLI no seu PC |
| GitHub Copilot | Login no GitHub |
| SuperGrok / X Premium+ | Login na xAI |
| Chaves de API | Anthropic, OpenAI, Google e outros, ou qualquer servidor compatível com OpenAI |

Conecte várias e escolha o modelo a cada mensagem. Se ainda não houver nada conectado, o ULTRAI abre uma janela em que você escolhe uma opção; ela instala o que for preciso e leva você até o login.

## Mais do que uma janela de chat

<!-- shots:phone -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/phone-dark.png">
    <img src="./assets/phone-light.png" alt="The same chat on a phone" width="210" align="right">
  </picture>
<!-- /shots:phone -->

- **Tarefas agendadas** — Diga “de segunda a sexta às 9h” e isso vira uma tarefa de verdade, vinculada àquela conversa. Na hora marcada, o pedido chega lá e o trabalho começa.
- **Metas** — Defina uma meta e uma avaliação independente julga cada turno. O assistente não pode decidir sozinho que terminou.
- **Pesquisa aprofundada** — Monta um plano, pesquisa e lê em paralelo, e escreve um relatório com citações que você guarda como arquivo.
- **ULTRA** — Para trabalhos que se ramificam em um projeto de código: um planejador, executores em paralelo com os modelos que você atribuir, verificação e, por fim, uma mesclagem.
- **Seu celular** — O app para Android abre o ULTRAI do seu computador: os mesmos chats, ao vivo nos dois lugares, com o microfone, a câmera e as notificações do celular. Em outros celulares, dá para usar o navegador. O computador precisa estar ligado e, fora de casa, os dois aparelhos precisam estar em uma rede privada, como a do Tailscale. Se você usa o ULTRAI em vários computadores, o app guarda uma lista deles para você escolher.
- **Voz** — Dite em vez de digitar, ouça as respostas em voz alta ou converse como em uma ligação. Para as ligações, é preciso ter uma chave de API do Gemini.
- **Chats que passam o trabalho adiante** — Um chat pode passar uma tarefa para outro em qualquer aba, como um projeto de código ou um canvas do Studio.
- **Tentar outro caminho** — Peça para refazer uma resposta e fique com as duas versões, ou bifurque o chat a partir de qualquer resposta; o original continua como estava.
- **Apontar o trecho exato** — Selecione uma frase em uma resposta e cite-a na sua próxima mensagem. Coloque um marcador nas mensagens às quais você vai voltar.
- **Mostrar a alguém** — Salve um chat ou um canvas como um único arquivo que abre em qualquer navegador, ou como imagem. Você escolhe o que entra e vê antes, exatamente como os outros vão ver.
- **Seus outros apps** — Conecte serviços como Notion, Airtable, Linear e Atlassian só fazendo login.
- **Seu próprio Chrome** — Com a extensão do navegador, o assistente trabalha no seu Chrome de verdade, dentro de um grupo de guias só dele.
- **Seu PC (beta)** — Em um chat em que você ativar esse recurso, o assistente abre programas no seu PC com Windows, clica e digita para você. Ele trabalha em segundo plano, com um ponteiro próprio, e deixa o mouse e o teclado com você. Quando não dá para fazer algo desse jeito, a tela fica vermelha para avisar você antes, e só durante esse tempo ele usa os dois.
- **Memória que você pode ler** — A memória é Markdown no seu disco. Cada linha pode ser lida, editada ou excluída nas Configurações, e uma resposta que alterou a memória avisa isso e permite desfazer a alteração.

## Do seu jeito

Agentes, habilidades e as seções do prompt de sistema são arquivos Markdown simples em `~/.ultrai`. Edite-os nas Configurações ou no seu próprio editor; os que vêm com o app podem ser restaurados a qualquer momento. Servidores MCP podem ser vinculados a um chat, a um projeto ou a tudo.

## Privacidade

As conversas e as configurações ficam armazenadas no seu computador. Não há conta do ULTRAI, servidor do ULTRAI nem telemetria. As imagens que você anexa perdem os dados de localização e da câmera antes de uma IA vê-las.

## Feito com

Tauri 2 e SolidJS, com um backend em Rust empacotado como um único binário.

<a name="languages"></a>

## Idiomas

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## Licença

O ULTRAI é um software gratuito, liberado para uso pessoal e comercial. O código-fonte não é publicado; este repositório distribui apenas as versões.

O ULTRAI começou como um fork do [opencode](https://github.com/sst/opencode) e já foi reconstruído muito além dele, mas ainda inclui código do opencode, distribuído sob a licença MIT — Copyright (c) 2025 opencode. A licença MIT é reproduzida na íntegra nos avisos que acompanham o app.
