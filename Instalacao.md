# Instalação

As versões prontas ficam nas [releases](https://github.com/ZeebxTeam/zeebx-emu/releases). O
desktop tem duas interfaces: a **Qt**, que é a principal, e a do **egui**, legada. Na dúvida, baixe
a Qt.

## Qual arquivo baixar

| Sistema | Arquivo |
|---|---|
| Windows | `zeebx-standalone-qt-windows-x86_64-setup.exe` |
| Linux (Debian, Ubuntu e derivados) | `zeebx-standalone-qt-linux-x86_64.deb` |
| Linux (qualquer distribuição) | `zeebx-standalone-qt-linux-x86_64.AppImage` |
| macOS com chip da Apple (M1 ou posterior) | `zeebx-standalone-qt-macos-arm64.dmg` |
| macOS com Intel | `zeebx-standalone-qt-macos-x86_64.dmg` |
| Android | `zeebx-android-arm64-v8a.apk` |
| iOS (AltStore) | `zeebx-ios.zip` |
| RetroArch e portáteis | o core Libretro (ver [[Outras plataformas|Outras-Plataformas]]) |

Os arquivos `zeebx-standalone-egui-…` são os mesmos formatos com a interface antiga, e o
`zeebx-headless-<sistema>.zip` é o binário sem interface, para quem já tem um frontend próprio.

Num Mac com chip da Apple, use sempre o `macos-arm64`. O `macos-x86_64` roda pelo Rosetta, e os
jogos param nele ([#53](https://github.com/ZeebxTeam/zeebx-emu/issues/53)).

## Homebrew (macOS e Linux)

```bash
brew install --cask zeebxteam/tap/zeebx-qt
```

No macOS o aplicativo vai para Aplicativos e pede o macOS 13 ou mais novo. No Linux, o AppImage
vai para `~/Applications/zeebx-qt.AppImage`. A interface do egui é o cask `zeebxteam/tap/zeebx`.

## Primeira abertura no macOS

O macOS avisa que a Apple não pôde verificar o Zeebx, porque a build não é assinada pela Apple.
Para liberar, use **Ajustes do Sistema › Privacidade e Segurança › Abrir Mesmo Assim**, ou rode no
terminal, depois de arrastar o aplicativo para Aplicativos:

```bash
xattr -dr com.apple.quarantine "/Applications/Zeebx Qt.app"
```

## Atualizações

No AppImage, no instalador do Windows e no `.app` do macOS, o emulador avisa quando sai uma
versão nova e oferece **Atualizar agora**. Ele só aceita pacotes assinados pela release. Em
**Configurações › Geral › Atualizações** dá para desligar a procura ao abrir e escolher se as
versões de pré-lançamento contam.

No `.deb`, atualize baixando o arquivo novo. No Homebrew, use `brew upgrade`.
