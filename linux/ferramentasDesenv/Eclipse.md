1. [Lançamento no Gnome 3](#lançamento-no-gnome-3)
1. [Plugins](#plugins)
1. [Configuração da IDE](#configuração-da-ide)
   1. [Exportando e Importando Configurações](#exportando-e-importando-configurações)
   1. [Eclipse.ini](#eclipse.ini)
   1. [Tema Escuro](#tema-escuro)
   1. [Corretor Ortográfico](#corretor-ortográfico)
   1. [Encoding](#encoding)
   1. [Templates de Comentários](#templates-de-comentários)
   1. [Versão do Java](#versão-do-java)
   1. [Maven](#maven)
   1. [Tomcat](#tomcat)

## Lançamento no Gnome 3

Em caso de problemas no lançamento do eclipse, pode ser necessário colocar a seguinte linha no `eclipse.ini`.

```yaml
--launcher.GTK_version
2
```

Essa linha deve ficar antes da opção `-vmargs`.

## Plugins

* **Darkest Dark**: Skin escura para a IDE.
* **Spring Tools**: Conjunto de ferramentas para utilização da framework Spring.
* **Lombok**: Plugin para processamento de anotações para evitar a necessidade de escrever vários códigos repetitivos, como getter's e setter's, através do uso de anotações.
* **mmm-Templates Variables**: Plugin para permitir referenciar informações do POM do projeto em templates de documentação.

## Configuração da IDE

Todas as configurações feitas a partir da interface da IDE, a partir do menu `Window > Preferences`, são gravadas na pasta escolhida como *workspace* durante a abertura da IDE. Assim sendo, se você trocar a versão da IDE mas continuar utilizando a mesma pasta de *workspace*, não será necessário refazer estas configurações. No entanto, se você abrir a ferramenta em outra pasta de *workspace*, você terá que refazer estas configurações, mesmo não tendo trocado a versão da IDE.

### Exportando e Importando Configurações

Depois de toda configuração feita, é possível salvar para arquivo todas as configurações de uma workspace, e carregar esse arquivo em outra workspace. A janela `Window > Preferences` possui a funcionalidade de exportar e importar configurações.

![Opções de importação e exportação no Eclipse Proton](img/importExportProton.png)

Na tela chamada `Export Preferences`, garanta que a opção `Export all` esteja selecionada, escolha o arquivo para onde a exportação será feita e clique no botão `Finish`.

![Janela de preferências da exportação](img/exportPreferences.png)

Na tela chamada `Import Preferences`, garanta que a opção `Import all` esteja selecionada, escolha o arquivo para onde a exportação será feita e clique no botão `Finish`.

![Janela de preferências da importação](img/importPreferences.png)

### Eclipse.ini

Abra o arquivo `eclipse.ini`, que se encontra na raiz do diretório de instalação do seu Eclipse.

Procure, nesse arquivo, a entrada `-Xms` e aumente o valor que lá se encontra para `1024m`.

Procure, nesse arquivo, a entrada `-Xmx` e aumente o valor que lá se encontra para `2048m`.

Verifique se esse arquivo possui uma entrada semelhante a `-javaagent:/opt/eclipseOxygen/lombok.jar`. No seu arquivo, ao invés do caminho `/opt/eclipseOxygen` deve estar o caminho para a sua instalação do Eclipse. Essa entrada é responsável por fazer o plugin `lombok` funcionar. Caso ela não esteja presente, isso será um sinal de que esse plugin não está instalado. É de vital importância que esse este plugin esteja instalado para a correta compilação do código fonte.

A imagem abaixo mostra um exemplo do conteúdo do arquivo `eclipse-ini` corretamente configurado.

![Configuração do arquivo eclipse.ini](img/configEclipseIni.png)

### Tema Escuro

Para que o Eclipse funcione corretamente com o tema escuro, é necessário ter instalado o plugin `Darkest Dark`.

Para utilizar o tema escuro, abra o menu `Window > Preferences`. Na janela `Preferences`, na árvore lateral, abra o agrupador `General` e selcione o item `Appearence`. Selecione a *check box* `Enable theming` e na *combo box* `theme` selecione a opção `DevStyle Theme`, conforme mostrado na imagem abaixo.

![Selecionando o tema escuro no eclipse](img/selectThemePref.png)

Para fazer um ajuste fino do tema, clique no link `Open Color Themes page`. Você será levado para a opção `DevStyle > Color Themes` da janela `Preferences`. Sugerimos que você selecione:

* Em `workbench theme` a opção `Dark Gray (Darkest Dark)`.
* Em `Icon colors` a opção `Primary Colors`.
* Em `Editor theme` a opção `Solarized Dark`.

Conforme mostrado na imagem abaixo.

![Ajustando as cores do tema escuro](img/colorThemePref.png)

Fique à vontade para escolher um ajuste de cores que mais lhe agrade.

### Corretor Ortográfico

Baixe para a sua máquina o arquivo [eclipse-pt_BR.dic](https://github.com/alandrade21/docsCompartilhados/blob/master/eclipse-pt_BR.dic) para a sua máquina.

No Eclipse, abra o menu `Window > Preferences`. Na janela `Preferences`, na árvore lateral, abra o agrupador `General > Editor > Text Editors` e selecione o item `Spelling`. Na combo box `Platform dictionary` selecione a opção `none`, e no campo `User defined dictionary` selecione o caminho para o arquivo `eclipse-pt_BR.dic` na sua máquina, conforme mostrado na imagem abaixo.

![Configurando o corretor ortográfico](img/spellingPref.png)

### Encoding

Essa é uma das configurações mais importantes. Sem ela, o processo de *build* e empacotamento de um WAR feito por dentro do Eclipse poderá gerar problemas de *encoding*.

Neste tópico será necessário fazer duas configurações.

A primeira é feita no menu `Window > Preferences`. Na janela `Preferences`, na árvore lateral, abra o agrupador `General`, selecione o item `Workspace` e confira se no conjunto de radio buttons `Text file encoding` está selecionada a opção `Default (UTF-8)`, conforme mostrado na imagem abaixo.

![Primeira configuração de encoding no Eclipse](img/workspaceEncoding.png)

Caso essa opção não esteja utilizando o *encoding* `UTF-8` (pode ser que essa opção esteja utilizando a codificação `ISO-8859-1`, principalmente se o seu sistema operacional for o Windows), você deve selecionar a opção `Other` e escolher `UTF-8` na combo box dessa opção.

A segunda configuração de *encoding* também é feita no menu `Window > Preferences`. Na janela `Preferences`, na árvore lateral, abra o agrupador `General`, selecione o item `Content Types`, e na list box `Content types` abra o agrupador `Text`, selecione o item `Java Properties File`, preencha o campo `Default encoding`, na base da janela, com `UTF-8` e pressione o botão `Update`, de acordo com a imagem abaixo.

![Segunda configuração de encoding no Eclipse](img/contentTypesConfig.png)

Sem esta última configuração, podem ocorrer diversos problemas de *encoding* com strings carregadas a partir de arquivos de propriedades quando o *build* for feito por dentro do Eclipse.

### Templates de Comentários

A arquitetura de micro serviços define templates de comentários a serem colocados no topo de cada arquivo, antes de cada declaração de classe e antes da declaração de cada método. Para que estes templates funcionem, seu eclipse deve ter instalado o plugin `mmm-TemplatesVariables`.

Para fazer a configuração dos templates de comentários, abra o menu `Window > Preferences`. Na janela `Preferences`, na árvore lateral, abra o agrupador `Java > Code Style` e selecione o item `Code Templates`. Na list box `Configure generated code and comments`, abra o agrupador `Comments`. Essa situação é mostrada na imagem abaixo:

![Configurando templates de comentários no Eclipse](img/templatesComentariosConfig.png)

Selecione o sub item `Files` e clique no botão `Edit...`. Na janela `Edit Template`, cole o texto abaixo no campo `Pattern` (se necessário substitua qualquer texto já existente nesse campo) e pressione o botão `OK`.

```java
/*
 * Copyright (c) Companhia Nacional de Abastecimento - Conab
 *
 * Este software é confidencial e propriedade da Conab.
 * Não é permitida sua distribuição ou divulgação do seu conteúdo sem
 * expressa autorização da Conab.
 * Este arquivo contém informações proprietárias.
 */
```

Esse template colocará o comentário acima no topo de todo arquivo de código java criado no Eclipse.

Selecione o sub item `Types` e clique no botão `Edit...`. Na janela `Edit Template`, cole o texto abaixo no campo `Pattern` (se necessário substitua qualquer texto já existente nesse campo) e pressione o botão `OK`.

```java
/**
 * @author ${user}
 * @since ${project_version}, ${date}
 */
```

Esse template atuará toda vez que você criar uma nova classe (ou interface, ou enum, etc...). Essa nova classe já virá com um comentário conforme o exemplo abaixo:

```java
/**
 * @author andre.andrade
 * @since 1.0.1, 20 de mar de 2019
 */
public class NovaClasse {
    ...
}
```

Assim, o campo `${user}` é substituído pelo nome do usuário logado na máquina, o campo `${project_version}` é substituído pelo número de versão contido no arquivo POM do projeto (essa substituição é feita pelo plugin `mmm-TemplatesVariables`) e o campo `${date}` é substituído pela data atual.

Selecione o sub item `Methods` e clique no botão `Edit...`. Na janela `Edit Template`, cole o texto abaixo no campo `Pattern` (se necessário substitua qualquer texto já existente nesse campo) e pressione o botão `OK`.

```java
/**
 * @author ${user}
 * @since ${project_version}, ${date}
 *
 * ${tags}
 */
```

Esse template atuará toda vez que você criar um comentário em um método de uma classe (on interface, ou enum, etc.) digitando `/**` e pressionando enter. O comentário criado será como o exemplo abaixo:

```java
/**
 *
 * @author andre.andrade
 * @since 1.0.1, 20 de mar de 2019
 *
 * @param Entrada
 * @return
 * @throws AlgumaCoisaHorrivelException
 */
public String fazAlgumaCoisa(String Entrada) throws AlgumaCoisaHorrivelException {
    ...
}
```

Aqui, a única novidade é a variável `${tags}`, que escaneia a assinatura do método e coloca as entradas javadoc `@param`, `@return` e `@throws` quando necessário e na quantidade necessária.

### Versão do Java

A versão do Java a ser utilizada é a 8. Assim, existem duas verificações a serem feitas no seu eclipse.

A primeira é no menu `Window > Preferences`. Na janela `Preferences`, na árvore lateral, abra o agrupador `Java`, selecione o item `Compiler` e verifique se a opção `1.8` está selecionada no combo box da opção `Compiler compliance level`, conforme a imagem abaixo:

![Configurando a versão do compilador Java no Eclipse](img/javaCompilerPref.png)

A segunda é no menu `Window > Preferences`. Na janela `Preferences`, na árvore lateral, abra o agrupador `Java`, selecione o item `Installed JREs` e verifique se a JRE em uso é a versão 8, conforme a imagem abaixo:

![Verificação da JRE em uso pelo Eclipse](img/jreConfig.png)

### Maven

No linux, caso o Maven tenha sido instalado por vias normais (gerenciador de pacotes apt), o arquivo `settings.xml` fica no diretório `/usr/share/maven/conf/`. No Windows, esse arquivo fica na pasta `conf` dentro do diretório de instalação do Maven.

É necessário dizer para o Eclipse utilizar o Maven instalado no sistema operacional. Para isso, no Eclipse, acesse o menu `Window > Preferences`. Na janela `Preferences`, na árvore lateral, abra o agrupador `Maven` e selecione o item `Installations`. Por padrão o Eclipse vem com uma versão embarcada do Maven, conforme mostrado na imagem abaixo:

![Eclipse usando uma versão embarcada do Maven](img/embbededMaven.png)

Para trocar a versão a ser utilizada do Maven, clique no botão `Add...`. Na janela `New Maven Runtime` (mostrada na imagem abaixo), selecione a opção `External` em `Installation type` e aponte o campo `Installation home` para o diretório de instalação do Maven. No linux, esse diretório é o `/usr/share/maven`. Clique no botão `Finish`.

![Configurando o Eclipse para usar a versão de Maven instalada no sistema operacional](img/newMavenRuntime.png)

A versão adicionada na janela anterior deve aparecer na janela `Preferences`, já selecionada como a versão atualmente em uso.

O próximo passo é apontar o local do arquivo `settings.xml` global para o Eclipse. Para isso, no Eclipse, acesse o menu `Window > Preferences`. Na janela `Preferences`, na árvore lateral, abra o agrupador `Maven` e selecione o item `User Settings`. A imagem abaixo mostra essa opção:

![Apontando o arquivo de configuração global para o Eclipse](img/settingsLocationPref.png)

Indique, no campo `Global Settings`, o arquivo `settings.xml` global, que no Windows está na pasta `conf` do diretório de instalação do Maven, e no Linux está na pasta `/usr/share/maven/conf`.

// TODO Alterar para uso pessoal

Por fim, a última configuração é adicionar o catálogo de arquétipos Maven da Conab ao Eclipse. Para isso, no Eclipse, acesse o menu `Window > Preferences`. Na janela `Preferences`, na árvore lateral, abra o agrupador `Maven`, selecione o item `Archetypes` e clique no botão `Add Remote Catalog...`, conforme mostrado na imagem abaixo:

![Adicionando o catálogo de arquétipos da Conab no Eclipse](img/remoteCatalog.png)

Na janela `Remote Archetype Catalog` preencha o campo `Catalog File` com o endereço `http://nexus.conab.gov.br/service/local/repositories/conab-2.0/content/archetype-catalog.xml` e aperte o botão `OK`, conforme mostrado na imagem abaixo:

![Configurando o endereço do catálogo da Conab no Eclipse](img/remoteArchetypeCatalog.png)

### Tomcat

O servidor de aplicações utilizado é o Tomcat, na versão 8.5+.

Para configurar o Eclipse para usar este servidor, no Eclipse, acesse o menu `Window > Preferences`. Na janela `Preferences`, na árvore lateral, abra o agrupador `Server`, selecione o item `Runtime Environment` e clique no botão `Add...`, como mostrado na imagem abaixo:

![Adicionando uma runtime do Tomcat no Eclipse](img/addServerPref.png)

Na janela `New Server Runtime Environment` selecione a opção `Apache Tomcat v8.5` (ou a versão que você está utilizando) e clique no botão `Next >`, conforme a figura abaixo:

![Selecionando o Tomcat 8.5 como servidor no Eclipse](img/newServerRuntimeEnvironment.png)

Na próxima tela da janela `New Server Runtime Environment`, aponte o campo `Tomcat installation directory` para o diretório onde está instalado o seu Tomcat e pressione o botão `Finish`, conforme a imagem abaixo:

![Selecionando o Tomcat 8.5 como servidor no Eclipse passo 2](img/newServerRuntimeEnvironmentFinish.png)

Agora, caso ainda não esteja aberta, abra a *view* Server (`Window > Show View > Server`). Caso ainda não haja um servidor configurado nessa *view*, aparecerá o link `No server are available. Click this link to create a new server...`. Clique neste link. Casa já haja outro servidor configurado nessa *view*, clique nela com o botão direito e selecione a opção `New > Server` no menu de contexto. A *view* server é mostrada na imagem abaixo:

![View server no Eclipse](img/viewServer.png)

Na janela `New Server`, no campo `Select the server type`, selecione a opção `Tomcat v8.5 Server` e no campo `Server runtime environment` selecione a runtime configurada nos passos anteriores deste texto, conforme a imagem abaixo:

![Selecionando a runtime do novo servidor no Eclipse](img/newServer.png)

Assim que seu novo servidor estiver aparecendo na *view* Server, dê um duplo clique nele, para abrir a janela de propriedades desse servidor. Na janela de propriedades do servidor, localize o agrupador `Server Locations` e selecione o radio button com a opção `Use Tomcat installation (takes control of Tomcat installation)`.

Ainda na janela de propriedades do servidor, localize o agrupador `General Information`. Dentro desse agrupador você encontrará um link `Open launch configuration`. Clique nesse link.

Os dois passos descritos nos dois parágrafos anteriores estão marcados na imagem abaixo:

![Configurando as propriedades do servidor no Eclipse](img/propriedadesServidor.png)

Será necessário pressionar o botão de `save` do eclipse, para gravar todas as configurações feitas.
