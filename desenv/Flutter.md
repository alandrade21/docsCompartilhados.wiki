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

### Named parameters

```dart
void nome_function({int param1, required int param2}) {...}
...
nome_function(param2: 345);
```

### Const

Declara coisas que são constantes em tempo de compilação. Por isso podem ser reutilizadas sempre que aparecerem no código.

### Wrapping widgets

Durante a codificação vai precisar fazer o wrapping de um widget por outro.

Dá pra fazer isso usando botão direito no widget. Opção refactor. Opção wrap with widget ou direto wrap with com o widget que quiser.

### Formatando o código

Coloca uma vírgula depois de cada fecha parenteses, com exceção do último (que tem o ponto e vírgula depois). Com isso o código é formatado de forma automática (ou utilizando o comando format do vscode via command palette menu - crtl + shift + p).

### Listas

São criadas com `[]` com elementos separados por vírgula.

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
