Aqui ficaram documentações tecnicas sobre features no Backend afim de orientar e auxiliar o time no Desenvolvimento e deixar claro o uso de referencias no desenvolvimento.

Para informações completas sobre cada rota consulte o [Swagger](http://localhost:8080/swagger-ui/index.html) do projeto. (Necessario estar com o projeto rodando)

---
# Endpoints da API

Abaixo estão listadas todas as rotas disponíveis na API `eco_points`.

**Base URL:** `/api/v1`

## Autenticação (`/auth`)
Rotas públicas para acesso ao sistema.

| Método | Rota | Descrição | Permissão |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/login` | Realiza login e retorna Token JWT. | Pública |
| `POST` | `/auth/register` | Cria um novo usuário (Gerador ou Coletor). | Pública |

## Descartes (`/descartes`)
Gerenciamento de solicitações de descarte de resíduos.

| Método | Rota | Descrição | Permissão |
| :--- | :--- | :--- | :--- |
| `POST` | `/descartes` | Cria solicitação de descarte. | `GERADOR` |
| `GET` | `/descartes/historico` | Histórico de descartes do usuário. | `GERADOR` |
| `DELETE` | `/descartes/{id}` | Cancela uma solicitação. | `GERADOR` |
| `GET` | `/descartes/pendentes` | Lista descartes aguardando coleta. | `COLETOR` |
| `POST` | `/descartes/{id}/status` | Atualiza status (ex: para recolhido). | `COLETOR` |

## Pontos de Coleta (`/pontos`)
Locais físicos para entrega de resíduos.

| Método | Rota | Descrição | Permissão |
| :--- | :--- | :--- | :--- |
| `GET` | `/pontos` | Busca pontos (filtros: `nome`, `materialId`). | Autenticado |
| `POST` | `/pontos` | Cria um novo ponto de coleta. | `COLETOR` |
| `GET` | `/pontos/meus` | Lista pontos criados pelo coletor logado. | `COLETOR` |
| `PUT` | `/pontos/{id}` | Edita um ponto de coleta. | `COLETOR` |
| `DELETE` | `/pontos/{id}` | Remove um ponto de coleta. | `COLETOR` |

## Materiais (`/materiais`)
Tipos de resíduos aceitos.

| Método | Rota | Descrição | Permissão |
| :--- | :--- | :--- | :--- |
| `GET` | `/materiais` | Lista materiais recicláveis disponíveis. | Autenticado |

## Usuário (`/usuarios`)
Gestão de perfil.

| Método | Rota | Descrição | Permissão |
| :--- | :--- | :--- | :--- |
| `GET` | `/usuarios/me` | Dados do usuário logado. | Autenticado |
| `PUT` | `/usuarios/me` | Atualiza dados do perfil. | Autenticado |

---
# Guia de Desenvolvimento e Features
### 1. Inicialização da aplicação
#### Pré-requisitos
* Java JDK 17
* Maven
* PostgreSQL
* VScode

#### Configuração do Banco de dados
Guia para configrar o anbiente local, criar o banco de dados `ecopoints` e verificar se as tabelas foram criados corretamente pelo hibernate.
Pré-requisito: PostgreSQL instalado

Abra o arquivo: `src/main/resources/application.properties` e verifique se as credenciais correspondem ao seu PostgreSQL

1. Criação do Banco de dados
````
psql -U postgres -h localhost

// Dentro do banco execute o comando para criar o banco
CREATE DATABASE ecopoints;

// verifique as tabelas
/dt

````
2. Reset do banco (apenas em caso extremo)
````
DROP TABLE IF EXISTS descartes, ponto_coleta_materiais, pontos_coleta, materiais, usuarios CASCADE;
````
#### Como rodar a aplicação
````
./mvnw spring-boot:run
````

### 2. Registro
[Card 22 ](https://github.com/users/guigs028/projects/2/views/1?pane=issue&itemId=141415684&issue=guigs028%7CstartDB-Sustentabilidade%7C22)

Implementação do fluxo de cadastro para usuarios dos tipos Gerador e coletor. O sistema recebe dados, valida e persiste a senha hasheada no banco de dados.

#### Request e Response

Exemplo de requisição
````
POST /api/v1/auth/register
````

Exemplo de resposta
````
{
  "nome": "fulano",
  "email": "teste@gmail.com",
  "senha": "minhasenhasupersecreta",
  "tipo": "COLETOR"
}
````
Response
* Sucesso: 201 Created (Corpo vazio, por motivos de segurança).
* Erro (Email duplicado): 409 Conflict ou 400 Bad Request.
* Erro (Validação): 400 Bad Request (caso a senha seja curta ou email inválido).

#### Decisões Técnicas Importantes
Para atender o requissito de não salvar senhas em texto plano, foi utilizado o Bcrypt

Referencias:
* [Autenticação e Autorização com Spring Security, JWT Tokens e Roles](https://www.youtube.com/watch?v=5w-YCcOjPD0&t=1742s)

#### 

### 3. Login
[Card 23](https://github.com/users/guigs028/projects/2/views/1?pane=issue&itemId=141419258&issue=guigs028%7CstartDB-Sustentabilidade%7C23)

Para permitir que usuarios tanto (Gerador e Coletor) entrem em nossa aplicação precisamos garantir a segurança deles. Foi realizada a implementação do token JWT permitindo realizar a identificação do tipo de usuario no sistema.

#### Especificações da API
````
POST /api/v1/auth/login
Acesso: Público 

````

#### Request e Response
Request:
````
 {
  "email": "usuario@exemplo.com",
  "senha": "senha123"
 }
````

Response:
ele retorna o token assinado
````
{
  "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOi..."
}
````

#### Respostas de Erro
* 401 Unauthorized: Retornado caso o e-mail não exista ou a senha não coincida com o hash salvo.
* 400 Bad Request: Caso os campos enviados sejam inválidos (validação @Valid).

Regras de negocio
* Validacao segura: Verifica existencia do email e compara a senha com o hash.
* Emissão do token: Gera um JWT contendo email e role. A validade é de 24h.

Referencias: (foi a mesma do registro)
* [Autenticação e Autorização com Spring Security, JWT Tokens e Roles](https://www.youtube.com/watch?v=5w-YCcOjPD0&t=1742s)


### 4. Solicitação Descarte - Gerador
Permite que o usuario com perfil gerador solicite a entrega de residuo ao coleto.

#### Request e Response 

Endpoint: POST /api/v1/descartes Permissão: ROLE_GERADOR
````
{
  "pontoColetaId": 10,
  "materialId": 5,
  "quantidade": 2.5,
  "unidadeMedida": "KG",
  "descricao": "Garrafas de vidro limpas e sem tampa"
}
````

Response
````
{
  "id": 55,
  "nomePonto": "Ecoponto Central",
  "nomeMaterial": "Vidro",
  "quantidade": 2.5,
  "unidade": "KG",
  "status": "PENDENTE",
  "dataCriacao": "2025-12-03T14:30:00"
}
````

### 5. Gestão de Pontos de Coleta - CRUD Coletor
[Card 27](https://github.com/users/guigs028/projects/2/views/1?pane=issue&itemId=141820521&issue=guigs028%7CstartDB-Sustentabilidade%7C27)
Permite que usuários com perfil Coletor cadastrem, visualizem, editem e removam seus locais de coleta. É através desta funcionalidade que o coletor disponibiliza seus serviços para os geradores.

1. Criar Ponto
Rota: POST /api/v1/pontos
Descrição: Cadastra um novo ponto vinculado automaticamente ao usuário logado.

Corpo (JSON):
````
{
  "nome": "Ecoponto Central",
  "endereco": "Rua das Flores, 123",
  "contato": "(11) 99999-9999",
  "materiaisAceitos": [1, 2, 5] // IDs dos materiais
}
````

2. Listar Meus Pontos
Rota: GET /api/v1/pontos/meus

Descrição: Retorna apenas os pontos pertencentes ao coletor logado.

3. Editar Ponto
Rota: PUT /api/v1/pontos/{id}

Descrição: Atualiza os dados cadastrais e a lista de materiais aceitos.

Regra: Sobrescreve a lista antiga de materiais pela nova enviada.

4. Excluir Ponto
Rota: DELETE /api/v1/pontos/{id}

Descrição: Remove o ponto de coleta do sistema.

Retorno: 204 No Content.

### 6. Busca de pontos de coleta
[Card 30](https://github.com/users/guigs028/projects/2?pane=issue&itemId=141829726&issue=guigs028%7CstartDB-Sustentabilidade%7C30)

Implementação do endpoint de pontos de coleta (GET /pontos) permitindo filtro dinamicos. O gerador consegue encontrar locais de descarte filtrando pelo nome do local ou pelo tipo de material aceito.

Disclaimer: Atualmente Apenas Gerador e Coletor podem listar, possivelmente possamos expandir e liberar o acesso ao publico em prol de atrair users fora da plataforma.

#### Request e Response
Exemplos de Requisição
````
GET http://localhost:8080/api/v1/pontos              => Pega todos os pontos
GET http://localhost:8080/api/v1/pontos?nome=centro  => Pega os ponto pelo nome do local
GET http://localhost:8080/api/v1/pontos?materialId=1 => Pega os pontos pelo tipo

Mais informações se encontram no swagger da aplicação
````

Exemplo de resposta (200 OK)
````
[
  {
    "id": 10,
    "nome": "Ecoponto Recicla Mais",
    "endereco": "Rua das Flores, 123",
    "materiais": [
      "Vidro",
      "Plástico"
    ]
  }
]
````
#### Decisões tecnicas Importantes
Uso de JPA Specification (Substituição do @Query)
Inicialmente, foi feito a tentativa de utilizar uma consulta estatica com Query. Mas optou-se por refatorar para JPA Specification pelos seguintes motivos
* Segurança e Tipagem: Evita erros de conversão de tipos do PostgreSQL e previne SQL inkection.
* Manutenibilidade: A lógica de filtro foi isolada em uma classe, desacoplando o repositorio da logica.

Para manter o projeto organizado seguindo boas praticas foi criada a seguinte estrutura:
* repository.specs: Contém as classes de especificação (ex: PontoColetaSpecs). Isso evita poluir o pacote de repositórios com classes utilitárias de query.

Foi utilizado query.distinct(true) na Specification para evitar que o LEFT JOIN com a tabela de materiais trouxesse linhas duplicadas do mesmo Ponto de Coleta no resultado final.

Referencias que ajudaram a concluir esse card
* [Vídeo: Filtragem avançada com Specifications](https://www.youtube.com/watch?v=1hV-HNdVkJw)
* [Introdução ao Specification no Spring Boot](https://blog.formacao.dev/introducao-ao-uso-de-specification-no-spring-boot/)
* [Artigo: Consulta parametrizada com Specification](https://vanderloureiro.medium.com/consulta-parametrizada-com-spring-data-specification-3f9ec82d0f02)
* [Doc Oficial: Spring Data JPA Specifications](https://docs.spring.io/spring-data/jpa/reference/jpa/specifications.html)


### 7. Processamento do descarte
[Card 36](https://github.com/users/guigs028/projects/2/views/1?pane=issue&itemId=142363227&issue=guigs028%7CstartDB-Sustentabilidade%7C36)

Funcionalidade permite que o coletor visualize as solicitações de descarte que chegaram aos seus pontos e tome uma ação sobre elas (Aceitar/recusar)

1. Listar pendencias: 
Retornar todos os descartes que estão aguardando aprovação nos pontos de coleta.

````
Permissão: ROLE_COLETOR
GET /api/v1/descartes/pendentes
````

2. Atualizar Status:
````
POST /api/v1/descartes/{id}/status
{
  "status": "CONCLUIDO"  // ou "CANCELADO"
}
````


### 8. Integração CORS
[Card 40](https://github.com/users/guigs028/projects/2/views/1?pane=issue&itemId=142446934&issue=guigs028%7CstartDB-Sustentabilidade%7C40)

Para impedir que os navegadores bloqueiem requisições feitas pelo frontend adicionamos a integração CORS diretamente no spring

* **Origens:** `http://localhost:5173` (Vite) e `http://localhost:3000` (React Padrão).
* **Métodos:** `GET`, `POST`, `PUT`, `DELETE`, `PATCH`.
* **Credenciais:** Habilitado (`AllowCredentials = true`) para suportar envio de cookies ou tokens se necessário.

#### Implementação
Arquivo: `src/main/java/com/ecodb/eco_points/config/SecurityConfig.java`

#### Referencias que ajudaram
* [Spring CORS Support](https://docs.spring.io/spring-security/reference/servlet/integrations/cors.html)

---