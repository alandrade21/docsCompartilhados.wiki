- [Instalação](#instalação)
  - [Instalando o typescript Globalmente](#instalando-o-typescript-globalmente)
  - [Instalando o ts local no projeto](#instalando-o-ts-local-no-projeto)
- [Configuração](#configuração)
- [ES6](#es6)
  - [Variáveis](#variáveis)
  - [Arrow Function](#arrow-function)
    - [Function Types](#function-types)
  - [Template String](#template-string)
  - [Optional Parameters](#optional-parameters)
  - [Spread Operator](#spread-operator)
  - [Object Destructuring](#object-destructuring)
  - [Array Spread e Destructuring](#array-spread-e-destructuring)
  - [Varargs](#varargs)
  - [?? - Nullish Operator](#---nullish-operator)
- [Types](#types)
  - [Objetos](#objetos)
  - [Null e Undefined](#null-e-undefined)
    - [Operador ?](#operador-)
    - [Operador ??](#operador--1)
  - [Tipo Any](#tipo-any)
    - [Tipo Unknown](#tipo-unknown)
  - [Union Types e Non Nullable Types](#union-types-e-non-nullable-types)
    - [Operador !](#operador--2)
  - [Tipos Literais](#tipos-literais)
    - [Tipo Never](#tipo-never)
  - [Type Alias](#type-alias)
  - [Interfaces](#interfaces)
    - [Atributos Opcionais e Somente de Leitura](#atributos-opcionais-e-somente-de-leitura)
    - [Interseção de Tipos](#interseção-de-tipos)
    - [Encurtamento de Sintaxe](#encurtamento-de-sintaxe)
  - [Enum](#enum)
  - [Type Casting](#type-casting)
    - [Compatibilidade entre Tipos](#compatibilidade-entre-tipos)
  - [Void Type](#void-type)
  - [Tuplas](#tuplas)
- [Módulos](#módulos)
  - [Organizando um Módulo](#organizando-um-módulo)
  - [Import As](#import-as)
  - [Default Export](#default-export)
  - [Third Party Types](#third-party-types)
- [Debug](#debug)
- [Classes](#classes)
  - [Getter \& Setter](#getter--setter)
  - [Read Only Members](#read-only-members)
  - [Generics](#generics)
    - [Partial](#partial)
    - [Readonly](#readonly)
- [Decorators](#decorators)
  - [De Método](#de-método)
  - [De Classe](#de-classe)
  - [De Propriedade](#de-propriedade)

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

Fica na raiz do projeto.

No `tsconfig.json`, usa as seguintes propriedades em novos sistemas:

```json
"noImplicitAny": true,
"strictNullChecks": true,
"noEmitOnError": true,      // Não compila em caso de erro
"sourceMap": true           // Permite debugar
"outDir": "dist"            // Diretório dos arquivos compilados.
```

Outras opções:

- **"files": ["",""]**: Lista os arquivos a serem compilados. Coloca aqui o arquivo de entry point da aplicação.
- **"include": ["",""]**: Se não tiver um entry point, essa configuração lista os arquivos a serem incluídos na compilação. Pode colocar algo do gênero `src/**/*` para compilar todos os arquivos em todas as subpastas da pasta src. Para excluir um conjunto de arquivos incluídos na diretiva include, use a diretiva exclude depois da include.
- **"rootDir": ""**: Indica um diretório onde estão os arquivos a serem compilados. De novo, só usa quando não tem um entry point. É uma opção ao include.
- **"allowJS": true**: Permite fazer imports de arquivos js. Usa em conjunto com `"checkJS": true` para detectar possíveis erros no js.
- **"experimentalDecorators": true**: Liga o suporte a decorators (annotations).

## ES6

### Variáveis

Cria com `let`, não com `var`. `var` não é limitada por escopo.

Constante com objeto atribuído. O conteúdo do objeto não é imutável:

```typescript
const objeto = { atributo: 'olá!' };
objeto.atributo = '';
```

### Arrow Function

Ao invés de escrever:

```ts
function saveCourse(course: Course, callback: Function) {
  setTimeout(function() {
    callback("success");
  }, 1000);
}

saveCourse({title:"título"},
  function(mensagem: string) {
    console.log(mensagem);
  }
)
```

Escreve:

```ts
function saveCourse(course: Course, callback: Function) {
  setTimeout(() => {
    callback("success");
  }, 1000);
}

saveCourse({title:"título"},
  (mensagem: string) => console.log(mensagem);
)
```

O uso de *arrow function* não cria um novo escopo, como o uso do comando function faz. Então this dentro de uma arrow usa o escopo do chamador.

#### Function Types

No exemplo acima não há nenhuma garantia que callback será chamada com um argumento string, uma vez que callback foi anotada apenas com o tipo Function.

Para resolver esse problema podemos fazer:

```ts
type OnCourseSaved = (mensagem: string) => void; // Recebe string retorna void.

function saveCourse(course: Course, callback: OnCourseSaved) { ... }
```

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

### Spread Operator

```ts
novoDTO = {
  ...antigoDTO,
  novoCampo: novoValor,
};
```

O spread operator abre todos os campos do objeto antigoDTO no novo objeto que está sendo definido.

Faz um shallow copy.

### Object Destructuring

Seja o objeto:

```ts
interface Curso {
  titulo: string,
  subTitulo: string,
  qtdadeLicoes: number
};
```

A primeira linha da função abaixo cria variáveis locais com o conteúdo dos respectivos campos do objeto. Os nomes dos campos locais devem ser os mesmos dos campos do objeto.

```ts
function printCurso(curso:Curso) {
  const {titulo, subtitulo, qtdadeLicoes} = curso;

  ...
}
```

O fragmento abaixo extrai o campo título para uma variável local e cria um novo objeto contendo os demais campos que não foram extraídos:

```ts
const {titulo, ...resto} = curso;
```

### Array Spread e Destructuring

Spread:

```typescript
const array1 = ['a', 'b', 'c'];
const array2 = [...array1, 'd'];
```

Ainda é shallow copy.

Destructuring:

```ts
const [primeiro, segundo, terceiro] = array2;
```

### Varargs

```typescript
function fazAlgo(param1: string, ...param2: string);
```

É equivalente a:

```typescript
function fazAlgo(param1: string, param2: string[]);
```

Com a diferença que os parâmetros são passados como:

```ts
fazAlgo("a", "b", "c", "d");
```

E não como:

```ts
fazAlgo("a", ["b", "c", "d"]);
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
  campo1: "a",  
  campo2: "b"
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

#### Tipo Unknown

`unknown` é parecido com `any`. Serve para qualquer coisa.

Uma variável `any` pose ser atribuída a uma variável de qualquer tipo.

Uma variável `unknown` só pode ser atribuída a uma `any` ou `unknown`. Para atribuir para qualquer outro tipo é preciso fazer uma checagem antes:

```ts
let unknownValue: unknown;

...

let value: string;
if (typeof unknownValue == "string") {
  value = unknownValue;
}
```

### Union Types e Non Nullable Types

Union types restringem os tipos que podem ser aceitos por uma variável.

```ts
let uniqueIdentifier: number | string = 1000;
```

Mas esse não é um bom uso. Melhor combinar com null e/ou undefined.

Para impedir que uma variável de um tipo possa receber `null` ou `undefined`, vai no `tsconfig.json` e coloca a propriedade `"strictNullChecks": true`.

Depois, para fazer com que um `null` ou `undefined` sejam aceitos, é necessário fazer:

```typescript
let minhaVariavel: MeuTipo | null | undefined;
```

#### Operador !

No caso de uso de `"strictNullChecks": true`, o uso abaixo será bloqueado sem um teste explícito de nulidade:

```ts
let curso: number | null;

...

curso.toString();
```

Caso se tenha certeza que nesse ponto do código a variável nunca será nula, isso é informado ao compilador com `curso!.toString()`.

Esse operador é chamado de Non Null Assertion Operator.

### Tipos Literais

```ts
let pageSize: 10 | 15 | 20 = 10;
```

Nesse caso, os literais definem o conjunto possível de valores que podem ser atribuídos a essa variável.

#### Tipo Never

```ts
type CourseStatus = "draft" | "published";

let courseStatus: CourseStatus;

...

if (courseStatus == "draft") {
  ...
} else if (courseStatus == "published") {
  ...
} else {
  /* Teoricamente, esse else nunca deveria ser executado, 
   * mas como a execução será em javascript, qualquer
   * coisa pode vir aqui dentro.
   */
  
  unexpectedError(courseStatus);
}

function unexpectedError(value: never) {
  throw new Error(`Unexpected value: ${value}`);
}
```

Isso só funciona se todos os casos possíveis forem cobertos na checagem. Se faltar um caso, dá um erro dizendo que a atribuição não pode acontecer para uma variável never.

### Type Alias

Define um novo tipo.

```ts
type PageSize = 10 | 15 | 20;
```

O exemplo sa seção anterior ficaria:

```ts
let pageSize: PageSize = 10;
```

Pode ser usado para definir objetos:

```typescript
type NovoTipo {
  campo1: string;
  campo2: string;
};
```

No entanto, é preferível utilizar interfaces ao invés disso.

### Interfaces

```typescript
interface NovoTipo {
  campo1: string;
  campo2: string;
};
```

Solução preferível ao type alias.

#### Atributos Opcionais e Somente de Leitura

```typescript
interface NovoTipo {
  campo1?: string;  // Esse é opcional.
  readonly campo2: string; // Esse é só de leitura
};
```

Interfaces são extensíveis. Se em outra parte do código aparecer:

```ts
interface NovoTipo {
  campo3?: number;
}
```

Esse novo campo agora faz parte da interface.

Type aliases não são extensíveis.

#### Interseção de Tipos

Combinação de tipos:

```typescript
interface HasName { firstName: string, lastName: string }
interface HasAddress { address: string }
type Player = HasName & HasAddress;
```

#### Encurtamento de Sintaxe

```ts
interface NovoTipo {
  campo1: string;
  campo2: number;
}

const campo1 = "a",
      campo2 = 10;

const tipo:NovoTipo = {
  campo1,
  campo2
};
```

Não precisa fazer `this.campo1 = campo1`.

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

### Type Casting

```ts
const input = <HTMLInputElement> document.getElementById("id_do_campo");
```

ou

```ts
const input = document.getElementById("id_do_campo") as HTMLInputElement;
```

Essa última forma é chamada de type assertion e é menos comum mas é mais legível.

#### Compatibilidade entre Tipos

Em TS, a compatibilidade de tipos é constatada não pelo nome do tipo, mas pela sua estrutura interna. Se a estrutura interna for a mesma (ou for compatível), mesmo que os nomes sejam diferentes, os tipos são compatíveis.

Converter primeiro para any, e depois para outro tipo sempre funciona.

### Void Type

Uma função sem return é do tipo `void`.

### Tuplas

```typescript
type Tupla = [string, number];
let minhaTupla: Tupla = ['Fulano', 1];
```

É preferível definir um tipo de objeto e utilizar sempre que possível.

## Módulos

Um módulo é um bloco de código reutilizável cuja existência não impacta, acidentalmente, outros códigos.

Cada arquivo ts é tratado como um módulo em separado.

Coisas criadas em um arquivo precisam ser exportadas para serem usadas em outros arquivos. O arquivo que usa precisa importar.

Arquivo `module-import.ts`:

```ts
export const PAGE_SIZE = 100;
```

Arquivo `module-import.ts`:

```ts
import {PAGE_SIZE} from "./module-import";

const pageSize = PAGE_SIZE;
```

### Organizando um Módulo

Vamos implementar um conjunto de funcionalidades correlatas que, do ponto de vista do resto do sistema, podem ser encapsuladas como um módulo.

Vamos colocar os arquivos ts com suas devidas implementações dentro de uma pasta. Cara arquivo ts, como é considerado um módulo, terá vários exports das partes públicas para o restante do sistema.

Na raiz da pasta, crie um arquivo chamado `index.ts`. Esse arquivo fará o import de todos os elementos públicos de cada um dos outros arquivos, e fara o re-export desses elementos.

Imagine que a pasta que contém o `index.ts` se chame `meuModulo` e que ela esteja na raiz do projeto. Um arquivo ts que esteja na raiz do projeto e quaira utilizar coisas desse novo módulo vai escrever o seguinte import:

```ts
import {CoisaDoModulo} from "./meuModulo";
```

### Import As

`index.ts` dentro da pasta `meuModulo`:

```ts
export const COURSE_TOTAL = 20;

export interface Curso {
  titulo: string,
  subTitulo: string,
  qtdadeLicoes: number
};

export function printCourse(curso: Curso) {
  console.log(`curso ${curso.titulo}`);
};
```

Arquivo consumidor, na raiz do projeto:

```ts
import * as moduloX from "./meuModulo";
```

Com essa sintaxe, os elementos exportados no `index.ts` podem ser acessados como `moduloX.printCourse(...)`, por exemplo, e a IDE vai listá-los numa dropdown.

### Default Export

Um dos exports pode ser marcado como default:

```ts
export default function printCourse(curso: Curso) {
  console.log(`curso ${curso.titulo}`);
};
```

Esse export default pode ser importado de forma mais simples com a sintaxe:

```ts
import printCourse from "./meuModulo";
```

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

### Read Only Members

```typescript
private readonly name: string = '';
```

### Generics

Ao invés de escrever

```typescript
  function cloneArray(array: any[]): any[]
```

escreve

```typescript
  function cloneArray<T>(array: T[]): T[]
```

#### Partial

```ts
interface Curso {
  titulo: string,
  subTitulo: string,
  qtdadeLicoes: number
};

function updateCurso(cursoId: number, update:Partial<Curso>) {
  ...
}
```

`Partial<Curso>` é um objeto com todas as propriedades do objeto `Curso` opcionais.

#### Readonly

De forma similar, `Readonly<Curso>` é um objeto com as propriedades do objeto `Curso` readonly.

## Decorators

### De Método

Imagine um decorator @Log("level"). Um decorator é uma função com o mesmo nome da anotação:

```ts
function Log(level: string): MethodDecorator {
  return (target: any, 
          properKey: string, 
          descriptor: PropertyDescriptor) => { // factory method.

  }
}
```

O parâmetro `target` recebe o prototype da classe onde o decorator está inserido.

O parâmetro `propertyKey` indica o elemento do prototype onde o decorator está aplicado.

O parâmetro `descriptor` é o descritor do elemento identificado em `propertyKey`.

Dentro do corpo da factory method é possível acessar a função anotada, fazer coisas antes, chamar a função e fazer coisas depois.

```ts
return (target: any, 
        properKey: string, 
        descriptor: PropertyDescriptor) => { // factory method.
  
  const original function = descriptor.value; // recupera e guarda a função original
  descriptor.value = function(...args: any[]) { // Substitui a função original 
                                                // preservando os parâmetros originais
    // Executa algo antes de chamar a função original

    originalFunction.apply(this, args); // Chama a função original. 
                                        // this é o contexto original, por isso esse
                                        // código não podia estar numa arrow function.

    // Executa algo depois de chamar a função original.
  }
}
```

### De Classe

No caso de decorator de classe, o método que define o decorator deve retornar `ClassDecorator`. Nesse caso, o factory method tem um único argumento `constructor: Function`;

```ts
function SealClass(): ClassDecorator {
  return (constructor: Function) => { // factory method.
    // Código do decorator
  }
}
```

Nos casos em que um decorator não recebe argumentos, ao invés de retornar uma factory function, a própria função do decorator pode ser a factory:

```ts
function SealClass(constructor: Function) {
  // Código do decorator
}
```

Na hora de usar, ao invés de `@SealClass()`, usa `@SealClass`.

### De Propriedade

```ts
function DatabaseId(): PropertyDecorator {
  return (classPrototype: any, properKey: string) => { // factory method.
    // Código do decorator
  }
}
```

Se a propriedade for estática, o primeiro argumento é a constructor function.
