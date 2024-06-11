## Instalação

A instalação do ecossistema flutter é feita seguindo as instruções da [página oficial](https://docs.flutter.dev/get-started/install).

Atualizações do flutter são feitas pelo comando `flutter upgrade`.

No vsCode usa a flutter extension.

## Novo Projeto

`flutter create <nome_projeto>`

## Named parameters

```dart
void nome_function({int param1, required int param2}) {...}
...
nome_function(param2: 345);
```

## Stateless widgets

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

## Statefull widget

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

Elementos cujo nome começa com **underscore** é um elemento privado.
