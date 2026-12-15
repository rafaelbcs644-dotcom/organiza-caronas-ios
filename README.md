# Organiza Caronas — app iOS nativo (Swift)

Projeto Swift/SwiftUI do aplicativo iOS específico do Organiza Caronas.
Ele abre a versão sincronizada publicada em https://organizarcaronas.netlify.app,
com ícone próprio, tela cheia, gesto de voltar e links externos (WhatsApp/mapa)
abrindo nos aplicativos do iPhone.

## O que a Apple exige

Diferente do Android, o iPhone não instala um arquivo solto como o APK.
Para gerar e instalar o app é preciso um Mac com Xcode e assinar o aplicativo:

1. **TestFlight / App Store** — conta Apple Developer paga (US$ 99/ano).
   É o caminho para instalar em vários iPhones e atualizar sem cabo.
2. **Instalação direta pelo Xcode** — com Apple ID gratuito, instala só no
   seu iPhone, mas o app expira em 7 dias e precisa reinstalar pelo Mac.

## Como gerar no Mac

1. Instale o Xcode pela App Store do Mac.
2. Instale o XcodeGen: `brew install xcodegen`
3. Nesta pasta, rode: `xcodegen generate`
4. Abra `OrganizaCaronas.xcodeproj` no Xcode.
5. Em **Signing & Capabilities**, escolha seu Apple ID/equipe.
6. Conecte o iPhone, selecione ele no topo e clique em **Run** (▶),
   ou use **Product → Archive** para enviar ao TestFlight.

Bundle ID: `br.org.mocidadecampineiro.organizacaronas`
Versão: 6.4 (64) · iOS 16 ou mais novo

## Sem Mac: gerar o IPA na nuvem e instalar pelo Windows

1. Crie um repositório no GitHub e envie esta pasta para ele.
2. No GitHub, abra **Actions → Gerar IPA do Organiza Caronas → Run workflow**.
3. Quando terminar, baixe o artefato **Organiza-Caronas-IPA** e extraia o
   arquivo `Organiza-Caronas.ipa`.
4. No Windows, instale o **SideStore** (ou AltStore) seguindo o guia oficial
   em sidestore.io, conecte o iPhone por cabo e entre com seu Apple ID gratuito.
5. No SideStore, toque em **+** e escolha o `Organiza-Caronas.ipa`.
6. No iPhone, se pedir, confie no desenvolvedor em
   **Ajustes → Geral → VPN e Gerenciamento de Dispositivo**.

Com Apple ID gratuito, o app expira em 7 dias. O SideStore renova a
assinatura pelo Wi-Fi quando o computador está ligado na mesma rede;
sem renovar, é só instalar de novo, sem perder os dados sincronizados.
