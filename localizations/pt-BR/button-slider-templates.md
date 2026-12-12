---
title: Modelos de botões e controles deslizantes
description: >-
  Aplique a textura, os sons e o estilo dos rótulos de um botão de modelo a
  todos os botões ou controles deslizantes de uma tela.
sourceBlobSha: dcecf1f4b8ed8fd276d04cbd060f308c22ea655e
---

# Modelos de botões e controles deslizantes

Um modelo é um [elemento Botão](/elements#button) que aplica sua aparência a todos os outros botões ou a todos os controles deslizantes da tela, tanto os nativos quanto os personalizados. Altere o modelo e todos eles serão alterados junto com ele.

> [!TIP]
> Para manter a mesma aparência em todos os menus do jogo, use [Personalizações globais](/global-customizations). Os modelos se aplicam a uma única tela ou a todas as telas carregadas por um [layout universal](/universal-layouts).

# Criar um modelo

1. Adicione um elemento Botão ao layout.
2. Clique nele com o botão direito, abra **Configurações do modelo** e ative **Modo de modelo**.
3. Em **Compartilhar configurações com**, selecione **Botões** ou **Controles deslizantes**.
4. Defina as texturas, os sons e as configurações de rótulo que você deseja para o modelo, como faria com qualquer outro botão. Quando **Controles deslizantes** estiver selecionado, as configurações de textura serão as dos controles deslizantes.

O modelo não aparece fora do editor, então coloque-o onde não atrapalhe. No editor, um modelo para controles deslizantes se parece com um controle deslizante.

# O que os modelos compartilham

## Sempre

- As texturas do botão (ou as texturas do controle deslizante) e suas configurações de [divisão em nove partes](/nine-slicing-and-tiling).
- Os sons de passar o cursor, tirar o cursor e clicar.

Enquanto um modelo estiver ativo, os botões usarão as texturas e os sons dele em vez dos próprios. Se o modelo não tiver texturas, os botões também não usarão as próprias texturas.

## Ao ativar

Ative estas opções em **Configurações do modelo**:

| Configuração | O que os botões recebem do modelo |
|---|---|
| **Compartilhar rótulo no modo de modelo** | **Rótulo** e **Rótulo ao passar o cursor** do modelo, além de todo o estilo do rótulo: **Alinhamento do rótulo**, **Escala do rótulo**, **Cor base do rótulo**, **Cor do rótulo ao passar o cursor**, **Sombra do rótulo** e **Sublinhar rótulo ao passar o cursor**. |
| **Compartilhar posição X no modo de modelo** e **Compartilhar posição Y no modo de modelo** | A posição do modelo. Os botões nativos só se movem quando seu **Ponto de ancoragem** é diferente de **Nativo (original)**. |
| **Compartilhar opacidade no modo de modelo** | A opacidade do modelo. |
| **Compartilhar visibilidade no modo de modelo** | A visibilidade do modelo. Os botões aparecem e desaparecem junto com ele, e as configurações de visibilidade próprias deles, como **Requisitos de carregamento**, não são consideradas. O texto de direitos autorais na tela de título permanece sempre visível. |

## Alinhamento do rótulo para todos os botões

Com **Compartilhar rótulo no modo de modelo** ativado, todos os botões também recebem o texto do modelo. Portanto, essa opção foi criada para telas em que todos os botões devem ter o mesmo texto.

Para alinhar apenas os rótulos e manter os textos de cada botão:

- Em uma tela, selecione os botões usando `Ctrl` + clique (consulte [Selecionar](/layout-editor#selecting)), clique com o botão direito em um deles e defina **Alinhamento do rótulo** uma vez para todos.
- Em todos os menus, use **Alinhamento do rótulo** em [Personalizações globais](/global-customizations#labels).

# Informações úteis

- Apenas elementos Botão podem ser modelos, mas eles funcionam com botões e controles deslizantes nativos e personalizados.
- Uma tela pode ter, ao mesmo tempo, um modelo para botões e outro para controles deslizantes. Se houver mais de um modelo do mesmo tipo, apenas um deles funcionará.
- Um modelo só funciona enquanto estiver visível. Você pode ativá-lo e desativá-lo usando [requisitos](/element-visibility).
- Um modelo com **Compartilhar visibilidade no modo de modelo** continua funcionando mesmo quando está oculto, e os botões também ficam ocultos com ele. Se você adicionar requisitos a esse tipo de modelo, poderá ocultar todos os botões da tela de uma só vez.
