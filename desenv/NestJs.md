## Instalação

Cli:

Recomenda-se instalar o cli em escopo global.

```bash
npm i -g @nestjs/cli
```

`nest new <nome>` cria um novo projeto.

Starter project from github:

Faça o `git clone` do [starter project](Faça o git clone do starter project).

```bash
git clone https://github.com/nestjs/typescript-starter.git
```

## Rodando o Projeto

```bash
npm run start:dev
```

O projeto sobe em `localhost:3000`.

## Modules

Pacote de funcionalidades (controladores, serviços, entidades, etc.).

Se o módulo chama `users`, seu entry point é `users.module.ts`.

Possui um controlador que roteia todas as requisições (api end points), de nome `users.controller.ts`.

Ainda pode ter arquivos para service, entity e spec.

O módulo padrão é o `app.module.ts` que está conectado ao bootstrap da aplicação, que é o arquivo `main.ts` (ambos na raiz de `/src`).

Todos os demais módulos devem estar conectados ao ap-p module para serem entendidos pelo nest.

Para criar um module com o CLI:

```bash
nest g module <nome>
```

## Controllers

Onde são criados os end points.

```bash
nest g controller <nome>
```

Tem que ser inserido no array de controladores do @Module. O comando acima já faz isso.

### Parâmetros, Queries, Body, etc.

Parâmetro obrigatório:

```ts
@Get('/:id/')
public getUser(@Params() params: any) {}
```

Parâmetro opcional:

```ts
@Get('/{:id}/')
public getUser(@Params() params: any) {}
```

Todos os parâmetros obrigatórios tem que vir antes dos opcionais.

Vários parâmetros:

```ts
@Get('/:param1/:param2')
public getUser(@Params() params: any) {}
```

Queries:

```ts
@Get()
public getUser(@Query() query: any) {}
```

Body:

```ts
@Post()
public getUser(@Body() body: any) {}
```

params, query e body são objetos js.

Para pegar o request inteiro, usa:

```ts
@Post()
public getUser(@Req() request: Request) {}
```

Onde `@Req` é do nest e `Request` é do express. Mais útil para debug.

Pegando um parâmetro específico:

```ts
@Get('/:param1/:param2')
public getUser(
  @Param('param1') param1: any,
  @Param('param2') param2: any,
) {}
```

Tb funciona com body.

`@Headers` pega os cabeçalhos. `@Ip` pega o endereço ip do sender.

Wrap up:

```ts
@Get('/:id/{:optional}')
public getUser(
  @Param('id', ParseIntPipe) id: number | undefined,
  @Param('optional') optional?: number | undefined,
  @Query('limit', parseIntPipe) limit?: number,
){}
```

## Providers

Services.
