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
