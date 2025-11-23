# Guia de Contribuição

## Estrutura de Branches

### Branches Principais

- **`main`**: Branch de produção. Contém código estável e testado.
- **`develop`**: Branch de desenvolvimento. Integração de novas funcionalidades.

### Branches de Trabalho

- **`feature/nome-da-funcionalidade`**: Para desenvolvimento de novas funcionalidades
- **`fix/nome-do-bug`**: Para correção de bugs
- **`hotfix/nome-da-correcao`**: Para correções urgentes em produção

## Fluxo de Trabalho

### 1. Iniciar Nova Funcionalidade

```bash
# Atualizar develop
git checkout develop
git pull origin develop

# Criar branch de feature
git checkout -b feature/nome-da-funcionalidade

# Trabalhar normalmente
git add .
git commit -m "feat: descrição da funcionalidade"

# Enviar para o remoto
git push -u origin feature/nome-da-funcionalidade
```

### 2. Manter Branch Atualizada

```bash
# Buscar atualizações do develop
git checkout feature/sua-feature
git pull origin develop

# Resolver conflitos se necessário
git add .
git commit -m "fix: resolve conflitos"
```

### 3. Finalizar Feature

```bash
# Atualizar com develop
git checkout feature/sua-feature
git pull origin develop

# Enviar alterações
git push origin feature/sua-feature

# Criar Pull Request no GitHub
# Aguardar revisão e aprovação
# Após merge, deletar branch local
git checkout develop
git pull origin develop
git branch -d feature/sua-feature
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
