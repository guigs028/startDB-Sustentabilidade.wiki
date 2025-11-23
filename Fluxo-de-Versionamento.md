# Guia de Contribuição

## Estrutura de Branches

### Branches Principais

- **`main`**: Branch de produção. Contém código estável e testado.

### Branches de Trabalho

- **`feat/nome-da-funcionalidade`**: Para desenvolvimento de novas funcionalidades
- **`fix/nome-do-bug`**: Para correção de bugs

## Fluxo de Trabalho

### Configurações iniciais
Configura todo pull com rebase por default, evita muito conflito e te força a trabalhar com versionamento por stash.
````bash
git config --global pull.rebase true
`````

### Passo a passo de como iniciar nova Funcionalidade

```bash

# Criar branch de feature
git checkout -b feat/nome-da-funcionalidade
git push -u origin feat/nome-da-funcionalidade # mande sua branch pro repositorio remoto
git merge main # se a branch não for da main de um merge da main na sua branch (use o stash se necessario)

# Trabalhe normalmente em sua branch
git add .
git commit -m "feat: descrição da funcionalidade"

# Finalize
git push
# Fluxo no GitHub:
# 1. Abra o Pull Request (PR)
# 2. Vincule o PR à issue correspondente
# 3. Aguarde o Code Review e a aprovação da CI
# 4. Após o merge/rebase, delete a branch local

```

### Manter Branch Atualizada

```bash
# Buscar atualizações da main com o repositorio remoto
git checkout main
git pull 
git fetch # Puxa todas as branchs remotas (se necessario)

# Para evitar conflitos caso tenha "uncommitted changes"
git stash push -m "WIP: trabalando...."  # O stash serve para guardar as suas alterações e evitar conflitos 
git stash list # retorna lista de tudo que foi stasheado
git stash pop # reaplique tudo que for guardado no stash
git stash drop stash@{0}   # remova o stash dps 

# Resolver conflitos se necessário
git add .
git commit -m "fix: resolve conflitos"

```

## Convenção de Commits

Utilize prefixos para categorizar commits:

- **`feat:`** - Nova funcionalidade
  ```bash
  git commit -m "feat: adiciona sistema de pontos ecológicos"
  ```

- **`fix:`** - Correção de bug
  ```bash
  git commit -m "fix: corrige cálculo de pontos"
  ```

- **`refactor:`** - Refatoração de código
  ```bash
  git commit -m "refactor: reorganiza estrutura de controllers"
  ```

- **`docs:`** - Documentação
  ```bash
  git commit -m "docs: atualiza README com instruções de instalação"
  ```

- **`test:`** - Adição ou modificação de testes
  ```bash
  git commit -m "test: adiciona testes para UserService"
  ```

- **`chore:`** - Tarefas de manutenção
  ```bash
  git commit -m "chore: atualiza dependências do Maven"
  ```

- **`style:`** - Formatação de código
  ```bash
  git commit -m "style: formata código segundo padrão do projeto"
  ```
