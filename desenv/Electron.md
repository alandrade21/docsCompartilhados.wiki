Documento com registros úteis para desenvolvimento na plataforma electron.

1. [Pós Instalação](#pós-instalação)
1. [Electron com Angular](#electron-com-angular)
1. [Comandos para Compilar e Rodar](#comandos-para-compilar-e-rodar)
1. [Problemas](#problemas)
1. [Package.json](#packagejson)
1. [Processos](#processos)
1. [BrowserWindow](#browserwindow)
1. [IPC](#ipc)
   1. [Comunicação do Renderer para o Main](#comunicação-do-renderer-para-o-main)
   1. [Comunicação do Main para o Renderer](#comunicação-do-main-para-o-renderer)
1. [Unsafe Content](#unsafe-content)
1. [Dialogs](#dialogs)
   1. [Criação:](#criação)
   1. [Pegar referência da janela no renderer](#pegar-referência-da-janela-no-renderer)
   1. [Message Dialogs](#message-dialogs)
   1. [Open File Dialog](#open-file-dialog)
   1. [Save File Dialog](#save-file-dialog)
1. [Menu](#menu)
   1. [Normal](#normal)
   1. [Separator](#separator)
   1. [Submenu](#submenu)
   1. [Check](#check)
   1. [Radio](#radio)
   1. [Accelerators](#accelerators)
   1. [Criação e uso](#criação-e-uso)
   1. [Menu de contexto](#menu-de-contexto)
1. [Dicas de Estilização](#dicas-de-estilização)
1. [Shell](#shell)
1. [i18n](#i18n)

## Pós Instalação

A partir do electron 5, após rodar o `npm install`, vai em `node_modules/electron/dist` e localiza o arquivo `chrome-sandbox`. Roda os seguintes comandos:

```bash
sudo chown root:root chrome-sandbox
sudo chmod 4755 chrome-sandbox
```

Sem isso o electron não roda. Se rodar sem isso, vai dar o seguinte erro:

```bash
[18371:0715/222931.349917:FATAL:setuid_sandbox_host.cc(157)] The SUID sandbox helper binary was found, but is not configured correctly. Rather than run without sandboxing I'm aborting now. You need to make sure that /home/andre/Desenv/templates/angular-electron-sqlite-alandrade21/node_modules/electron/dist/chrome-sandbox is owned by root and has mode 4755.
```

## Electron com Angular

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

## i18n

A implementação de internationalization é feita com as libs `i18next` e `i18next-node-fs-backend`, que devem ser instaladas com a opção -S.

```bash
npm install --save i18next i18next-node-fs-backend
```
