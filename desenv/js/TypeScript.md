- [Instalação](#instalação)
  - [Instalando o typescript Globalmente](#instalando-o-typescript-globalmente)
  - [Instalando o ts local no projeto](#instalando-o-ts-local-no-projeto)
- [Configuração](#configuração)
- [ES6](#es6)
  - [Variáveis](#variáveis)
  - [Arrow Function](#arrow-function)
  - [Template String](#template-string)
  - [Optional Parameters](#optional-parameters)
  - [Concatenação de Arrays](#concatenação-de-arrays)
  - [Spread Operator](#spread-operator)
  - [Varargs](#varargs)
  - [?? - Nullish Operator](#---nullish-operator)
- [Types](#types)
  - [Objetos](#objetos)
  - [Null e Undefined](#null-e-undefined)
    - [Operador ?](#operador-)
    - [Operador ??](#operador--1)
  - [Atributos Opcionais](#atributos-opcionais)
  - [Tuplas](#tuplas)
  - [Enum](#enum)
  - [Non Nullable Types](#non-nullable-types)
  - [Vários Tipos](#vários-tipos)
  - [Tipo Any](#tipo-any)
  - [Third Party Types](#third-party-types)
  - [Never Type](#never-type)
  - [Compatibilidade entre Tipos](#compatibilidade-entre-tipos)
- [Debug](#debug)
- [Classes](#classes)
  - [Getter \& Setter](#getter--setter)
- [Read Only Members](#read-only-members)
- [Generics](#generics)

---

## Instalação

### Instalando o typescript Globalmente

```bash
npm install -g typescript
```

teste

```bash
tsc -v
```

Config do typescript

```bash
tsc -init
```

ligar a compilação automática

```bash
tsc -w
```

### Instalando o ts local no projeto

```bash
npm i typescript -D
```

A opção -D diz que essa é uma dependência de desenvolvimento, ou seja, ela vai para o `devDepencencies` do `package.json`.

## Configuração

No `tsconfig.json`, usa as seguintes propriedades em novos sistemas:

```json
"noImplicityAny": true,
"strictNullChecks": true,
"noEmitOnError": true,      // Não compila em caso de erro
"sourceMap": true           // Permite debugar
```

## ES6

### Variáveis

Cria com `let`, não com `var`. `var` não é limitada por escopo.

Constante com objeto atribuído. O conteúdo do objeto não é imutável:

```typescript
const objeto = { atributo: 'olá!' };
objeto.atributo = '';
```

### Arrow Function

O uso de *arrow function* não cria um novo escopo, como o uso do comando function faz.

### Template String

Qualquer texto concatenado com `${variavel}`.

*Template strings* aceita quebra de linha, e reproduz essa quebra de linha na saída.

Template strings são delimitadas pelo sinal de acento grave (`), e código js pode ser colocado dentro desde que delimitado por ${}.

```js
var name = 'John Doe';
var greet = `Hello ${name}`;
```

### Optional Parameters

By default value: `function fazAlgo(param1, param2 = '');`

Nesse caso, se a função for chamada só com 1 parâmetro, o segundo é usado com seu valor default.

### Concatenação de Arrays

```typescript
const array1 = ['a', 'b', 'c'];
const array2 = [...array1, 'd'];
```

### Spread Operator

```ts
novoDTO = {
  ...antigoDTO,
  novoCampo: novoValor,
};
```

O spread operator abre todos os campos do objeto antigoDTO no novo objeto que está sendo definido.

### Varargs

```typescript
function fazAlgo(param1, ...param2);
```

### ?? - Nullish Operator

```ts
entidade.title = dto.title ?? entidade.title
```

Se a propriedade title existir no DTO sem ser nula ou undefined, retorna o valor dessa propriedade, senão, usa a propriedade que já estava no objeto entidade.

## Types

Tipos primitivos: number, string, boolean (`true` ou `false`).

Usa declaração de tipos só nos parâmetros de uma função.

Operador unário `typeof <variável>` retorna uma string com o tipo da variável operada.

### Objetos

```typescript
let novoObj = {
  campo1: string,  // Esse é opcional.
  campo2: string
};
```

`novoObj` é do tipo object.

`novoObj.novoCampo = 10` dá pau em TS.

### Null e Undefined

```ts
let title: string;

console.log(title);
```

Imprime `undefined`, significando que a variável não foi inicializada.

`undefined` é o valor padrão atribuído à toda variável não inicializada.

`null` é um valor explicitamente atribuído à uma variável.

#### Operador ?

`if(curso && curso.titulo)` pode ser escrito como `if(curso?.titulo)`. Esse operador é chamado de optional chaining operator e ele retorna `undefined` quando o elemento opcional não é achado.

#### Operador ??

`const titulo = curso?.titulo ?? 'Nenhum título encontrado'` Se a primeira parte for `undefined` retorna a segunda parte.

Esse operador é chamado de null coalescing operator.

### Atributos Opcionais

```typescript
type NovoTipo = {
  campo1?: string,  // Esse é opcional.
  campo2: string
};
```

### Tuplas

```typescript
type Tupla = [string, number];
let minhaTupla: Tupla = ['Andre', 1];
```

### Enum

```typescript
enum PlayerPosition {
  Guard, Forward, Center
}
```

Um *enum* é convertido em `number`, iniciando em 0, na ordem de declaração.

Para obter o *enum value* com base numa string, usa `PlayerPosition["Guard"]`.

Para obter a string de um *enum* faz `PlayerPosition[x]`, onde x é o índice do *enum*.

Também pode fazer assim:

```typescript
enum PlayerPosition {
  Guard = 'GUARD', 
  Forward = 'FORWARD', 
  Center = 'CENTER'
}
```

Desse jeito vira uma string.

### Non Nullable Types

Para impedir que uma variável de um tipo possa receber `null` ou `undefined`, vai no `tsconfig.json` e coloca a propriedade `"strictNullChecks": true`.

Depois de setar isso, para fazer com que um `null` ou `undefined` sejam aceitos, é necessário fazer:

```typescript
let minhaVariavel: MeuTipo | null | undefined;
```

### Vários Tipos

Um tipo ou outro:

```typescript
let mensagem: string | number;
```

Combinação de tipos:

```typescript
interface HasName { firstName: string, lastName: string };
interface HasAddress { address: string };
type Player = HasName & HasAddress;
```

### Tipo Any

`Any` funciona por fora da checagem de tipos do compilador, então:

```typescript
let myVar: any;
myvar = {};
let str:string = '';
str = myVar;
```

É válido. `Any`, efetivamente troca o tipo e contorna o sistema de checagem de tipos.

Para evitar que o compilador associe o tipo `any` por inferência qdo não conseguir descobrir o tipo, coloca no `tsconfig.json` a propriedade `"noImplicityAny": true`.

### Third Party Types

Se for usar o comando `require` da `commonjs`, tem que instalar:

```bash
npm i @types/node -D
```

Qdo for usar uma biblioteca de terceiros que não tem definição de tipos embutida, sempre instala, além da biblioteca:

```bash
npm i @types/<<biblioteca>> -D
```

Para usar as definições de tipo no programa, ao invés de usar `require`, usa `import`. Ex:

Ao invés de:

```typescript
const _ = require('lodash');
```

usa:

```typescript
import * as _ from 'lodash'; // ES6 syntax
```

Se a biblioteca não tiver uma definição de tipos, seja interna ou externa, tem que criar uma. Um arquivo de definição de tipos é nomeado com a extensão `.d.ts`. Usando lodash como exemplo:

lodash.d.ts:

```typescript
declare interface FirstFunction { (data: any[]): any; }
declare interface Lodash { first: FirstFunction; }
```

seuCodigo.ts:

```typescript
const _: Lodash = require('lodash');
const colors = ["Red", "Green", "Blue"];
const firstColor = _.first(colors);
```

No exemplo acima, para usar o comando import ao invés do require é necessário criar um módulo:

lodash.d.ts:

```typescript
declare module "lodash" {
  declare interface FirstFunction { (data: any[]): any; }
  declare interface Lodash { first: FirstFunction; }
  export const _: Lodash;
}
```

seuCodigo.ts:

```typescript
import { _ } from "lodash";
```

### Never Type

Se uma função nunca retorna nada, só dispara um erro, essa função deve ser marcada como do tipo `never`. Ou seja, essas funções nunca atingem um ponto de retorno.

### Compatibilidade entre Tipos

Em TS, a compatibilidade de tipos é constatada não pelo nome do tipo, mas pela sua estrutura interna. Se a estrutura interna for a mesma (ou for compatível), mesmo que os nomes sejam diferentes, os tipos são compatíveis.

## Debug

Para adicionar um break point de forma programática, coloca no código: `debugger;`.

## Classes

### Getter & Setter

```typescript
class SuperHero {
  constructor(
    private _name: string
  ){}

  get name(): string {
    return this._name;
  }

  set name(name: string) {
    this._name = name;
  }
}

const superman = new SuperHero('superman');
console.log(superman.name); // isso usa o getter.
superman.name = 'Clark Kent'; // iso usa o setter.
```

## Read Only Members

```typescript
private readonly name: string = '';
```

## Generics

Ao invés de escrever

```typescript
  function cloneArray(array: any[]): any[]
```

escreve

```typescript
  function cloneArray<T>(array: T[]): T[]
```
