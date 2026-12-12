---
title: Scripts de Ação
description: >-
  Faça botões e menus executarem ações com scripts de ação e conheça todas as
  ações do FancyMenu.
sourceBlobSha: 24255726eadbcdd8e9426c58a78c97a6f94626ce
---

# Scripts de Ação

Um script de ação é uma lista de coisas que o FancyMenu faz quando algo acontece, como quando um botão é clicado ou um menu é aberto. Cada item é uma ação: abrir um menu, entrar em um servidor, exibir uma mensagem, tocar um som e muito mais. Instruções como IF e WHILE determinam quais ações são executadas e com que frequência.

> [!CAUTION]
> Scripts de ação podem alterar arquivos, entrar em contato com servidores, abrir links e executar comandos. Use apenas scripts de layouts em que você confia.

<img width="800" alt="O script de ação de um botão é criado no editor de layout: Edit Action Script, o seletor de ações com Show Toast e o título e a mensagem do toast" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/action_script_make.gif?raw=true">

# Criar um Script de Ação

1. No editor de layout, clique com o botão direito em um botão e selecione **Edit Action Script**.
2. Pressione `A` para abrir o seletor de ações.
3. Pesquise a ação, clique nela e selecione **Next Step**.
4. Configure a ação na janela e clique em **Done**. Para ações sem configurações, basta clicar em **Done** no seletor.
5. Clique em **Done** no editor de scripts e salve o layout.

Fora do editor, o botão executa o script quando é clicado:

<img width="800" alt="Ao clicar no botão What's New? na tela inicial, aparece um toast com o título e a mensagem da atualização" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/action_script_use.gif?raw=true">

> [!TIP]
> Clique com o botão direito na área do script e abra **Add Action** para ver uma lista de todas as ações. Clique com o botão direito em uma ação nessa lista para adicioná-la aos favoritos; assim, ela aparecerá no topo.

# Onde Você Pode Usar Scripts de Ação

