## Metodologia
Essa pagina documenta nosso processo e convenções adotadas pela equipe para garantir agilidade, qualidade e organização.

---
### Gestão e Organização
Adotamos uma abordagem híbrida baseada em metodologias ágeis para gerenciar as tarefas e entregas, permitindo flexibilidade e adaptação rápida a mudanças.

Atuamos de forma colaborativa e multidisciplinar. Não houve divisão rígida de papéis; cada integrante assumiu funções de Backend ou Frontend conforme a necessidade do card e do momento do projeto, garantindo que não houvesse gargalos.

---
### Kanban
Utilizamos o quadro do github Projects para visualizar o fluxo do nosso trabalho.
* Backlog
* To do
* In Progress
* Done

Cada um movimentou e escolheu os cards de acordo com a preferencia. 

Escrevemos os cards de acordo com a necessidade.

---
### Fluxo do desenvolvimento
* Backend First: Iniciamos pelo desenvolvimento da API e regras de negócio no Backend para garantir a estabilidade dos dados.
* Integração: Após a estabilização da API, partimos para a construção das interfaces no Frontend e a integração dos serviços.
* Qualidade: Implementamos testes de integração e unitários para garantir a robustez das entregas.
* Code Review: Todas as alterações passaram por Pull Requests (PRs) e revisão de código antes de entrarem na branch principal.

---
### Pair Programming
Fizemos alguns pairs durante o desenvolvimento para acelerar tarefas e resolver bugs.

---
## Fluxo De Versionamento

### Estrutura de Branches

#### Branches Principais

- **`main`**: Branch de produção. Contém código estável e testado.

#### Branches de Trabalho

- **`feat/nome-da-funcionalidade`**: Para desenvolvimento de novas funcionalidades
- **`fix/nome-do-bug`**: Para correção de bugs

### Fluxo de Trabalho

#### Configurações iniciais
Configura todo pull com rebase por default, evita muito conflito e te força a trabalhar com versionamento por stash.
````bash
git config --global pull.rebase true
`````

#### Iniciar nova Funcionalidade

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

#### Manter Branch Atualizada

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

### Convenção de Commits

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
