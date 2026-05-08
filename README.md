# ZapFile

ZapFile e um aplicativo mobile desenvolvido em React Native para selecionar arquivos no Android e envia-los para um servidor configurado por QR Code.

O app permite escanear um QR Code contendo uma URL, salvar essa configuracao localmente e escolher arquivos do dispositivo para upload.

## Funcionalidades

- Leitura de QR Code com a camera do dispositivo.
- Armazenamento local da URL lida no QR Code.
- Selecao de arquivos do armazenamento do Android.
- Upload de arquivo via requisicao multipart.
- Indicador de progresso durante o envio.
- Alertas de sucesso, erro e informacao.

## Tecnologias

- React Native 0.79.1
- React 19
- TypeScript
- React Navigation
- React Native Paper
- React Native Camera Kit
- React Native File Picker
- React Native FS
- Async Storage

## Requisitos

- Node.js 18 ou superior
- Yarn ou npm
- Android Studio com Android SDK configurado
- JDK compativel com o Android Gradle Plugin
- Dispositivo Android ou emulador

## Instalacao

Instale as dependencias do projeto:

```bash
yarn install
```

Ou, usando npm:

```bash
npm install
```

## Executando o app

Inicie o Metro Bundler:

```bash
yarn start
```

Em outro terminal, rode o app no Android:

```bash
yarn android
```

Tambem e possivel executar diretamente com o Gradle:

```bash
./gradlew assembleDebug
```

No Windows:

```powershell
.\gradlew.bat assembleDebug
```

## Gerando APK

Para gerar um APK debug:

```powershell
.\gradlew.bat assembleDebug
```

O APK sera gerado em:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Estrutura do projeto

```text
src/
  App.tsx
  components/
    dialogs/
  hooks/
  screens/
    HomeScreen.tsx
    QRCodeScanner.tsx
  types/
  utils/
app/
  src/main/
```

## Observacoes

- O projeto esta configurado para Android no root do repositorio, em vez de usar uma pasta `android/`.
- O arquivo `react-native.config.js` informa esse caminho ao React Native CLI.
- O APK debug usa uma chave de desenvolvimento e nao deve ser usado para publicacao em loja.

## Licenca

Este projeto ainda nao possui uma licenca definida.
