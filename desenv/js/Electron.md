Documento com registros úteis para desenvolvimento na plataforma electron.

- [Electron com Angular](#electron-com-angular)
  - [Inicialização do Projeto Electron](#inicialização-do-projeto-electron)
  - [Inicialização do Projeto Angular](#inicialização-do-projeto-angular)
  - [Build de Produção](#build-de-produção)
- [Electron com Angular - OLD](#electron-com-angular---old)
- [Comandos para Compilar e Rodar](#comandos-para-compilar-e-rodar)
- [Problemas](#problemas)
- [Package.json](#packagejson)
- [Processos](#processos)
- [BrowserWindow](#browserwindow)
- [IPC](#ipc)
  - [Comunicação do Renderer para o Main](#comunicação-do-renderer-para-o-main)
  - [Comunicação do Main para o Renderer](#comunicação-do-main-para-o-renderer)
- [Unsafe Content](#unsafe-content)
- [Dialogs](#dialogs)
  - [Criação:](#criação)
  - [Pegar referência da janela no renderer](#pegar-referência-da-janela-no-renderer)
  - [Message Dialogs](#message-dialogs)
  - [Open File Dialog](#open-file-dialog)
  - [Save File Dialog](#save-file-dialog)
- [Menu](#menu)
  - [Normal](#normal)
  - [Separator](#separator)
  - [Submenu](#submenu)
  - [Check](#check)
  - [Radio](#radio)
  - [Accelerators](#accelerators)
  - [Criação e uso](#criação-e-uso)
  - [Menu de contexto](#menu-de-contexto)
- [Dicas de Estilização](#dicas-de-estilização)
- [Shell](#shell)
- [Deprecated](#deprecated)
  - [Pós Instalação](#pós-instalação)

## Electron com Angular

Depois de vários experimentos, a melhor opção foi separar o projeto Angular e o projeto Electron em dois projetos separados, com duas esteiras de build separadas. Dessa forma, o projeto Electron consome a build gerada pelo projeto Angular.

Para facilitar o processo de build, a estrutura do projeto fica assim:

```bash
- meu-projeto
  |_ meu-projeto-front
  |_ meu-projeto-back
```

`meu-projeto-front` é a raiz do projeto Angular. `meu-projeto-back` é a raiz do projeto Electron.

### Inicialização do Projeto Electron

Usa [Electron Forge](https://www.electronforge.io/) para criar um novo projeto electron.

Roda o comando abaixo dentro da pasta do projeto electron. Esse comando não cria uma nova pasta.

```bash
npx create-electron-app
```

Usa `webpack` como bundle e typescript como linguagem.

Após a criação:

- No arquivo `package.json` define uma variável de ambiente de nome `AMBIENTE` no comando `start` (usado para dev): `
  
  ```json
  "start": "AMBIENTE=DEV electron-forge start",
  ```

- No arquivo `index.ts` troca a linha com o código `mainWindow.loadURL(MAIN_WINDOW_WEBPACK_ENTRY);` pelo bloco:

  ```ts
  const ambiente = process.env.AMBIENTE || 'PROD';
  console.log('AMBIENTE:', ambiente);
  const startUrl = ambiente === 'DEV' ? MAIN_WINDOW_WEBPACK_ENTRY : 'http://localhost:4200';
  console.log('Carregando:', startUrl);
  mainWindow.loadURL(startUrl);
  ```

  Em ambiente de desenvolvimento o Electron carregará a app Angular de localhost:4200.

### Inicialização do Projeto Angular

```bash
ng new meu-projeto \
  --style=scss \
  --routing \
  --skip-tests \
  --strict \
  --standalone
```

O `ng new` vai perguntar o formato de stylesheet. Dê preferência para SCSS. Pode usar a opção `--style=scss`. Também vai perguntar se quer usar rotas `--routing`.

Para não gerar testes, use `--skip-tests`.

Ative o modo strict com `--strict`.

Ative o modo standalone (sem modules) com `--standalone`.

### Build de Produção

Build do angular na pasta dist

index.ts

```ts
const startUrl = process.env.ELECTRON_START_URL || 
                 `file://${path.join(__dirname, 
                 '../tainted-tools-front/dist/tainted-tools-front/index.html')}`;
mainWindow.loadURL(startUrl);
```

## Electron com Angular - OLD

No index html coloca `./` como base href, ao invés de `/`.

Instala o electron no projeto

```bash
npm install electron --save-dev
```

Cria o arquivo `main.js` na raiz do projeto. Qdo for carregar o `index.html` usa:

```typescript
const mainWindow = new BrowserWindow({});
 mainWindow.loadURL(`file://${__dirname}/dist/<nome do projeto>/index.html`);
```

Para mais detalhes, veja o meu projeto [angular-electron-boilerplate](https://github.com/alandrade21/angular-electron-boilerplate).

## Comandos para Compilar e Rodar

No arquivo `package.json`:

* Cria uma entrada `"main": "main.js"` logo abaixo de `"version"`.

* Na seção de scripts cria dois scripts:

```json
"electron": "electron ."
"electron-build": "ng build && electron ."
```

Para mais detalhes, veja o meu projeto [angular-electron-boilerplate](https://github.com/alandrade21/angular-electron-boilerplate).

## Problemas

Com Angular 6, referenciando o electron dentro do angular, acontece um problema que não é possível referenciar as bibliotecas nativas do node. A solução:

* Em `index.html`, coloque o seguinte código:

```html
<script>
  var electron = require('electron');
</script>
```

## Package.json

Package,json tem 3 elementos obrigatórios: name (sem espaços), version e main (caminho para `main.js` relativo ao package.json).

## Processos

O processo principal (Main Process) é o que carrega o electron e dispara a janela principal.

O processo de renderer (Renderer Process) é criado para cada janela aberta (browser window), e é responsável por rodar o app web embarcado no electron.

## BrowserWindow

Propriedades para criação:

```typescript
{ width: ,
  height: ,
  minWidth: ,
  minHeight: ,
  maxWidth: ,
  maxHeight: ,   // --> (todos acima aceitam números ou porcentagens)
  resizeable: ,
  movable: ,
  minimizable: ,
  closable: ,
  focusable: ,
  fullscreenable: , // --> (todos booleanos, alguns não são implementados em linux)
  icon: path.join(_dirname, 'myapp.png'),
  title: 'My Title',
  fullscreen: false,
  frame: true,      // --> (frame false apaga a moldura da janela, com os botões de controle)
  backgroundColor: '#eeeeee'}
```

Eventos `win.on(' ', () => {})`: `closed`, `maximize`, `minimize`, `resize`, `move`, `show`, `hide`.

```typescript
win.on('ready-to-show', () => {
  win.show();
});  // --> Esse código é comum para evitar o flicker de janelas que demoram demais pra carregar.
```

Métodos `win. ()`: `show`, `hide`, `focus`, `close`.

## IPC

### Comunicação do Renderer para o Main

No Renderer Process

```typescript
electron.ipcRenderer.send('print-hello', 'John Doe');
```

No Main Process

```typescript
electron.ipcMain.on('print-hello', (event, argument) => {
  console.log(`hello, $argument}!`);
});
```

### Comunicação do Main para o Renderer

No Main Process

```typescript
win.webContents.send('print-hello', 'John Doe');
```

No Renderer Process

```typescript
electron.ipcRenderer.on('print-hello', (event, argument) => {
  console.log(`hello, $argument}!`);
});
```

## Unsafe Content

Toda vez que tiver que carregar uma página externa num app electron, considere essa página externa um *unsafe content*.

No objeto de criação da janela onde será aberto o *unsafe content*, adicione o seguinte:

```typescript
new electron.BrowserWindow({
  webPreferences: {
    nodeIntegration: false,  // (Essa opção não permite ao código carregado na janela acessar o node, ou seja, a browser window vai funcionar como um browser normal.)
    javascript: false // (Essa opção desliga o suporte ao js na nova janela. Essa opção pode ser deixada ligada.)
  }
});
```

## Dialogs

4 tipos: `Open file`, `Save file`, `Message`, `Error`.

### Criação:

No Main:

```typescript
electron.dialog.showErrorBox('oops!', 'Somethig Happened!');
```

No Renderer

```typescript
electron.remote.dialog.showErrorBox('oops!', 'Somethig Happened!');
```

### Pegar referência da janela no renderer

```typescript
electron.remote.getCurrentWindow();
electron.remote.BrowserWindow.getAllWindows();
electron.remote.BrowserWindow.getFocusedWindow();
```

### Message Dialogs

```typescript
const currentWindow = electron.remote.getCurrentWindow();
electron.remote.dialog.showMessageBox( currentWindow, {
  type: 'warning', // or none, info, error, question
  title: '',
  message: '',
  detail: '',
  icon: path.join(__dirname, 'danger.png'),
  buttons: ['OK', 'Cancel'],
  defaultId: 0, // Id do default button
  cancelId: 1,  // Id do cancel button
  checkboxLabel: 'Don\'t warn me about this again',
  checkboxChecked: false
}, (response, checkboxChecked) => {
  if (response === 0) console.log('User clicked OK');
  if (checkboxChecked) console.log('Checkbox checked');
});
```

### Open File Dialog

```typescript
const currentWindow = electron.remote.getCurrentWindow();
electron.remote.dialog.showOpenDialog(currentWindow, {
  title: '',
  buttonLabel: 'Load File',
  filters: [
    {name: "Pictures", extensions: ["png", "jpg", "gif"]},
    {name: "All Files", extensions: ["*"]}
  ],
  properties: ['openFile', 'openDirectory', 'multiSelections']
}, (selectedFiles) => {
  selectedFiles.forEach((selectedFile) => {
    console.log(selectedFile);
  });
});
```

### Save File Dialog

```typescript
const currentWindow = electron.remote.getCurrentWindow();
electron.remote.dialog.showSaveDialog(currentWindow, {
  title: '',
  buttonLabel: 'OK',
  filters: [
    {name: "Pictures", extensions: ["png", "jpg", "gif"]}
  ]
}, (filePath) => {
  console.log(filePath);
});
```

## Menu

Tipos de itens de menu: `normal`, `separator`, `submenu`, `checkbox`, `radio`.

### Normal

```typescript
{
  type: 'normal',
  label: '',
  accelerator: 'CommandOrControl+Shift+A',
  enabled: true,
  visible: true,
  click: () => {}
}
```

### Separator

```typescript
{ type: 'separator' }
```

### Submenu

```typescript
{
  label: '',
  type: 'submenu',
  submenu: [
    { type: 'normal', label: ''}
    { type: 'checkbox', label: '', checked: true}
    ...
  ]
}
```

### Check

```typescript
{
  type: 'checkbox',
  label: '',
  enabled: true,
  visible: true,
  checked: true,
  click: (item) => {
    if(item.checked) {
    } else {
    }
  }
}
```

### Radio

```typescript
[
  {type: 'radio', label: ''},
  {type: 'radio', label: '', checked: true},
  ...
]
```

### Accelerators

Mods: `Command`, `Control`, `CommandOrControl`, `Alt`, `Option`, `AltGr`, `Shift`, `Super`.

Keys: `Space`, `Tab`, `Backspace`, `Delete`, `Insert`, `Enter`, `Up`, `Down`, `Left`, `Right`, `Escape`.

### Criação e uso

```typescript
const myMenu = electron.Menu.buildFromTemplate([{...}, {...}, ...]);
electron.Menu.setApplicationMenu(myMenu);
```

Faz isso só depois de app ready.

### Menu de contexto

```typescript
const myMenu = electron.Menu.buildFromTemplate([{...}, {...}, ...]);
window.addEventListener('contextmenu', () => {
  myMenu.popup(electron.remote.getCurrentWindow());
});
```

## Dicas de Estilização

* Button Outlines: Tira com css

  ```typescript
  button:focus {
    outline: none !important;
  }
  ```

* User selections: Tira com css no elemento que não quer deixar selecionar

  ```css
  user-select: none;
  ```

  Por exemplo, numa sidebar:

  ```css
  #sidebar {
    ...
    user-select: none;
  }
  ```

* Browser zoom: Limita no `index.html`, cria uma seção de script e coloca:

  ```html
  <script>
    const electron = require('electron');
    electron.webFrame.setZoomLevelLimits(1, 1);
  </script>
  ```

## Shell

```typescript
const result = electron.shell.openExternal('');
```

Retorna um booleano. Recebe um endereço web, um arquivo via `file://`, ou um e-mail `mailto:`.

```typescript
const result = electron.shell.openFile('');
```

Recebe o path para o arquivo. Não precisa colocar `file://`.

```typescript
const result = electron.shell.showItemInFolder('');
```

Recebe o path para o arquivo.

```typescript
const result = electron.shell.moveItemToTrash('');
```

Recebe o path para o arquivo.

## Deprecated

### Pós Instalação

A partir do electron 5, após rodar o `npm install`, vai em `node_modules/electron/dist` e localiza o arquivo `chrome-sandbox`. Roda os seguintes comandos:

```bash
sudo chown root:root chrome-sandbox
sudo chmod 4755 chrome-sandbox
```

Sem isso o electron não roda. Se rodar sem isso, vai dar o seguinte erro:

```bash
[18371:0715/222931.349917:FATAL:setuid_sandbox_host.cc(157)] The SUID sandbox helper binary was found, but is not configured correctly. Rather than run without sandboxing I'm aborting now. You need to make sure that /home/andre/Desenv/templates/angular-electron-sqlite-alandrade21/node_modules/electron/dist/chrome-sandbox is owned by root and has mode 4755.
```