| Onde | Executado quando | Onde editar |
|---|---|---|
| [Botão](/elements#button) | O botão é clicado. | Clique com o botão direito no botão -> **Edit Action Script** |
| [Controle deslizante](/elements#slider) | O valor do controle deslizante muda. `$$value` é o novo valor. | Clique com o botão direito no controle deslizante -> **Edit Action Script** |
| [Caixa de seleção](/elements#checkbox) | A caixa é marcada ou desmarcada. `$$value` é seu novo estado: `true` ou `false`. | Clique com o botão direito na caixa de seleção -> **Edit Action Script** |
| [Ticker](/elements#ticker) | Conforme indicado em **Tick Mode**: repetidamente, uma vez por sessão de jogo ou uma vez quando o menu é carregado. | Clique com o botão direito no ticker -> **Edit Action Script** |
| Abertura de um menu | O menu do layout é aberto. | Clique com o botão direito no fundo do editor -> **Edit 'Open Screen' Action Script** |
| Fechamento de um menu | O menu do layout é fechado. | Clique com o botão direito no fundo do editor -> **Edit 'Close Screen' Action Script** |
| [Listeners](/listeners) | O evento correspondente acontece, como o pressionamento de uma tecla ou uma mensagem no chat. | **barra de menus -> Customization -> Manage Listeners** |
| [Agendadores](/schedulers) | No horário definido, mesmo quando nenhum menu está aberto. | **barra de menus -> Customization -> Manage Schedulers** |

Os scripts de abertura e fechamento também ficam no menu **Layout -> Layout Properties** do editor.

# O Editor de Scripts

- As ações são executadas de cima para baixo. Os itens dentro de uma instrução ou pasta ficam recuados abaixo dela.
- Novos itens são adicionados abaixo do item selecionado. Se uma instrução ou pasta estiver selecionada, eles são adicionados no início dela.
- Clique duas vezes em um valor para editá-lo diretamente na lista. Valores que exibem um resumo curto abrem a janela correspondente.
- Arraste os itens para movê-los. Cadeias IF, loops e pastas podem ser recolhidos pelo pequeno controle à frente deles. Isso altera apenas a visualização.
- A barra à direita mostra um mapa do script inteiro. Clique nela para ir até uma parte do script.
- Clique com o botão direito na área do script para acessar as demais opções, como adicionar instruções e **Export Action Script for AI** (consulte [Exportar para IA](/export-for-ai)).
- **Cancel** ou fechar a janela descarta as alterações. Se houver alterações, o editor perguntará antes.

## Atalhos

No macOS, `Ctrl` corresponde a `Cmd`.

| Atalho | O que faz |
|---|---|
| `A` | Abre o seletor de ações. |
| `Enter` | Edita o item selecionado. |
| `Delete` | Exclui o item selecionado. |
| `Up` / `Down` | Seleciona o item acima ou abaixo. |
| `Shift + Up` / `Shift + Down` | Move o item selecionado para cima ou para baixo. |
| `Ctrl + C` / `Ctrl + V` | Copia e cola uma ação. Instruções e blocos não podem ser copiados. |
| `Ctrl + Z` | Desfaz. |
| `Ctrl + Y` ou `Ctrl + Shift + Z` | Refaz. |
| `Ctrl + S` | Salva o script e fecha o editor, como **Done**. |

# Instruções

As instruções determinam quais ações são executadas e com que frequência. Adicione-as clicando com o botão direito na área do script.

## If, Else-If e Else

**Add IF Statement** solicita [requisitos](/conditions). As ações dentro do IF só são executadas quando eles são atendidos.

Clique com o botão direito em um IF para adicionar itens à cadeia:

- **Append ELSE-IF Statement**: verifica os próprios requisitos quando o IF acima não é executado.
- **Append ELSE Statement**: é executado quando nenhum item anterior da cadeia foi executado.

Por exemplo, um IF com **Is Layout Enabled** pode exibir um toast somente enquanto o layout de inverno estiver ativo; um ELSE pode tocar um som caso contrário.

## Loop While

**Add WHILE Loop** repete as ações enquanto os [requisitos](/conditions) forem atendidos.

Cada execução é interrompida após 3 segundos, para que um loop infinito não congele o jogo. Isso não é um temporizador: para ações que devem acontecer mais tarde ou se repetir, use [Execute Later](#execute-later), um [Ticker](/elements#ticker) ou um [Agendador](/schedulers).

## Loop For Each

**Add FOR EACH Loop** executa as ações uma vez para cada item de uma [variável de lista](/variables#text-and-list-variables), do primeiro ao último item.

- `$$list_entry` é o item atual e `$$list_index` é seu índice. O primeiro item tem índice 0.
- Ambos podem ser usados nos valores das ações e nos requisitos dentro do loop.
- Digite o nome da lista sem `$$`, como `quest_log`. Placeholders podem ser usados no nome.
- O loop lê a lista uma vez ao começar, então as ações dentro dele podem alterar a lista com segurança.
- Assim como os loops WHILE, cada execução é interrompida após 3 segundos.

Veja [Percorrer uma Lista](/variables#going-through-a-list) para conferir exemplos.

# Blocos

Os blocos alteram quando as ações são executadas ou ajudam a manter o script organizado. Adicione-os clicando com o botão direito na área do script.

## Bloco Delay Gate

**Add DELAY GATE Block** atrasa as ações por um período em milissegundos (`1000` equivale a um segundo).

- Na primeira vez que o script chega ao bloco, o temporizador é iniciado e as ações são ignoradas. O restante do script continua sendo executado imediatamente.
- Se o script chegar ao bloco novamente antes de o tempo acabar, as ações serão ignoradas outra vez.
- Depois que o tempo acabar, as ações serão executadas sempre que o script chegar ao bloco.
- Em scripts de elementos, o temporizador é reiniciado quando o menu é aberto novamente ou redimensionado.

Esse bloco é útil para [Tickers](/elements#ticker), por exemplo, para exibir algo apenas alguns segundos depois de o menu ser aberto. Ele nunca executa nada por conta própria: para isso, use Execute Later.

## Execute Later

**Add EXECUTE LATER Block** executa as ações uma vez após um intervalo em milissegundos. O restante do script continua sendo executado imediatamente.

Sempre que o script chega ao bloco, uma nova contagem regressiva começa. Isso é útil para scripts executados apenas uma vez, como ao clicar em um botão ou abrir um menu.

## Pasta

**Add Folder** agrupa ações sob um nome. Ela executa tudo o que está dentro e serve apenas para organizar scripts longos. Clique duas vezes no nome para renomeá-lo.

## Comentário

**Add Comment** adiciona uma nota para você. Não faz nada. Clique duas vezes no comentário para editá-lo.

# Como os Scripts São Executados

- As ações são executadas de cima para baixo. Se uma ação falhar, um erro será registrado no log do jogo, mas o restante do script continuará sendo executado.
- Os placeholders nos valores são substituídos pelo valor atual no momento em que a ação é executada. Assim, uma ação vê as alterações feitas pelas ações anteriores.
- Downloads, extração de arquivos ZIP e solicitações Web são concluídos em segundo plano. A próxima ação não espera por eles. Para executar ações quando terminarem, use os listeners [**On File Downloaded via Action**](/listeners#on-file-downloaded-via-action) e [**On ZIP Extracted via Action**](/listeners#on-zip-extracted-via-action), ou uma variável de resposta de [**Send HTTP Request**](#send-http-request).

# Valores das Ações

A maioria das ações precisa de um valor, como o endereço de um servidor. Valores simples são textos digitados por você. Ações com mais configurações têm uma janela própria.

## Placeholders

Os valores podem conter [placeholders](/placeholders), como o nome do jogador. Eles são substituídos quando a ação é executada:

```
/say Bem-vindo de volta, {"placeholder":"playername"}!
```

## Variáveis $$

Digite `$$` seguido do nome de uma variável para usar seu valor em uma ação ou requisito. Maiúsculas e minúsculas fazem diferença nos nomes. Isso funciona com dois tipos de variáveis:

### Suas Próprias Variáveis

Todas as variáveis criadas em **barra de menus -> Customization -> Manage Variables** podem ser usadas com `$$` e seus nomes. Uma variável chamada `coins` é `$$coins` em qualquer script. Por exemplo, **Display In Chat [Client-Side]** com este valor informa ao jogador quantas moedas ele tem:

```
&6Você tem $$coins moedas!
```

Consulte [Variáveis](/variables) para saber como criá-las e alterá-las.

### Variáveis do Script

Alguns recursos fornecem variáveis próprias ao script:

- Um [Controle deslizante](/elements#slider) fornece `$$value`, seu novo valor.
- Uma [Caixa de seleção](/elements#checkbox) fornece `$$value`, seu novo estado: `true` ou `false`.
- Um [Loop For Each](#for-each-loop) fornece `$$list_entry` e `$$list_index`.
- Cada [listener](/listeners#listener-variables) lista as variáveis que fornece, como a tecla que foi pressionada.

Essas variáveis só existem enquanto o script está sendo executado. Se uma delas tiver o mesmo nome de uma variável sua, `$$name` se refere à variável do script.

# Todas as Ações

Todas as ações disponíveis no FancyMenu, organizadas pelo que fazem.

## Telas e Menus

### Abrir Tela ou GUI Personalizada

**Identifier:** `opengui`

Abre um menu do jogo, de um mod ou uma [GUI Personalizada](/custom-guis).

**Value:** o [identificador da tela](/screen-identifiers), como `options_screen`

Maiúsculas e minúsculas fazem diferença. Alguns menus de mods não podem ser abertos dessa forma. Nesse caso, use [**Mimic Vanilla/Mod Button**](#mimic-vanillamod-button) em um botão que os abra.

### Fechar Tela

**Identifier:** `closegui`

Fecha o menu aberto. Fora dos mundos, a tela inicial é aberta.

**Value:** nenhum

### Atualizar Tela

**Identifier:** `update_screen`

Reconstrói o menu aberto, como acontece ao redimensionar a janela. Útil depois de alterar a escala da GUI ou outras opções.

**Value:** nenhum

### Voltar à Tela Anterior

**Identifier:** `back_to_last_screen`

Volta ao menu que estava aberto antes. No caso de uma [GUI Personalizada](/custom-guis), volta ao menu de onde ela foi aberta.

**Value:** nenhum

### Exibir Toast

**Identifier:** `show_toast`

Exibe uma notificação toast no canto superior direito, configurada na janela da ação:

- **Toast Width**: de 120 a 320 pixels.
- **Duration (ms)**: por quanto tempo ela fica visível, de 1 segundo (`1000`) a 10 minutos.
- **Title** e **Message**: texto com [códigos de formatação](/text-formatting#minecraft-text-formatting) ou JSON de componente de texto do Minecraft.
- **Icon Texture Source** e **Background Texture Source**: [imagens](/resources) opcionais. Os ícones ficam melhores em 20x20 pixels; os planos de fundo devem ter 32 pixels de altura e a mesma largura do toast.

### Simular Botão do Vanilla/Mod

**Identifier:** `mimicbutton`

Clica em um botão do jogo ou de um mod como se o jogador tivesse clicado nele.

**Value:** o [localizador de widget](/widget-locators) do botão, como `title_screen:mc_titlescreen_options_button`

Para obtê-lo, clique com o botão direito no botão no editor e selecione **Copy Widget Locator**.

## Layouts e Elementos

### Alternar Layout

**Identifier:** `toggle_layout`

Desativa um layout se estiver ativo e o ativa se estiver desativado.

**Value:** o nome do layout, sem `.txt`, como `winter_title_screen`

### Ativar Layout

**Identifier:** `enable_layout`

Ativa um layout.

**Value:** o nome do layout, sem `.txt`

### Desativar Layout

**Identifier:** `disable_layout`

Desativa um layout.

**Value:** o nome do layout, sem `.txt`

As três ações de layout salvam a alteração e atualizam o menu aberto imediatamente. Maiúsculas e minúsculas fazem diferença no nome.

### Alternar Animador de Elemento

**Identifier:** `toggle_element_animator`

Ativa um [Animador de Elemento](/element-animator) se estiver desativado e o desativa se estiver ativo. A animação começa do início. O estado é salvo.

**Value:** o identificador do Animador de Elemento

### Ativar Animador de Elemento

**Identifier:** `enable_element_animator`

Ativa um [Animador de Elemento](/element-animator). Se estava desativado, a animação começa do início.

**Value:** o identificador do Animador de Elemento

### Desativar Animador de Elemento

**Identifier:** `disable_element_animator`

Desativa um [Animador de Elemento](/element-animator) e reinicia sua animação.

**Value:** o identificador do Animador de Elemento

### Reiniciar Animador de Elemento

**Identifier:** `reset_element_animator`

Reinicia a animação de um [Animador de Elemento](/element-animator) sem ativá-lo nem desativá-lo.

**Value:** o identificador do Animador de Elemento

### Definir Valor do Campo de Entrada de Texto

**Identifier:** `set_text_input_field_value`

Define o texto de um [Campo de Entrada de Texto](/elements#text-input-field), do FancyMenu ou do jogo.

**Value:** `element_identifier|||text|||force`

Se `force` estiver definido como `true`, o texto também será alterado quando o campo estiver desativado (inativo).

### Rolar um Elemento

**Identifier:** `scroll_scroll_area`

Rola uma [Área Rolável](/scrollable-areas) ou um elemento de [Texto](/elements#text), configurado na janela da ação:

- **Identifier of the Element to Scroll**: a área ou o elemento de Texto a ser rolado.
- **Scroll To**:
  - **Start** ou **End**.
  - **Position**: **Horizontal Position** e **Vertical Position** em pixels. Deixe um deles vazio para mantê-lo como está.
  - **Element** (somente áreas): rola até que o elemento com o **Identifier of the Element to Scroll To** fique no início.
  - **Line Number** (somente textos): a primeira linha é `1`.
  - **Line with Text** (somente textos): a primeira linha que contém o **Text in the Line**. Maiúsculas e minúsculas não fazem diferença.
- **Glide There**: rola suavemente até o destino, em vez de pular. A rolagem suave precisa estar ativada para o elemento.

Não faz nada se o elemento não existir.

## Áudio e Vídeo

### Próxima Faixa

**Identifier:** `audio_next_track`

Avança para a próxima faixa de um [elemento de Áudio](/elements#audio).

**Value:** o identificador do elemento de Áudio, como `menu_music`

### Faixa Anterior

**Identifier:** `audio_previous_track`

Volta à faixa anterior de um [elemento de Áudio](/elements#audio).

**Value:** o identificador do elemento de Áudio

### Definir Volume do Áudio

**Identifier:** `set_audio_element_volume`

Define o volume de um [elemento de Áudio](/elements#audio), de `0.0` (0%) a `1.0` (100%).

**Value:** `element_identifier:volume`, como `menu_music:0.5`

### Alternar Reprodução/Pausa da Faixa

**Identifier:** `audio_toggle_play`

Pausa um [elemento de Áudio](/elements#audio) em reprodução ou reproduz um que esteja pausado.

**Value:** o identificador do elemento de Áudio

### Reproduzir Áudio

**Identifier:** `play_audio`

Reproduz um arquivo de áudio uma vez, configurado na janela da ação: **Audio Source**, **Sound Channel** e **Base Volume** (até 100%).

- O FancyMenu aguarda até dez segundos para o áudio carregar.
- Não funciona em um [Ticker](/elements#ticker) executado em segundo plano (assíncrono). Nesse caso, o FancyMenu exibe um erro.

[**Stop All Action Audios**](#stop-all-action-audios) interrompe os áudios iniciados por esta ação.

### Parar Todos os Áudios de Ações

**Identifier:** `stop_all_action_audios`

Interrompe todos os áudios iniciados por [**Play Audio**](#play-audio). Elementos de áudio, sons de menu e sons de botão continuam tocando.

**Value:** nenhum

### Definir Volume do Elemento de Vídeo

**Identifier:** `set_video_element_volume`

Define o volume de um [elemento de Vídeo](/video), de `0.0` (0%) a `1.0` (100%).

**Value:** `video_element_identifier:volume`

### Definir Tempo de Reprodução do Elemento de Vídeo

**Identifier:** `set_video_element_play_time`

Avança para um determinado instante de um [elemento de Vídeo](/video), em milissegundos.

**Value:** `video_element_identifier:time_in_ms`, como `intro_video:30000`

### Alternar Estado de Pausa do Elemento de Vídeo

**Identifier:** `toggle_video_element_pause_state`

Pausa um [elemento de Vídeo](/video) em reprodução ou reproduz um que esteja pausado.

**Value:** o identificador do elemento de Vídeo

### Definir Volume do Plano de Fundo de Vídeo

**Identifier:** `set_video_menu_background_volume`

Define o volume de um [plano de fundo de menu em vídeo](/video), de `0.0` (0%) a `1.0` (100%).

**Value:** `background_identifier:volume`

> [!NOTE]
> Para obter o identificador de um plano de fundo de menu, clique com o botão direito no fundo do editor e selecione **Copy Background Identifier**.

### Definir Tempo de Reprodução do Plano de Fundo de Vídeo

**Identifier:** `set_video_menu_background_play_time`

Avança para um determinado instante de um [plano de fundo de menu em vídeo](/video), em milissegundos.

**Value:** `background_identifier:time_in_ms`

### Alternar Estado de Pausa do Plano de Fundo de Vídeo

**Identifier:** `toggle_video_menu_background_pause_state`

Pausa um [plano de fundo de menu em vídeo](/video) em reprodução ou reproduz um que esteja pausado.

**Value:** o identificador do plano de fundo do menu

## Mundos e Servidores

### Entrar em um Servidor

**Identifier:** `joinserver`

Conecta-se a um servidor de Minecraft.

**Value:** `address` ou `address:port`, como `play.example.net`

Se nenhuma porta for especificada, será usada a porta `25565`. Se um mundo ou servidor estiver carregado, a ação exibirá um erro. Servidores que não estiverem na lista de servidores serão adicionados a ela.

### Entrar em um Mundo

**Identifier:** `loadworld`

Carrega um mundo de um jogador.

**Value:** o nome da pasta do mundo em `saves`, como `Survival Island`

Não faz nada se o mundo não existir. Se um mundo ou servidor estiver carregado, a ação exibirá um erro.

### Entrar no Último Mundo/Servidor

**Identifier:** `join_last_world`

Carrega o mundo ou entra no servidor que o jogador acessou por último.

**Value:** nenhum

Se um mundo ou servidor estiver carregado, a ação exibirá um erro. Um servidor que não estiver na lista de servidores será adicionado a ela.

### Sair do Mundo ou Servidor

**Identifier:** `disconnect_server_or_world`

Sai do mundo ou servidor e abre um menu.

**Value:** o [identificador da tela](/screen-identifiers) do menu a ser aberto, como `title_screen`

Só funciona quando há um mundo carregado. [GUIs Personalizadas](/custom-guis) também podem ser usadas. Se não for possível abrir o menu, a tela inicial será aberta.

## Chat e Comandos

### Enviar Mensagem no Chat/Comando

**Identifier:** `sendmessage`

Envia uma mensagem no chat ou executa um comando, como se o jogador tivesse digitado.

**Value:** a mensagem ou um comando com `/`, como `/spawn`

### Executar Comando como Servidor Integrado

**Identifier:** `execute_command_as_integrated_server`

Executa um comando no modo para um jogador como servidor, independentemente das permissões do jogador ou da configuração de trapaças.

**Value:** o comando, como `/give @p minecraft:diamond 1`

> [!WARNING]
> Só funciona no modo para um jogador quando o mundo não está aberto para LAN. Em qualquer outra situação, não faz nada.

### Colar no Chat

**Identifier:** `paste_to_chat`

Insere texto no campo de entrada do chat enquanto um mundo está carregado. Se o chat não estiver aberto, ele será aberto com o texto.

**Value:** `true:text` adiciona o texto ao que já foi digitado; `false:text` substitui o texto existente

### Exibir no Chat [Apenas no Cliente]

**Identifier:** `display_in_chat_client_side`

Exibe uma mensagem no chat que só este jogador vê. Nada é enviado ao servidor.

**Value:** o texto com [códigos de formatação](/text-formatting#minecraft-text-formatting) ou em JSON de componente de texto do Minecraft, como `&aBem-vindo de volta!`

Não faz nada se nenhum mundo estiver carregado.

## Variáveis e Listas

### Definir Valor de Variável (Variável do FM)

**Identifier:** `set_variable`

Define uma [variável](/variables).

**Value:** `variable_name:value`, como `coins:100`

- Apenas o primeiro `:` separa o nome do valor.
- [Variáveis de lista](/variables#text-and-list-variables) continuam sendo listas: um array JSON como `["a","b"]` se torna os itens da lista; qualquer outro texto se torna o único item; e um texto vazio esvazia a lista.

### Excluir Variável (Variável do FM)

**Identifier:** `delete_variable`

Exclui completamente uma [variável](/variables). As demais variáveis são mantidas. Para apenas esvaziá-la, use [**Definir Valor de Variável (Variável do FM)**](#set-variable-value-fm-variable).

**Value:** o nome da variável

### Limpar Todas as Variáveis (Variável do FM)

**Identifier:** `clear_variables`

Exclui todas as [variáveis](/variables), tanto de texto quanto de lista.

**Value:** nenhum

### Adicionar à Lista (Variável do FM)

**Identifier:** `add_to_list`

Adiciona um item a uma [variável de lista](/variables#list-actions).

- **List Variable**: o nome da lista. Se ainda não houver uma variável com esse nome, a ação criará a lista.
- **New Entry**: o texto do item.
- **Index (Optional)**: onde o item será inserido. Se ficar vazio, ele será adicionado ao final. Os itens a partir dessa posição serão deslocados uma posição para trás.
- **Skip If Already in List**: não adiciona nada se a lista já tiver um item com o mesmo texto. **Ignore Case** faz com que `Apple` corresponda a `apple`.

### Definir Item da Lista (Variável do FM)

**Identifier:** `set_list_entry`

Substitui o item no **Index** de uma [variável de lista](/variables#list-actions) pelo **New Value**. Não faz nada se não houver um item nessa posição.

### Remover da Lista (Variável do FM)

**Identifier:** `remove_from_list`

Remove itens de uma [variável de lista](/variables#list-actions). **Remove** permite escolher quais itens remover:

- **Entry at Index**: o item em um índice específico.
- **First Match**: o primeiro item que corresponder exatamente a **Value to Remove**.
- **All Matches**: todos os itens correspondentes.

**Ignore Case** faz com que `Apple` corresponda a `apple`.

### Limpar Lista (Variável do FM)

**Identifier:** `clear_list`

Remove todos os itens de uma [variável de lista](/variables#list-actions). A lista vazia é mantida.

### Definir Lista (Variável do FM)

**Identifier:** `set_list`

Substitui todos os itens de uma [variável de lista](/variables#list-actions). **Entries From** permite escolher de onde eles vêm:

- **Split Text**: divide o **Text to Split** pelo **Separator**, como `,`. Se o separador ficar vazio, o texto será dividido nas quebras de linha. **Trim Entries** remove espaços no início e no fim dos itens; **Skip Empty Entries** ignora os itens vazios.
- **JSON Array**: usa os itens de um array como `["Diamonds","Emeralds"]`, ou `$$other_list` para copiar outra lista. Qualquer outro texto se torna o único item, e um texto vazio esvazia a lista.

A janela mostra uma prévia dos itens.

### Organizar Lista (Variável do FM)

**Identifier:** `arrange_list`

Altera a ordem dos itens de uma [variável de lista](/variables#list-actions). **Arrangement**:

- **Sort A–Z** e **Sort Z–A**: organiza em ordem alfabética.
- **Numbers, Smallest First** e **Numbers, Biggest First**: organiza por valor numérico. Itens que não são números vão para o final.
- **Reverse Order**: o último item passa a ser o primeiro.
- **Shuffle**: organiza em ordem aleatória.
- **Remove Duplicates**: mantém apenas a primeira ocorrência de cada valor.

Em todas as ações de lista, o primeiro item tem índice `0` e `-1` é o índice do último. O nome da lista pode conter placeholders; se tiver `$$` no início, a ação usa o valor dessa variável como nome da lista. Variáveis de texto que tenham um valor permanecem como estão, e a ação registra um aviso no log do jogo.

## Web e Rede

### Abrir URL no Navegador

**Identifier:** `openlink`

Abre um site no navegador padrão ou uma nova mensagem de e-mail no aplicativo de e-mail padrão, sem pedir confirmação.

**Value:** o link, como `https://discord.gg/example`

- Links de sites começam com `https://` ou `http://`.
- Links de e-mail começam com `mailto:` e podem preencher `to`, `cc`, `bcc`, `subject` e `body`, como `mailto:feedback@example.com?subject=Modpack%20Feedback`. `%20` representa um espaço.

Use apenas links em que você confia.

### Enviar Solicitação HTTP

**Identifier:** `send_http_request`

Envia uma solicitação Web em segundo plano. A resposta pode ser registrada no log do jogo ou armazenada em uma variável.

| Configuração | O que faz |
|---|---|
| URL | O endereço HTTP ou HTTPS. |
| Method | `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD` ou `OPTIONS`. |
| Body | Os dados a enviar. Não é enviado com `GET` nem `HEAD`. |
| Content type | O `Content-Type` do corpo da solicitação, como `application/json`. |
| Timeout | Quantos segundos aguardar pela conexão e pela resposta. |
| Log response | Registra a resposta no log do jogo. |
| Response variable | Armazena a resposta nesta variável quando ela chegar. |
| Single-line response | Remove as quebras de linha da resposta antes de armazená-la. |
| Authentication | Nenhuma, Basic, Bearer ou chave de API. |
| Headers | Cabeçalhos adicionais da solicitação. |

A próxima ação não espera pela resposta. Respostas de erro também são registradas e armazenadas. Não inclua senhas nem tokens de acesso na ação: qualquer pessoa com acesso ao layout pode lê-los.

### Enviar Dados do FM para o Servidor

**Identifier:** `send_fm_data_to_server`

Envia [Dados do FM](/fm-data) ao servidor, que também precisa ter o FancyMenu.

**Value:** `data_identifier||data`

### Conectar a um Servidor Remoto

**Identifier:** `connect_to_remote_server`

Conecta-se a um servidor remoto ou usa a conexão que já estiver aberta.

**Value:** o endereço do servidor, como `wss://example.com/ws`

Consulte [Comunicação com Servidor Remoto](/remote-server-communication#url-modes) para ver os endereços compatíveis.

### Enviar Dados para um Servidor Remoto

**Identifier:** `send_data_to_remote_server`

Envia texto a um servidor remoto e, se necessário, conecta-se a ele primeiro.

**Value:** `server_address||data`

### Fechar Conexão com Servidor Remoto

**Identifier:** `close_remote_server_connection`

Fecha uma conexão com um servidor remoto.

**Value:** o ID da solicitação, geralmente `$$request_id` de [**On Remote Server Connected**](/listeners#on-remote-server-connected)

### Fechar Todas as Conexões com Servidores Remotos

**Identifier:** `close_all_remote_server_connections`

Fecha todas as conexões com servidores remotos abertas pelo FancyMenu.

**Value:** nenhum

## Arquivos

As ações de arquivo só funcionam dentro da pasta do jogo (pasta da instância). Caminhos que começam com `.minecraft/` usam a pasta `.minecraft` padrão, que pode ser diferente.

Para proteger os computadores dos jogadores:

- As ações de arquivo só criam arquivos de dados, como configurações, imagens, arquivos de áudio e textos.
- Na pasta `mods`, as ações de arquivo só podem renomear arquivos.
- Arquivos do launcher e da própria instalação do Minecraft podem ser lidos, mas não alterados.
- Algumas pastas do launcher e do carregador de mods não podem ser acessadas.

Quando o FancyMenu bloqueia uma ação, ele exibe um aviso ao jogador informando o que foi bloqueado e por quê.

### Criar Arquivo no Diretório do Jogo

**Identifier:** `create_file_in_game_dir`

Cria um arquivo vazio. Pastas inexistentes também são criadas. Um arquivo já existente permanece como está.

**Value:** o caminho do arquivo, como `config/mymodpack/first_start.txt`

### Excluir Arquivo/Pasta no Diretório do Jogo

**Identifier:** `delete_file_in_game_dir`

Exclui um arquivo ou uma pasta e tudo o que estiver nela.

**Value:** o caminho, como `config/mymodpack/cache.txt`

Com `*` no final, como em `config/downloads/*`, exclui todos os arquivos diretamente nessa pasta, mas mantém a pasta e as pastas dentro dela.

### Copiar Arquivo/Pasta no Diretório do Jogo

**Identifier:** `copy_file_in_game_dir`

Copia um arquivo ou uma pasta e tudo o que estiver nela.

**Value:** `source||destination`, como `config/presets/default.json||config/mymod/settings.json`

- Com `*` no final da origem, como em `config/presets/*||config/mymod/`, copia todos os arquivos diretamente nessa pasta, mas não as pastas. Nesse caso, o destino é uma pasta e será criado se necessário.
- Nada é sobrescrito: se o destino já existir, a ação falhará.

### Mover Arquivo/Pasta no Diretório do Jogo

**Identifier:** `move_file_in_game_dir`

Move um arquivo ou uma pasta e tudo o que estiver nela.

**Value:** `source||destination`

O `*` no final da origem funciona como em [**Copiar Arquivo/Pasta no Diretório do Jogo**](#copy-filefolder-in-game-directory). Nada é sobrescrito.

### Renomear Arquivo/Pasta no Diretório do Jogo

**Identifier:** `rename_file_in_game_dir`

Renomeia um arquivo ou uma pasta. A ação falha se já existir algo com o novo nome.

**Value:** `path||new_name`, como `config/mymod/old_name.txt||new_name.txt`

Para desativar um mod, adicione `.disabled` ao final do nome do arquivo:

```
mods/examplemod-1.0.jar||examplemod-1.0.jar.disabled
```

### Baixar Arquivo para o Diretório do Jogo

**Identifier:** `download_file_to_game_dir`

Baixa um arquivo para uma pasta em segundo plano.

**Value:** `url||target_folder`, como `https://example.com/pack.zip||downloads`

- A segunda parte é uma pasta, não o nome de um arquivo. O FancyMenu obtém o nome do download ou do link.
- Um arquivo com o mesmo nome será sobrescrito.
- [**On File Downloaded via Action**](/listeners#on-file-downloaded-via-action) é executado quando o download termina ou falha. Se der certo, `$$target_file_path` contém o caminho do arquivo salvo.

### Extrair Arquivo ZIP no Diretório do Jogo

**Identifier:** `extract_zip_file_in_game_dir`

Extrai um arquivo ZIP para uma pasta em segundo plano.

**Value:** `zip_path||target_folder`, como `downloads/pack.zip||resourcepacks/MyPack`

Arquivos com o mesmo nome são substituídos, e nenhuma pasta extra com o nome do ZIP é criada. [**On ZIP Extracted via Action**](/listeners#on-zip-extracted-via-action) é executado quando a extração termina. Extraia apenas arquivos ZIP em que você confia.

### Abrir Arquivo/Pasta no Diretório do Jogo

**Identifier:** `open_file_folder_in_game_dir`

Abre uma pasta no gerenciador de arquivos ou um arquivo no programa associado pelo sistema.

**Value:** o caminho, como `screenshots`

Abre pastas e os seguintes tipos de arquivo:

| Tipo | Extensões |
|---|---|
| Imagens | `png`, `apng`, `jpg`, `jpeg`, `jpe`, `jfif`, `gif`, `bmp`, `webp`, `tif`, `tiff`, `ico`, `avif`, `heic`, `heif`, `tga` |
| Áudio | `mp3`, `ogg`, `oga`, `opus`, `wav`, `flac`, `m4a`, `aac`, `aif`, `aiff`, `mid`, `midi` |
| Vídeo | `mp4`, `m4v`, `webm`, `mkv`, `mov`, `avi`, `ogv`, `mpg`, `mpeg` |
| Textos e configurações | `txt`, `log`, `json`, `json5`, `jsonc`, `md`, `toml`, `yml`, `yaml`, `properties`, `cfg`, `conf`, `ini`, `mcmeta`, `lang`, `snbt`, `mcfunction`, `fsh`, `vsh`, `glsl` |

Durante 10 segundos após a abertura, as ações de arquivo não podem alterar, mover nem excluir o item aberto ou as pastas onde ele está.

### Gravar em Arquivo no Diretório do Jogo

**Identifier:** `write_file_in_game_dir`

Grava texto em um arquivo. O arquivo e suas pastas são criados se necessário.

**Value:** `path|||text|||append`, como `config/mymodpack/log.txt|||Entrou no servidor\n|||true`

`\n` inicia uma nova linha. Se `append` estiver definido como `true`, o texto será adicionado ao final do arquivo; se estiver definido como `false`, o conteúdo será substituído.

### Selecionar Arquivo do Sistema

**Identifier:** `select_file_to_game_dir`

Abre o seletor de arquivos do sistema e copia o arquivo selecionado para a pasta do jogo.

**Value:** `target_path|||filter_name|||extensions|||overwrite`, como `config/fancymenu/assets/background.png|||Images|||png;jpg|||true`

- `target_path` é o caminho completo da cópia, incluindo o nome do arquivo.
- Separe as extensões com `;` ou `,`. Se não informar extensões, será possível selecionar qualquer arquivo.
- Se `overwrite` estiver definido como `false`, a ação falhará se o arquivo já existir.

[**On File Selected**](/listeners#on-file-selected) é executado quando o arquivo é copiado, o seletor é cancelado ou ocorre uma falha.

## Jogo e FancyMenu

### Sair do Minecraft

**Identifier:** `quitgame`

Fecha o jogo.

**Value:** nenhum

### Definir Opção do Minecraft

**Identifier:** `edit_minecraft_option`

Altera uma opção do Minecraft, como a distância de renderização ou a escala da GUI.

**Value:** `option_name:value`, como `renderDistance:12`

Consulte [Opções do Minecraft](/minecraft-options) para ver os nomes das opções.

### Simular Tecla

**Identifier:** `mimic_keybind`

Pressiona uma tecla vinculada do Minecraft, como pular ou agachar, e pode mantê-la pressionada.

**Value:** `keybind|||hold|||duration_ms`, como `key.jump|||false|||1000`

| Parte | O que é |
|---|---|
| `keybind` | O ID da tecla vinculada, como `key.jump` ou `key.sneak`. |
| `hold` | `true` mantém a tecla pressionada; `false` pressiona uma vez. |
| `duration_ms` | Por quanto tempo a tecla fica pressionada, em milissegundos. O padrão é `1000`. |

### Gerenciar Pacote de Recursos

**Identifier:** `manage_resource_pack`

Ativa ou desativa um pacote de recursos, conforme as opções configuradas na janela da ação:

- **Target Resource Pack**: o nome do pacote, como aparece na tela Pacotes de Recursos. Maiúsculas e minúsculas não fazem diferença.
- **Action Mode**: **Enable**, **Disable** ou **Toggle**.
- **Reload Resources**: recarrega os pacotes de recursos logo após a alteração. Desative esta opção para recarregá-los mais tarde, por exemplo, com [**Reload Resource Packs**](#reload-resource-packs).

Pacotes necessários para o jogo não podem ser desativados.

### Recarregar Pacotes de Recursos

**Identifier:** `reload_resource_packs`

Recarrega os pacotes de recursos, como `F3 + T`. Durante cinco segundos após o recarregamento, a ação não faz nada, impedindo recarregamentos repetidos.

**Value:** nenhum

### Recarregar FancyMenu

**Identifier:** `reloadmenu`

Recarrega os layouts, [GUIs Personalizadas](/custom-guis), [panoramas](/panoramas), [apresentações de slides](/slideshows), configurações e arquivos do FancyMenu. Os pacotes de recursos não são recarregados.

**Value:** nenhum

> [!WARNING]
> O recarregamento leva alguns instantes. Use esta ação em um botão, nunca em um [Ticker](/elements#ticker) ou [listener](/listeners) executado com frequência.

### Iniciar Agendador

**Identifier:** `start_scheduler`

Inicia um [agendador](/schedulers).

**Value:** o identificador do agendador

### Parar Agendador

**Identifier:** `stop_scheduler`

Para um [agendador](/schedulers).

**Value:** o identificador do agendador

### Copiar Texto para a Área de Transferência

**Identifier:** `copytoclipboard`

Copia texto para a área de transferência.

**Value:** o texto, como `play.example.net`

### Imprimir no Log do Jogo

**Identifier:** `print_to_log`

Escreve uma linha no log do jogo. Útil para descobrir o que um script faz.

**Value:** o texto
