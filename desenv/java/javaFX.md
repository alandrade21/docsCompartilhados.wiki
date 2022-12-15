Nesta página:

* [Maven](#maven)
* [Estrutura JavaFX e Ciclo de Vida](#estrutura-javafx-e-ciclo-de-vida)
* [Passagem de Parâmetros para a Aplicação](#passagem-de-parâmetros-para-a-aplicação)

## Maven

Ao criar um projeto novo, o template `org.openjfx.javafx-archetype-fxml` do maven central.

Um projeto javaFX tem as seguintes dependências:

```xml
<dependency>
  <groupId>org.openjfx</groupId>
  <artifactId>javafx-controls</artifactId>
  <version>19</version>
</dependency>
<dependency>
  <groupId>org.openjfx</groupId>
  <artifactId>javafx-fxml</artifactId>
  <version>19</version>
</dependency>
<dependency>
  <groupId>org.openjfx</groupId>
  <artifactId>javafx-web</artifactId>
  <version>19</version>
</dependency>
```

`javafx.base` é uma dependência transitiva. Outros pacotes podem ser acrescidos, a depender das necessidades, como `javafs.graphics`, ou suporte à 3D.

Ainda é necessário o plugin abaixo:

```xml
<plugin>
  <groupId>org.openjfx</groupId>
  <artifactId>javafx-maven-plugin</artifactId>
  <version>0.0.6</version>
  <executions>
    <execution>
      <!-- Default configuration for running -->
      <!-- Usage: mvn clean javafx:run -->
      <id>default-cli</id>
      <configuration>
        <mainClass>br.eti.alandrade21.myApp/br.eti.alandrade21.myApp.Launcher</mainClass>
      </configuration>
    </execution>
    <execution>
      <!-- Configuration for debugging -->
      <id>debug</id>
      <configuration>
        <options>
          <option>-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=*:8000</option>
        </options>
        <mainClass>br.eti.alandrade21.myApp/br.eti.alandrade21.myApp.Launcher</mainClass>
      </configuration>
    </execution>
  </executions>
</plugin>
```

Essa configuração define qual é a classe com o método main, no formato `nome-do-módulo/nome-da-classe`.

No projeto é necessário a definição do `module-info.java`. Um exemplo abaixo:

```java
module br.eti.alandrade21.myApp {
  requires javafx.controls;
  requires javafx.fxml;
  requires javafx.web;
  requires javafx.graphics;

  opens br.eti.alandrade21.myApp to javafx.fxml;
  opens br.eti.alandrade21.myApp.controller to javafx.fxml;

  exports br.eti.alandrade21.myApp;
}
```

O primeiro bloco declara quais pacotes do jFX serão utilizados pelo seu sistema.

O javaFX faz uma série de *reflections* com o seu código. Para permitir esses *reflections* é necessário as cláusulas `open`.

## Estrutura JavaFX e Ciclo de Vida

```java
package br.eti.alandrade21.myApp;

import javafx.application.Application;
import javafx.stage.Stage;
import java.Exception;

/**
 * JavaFX App
 */
public class Launcher extends Application {
  
  public static void main(String[] args) {
      launch();
  }

  @Override
  public void start(Stage stage) throws Exception {
    
    // Disparo da aplicação.
  }
}
```

O método `launch()` só retorna qdo todas as janelas são fechadas (`javafx.application.Platform.setImplicitExit(true)`, o que vem setado por padrão), ou quando `javafx.application.Platform.exit()` é chamado.

Após o disparo do método `launch()`, o javaFX chama os seguintes métodos da classe que herda de `Applications`:

* O construtor padrão.
* O método init().
* O método start(stage).
* O método stop().

`init` e `stop` estão vazios na classe `Application`.

## Passagem de Parâmetros para a Aplicação

```java
@Override
public void start(Stage stage) {
  // Get application parameters
  Parameters p = this.getParameters();
  Map<String, String> namedParams = p.getNamed();
  List<String> unnamedParams = p.getUnnamed();
  List<String> rawParams = p.getRaw();

  ...
}
```

Parâmetros nomeados são passados na forma `--key=value`. Então na seguinte linha de parâmetros `... Anna Lola --width=200 --heigh=100`:

* Há dois parâmetros não nomeados e dois nomeados.
* A lista de parâmetros *raw* conteria algo como `[Anna, Lola, --width=200, --height=100]`.
