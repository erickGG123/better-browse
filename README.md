# Better Browse

Navegador Android feito do zero em Java puro (WebView do sistema, sem AndroidX e sem Gradle), com interface **liquid glass** e barra de pesquisa sempre visível na parte inferior.

![Better Browse 3.6 no S22 Ultra](docs/tela-s22.png)

## O que é

O Better Browse é um navegador leve para Android 8.0 ou superior, feito para uso próprio e para jogar na nuvem: abre o Xbox Cloud Gaming (xCloud) em tela cheia e mantém seus logins salvos entre sites.

Feito do zero por @erickkvss no TikTok e @erick.kvss no Instagram.

## Recursos

### Interface liquid glass

- Barra de pesquisa flutuante na parte inferior, **sempre visível** (só some em tela cheia)
- Terminal de vidro translúcido em tudo: barra, menu ⋮, diálogos, histórico, favoritos e tela de Downloads
- **Cantos arredondados** em todos os menus, botões, diálogos e cards — nada de ponta viva
- **Idioma do navegador configurável** nas Configurações, com busca para achar seu idioma (textos traduzidos em português, inglês, espanhol, francês, alemão e italiano; demais idiomas da lista usam inglês nos textos ainda não traduzidos)
- **Widget Limpar RAM** na tela inicial: mostra a memória livre e limpa os processos em segundo plano com um toque
- Barra de progresso fina de carregamento, barra de status imersiva e suporte ao recorte da câmera

### Navegação

- **Botão Voltar inteligente**: volta para a página anterior da aba (pilha de navegação própria) e, na primeira página, para a página anterior do histórico — sem sair do navegador sem querer
- Atalhos no topo do menu ⋮: **Voltar**, **Avançar**, **Recarregar**, **Página inicial**, **Login Google** e **Compartilhar**
- **Abas** com contador, nova guia e fechar guia
- Toque longo em um link: abrir em nova guia, abrir o link ou copiar o endereço
- **Modo PC** ativável e desativável no menu ⋮, por aba (igual ao modo PC do Chrome): o site é recarregado com User-Agent de desktop
- Zoom de página por pinça, tela cheia manual pelo menu e tela cheia automática de vídeo/xCloud
- As sugestões de pesquisa do Google **não ficam por cima** dos botões da barra

### Login Google salvo entre sites

- Ícone de login ao lado do ícone de casa (Página inicial) no menu ⋮, que abre a aba de **Login Google**
- A conta fica salva: a sessão do Google persiste nos cookies do navegador e é reconhecida nos outros sites
- Janelas de login que abrem em outra janela são abertas em uma **nova aba**, em vez de travarem a página
- **Microfone sob demanda**: nenhum pedido ao abrir; o Android só pergunta quando um site pede o microfone, e o áudio só é liberado se você aceitar (pedidos de câmera são negados); **transcrição de voz somente em português**, fixa e sem opção de troca

### Histórico e favoritos

- O histórico mostra **só o título do site**, em uma linha — sem aquela URL gigante ocupando a tela
- **Limpeza automática configurável**: a cada **24 horas**, **48 horas**, **72 horas** (padrão) ou **nunca apagar** — você escolhe em *Limpeza automática do histórico*, no menu ⋮. Cada visita tem sua data, e o que passar do prazo sai sozinho
- Favoritar páginas com a estrela da barra, e remover itens do histórico/favoritos com toque longo
- Opção separada **Limpar cache e cookies** para apagar cache e sessões quando quiser

### Atualização pelo GitHub

- Ao abrir, o navegador confere a Release mais recente no GitHub: havendo versão nova, ele **baixa o APK automaticamente** e abre o instalador em seguida (só falta tocar em Instalar, exigência do Android); os outros sites continuam funcionando normalmente enquanto isso (sem trava)
- **Baixar imagem**: toque longo na foto (ou clique direito do mouse sobre ela) pergunta se quer baixar a imagem; qualquer link também pode ser baixado pelo toque longo

### Downloads próprios

Sem depender do DownloadManager do Android — travamentos de fila não prendem mais os downloads:

- Baixa arquivos **HTTP/HTTPS, `blob:` e `data:`**, com User-Agent, Referer e cookies da página
- Nome do arquivo correto (do servidor, com limpeza de caracteres inválidos)
- Salva na pasta **Downloads** do aparelho e lista tudo na tela de Downloads, com progresso
- Antes de cada download, o navegador **pergunta se você quer baixar** o arquivo
- Na tela de Downloads, tocar no arquivo:
  - **APK/APKS** → abre o **instalador** do Android
  - **ZIP/RAR** → abre o seletor **“Abrir com”** para escolher o gerenciador de arquivos
- Ações por item: compartilhar, copiar endereço, cancelar, tentar novamente e excluir

### Segurança da página

- Cadeado na barra mostra as informações de segurança da conexão e trata certificados inválidos com aviso

## Download

Baixe o APK mais recente na aba **[Releases](https://github.com/erickGG123/better-browse/releases)** deste repositório:

- **Versão:** 3.32 (`versionCode` 44)
- **Arquivo:** `Better.Browse.apk`
- **Tamanho:** ~198 KB
- **SHA-256:** `dd73fae0669cd1481f16ecdbce3756342893370263fe991c0aa381cd400287fe`

### Como instalar

1. Baixe o `Better.Browse.apk` da Release.
2. Abra o arquivo e, na primeira vez, autorize o Android a instalar apps desta origem (fontes desconhecidas / “Permitir desta fonte”).
3. Toque em **Instalar** e depois em **Abrir**.

Requisitos: Android 8.0 (API 26) ou superior.

## Better XCloud

O **Better XCloud** (app oficial Android, pacote `com.redphx.betterxc`) é um aplicativo separado, feito para melhorar o Xbox Cloud Gaming no celular. Ele **não** está dentro do APK do Better Browse — instale o app oficial pelo repositório do projeto original: <https://github.com/redphx/better-xcloud-android>

## Código-fonte

O código-fonte do Better Browse não é divulgado publicamente.

## Créditos

Feito do zero por **@erickkvss no TikTok** e **@erick.kvss no Instagram**.
