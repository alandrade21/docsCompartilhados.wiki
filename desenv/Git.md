## Ignorando alterações locais em arquivo rastreado

```bash
git update-index --skip-worktree <arquivo>
```

Para desfazer:

```sh
git update-index --no-skip-worktree <arquivo>
```

## Config

Para lembrar as credenciais digitadas durante um tempo

```bash
git config --global credential.helper cache
```

Para determinar o tempo de cache para 8 horas:

```bash
git config --global credential.helper 'cache --timeout=28800'
```

Para configurar nome de usuário e email para histórico de commits:

´´´bash
git config user.name "André Andrade"
git config user.email "alandrade21@gmail.com"
´´´

Lista as mudanças feitas na pasta de trabalho

```bash
git status
```

Lista as mudanças feitas num projeto

```bash
git log
```

Deixa os outputs dos comandos git coloridos (syntax highlighting por exemplo)

```bash
git config color.ui true
```

Mostra os commits em apenas uma linha por padrão ao executar `git log`

```bash
git config format.pretty oneline
```

## Remote

Lista os repositórios remotos configurados

```bash
git remote -v
```

Adicionar remote

```bash
git remote add [shortname] [url]
```

Renomear remoto

```bash
git remote rename [oldname] [newname]
```

Remover remote

```bash
git remote rm [name]
```

## Tags

Listar as tags

```bash
git tag
```

Criar tag

```bash
git tag -a [tagname] -m '[comentário]'
```

Mandar a tag para o servidor

```bash
git push origin [tagname]
```

ou

```bash
git push origin --tags
```

## Branches

Listar as branches

```bash
git branch
```

Criar branch

```bash
git branch [branchname]
```

Mudar para uma barnch

```bash
git checkout [branchname]
```

Criar uma branch e mudar para ela

```bash
git checkout -b [branchname]
```

Criar branch a partir de uma tag e mudar para ela

```bash
git checkout -b [branchname] [tagname]
```

Fazer merge para a branch atual (head) a partir de outra branch

```bash
git merge [frombranchname]
```

Apagar uma branch

```bash
git branch -d [branchname]
```

Mandar branch para o servidor

```bash
git push [remote] [branch]
```

Buscar branch do servidor

```bash
git checkout --track [remote]/[branch]
```

Fazer o track de uma branch

```bash
git branch --set-upstream-to=origin/[branch]
```

Apagar branch remota

```bash
git push [remote] --delete [branch]
```

## Git Server

Vai para o servidor remoto e cria um novo projeto

```bash
git init --bare nome_projeto.git
```

Vai para o projeto local e adiciona o remoto

```bash
git remote add origin ssh://user@host_remoto/caminho_no_remoto
```

Via file system:

```bash
git remote add origin /path/to/repos/nome_projeto.git
```
