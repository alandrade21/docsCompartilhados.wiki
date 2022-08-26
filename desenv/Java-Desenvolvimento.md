Nesta página:

* [Lambda Functions](#lambda-functions)
* [Functional Interfaces](#functional-interfaces)
* [Method Reference](#method-reference)
* [Java Shell](#java-shell)
* [Módulos](#módulos)
  * [Dependências](#dependências)
  * [Dependências Transitivas](#dependências-transitivas)
  * [Módulos Agregadores](#módulos-agregadores)
  * [Serviços](#serviços)

## Lambda Functions

*Lambda functions* são funções anônimas, funções que não tem um nome.

Equivalem às *arrow functions* do javascript.

Sintaxe: `() -> {}`. Entre parênteses vem a lista de parâmetros. Entre chaves o corpo da função, que pode referenciar os parâmetros.

Uma lambda pode ser guardada em uma variável e passada como parâmetro.

Funções que antes eram implementadas como classes anônimas agora podem ser implementadas como lambda:

```java
/**
 * Prior Java 8
 */

Runnable runnable = new Runnable() {
  @Override
  public void run() {
      System.out.println("Inside Runnable 1");
  }
};

new Thread(runnable).start();

//Java 8 - Lambda Syntax
Runnable runnableLambda = () -> {
  System.out.println("Inside Runnable 2");
};

new Thread(runnableLambda).start();
```

## Functional Interfaces

São interfaces que contém apenas um método abstrato.

O compilador java a partir da versão 8 permite que functional interfaces sejam implementadas como *lambda functions*.

Existe a anotação `@FunctionalInterface`, que faz com que o compilador verifique se a classe anotada atende às especificações de uma functional interface (ser uma interface e conter apenas um único método abstrato).

No pacote `java.util.function` existem várias interfaces funcionais já criadas.

## Method Reference

É uma forma ainda mais resumida de se escrever uma lambda.

Exemplo com lambda:

```java
Function<String, String> toUpperCaseLambda = (s) -> s.toUpperCase();
```

O mesmo exemplo com method reference:

```java
Function<String, String> toUpperCaseMethodReference = String::toUpperCase;
```

Muito útil para chamar `System.out::println`:

```java
Consumer<String> consolePrinter = System.out::println;
```

É possível chamar um construtor do mesmo jeito: `Classname::new`. Isso é chamado de *Constructor Reference*.

## Java Shell

Ambiente REPL (Read Evaluate Print Loop), para testar a linguagem.

Roda com `jshell -v`. `-v` liga o verbose mode.

Se o jshell entrar em loop infinito em uma execução, interrompe a execução com `ctrl + c`.

Sai do jshell com `/exit`.

## Módulos

A estrutura de um projeto modular é diferente:

``` txt
src
 |__ hello
      |__ br.com.pacote
      |    |__ HelloModules.java
      |__ module-info.java
```

Há um novo nível entre a pasta `src` e os pacotes. Esse novo nível é a pasta onde fica o arquivo `module-info.java` de declaração do módulo.

O módulo deve ter o mesmo nome da pasta do módulo. Assim, no exemplo acima, a declaração do módulo ficaria:

```java
module hello {
  
}
```

Na prática, numa IDE, a pasta de código fonte deve ser configurada para `src/hello` (seguindo o exemplo acima), e a pasta de *output* também deve replicar essa estrutura, ou seja, ela ficaria `bin/hello`.

No caso de outros módulos nesse mesmo projeto, cada um teria sua pasta de fonte e de *output* separadas.

### Dependências

Agora imagine uma situação onde um módulo `cliente` precise consumir um módulo `api`, que precisa consumir um módulo `domínio`.

```txt
cliente ---> api ---> domínio
```

A definição dos módulos fica:

```java
module cliente {
  requires br.com.api; 
}

module api {
  exports br.com.api; 
  requires br.com.dominio; 
}

module dominio {
  exports br.com.dominio;
}
```

Dependências necessárias apenas para compilação (como anotações, por exemplo) podem ser expressas com `requires static`.

```java
module framework {
  requires static lombok;
}
```

### Dependências Transitivas

Usando o mesmo exemplo da seção anterior, imagine agora que no módulo `api` há uma classe chamada `Serviço` que publique o método `public Retorno fazAlgumaCoisa()`, e que a classe `Retorno` está definida no módulo `dominio`, de forma que o código no módulo cliente chame algo do tipo `Retorno retorno = servico.fazAlgumaCoisa();`. Essa chamada retornará o seguinte erro: `Retorno is defined in an inaccessible class or interface`.

Há duas soluções para esse problema. A primeira, menos elegante, é colocar a dependência ao módulo `dominio` no módulo cliente:

```java
module cliente {
  requires br.com.api; 
  requires br.com.dominio; 
}
```

Essa solução é pouco elegante porque transforma o grafo de dependências de:

```txt
cliente ---> api ---> domínio
```

Em:

```txt
cliente ---> api
        |     |
        |     |
        |     v
        --> dominio     
```

A melhor solução seria transformar a dependência do módulo `api` ao módulo `dominio` numa dependência transitiva:

```java
module api {
  exports br.com.api; 
  requires transitive br.com.dominio; 
}
```

Esse mesmo raciocínio deve ser utilizado para tipos utilizados em atributos e tipos de exceções lançadas pelos serviços de um módulo que residam em outros módulos.

Se a compilação for feita com a opção `-Xlint:exports`, o compilador gerará um *warning* para todos os `requires` que deveriam ser transitivos e não são.

### Módulos Agregadores

Imagine um projeto de uma biblioteca que possui vários módulos pouco relacionados entre si, de forma que um consumidor possa utilizar apenas alguns módulos e ignorar outros.

Para evitar que um consumidor tenha que ficar declarando módulos específicos da lib, o que pode ser confuso, é possível declarar um módulo agregador que possua apenas as dependências transitivas para todos os demais módulos da lib, de forma que o cliente use apenas este módulo agregador. Na prática, esse módulo agregador funciona como uma fachada para sua lib.

Exemplo desse módulo agregador:

```java
module library {
  requires transitive library.one;
  requires transitive library.two;
  requires transitive library.three;
}
```

Ainda seria possível para um cliente usar apenas um módulo específico.

O uso dessa solução é particularmente útil quando é necessário quebrar um módulo que ficou muito grande em módulos menores, mantendo a retrocompatibilidade.

### Serviços

Imagine que seu módulo `cliente` precisa consumir serviços de provedores desconhecidos. Então uma interface para esses serviços é criada num módulo `api`.

Usemos a interface hipotética abaixo:

```java
package br.eti.alandrade21.api;
...
public interface Servico {

   String getName();

   double execute(...);
}
```

O módulo `api` ficaria:

```java
module api {
   exports br.eti.alandrade21.api;
}
```

Enquanto o módulo `client` ficaria:

```java
module client {
   requires br.eti.alandrade21.api;
}
```

Um primeiro provedor desse serviço, implementando-o em um módulo `servicoX`, utilizando uma classe concreta `br.com.provedor1.ServicoImpl` (que implementa a interface `br.eti.alandrade21.api.Servico`), teria seu módulo definido da seguinte forma:

```java
module servicoX {

   requires br.eti.alandrade21.api;

   provides br.eti.alandrade21.api.Servico
       with br.com.provedor1.ServicoImpl;
}
```

A cláusula `provides` informa que esse módulo fornece uma implementação para a interface `Serviço` através da classe `ServicoImpl`. Repare que essa classe concreta não é exportada pelo módulo, ficando encapsulada.

Para o cliente consumir este serviço é necessário alterar seu módulo da seguinte forma:

```java
module client {
   requires br.eti.alandrade21.api;

   uses br.eti.alandrade21.api.Servico;
}
```

A cláusula `uses` informa que este módulo deseja consumir classes que implementem a interface `br.eti.alandrade21.api.Servico` como serviços.

Para atender essa necessidade, o sistema de módulos do java implementa um `ServiceLoader`.

O `client` precisa inserir em seu código o seguinte bloco:

```java
Iterable<Servico> servicos = ServiceLoader.load(Servico.class); 

for (Servico servico: servicos) { 
   System.out.println(servico.getName() + ": " + servico.execute(...));
}
```

`ServiceLoader.load(Servico.class)` busca, no *module path* por todos os provedores do serviço `br.eti.alandrade21.api.Servico`, os instancia e retorna um `Iterable` com todas as instâncias criadas.

Dessa forma, as classes concretas que implementam os serviços não precisam estar presentes em tempo de compilação do cliente. É importante perceber que em tempo de execução pode não haver nenhum implementação disponível.

Para que a classe que implementa a interface seja instanciada pelo *service loader*, essa classe deve ter um construtor padrão público, ou deve prover um método estático de instanciamento, chamado `provider()`, e cujo tipo de retorno é o tipo da classe concreta que implementa a interface. No caso do exemplo acima, esse método provider para a classe `ServicoImpl` ficaria:

```java
public class ServicoImpl implements Servico {
  ...

  public static ServicoImpl provider() {
    return new ServicoImpl();
  }

  private ServicoImpl(){};

  ...
}
```

Por fim, é recomendável colocar o `ServiceLoader.load(Servico.class)` dentro da interface, assim:

```java
package br.eti.alandrade21.api;
...
public interface Servico {

   String getName();

   double execute(...);

  static Iterable<Analyzer> getServices() {
    return ServiceLoader.load(Analyzer.class); 
  }
}
```

Isso faz com que o cliente não tenha que saber nada sobre *service loaders*. Agora, para obter a lista dos *impl* é só chamar `Servico.getServices()`.

O módulo api precisa ser alterado da seguinte forma:

O módulo `api` ficaria:

```java
module api {
   exports br.eti.alandrade21.api;

   uses br.eti.alandrade21.api.Servico;
}
```

Obviamente a cláusula `uses` sai do módulo `Cliente`.

### Dependências opcionais

```java
module framework {
  requires static fastjsonlib;
  uses javamodularity.fastjsonlib.FastJson;
}

FastJson fastJson =
  ServiceLoader.load(FastJson.class)
               .findFirst() // Retorna um empty Optional se não achar
               .orElse(getFallBack());
```
