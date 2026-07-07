Documento com registros úteis para desenvolvimento na plataforma electron.

- [Electron com Angular](#electron-com-angular)
  - [Criando os Projetos](#criando-os-projetos)
  - [Git](#git)
  - [VSCode](#vscode)
  - [Inicialização do Projeto Electron](#inicialização-do-projeto-electron)
  - [Inicialização do Projeto Angular](#inicialização-do-projeto-angular)
  - [Build de Produção](#build-de-produção)
  - [Angular Acessando Electron](#angular-acessando-electron)
  - [IPC Modular](#ipc-modular)
- [Electron com SQLite e TypeORM](#electron-com-sqlite-e-typeorm)
  - [Migrations](#migrations)
  - [Sem TypeORM](#sem-typeorm)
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
  |_ angular
  |_ electron
  |_ shared
```

### Criando os Projetos

Usa [Electron Forge](https://www.electronforge.io/) para criar um novo projeto electron.

Na raiz da pasta `mei-projeto` roda:

```bash
npx create-electron-app electron
```

Usa `webpack` como bundler e typescript como linguagem. Não inicialize o git.

Usa o angular cli para criar o projeto angular.

Naa raiz de `meu-projeto` e roda:

```sh
npx @angular/cli new angular \
  --style=scss \
  --routing \
  --skip-tests \
  --strict \
  --standalone
```

O `--style=scss` vai definir o formato de stylesheet como SCSS. 

O `--routing` habilita o uso de rotas .

O `--skip-tests` não gerar testes.

O `--strict` ativa o modo strict.

O `--standalone` coloca o angular em modo standalone (sem modules).

Isso vai criar a pasta `angular`.

Tanto a pasta angular quanto a electron terão uma pasta node_modules.

### Git

Vamos fazer um monorepo com todas as pastas do projeto. Assim, o git deve ser inicializado na pasta `meu-projeto`:

```sh
git init
```

Troque o nome da branch master para main:

```sh
git branch -m main
```

Inicialize os dados de nome de usuário e email neste repo:

```sh
git config user.name "nome"
```

```sh
git config user.email "email"
```

Mantenha os arquivos `.gitignore` do angular e do electron. Dará menos trabalho trabalhar com esses arquivos locais. Crie um novo `.gitignore` na raiz de `meu-projeto`. Esse arquivo tratará dos arquivos que devem ser ignorados na raiz do projeto, como a pasta `.vscode` que abordaremos à seguir.

### VSCode

Abra a raiz de `meu-projeto` no VSCode.

Agora alguns arquivos e pastas devem vir para a raiz do projeto.

- Pasta `.vscode`:
  - Arquivo `extensions.json`
  
    ```json
    {
      "recommendations": [
        "angular.ng-template",
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode"
      ]
    }
    ```

  - Arquivo `launch.json`

  ```json
  {
    "version": "0.2.0",
    "configurations": [
      {
        "name": "Angular: Serve (Chrome)",
        "type": "chrome",
        "request": "launch",
        "preLaunchTask": "Angular: Start",
        "url": "http://localhost:4200/"
      },
      {
        "name": "Angular: Test (Chrome)",
        "type": "chrome",
        "request": "launch",
        "preLaunchTask": "Angular: Test",
        "url": "http://localhost:9876/debug.html"
      },
      {
        "name": "Electron: Main Process",
        "type": "node",
        "request": "launch",
        "cwd": "${workspaceFolder}/electron",
        "runtimeExecutable": "${workspaceFolder}/electron/node_modules/.bin/electron",
        "runtimeArgs": ["."],
        "env": {
          "AMBIENTE": "DEV"
        }
      }
    ]
  }
  ```

  - Arquivo `mcp.json`

  ```json
  {
    "servers": {
      "angular-cli": {
        "command": "npx",
        "args": ["-y", "@angular/cli", "mcp"]
      }
    }
  }
  ```

  - Arquivo `settings.json`

  ```json
  {
    "editor.formatOnSave": true,
    "files.eol": "\n",
    "typescript.tsdk": "angular/node_modules/typescript/lib",
    "files.exclude": {
      "**/.angular": true,
      "**/.webpack": true
    }
  }
  ```

  - Arquivo `tasks.json`

  ```json
  {
    "version": "2.0.0",
    "tasks": [
      {
        "label": "Angular: Start",
        "type": "npm",
        "script": "start",
        "path": "angular",
        "isBackground": true,
        "problemMatcher": {
          "owner": "typescript",
          "pattern": "$tsc",
          "background": {
            "activeOnStart": true,
            "beginsPattern": {
              "regexp": "Changes detected"
            },
            "endsPattern": {
              "regexp": "bundle generation (complete|failed)"
            }
          }
        }
      },
      {
        "label": "Angular: Test",
        "type": "npm",
        "script": "test",
        "path": "angular",
        "isBackground": true,
        "problemMatcher": {
          "owner": "typescript",
          "pattern": "$tsc",
          "background": {
            "activeOnStart": true,
            "beginsPattern": {
              "regexp": "Changes detected"
            },
            "endsPattern": {
              "regexp": "bundle generation (complete|failed)"
            }
          }
        }
      },
      {
        "label": "Electron: Start",
        "type": "npm",
        "script": "start",
        "path": "electron",
        "isBackground": true,
        "problemMatcher": []
      },
      {
        "label": "Electron: Rebuild",
        "type": "npm",
        "script": "rebuild",
        "path": "electron"
      }
    ]
  }
  ```

- Arquivo `.editorconfig`

```sh
# Editor configuration, see https://editorconfig.org
root = true

[*]
charset = utf-8
indent_style = space
indent_size = 2
insert_final_newline = true
trim_trailing_whitespace = true

[*.ts]
quote_type = single
ij_typescript_use_double_quotes = false

[*.md]
max_line_length = off
trim_trailing_whitespace = false
```

- Arquivo `.prettierrc`

```json
{
  "printWidth": 100,
  "singleQuote": true,
  "overrides": [
    {
      "files": "*.html",
      "options": {
        "parser": "angular"
      }
    }
  ]
}
```

Lembre de criar um `.gitignore` na raiz do projeto com, no mínimo, o conteúdo:

```sh
# ── Visual Studio Code ────────────────────────────
.vscode/*
!.vscode/settings.json
!.vscode/tasks.json
!.vscode/launch.json
!.vscode/extensions.json
!.vscode/mcp.json
```

### Inicialização do Projeto Electron

Após a organização dos projetos:

- No arquivo `package.json` define uma variável de ambiente de nome `AMBIENTE` no comando `start` (usado para dev): `
  
  ```json
  "start": "AMBIENTE=DEV electron-forge start",
  ```

  Depois vamos instalar as libs abaixo:

  ```sh
  npm install -D typescript ts-node @types/node
  ```

  Por fim, é necessário atualizar o typescript da versão 4 para a versão 5. Na época em que este documento foi escrito, a versão era 5.6.0. Várias configurações não funcionam na versão 4.

- No `tsconfig.json`, algumas opções precisam ser substituídas/inseridas. Veja o conteúdo desse arquivo mais abaixo.

  Uma vez que o build do electron será feito pelo `electron-forge`, o ts será usado apenas como um verificador de tipos. Essas configurações garantem que erros do TS não serão gerados.

  Ao fim o `tsconfig.json` fica assim

  ```json
  {
    "compilerOptions": {
      "target": "ES2020",
      "allowJs": true,
      "module": "preserve",
      "skipLibCheck": true,
      "esModuleInterop": true,
      "noImplicitAny": true,
      "sourceMap": true,
      "rootDir": "..",
      "outDir": "dist",
      "moduleResolution": "bundler",
      "resolveJsonModule": true,
      "strict": true,
      "types": ["node", "electron"],
      "paths": {
        "@shared/*": ["../shared/*"]
      }
    },
    "include": ["src/**/*", "../shared/**/*", "webpack.*.ts", "forge.config.ts"],
    "ts-node": {
      "compilerOptions": {
        "module": "commonjs",
        "moduleResolution": "node"
      }
    }
  }
  ```

- Nos arquivos `webpack.main.config.ts` e `webpack.render.config.ts` é necessário configurar um caminho para shared, uma vez que a resolução de caminhos do webpack é diferente da resolução do typescript. É necessário adicionar no bloco `resolove`:

  ```ts
  alias: {
    '@shared': path.resolve(__dirname, '..', 'shared'),
  },
  ```

- No arquivo `.eslintrc.json` é necessário acrescentar o bloco:

  ```json
  "settings": {
    "import/extensions": [
      ".js",
      ".jsx",
      ".ts"
    ]
  }
  ```

  Isso faz com que os imports de `@shared` parem de dar erro.

- No arquivo `src/index.ts`: 
  - no bloco de definição da `const createWindow`, acrescente as `webpreferences` `contextIsolation: true` e `nodeIntegration: false`. Mesmo que essas opções sejam default, não custa deixá-las explícitas, por uma questão de segurança. Esse bloco fica assim:

  - No arquivo `src/index.ts` troca a linha com o código `mainWindow.loadURL(MAIN_WINDOW_WEBPACK_ENTRY);` pelo bloco:

    ```ts
    const ambiente = process.env.AMBIENTE || 'PROD';
    console.log('AMBIENTE:', ambiente);
    const startUrl = ambiente === 'PROD' ? MAIN_WINDOW_WEBPACK_ENTRY : 'http://localhost:4200';
    console.log('Carregando:', startUrl);
    mainWindow.loadURL(startUrl);
    ```

    Em ambiente de desenvolvimento o Electron carregará a app Angular de localhost:4200.

  O bloco inteiro fica assim:

  ```ts
  const createWindow = (): void => {
    // Create the browser window.
    const mainWindow = new BrowserWindow({
      height: 600,
      width: 800,
      webPreferences: {
        preload: MAIN_WINDOW_PRELOAD_WEBPACK_ENTRY,
        contextIsolation: true,
        nodeIntegration: false,
      },
    });

    // and load the index.html of the app.
    //mainWindow.loadURL(MAIN_WINDOW_WEBPACK_ENTRY); //localhost:4200
    const ambiente = process.env.AMBIENTE || 'PROD';
    console.log('AMBIENTE:', ambiente);
    const startUrl = ambiente === 'PROD' ? MAIN_WINDOW_WEBPACK_ENTRY : 'http://localhost:4200';
    console.log('Carregando:', startUrl);
    mainWindow.loadURL(startUrl);

    // Open the DevTools.
    mainWindow.webContents.openDevTools();
  };
  ```

### Inicialização do Projeto Angular

```
Angular
   ↓
Angular Service
   ↓
window.api.module.method()
   ↓
preload modular
   ↓
ipc handlers modulares
   ↓
services Electron
   ↓
Node.js
```

### Build de Produção

Build do angular na pasta dist

index.ts:

```ts
const startUrl = process.env.ELECTRON_START_URL || 
                 `file://${path.join(__dirname, 
                 '../tainted-tools-front/dist/tainted-tools-front/index.html')}`;
mainWindow.loadURL(startUrl);
```

### Angular Acessando Electron

Estrutura:

```plain
project/
├── electron/
│   ├── main.ts
│   ├── preload.ts
│   ├── tsconfig.json
│
├── angular/
│   └── src/
│       ├── app/
│       └── typings/
│           └── electron.d.ts
```

Queremos que o angular funcione assim:

```ts
window.electronAPI.readFile('/tmp/a.txt')
```

Com autocomplete e type safety.

`tsconfig.json` do electron:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "outDir": "../dist-electron",
    "strict": true,
    "esModuleInterop": true,
    "types": ["node"]
  },
  "include": ["./**/*.ts"]
}
```

`preload.ts`:

```ts
import { contextBridge, ipcRenderer } from 'electron';

contextBridge.exposeInMainWorld('electronAPI', {

  readFile: (path: string): Promise<string> =>
    ipcRenderer.invoke('read-file', path),

  saveFile: (
    path: string,
    content: string
  ): Promise<void> =>
    ipcRenderer.invoke('save-file', {
      path,
      content
    })

});
```

O preload roda antes do angular carregar. Ele tem acesso ao electron, mas de forma isolada. Na prática, é como se o angular estivesse numa sandbox. Na prática, a arquitetura fica:

```plain
Angular
(renderer)
    ↓

window.electronAPI
    ↓

preload.js
    ↓

ipcRenderer
    ↓

main.js
    ↓

Node.js / Sistema Operacional
```

O preload funciona como uma fachada para o ipcRenderer via `window.electronAPI`.

No `main.ts` do electron:

```ts
import { app, BrowserWindow, ipcMain } from 'electron';
import * as path from 'path';
import * as fs from 'fs';

function createWindow() {

  const win = new BrowserWindow({
    width: 1200,
    height: 800,

    webPreferences: {
      preload: path.join(
        __dirname,
        'preload.js'
      ),

      contextIsolation: true,
      nodeIntegration: false
    }
  });

  win.loadURL('http://localhost:4200');
}

app.whenReady().then(createWindow);

ipcMain.handle(
  'read-file',
  async (_, filePath: string) => {

    return fs.readFileSync(
      filePath,
      'utf-8'
    );
  }
);

ipcMain.handle(
  'save-file',
  async (_, data: {
    path: string;
    content: string;
  }) => {

    fs.writeFileSync(
      data.path,
      data.content
    );
  }
);
```

Atenção para `contextIsolation: true` e `nodeIntegration: false`. Essas configurações são importantíssimas para garantir a segurança impedindo ao angular (e à qualquer página web carregada) de ter acesso ao node.

No `package.json` do electron:

```json
{
  "scripts": {
    "build:electron": "tsc -p electron/tsconfig.json",
    "start:electron": "npm run build:electron && electron dist-electron/main.js"
  }
}
```

No angular, cria um `src/typings/electron.d.ts`:

```ts
export {};

declare global {

  interface Window {

    electronAPI: {

      readFile(
        path: string
      ): Promise<string>;

      saveFile(
        path: string,
        content: string
      ): Promise<void>;
    };
  }
}
```

É isso que faz com que o typescript reconheça `window.electronAPI`.

Agora encapsule as chamadas num serviço angular `electron.service.ts`:

```ts
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class ElectronService {

  isElectron(): boolean {
    return !!window.electronAPI;
  }

  readFile(path: string) {

    if (!this.isElectron()) {
      throw new Error(
        'Electron não disponível'
      );
    }

    return window.electronAPI
      .readFile(path);
  }

  saveFile(
    path: string,
    content: string
  ) {

    return window.electronAPI
      .saveFile(path, content);
  }
}
```

Isso pode ser utilizado assim, nos componentes angular:

```ts
constructor(
  private electron: ElectronService
) {}

async ngOnInit() {

  const text =
    await this.electron.readFile(
      '/tmp/test.txt'
    );

  console.log(text);
}

```

Não instala nada do electron no projeto angular. Isso vai quebrar o build.

Um exemplo de tsconfig do angular:

```json
{
  "compileOnSave": false,

  "compilerOptions": {
    "baseUrl": "./",
    "outDir": "./dist/out-tsc",

    "strict": true,

    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,

    "sourceMap": true,

    "declaration": false,

    "experimentalDecorators": true,
    "moduleResolution": "node",

    "importHelpers": true,

    "target": "ES2022",
    "module": "ES2022",

    "useDefineForClassFields": false,

    "lib": [
      "ES2022",
      "dom"
    ]
  },

  "angularCompilerOptions": {
    "strictTemplates": true,
    "strictInjectionParameters": true
  }
}
```

As definições de tipos e constantes comuns a ambos os projetos podem ser inseridos num terceiro projeto shared:

```plain
project/
├── angular/
├── electron/
└── shared/
```

Por exemplo no angular o código que faz `ipcRenderer.invoke('read-file')` e no electron o código que faz `ipcMain.handle('read-file')` dependem da string `read-file`, que pode ser definida como uma constante no shared:

```ts
export const IPC_CHANNELS = {

  READ_FILE: 'read-file',

  SAVE_FILE: 'save-file',

  GET_USERS: 'get-users'

} as const;
```

Com isso, essas chamadas ficariam `ipcRenderer.invoke(IPC_CHANNELS.READ_FILE)` e `ipcMain.handle(IPC_CHANNELS.READ_FILE)`.

Além disso, é uma boa prática criar no shared uma interface para a API:

```ts
export interface FileAPI {

  readFile(
    path: string
  ): Promise<string>;

  saveFile(
    path: string,
    content: string
  ): Promise<void>;
}
```

Dessa forma, o preload ficaria:

```ts
import {
  contextBridge,
  ipcRenderer
} from 'electron';

import { FileAPI }
from '../shared/ipc/file-api';

import { IPC_CHANNELS }
from '../shared/ipc/channels';

const api: FileAPI = {

  readFile: (path) =>
    ipcRenderer.invoke(
      IPC_CHANNELS.READ_FILE,
      path
    ),

  saveFile: (path, content) =>
    ipcRenderer.invoke(
      IPC_CHANNELS.SAVE_FILE,
      {
        path,
        content
      }
    )
};

contextBridge.exposeInMainWorld(
  'electronAPI',
  api
);
```

Um exemplo de estrutura para o shared:

```plain
shared/
├── ipc/
│   ├── channels.ts
│   ├── file-api.ts
│   ├── settings-api.ts
│   └── dialog-api.ts
│
├── models/
│   ├── user.ts
│   ├── config.ts
│   └── project.ts
│
└── types/
    ├── result.ts
    └── pagination.ts
```

### IPC Modular

Ao invés de colocar tudo no `main.ts` do electron, separa o IPC por responsabilidade:

```plain
File IPC
Settings IPC
Dialog IPC
Database IPC
Auth IPC
```

Sendo que cada módulo defini canais, contratos, handlers e preload.

O resultado é isso:

```ts
window.api.files.read()
window.api.settings.load()
window.api.dialog.openFile()
```

Ao invés disso:

```ts
window.electronAPI.invoke('do-anything')
```

A estrutura dos projetos ficam assim:

```txt
project/
├── angular/
├── electron/
│
│   ├── ipc/
│   │   ├── files/
│   │   ├── settings/
│   │   ├── dialog/
│   │   └── database/
│   │
│   ├── preload/
│   │   ├── files.preload.ts
│   │   ├── settings.preload.ts
│   │   └── index.ts
│   │
│   ├── main.ts
│   └── preload.ts
│
└── shared/
    ├── ipc/
    └── models/
```

Exemplo de contrato (`shared/ipc/files.contract.ts`):

```ts
export interface FilesAPI {

  readFile(
    path: string
  ): Promise<string>;

  saveFile(
    path: string,
    content: string
  ): Promise<void>;
}
```

Exemplo de canal (`shared/ipc/files.channels.ts`):

```ts
export const FILES_CHANNELS = {

  READ_FILE: 'files:read',

  SAVE_FILE: 'files:save'

} as const;
```

Interessante utilizar namespaces no canais. Por exemplo:

```txt
files:read
settings:load
db:query
```

Exemplo de handler (`electron/ipc/files/file.handlers.ts`):

```ts
import { ipcMain }
from 'electron';

import * as fs from 'fs';

import {
  FILES_CHANNELS
}
from '../../../shared/ipc/files.channels';

export function registerFilesHandlers() {

  ipcMain.handle(

    FILES_CHANNELS.READ_FILE,

    async (_, path: string) => {

      return fs.readFileSync(
        path,
        'utf-8'
      );
    }
  );

  ipcMain.handle(

    FILES_CHANNELS.SAVE_FILE,

    async (_, data) => {

      fs.writeFileSync(
        data.path,
        data.content
      );
    }
  );
}
```

Exemplo de preload (`electtron/preload/files.preload.ts`):

```ts
import { ipcRenderer }
from 'electron';

import {
  FilesAPI
}
from '../../../shared/ipc/files.contract';

import {
  FILES_CHANNELS
}
from '../../../shared/ipc/files.channels';

export const filesAPI: FilesAPI = {

  readFile: (path) =>

    ipcRenderer.invoke(
      FILES_CHANNELS.READ_FILE,
      path
    ),

  saveFile: (path, content) =>

    ipcRenderer.invoke(
      FILES_CHANNELS.SAVE_FILE,
      {
        path,
        content
      }
    )
};
```

E o preload principal (`electron/preload.ts`):

```ts
import {
  contextBridge
}
from 'electron';

import { filesAPI }
from './preload/files.preload';

contextBridge.exposeInMainWorld(
  'api',
  {

    files: filesAPI
  }
);
```

E, no `main.ts` do electron, fica o registro dos módulos IPC:

```ts
import {
  registerFilesHandlers
}
from './ipc/files/files.handlers';

app.whenReady().then(() => {

  registerFilesHandlers();
  registerSettingsHandlers()
  registerDatabaseHandlers()
  registerDialogHandlers()

  createWindow();
});
```

Por fim, no angular, o `electron.d.ts`:

```ts
import {
  FilesAPI
}
from '../../../shared/ipc/files.contract';

declare global {

  interface Window {

    api: {

      files: FilesAPI;
    };
  }
}
```

E o service angular `files.service.ts`:

```ts
@Injectable({
  providedIn: 'root'
})
export class FilesService {

  read(path: string) {

    return from(
      window.api.files.readFile(path)
    );
  }
}
```

## Electron com SQLite e TypeORM

Usa biblioteca `better-sqlite3`.

```bash
npm install better-sqlite3
npm install -D @types/better-sqlite3
```

Depois roda:

```bash
npm install --save-dev electron-rebuild
npx electron-rebuild
```

E finalmente instala o typeORM:

```bash
npm install typeorm reflect-metadata
```

O `tsconfig.json` do electron precisa conter o seguinte para o typeORP funcionar:

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

A estrutura recomendada:

```txt
electron/
├── database/
│   ├── data-source.ts
│   ├── entities/
│   ├── repositories/
│   ├── migrations/
│   └── services/
│
├── ipc/
├── preload/
└── main.ts
```

No `data-sourcce.ts`:

```ts
import 'reflect-metadata';

import { DataSource } from 'typeorm';

import { app } from 'electron';

import path from 'path';

import { Note } from './entities/note.entity';

const dbPath = path.join(

  app.getPath('userData'),

  'app.db'
);

export const AppDataSource =
  new DataSource({

    type: 'better-sqlite3',

    database: dbPath,

    entities: [Note],

    synchronize: false,

    logging: false,

    prepareDatabase(db) {

      db.pragma(
        'journal_mode = WAL'
      );

      db.pragma(
        'foreign_keys = ON'
      );

      db.pragma(
        'synchronous = NORMAL'
      );

      db.pragma(
        'temp_store = MEMORY'
      );
    }
  });
```

`app.getPath('userData')` faz com que o banco seja criado, no linux em `/home/user/.config/MyApp`, no windows em `/home/user/.config/MyApp` e no macOS em `Library/Application Support`.

Muito importante deixar `synchronize` em false. Principalmente em produção. Vamos fazer a criação e alterações no banco usando o migrations.

A opção `logging` mostra sql no console.

A linha `db.pragma('journal_mode = WAL')` liga Write-Ahead Logging que melhora questões ligadas à concorrência, performance, estabilidade e locking.

A inicialização, no `main.ts`, fica assim:

```ts
import { app } from 'electron';

import { AppDataSource } from './database/data-source';

app.whenReady().then(async () => {

  await AppDataSource.initialize();

  /**
   * Executa migrations de banco.
   */
  await runMigrations();

  createWindow();
});
```

### Migrations

Na pasta `migrations` haverá uma série de scripts SQL com a criação da versão inicial do banco e uma série de alterações a serem feitas a cada versão do sistema. Abaixo um exemplo dessa situação:

```txt
project/
├── angular/
│
├── electron/
│   ├── database/
│   │   ├── data-source.ts
│   │   ├── entities/
│   │   ├── migrations/
│   │   │   ├── 000-init.sql
│   │   │   ├── 001-add-content.sql
│   │   │   └── 002-create-tags.sql
│   │   │
│   │   ├── migration-runner.ts
│   │   └── repositories/
│   │
│   ├── ipc/
│   ├── preload/
│   └── main.ts
│
└── shared/
```

Nesta solução não estamos usando o mecanismo de migrations do typeORM, mas estamos escrevendo um mecanismo próprio baseado em SQL puro. Um exemplo (`migration-runner.ts) abaixo:

```ts
import fs from 'fs';
import path from 'path';

import { AppDataSource }
from './data-source';

export async function runMigrations() {

  const db = AppDataSource.driver.databaseConnection;

  db.exec(`
    CREATE TABLE IF NOT EXISTS migrations (

      id TEXT PRIMARY KEY
    )
  `);

  const executed =
    db.prepare(`
      SELECT id FROM migrations
    `).all();

  const executedIds =
    new Set(
      executed.map((m: any) => m.id)
    );

  const migrationsDir = path.join(
    __dirname,
    'migrations'
  );

  const files = fs
    .readdirSync(migrationsDir)
    .sort();

  for (const file of files) {

    if (executedIds.has(file)) {
      continue;
    }

    console.log(
      'Running migration:',
      file
    );

    const sql =
      fs.readFileSync(
        path.join(
          migrationsDir,
          file
        ),
        'utf-8'
      );

    db.exec(sql);

    db.prepare(`
      INSERT INTO migrations (id)
      VALUES (?)
    `).run(file);
  }
}
```

Esse código, na inicialização cria a tabela migrations, lista os arquivos SQL e executa apenas os novos, registra as execuções. Em toda subida do app esse código deve ser executado. Assim, em uma nova versão, haverá um novo arquivo aqui com as devidas alterações a serem feitas no banco. E não só de estrutura, mas de manipulação de dados.

O SQLite não lida bem com remoção de colunas. O fluxo ideal é criar uma nova tabela sem as colunas que seriam removidas. Copiar os dados. Remover a tabela antiga e renomear a nova.

### Sem TypeORM

Estrutura:

```txt
electron/
├── database/
│   ├── db.ts
│   ├── migrations/
│   ├── repositories/
│   └── services/
│
├── ipc/
└── preload/
```

No `db.ts`:

```ts
import Database
from 'better-sqlite3';

import { app }
from 'electron';

import path from 'path';

const dbPath = path.join(

  app.getPath('userData'),

  'app.db'
);

export const db =
  new Database(dbPath);

db.pragma('journal_mode = WAL');
```

Inicialização:

```ts
import { db } from '../db';

const migration = fs.readFileSync(
  migrationPath,
  'utf-8'
);

db.exec(migration);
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
