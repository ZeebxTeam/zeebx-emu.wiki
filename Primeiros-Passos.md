# Primeiros passos

## Os jogos

O Zeebx **não distribui jogos**. Coloque os seus numa pasta e aponte para ela em
**Configurações › Geral › Pasta de ROMs**. A pasta pode ter um diretório por título ou os
próprios arquivos `.mod`. Arquivos `.zip` também servem: o emulador extrai para um cache e escolhe
o `.mod` certo sozinho.

## A biblioteca

A janela principal mostra os jogos encontrados. Em **Configurações › Geral › Exibição da
biblioteca** há dois modos:

- **Grade**: todos os jogos à vista
- **Slider**: um jogo por vez, como na Z-Wheel, com o rolo de logos em cima, a caixa no meio e a
  descrição embaixo

A biblioteca também se navega pelo controle:

| Controle | Teclado | O que faz |
|---|---|---|
| Direcional | Setas | escolhe o jogo |
| Botão 1 | Enter | abre o jogo |
| Botão 2 (X) | — | configurações só deste jogo |
| Botão 3 (Y) | — | detalhes do jogo (ClassID, ID do módulo, arquivo, tamanho) |
| HOME | — | abre a Z-Wheel |

Com o mouse, clique com o botão direito num jogo para ver as mesmas opções.

## A Z-Wheel

A Z-Wheel é o menu do console de verdade. Se você tiver o pacote dela (`.zip`, `.mod` ou a
pasta), aponte para ele em **Configurações › Geral › Z-Wheel**, ou use **Detectar**. Ela passa a
abrir pelo botão da barra de cima e empresta à biblioteca as capas, os nomes oficiais e as
descrições dos jogos.

## Jogando

Na janela do jogo:

| Tecla | O que faz |
|---|---|
| Esc | fecha o jogo (pergunta antes; o progresso não salvo se perde) |
| P | pausa |
| F11 ou Alt+Enter | tela cheia |
| F9 | screenshot |
| F10 | fast-forward |
| F8 | rewind (precisa ser ligado na aba Velocidade) |

Os atalhos se trocam na aba **Atalhos** das configurações. Os controles do jogo estão em
[[Controles e Boomerang|Controles-e-Boomerang]].

## Onde ficam as configurações e os saves

| Sistema | Pasta |
|---|---|
| Windows | `%APPDATA%\Zeebx` |
| macOS | `~/Library/Application Support/Zeebx` |
| Linux | `~/.config/zeebx` |

O progresso dos jogos fica na subpasta `saves`. O **Gerenciador de saves** da interface lista o
que cada jogo gravou e deixa apagar. O item **Aparelho** é o armazenamento que os jogos
compartilham: o Zeeboids guarda os bonecos ali, e o Zeebo F.C. os lê de lá.
