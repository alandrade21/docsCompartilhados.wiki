## Instalar nodeJs

```bash
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
sudo apt install nodejs
sudo apt install build-essential
```

Testa a instalação

```bash
node -v
npm -v
```

## Configurar npm

Roda os comandos abaixo depois de instalar o npm.

```bash
npm set init.author.name 'André Andrade'
npm set init.author.email 'alandrade21@gmail.com'
npm set init.author.url 'https://github.com/alandrade21'
npm adduser
```

Esse último comando vai pedir seu usuário e sua senha no repositório npm, e será utilizado na hora de publicar pacotes.

Verifica as configurações feitas com o comando

```bash
npm config ls
```

## Instalar Dependência

Dependências de desenvolvimento

```bash
npm i <pacote> -D
```

ou

```bash
npm install @types/node --save-dev
```

Dependências de RunTime

```bash
npm i <pacote> -S
```

## Criação de componentes em TS

Crie um novo diretório de projeto para escrever o código do componente.

Entre nesse diretório e inicialize o projeto com

```bash
npm init -y
```

Gera o arquivo `tsconfig.json` com o comando `tsc --init`.

No `tsconfig.json` coloca a propriedade `"declaration" : true`. Isso vai gerar o arquivo de tipos `.d.ts`.

Escreve o componente, de preferência no arquivo `index.ts`.

Transpila o componente com `tsc`. O resultado vai aparecer na pasta `./dist`.

Completa o arquivo `package.json` com as entradas:

```json
"main": "dist/index.js",
"types" : "dist/index.d.ts"
```

Coloque seu namespace no nome do componente: `@alandrade21/<nome-do-componente>`.

### Compartilhando o código do componente em desenv

Para evitar publicar um componente antes do término do seu desenvolvimento e ainda assim permitir seu uso em outros projetos, vamos linkar a pasta do componente no projeto.

Vai para a pasta do componente e roda o comando:

```bash
sudo npm link
```

Isso cria um link global para o componente em `/usr/lib/node_modules/@alandrade21/<nome-do-componente>`. Por isso a permissão de sudo.

Vai para a pasta do projeto que usará o componente e roda o comando:

```bash
npm link <nome-do-componente>
```

### Publicar um pacote

Coloca a entrada `files` no `package.json`, da seguinte forma:

```json
“files”: [“dist/**/*”]
```

Isso garante que apenas os arquivos necessários serão utilizados no empacotamento.

Loga no repositório npm com o comando:

```bash
npm login
```

Dentro do diretório do componente a ser publicado, publica o pacote com o comando:

```bash
npm publish
```

### Desfazer um link antes do build de produção

Desfaça o link no projeto que consome o compenente.

```bash
npm uninstall --no-save <nome-do-componente>
```

Instale o pacote a partir do npm:

```bash
npm install
```

O componente já está no `package.json`, é só rodar o comando acima para usar a versão publicada.

Para apagar o link global, vai para o diretório do componente e roda:

```bash
npm uninstall
```

## Números de Versão no package.json

Número de versão composto por `Major.Minor.Patch`.

* `~`: Atualiza para versões mais novas que tenham trocado apenas o patch number.
* `^`: Atualiza para versões mais novas que tenham trocado ou o patch number ou minor number.
