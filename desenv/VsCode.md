Nesta página:

1. [Configs](#configs)
1. [Usar com Java](#usar-com-java)
   1. [Instalação](#instalação)
   1. [Buscas](#buscas)

## Configs

Toda configuração é feita no arquivo `.vscode/setings.json`.

Para corrigir erro de `experimental decorator`:

```json
"typescript.tsdk": "/usr/lib/node_modules/typescript/lib"
```

Para aumentar fontes do ambiente:

```json
"editor.fontSize": 14
"window.zoomLevel": 2
```

Para resolver problemas de endentação no código:

```json
"editor.tabSize": 2
"editor.detectIndentation": false
```

## Usar com Java

### Instalação

Instale as seguintes extensões:

1. [anguage Support for Java™ by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.java)
1. [Debugger for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-debug)
1. [Test Runner for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-test)
1. [Maven for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-maven)
1. [Project Manager for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-dependency)
1. [Visual Studio IntelliCode](https://marketplace.visualstudio.com/items?itemName=VisualStudioExptTeam.vscodeintellicode)

Outras extensões:

1. [Spring Boot Extension Pack](https://marketplace.visualstudio.com/items?itemName=Pivotal.vscode-boot-dev-pack)
1. [Community Server Connectors](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-community-server-connector) (o servidor tomcat está aqui)
1. [Checkstyle for Java](https://marketplace.visualstudio.com/items?itemName=shengchen.vscode-checkstyle)
1. [SonarLint](https://marketplace.visualstudio.com/items?itemName=SonarSource.sonarlint-vscode)

#### Referências

* [Java in Visual Studio Code](https://code.visualstudio.com/docs/languages/java)
* [Getting Started with Java in VS Code](https://code.visualstudio.com/docs/java/java-tutorial)

### Buscas

`ctrl+T` (se o arquivo não estiver aberto acha na árvore), ou `ctrl+P` (quick open). Esses comandos abrem uma caixa de busca no topo do app.

Começar a busca com `#` busca em todo workspace.

Começar a busca com @ busca no arquivo atualmente aberto.

Com Spring Boot:

* `@/` shows all defined request mappings (mapped path, request method, source location)
* `@+` shows all defined beans (bean name, bean type, source location)
* `@>` shows all functions (prototype implementation)
* `@` shows all Spring annotations in the code
