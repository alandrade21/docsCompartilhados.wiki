## Instalação

npm i -g @ionic/cli

npm i -g @angular/cli

ionic start -> Cria a appn Cria com a pasta, então roda na raiz.

Não usa wizard. Usa Angular. Nome. Template. Angular standalone ou NgModules.

Já vem com capacitor.

ionic serve -> Inicia a app

Extensões vscode
WebNative

capacitor.config.ts -> Muda o nome da aplicação aqui

Variáveis de ambiente

ANDROID_SDK_ROOT = /home/andre/Android/Sdk

Coloca no path

$ANDROID_SDK_ROOT/tools/bin

$ANDROID_SDK_ROOT/platform-tools

$ANDROID_SDK_ROOT/emulator

$ANDROID_SDK_ROOT/build-tools/<version>

(export PATH=$PATH:$ANDROID_SDK_ROOT/tools/bin)

Tb precisa da JAVA_HOME (17?) -> usa /home/andre/opt/android-studio/jbr/ -> Vem na instalação do android studio.

Coloca JAVA_HOME/bin no path.

export CAPACITOR_ANDROID_STUDIO_PATH=/home/andre/opt/android-studio/bin/studio.sh

gerajndo aplicação android

ionic build -> comando que builda a aplicação como se fosse rodar na web. O conteúdo para na pasta www no mesmo nível da src.

ionic cap add android -> usa o capacitor para transformar a aplicação web numa aplicação android. O resultado para na pasta android, no mesmo nível de scr.

ionic cap open android -> abre a aplicação gerada no android studio. Com isso pode rodar a aplicação no emulador ou no dispositivo físico (habilitar usb debugging no android).

ionic cap run android -l --external --> Live reload no emulador do android studio