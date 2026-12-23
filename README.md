# Kizuri Studio: releases

Canal oficial de versões estáveis dos aplicativos da Kizuri Studio.

Cada aplicativo tem sua própria pasta neste repositório, com o manifesto de atualização usado pelo aplicativo e o link para a versão estável mais recente. As notas de cada release trazem apenas requisitos, integridade do arquivo e instruções de instalação.

## Aplicativos

| Aplicativo | Plataforma | Download | Manifesto |
| --- | --- | --- | --- |
| Caligo Modeler | Android | [CaligoModeler.apk](https://github.com/KizuriStudio/releases/releases/download/caligo-modeler-v1.0.1/CaligoModeler.apk) | [latest.json](caligo-modeler/latest.json) |

## Manifesto de atualização

Cada pasta de aplicativo contém um `latest.json` com os campos abaixo:

- `versionCode`: código inteiro da versão.
- `versionName`: nome público da versão.
- `packageName`: identificador do aplicativo no sistema.
- `apkUrl`: endereço HTTPS do APK no GitHub.
- `sha256`: resumo SHA-256 do APK.
- `publishedAt`: data de publicação no formato `AAAA-MM-DD`.

O aplicativo lê apenas o manifesto da própria pasta e confere pacote, assinatura e integridade antes de abrir o instalador do Android.

## Licença

Software proprietário da Kizuri Studio. Todos os direitos reservados. Consulte o arquivo `LICENSE`.

Site: https://www.kizuri-studio.me/
