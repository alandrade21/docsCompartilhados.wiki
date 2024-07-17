## Instalação

A instalação do ecossistema flutter é feita seguindo as instruções da [página oficial](https://docs.flutter.dev/get-started/install).

Atualizações do flutter são feitas pelo comando `flutter upgrade`.

No vsCode usa a flutter extension.

## Novo projeto

Cria uma pasta (nomes separados por underscore) como raiz dos projetos.

`flutter create <nome_projeto>`

Esse comando cria a pasta `nome_projeto` junto com o novo projeto.

Os arquivos de código ficam na pasta `/lib`. O arquivo principal é o `main.dart`.

`pubspec.yaml` é onde fica a declaração dos pacotes e recursos em uso no projeto.

## Linguagem Dart

### Nome dos arquivos

Se a classe se chama `GradientContainer`, o arquivo que a contém deve se chamar `gradient_container.dart`.

### Formatando o código

Coloca uma vírgula depois de cada fecha parenteses, com exceção do último (que tem o ponto e vírgula depois). Com isso o código é formatado de forma automática (ou utilizando o comando format do vscode via command palette menu - crtl + shift + p).

### Named parameters

```dart
void nome_function({int param1, required int param2}) {...}
...
nome_function(param2: 345);
```

### Wrapping widgets

Durante a codificação vai precisar fazer o wrapping de um widget por outro.

Dá pra fazer isso usando botão direito no widget. Opção refactor. Opção wrap with widget ou direto wrap with com o widget que quiser.

### Listas

São criadas com `[]` com elementos separados por vírgula.

### Variáveis

Uma variável pode ser criada com `var` ao invés de um tipo. Neste caso, o tipo da variável é inferido pela sua inicialização. Mas se a variável não for imediatamente inicializada, ela fica com o tipo `dynamic`. Não é recomendado esse tipo de uso. Variáveis que não são imediatamente inicializadas devem ter seu tipo definido em sua declaração.

Variáveis que tem um tipo mas não são imediatamente inicializadas geram um erro, indicando que seu conteúdo pode ser nulo. Para dizer que `null` é um valor aceitável, o tipo deve terminar com uma `?`: `Aligment? startAlignment;`.

### Const

Declara coisas que são constantes em tempo de compilação. Por isso podem ser reutilizadas sempre que aparecerem no código.

Constantes que não são constantes em tempo de compilação, mas em tempo de execução, devem ser declaradas com `final`.

### Construtores

Com lista de inicialização no construtor.

```dart
class MinhaClasse {
  MinhaClasse(String dado): this.dado = dado;

  String dado;
  ...
}
```

Uma maneira mais curta de escrever a mesma coisa.

```dart
class MinhaClasse {
  MinhaClasse(this.dado);

  String dado;
  ...
}
```

Métodos construtores podem ser criados com comportamentos padrão:

```dart
const GradientContainer(this.color1, this.color2, {super.key});

const GradientContainer.purple({super.key})
    : this.color1 = Colors.deepPurple,
      this.color2 = Colors.indigo;

final Color color1;
final Color color2;
```

### Imagens e Assets

Cria uma pasta `assets` na raiz do projeto e copia as imagens para a subpasta `images` (os nomes não são padrão).

Vai no arquivo `pubspec.yaml`, acha a seção `assets` (descomenta se estiver comentada), e insere os caminhos relativos para as imagens como itens aninhados ao `assets` (iniciando com `-`).

```yaml
assets:
  - assets/images/image1.png'
```

Para acessar essas imagens usa o widget `Image` na forma `Image.asset(name)`, onde o `name` é o caminho relativo para a imagem, o mesmo caminho fornecido no arquivo `pubspec.yaml`.

Esse construtor tem um parâmetro `width` que permite ajustar o tamanho da imagem.

### Stateless widgets

Serve quando vc precisa receber algum dado e cuspir um widget.

```dart
class MeuWidget extends StatelessWidget {
  MeuWidget(this.color1, this.color2, {super.key});

  MeuWidget.purple({super.key}):
    color1 = Colors.deepPurple,
    color2 = Colors.indigo;
  ...
  final Color color1; // constantes. Podia ser const. const é constante em tempo de 
  final Color color2; // compilação.
  ...
  @override
  Widget build(BuildContext context) {
    return //<<código de construção do widget>>
  }
}
```

### Statefull widget

Serve quando uma variável interna muda e, por isso, a renderização da UI deve mudar.

```dart
class MeuWidget extends StatefulWidget {

  const MeuWidget({super.key});
  ...
  @override
  State<MeuWidget> createState() {
    return _MeuWidgetState();
  }
}

class _MeuWidgetState extends State<MeuWidget> {

  var controle = "x";

  void trocaControle() {
    setState(() { // Set state atualiza a UI com as alterações de estado.
      controle = "y";
    });
  }

  @override
  Widget build(BuildContext context) {
    return //<<código de construção do widget>>
  }
}
```

Elementos cujo nome começa com **underscore** são elementos privados.

## Widegets

Há um catálogo de widgets na documentação do flutter.

### Material design

Flutter por default usa google [material design](material.io).

No main.dart

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: Scaffold(
        backgroundColor: Colors.deepPurple,
        body: Center(
          child: Text('Hello World!'),
        ),
      ),
    );
  }
}
```

### Column

```dart
Column(
  mainAxisSize: MainAxisSize.min, // Provoca a centralização vertical do conteúdo.
  children: [
    ... // Lista de widgets a serem empilhados
  ],
);
```

Para centralização horizontal, coloca Column dentro de um Center.

```dart
Center(
  child: Column(
    ...
  ),
);
```

### SizedBox - Espaçamento entre Widgets

Pode ser feito com a propriedade `padding` presente na maior parte dos widgets.

`padding: EdgeInsets.all(10),`

`padding: const EdgeInsets.only(top: 10,),`

O mais comum é usar o widget `SizedBox` entre os widgets onde o espaço deve ficar.

```dart
children: [
  Image.asset(
    ...
  ),
  const SizedBox(
    height: 20, // Tb pode setar width.
  ),
  TextButton(
    ...
  ),
]
```

### Buttons

#### TextButton

```dart
TextButton(
  onPressed: fazAlgumaCoisa, // Ponteiro para uma função definida na classe. Pode ser (){}.
  style: TexButton.styleFrom(
    foregroundColor: Colors.white,
    textStyle: const TextStyle(
      color: Colors.white, // exemplo, é redundante com o de cima.
      fontSize: 28,
    )
  ),
  child: const Text('Button Text');
);
```