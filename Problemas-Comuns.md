# Problemas comuns

## O macOS diz que o aplicativo está danificado ou não pode ser verificado

Num Mac com chip da Apple, confira se baixou o `macos-arm64`. Depois libere o aplicativo como em
[[Instalação|Instalacao#primeira-abertura-no-macos]].

## A biblioteca está vazia

Confira a **Pasta de ROMs** em **Configurações › Geral** e use **Procurar de novo** na biblioteca.
A pasta precisa ter os `.mod`, um diretório por título ou os `.zip` dos jogos.

## O jogo não responde ao direcional

Alguns jogos, como os arcades da Data East, só leem o analógico. Ligue **Direcional também no
manche** na tela de controles (ver [[Controles e Boomerang|Controles-e-Boomerang]]).

## O jogo está lento

- Ligue **Preencher o 3D na placa de vídeo** em **Configurações › Gráficos**
- Baixe a **resolução interna** e o **antialias**
- Em aparelho fraco, use **Pular quadros** em **Configurações › Velocidade**
- Com o painel de **Depuração** ligado, a porcentagem mostra a velocidade em relação ao console

## Música sem instrumentos, ou sem som de MIDI

O MIDI precisa de um banco de instrumentos `.sf2`. Escolha um em **Configurações › Áudio**, ou
ponha um na pasta `soundfonts`.

## O jogo travou ou fechou

1. Ligue **Gravar cada sessão em arquivo** em **Configurações › Depuração**
2. Repita até travar de novo
3. Abra uma issue com o `.log` da sessão (o botão ao lado da opção abre a pasta)

O roteiro completo do relato está em [[Como colaborar|Como-Colaborar]].
