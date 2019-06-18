Logar em `http://192.168.15.1/padrao`

Usuário: `support`
Senha: (ver etiqueta embaixo do aparelho - mesma de admin)

Acessar `http://192.168.15.1/saveconf.htm`

Salve o arquivo de configuração. Abra no editor de texto.

Altere as seguintes linhas:

De:

```xml
<V N="ENABLE_ADVANCE_PAGE" V="0x0"/>
```

Para:

```xml
<V N="ENABLE_ADVANCE_PAGE" V="0x1"/>
```

De:

```xml
<V N="PADRAO_WIFI_ONLY" V="0x1"/>
```

Para:

```xml
<V N="PADRAO_WIFI_ONLY" V="0x0"/>
```

Salve o arquivo e faça o upload.

Acesse novamente `http://192.168.15.1/padrao`

As configurações devem estar desbloqueadas.

Ps. Caso realize alguma configuração errada basta resetar para as configurações de fábrica (segurar por 5s botão de restet atrás do modem).
