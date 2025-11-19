- [Instalação](#instalação)
- [Rodando o Projeto](#rodando-o-projeto)
- [Modules](#modules)
- [Request Response Lifecycle](#request-response-lifecycle)
- [Controllers](#controllers)
  - [Parâmetros e Queries](#parâmetros-e-queries)
  - [Pipes - Validação e Transformação de Parâmetros e Queries](#pipes---validação-e-transformação-de-parâmetros-e-queries)
  - [Validação de DTOs](#validação-de-dtos)
  - [Body](#body)
- [Providers e Dependency Injection](#providers-e-dependency-injection)
  - [Intra-Module Dependency](#intra-module-dependency)
  - [Inter-Module Dependency](#inter-module-dependency)
  - [Circular Dependencies](#circular-dependencies)

---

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

O módulo é um encapsulador. Tudo criado dentro de um módulo não é visível fora dele. Para tornar elemento criados dentro de um módulo visíveis fora dele é preciso que o módulo `export` esses elementos.

O módulo também controla visibilidade dentro dele. Para que um elemento criado dentro de um módulo enxergue outros elementos criados dentro do mesmo módulo, é preciso que o módulo `provide` esses elementos.

## Request Response Lifecycle

![Ciclo de vida das requisições no nest](../img/nest_req_res_lifecycle.png)

## Controllers

Onde são criados os end points.

```bash
nest g controller <nome>
```

Tem que ser inserido no array de controladores do @Module. O comando acima já faz isso.

### Parâmetros e Queries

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

Acima, `params` e `query` são objetos js.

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

`@Headers` pega os cabeçalhos. `@Ip` pega o endereço ip do sender.

Wrap up:

```ts
@Get('/:id/{:optional}')
public getUser(
  @Param('id', ParseIntPipe) id: number | undefined, // undefined se for optional e ausente
  @Param('optional') optional?: number | undefined,
  @Query('limit', parseIntPipe) limit?: number,
){}
```

### Pipes - Validação e Transformação de Parâmetros e Queries

São executados logo antes da requisição chegar no controller.

São úteis para escrever código de validação dos dados da requisição e de transformação de dados da request.

A lista de pipes internos do nest está na página [pipes](https://docs.nestjs.com/pipes) da documentação.

Um pipe de transformação/validação é usado como parâmetro de um decorator. Por exemplo:

```ts
@Param('id', ParseIntPipe) id: number
```

Nesse caso, se a validação falhar, volta um erro 400 com uma mensagem de falha de validação, por padrão.

DefaultValuePipe atribui um valor default para um elemento:

```ts
@Query('limit', new DefaultValuePipe(10), ParseIntPipe) limit: number
```

### Validação de DTOs

Usar o pacote class-validator. A documentação pode ser encontrada noi [npm](https://www.npmjs.com/package/class-validator) e no github(https://github.com/typestack/class-validator). Tudo o que essa lib faz é suportado pelo nest.

```bash
npm i class-validator
```

```ts
export class UserDto {

  @IsOptional()
  @IsInt()
  id?: number | undefined;

  @IsString()
  @IsNotEmpty()
  @MinLength(3)
  firstName: string;

  @IsString()
  @IsOptional()
  @MinLength(3)
  lastName?: string | undefined;

  @IsEmail()
  @IsNotEmpty()
  email: string;

  @IsString()
  @IsString()
  @MinLength(8)
  @Matches(... regex ..., {
    message: 'mensagem customizada'
  })
  password: string;
}
```

O DTO é criado no arquivo `user.dto.ts`.

### Body

Para ligar DTOs ao body, usa o pacote `class-transform`.

```bash
npm i class-transform
```

```ts
@Post()
public createUser(@Body(new ValidationPipe()) userDto: UserDto) {}
```

Nesse caso userDto será um object, não uma instância de UserDto.

Ao invés de fazer isso em todo DTO em todo serviço, dá pra ligar a validação globalmente no `main.ts`:

```ts
app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true, // Se vier algum campo no body não presente no DTO, remove o campo.
      forbidNonWhitelisted: true, // Dá erro se vierem campos adicionais.
      transform: true, // transforma o dto recebido numa instância do tipo fornecido;
    }),
);
```

## Providers e Dependency Injection

### Intra-Module Dependency

Um serviço precisa ser declarado com o decorator `@Injectable()`.

```ts
@Injectable
export class MeuServico {}
```

O serviço é criado no arquivo `meuServico.service.ts`.

No módulo que precisa usar esse serviço, o serviço precisa ser inserido no array de `providers` desse módulo:

```ts
@Module({
  imports: [],
  controllers: [AppController],
  providers: [MeuServico],
})
export class AppModule {}
```

Para usar o serviço, basta colocá-lo como parâmetro no construtor do controller.

```ts
@Controller()
export class AppController {
  constructor(private readonly meuServico: MeuServico) {}

  ...
}
```

Criando um serviço via CLI:

```bash
nest g service <nome>
```

### Inter-Module Dependency

Imagine um serviço `ServiceA`, criado dentro de um `ModuleA`, que precise ser consumido por um `ServiceB`, criado em um `ModuleB`.

Assim, `ModuleA` precisa exportar `ServiceA`:

```ts
@Module({
  controllers: [ControllerA],
  providers: [ServiceA],
  exports: [ServiceA],
})
exports class ModuleA {}
```

Para acessar os serviços exportados por `ModuleA`, `ModuleB` precisa importar `ModuleA`:

```ts
@Module({
  controllers: [ControllerB],
  providers: [ServiceB],
  imports: [ModuleA],
})
exports class ModuleB {}
```

Agora `ServiceB` pode injetar `ServiceA`:

```ts
@Injectable()
exports class ServiceB {
  constructor(private readonly serviceA: ServiceA) {}

  ...
}
```

### Circular Dependencies

Dão um erro `A circular dependency between modules.` no terminal. Para evitar o problema usa `forwardRef`:

```ts
@Module({
  controllers: [ControllerA],
  providers: [ServiceA],
  exports: [ServiceA],
  imports: [forwardRef(() => ModuleB)],
})
exports class ModuleA {}

@Module({
  controllers: [ControllerB],
  providers: [ServiceB],
  exports: [ServiceB],
  imports: [forwardRef(() => ModuleA)],
})
exports class ModuleB {}

@Injectable()
exports class ServiceB {
  constructor(
    @Inject(forwardRef(() => ServiceA))
    private readonly serviceA: ServiceA
  ) {}

  ...
}

@Injectable()
exports class ServiceA {
  constructor(
    @Inject(forwardRef(() => ServiceB))
    private readonly serviceB: ServiceB
  ) {}

  ...
}
```
