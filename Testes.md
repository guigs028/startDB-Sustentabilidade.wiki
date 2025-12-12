# Documentação de Testes 

Este documento detalha a estratégia e a cobertura de testes automatizados implementados no backend do sistema. O objetivo é garantir a integridade dos fluxos de descarte, gestão de materiais e pontos de coleta, validando tanto as regras de negócio quanto as interfaces REST.

## Tecnologias e Ferramentas

Os testes foram escritos utilizando a stack padrão do Spring Boot:

* **JUnit 5:** Framework de testes unitários.
* **Mockito:** Framework para criação de mocks (simulação de dependências).
* **Spring Boot Test:** Suporte para testes de integração e fatiamento de contexto (`@WebMvcTest`).
* **MockMvc:** Para simular requisições HTTP aos controllers.
* **Hamcrest:** Para assertivas fluídas e legíveis (ex: `hasSize`).

---

## Estrutura dos Testes

A suíte de testes está dividida em duas camadas principais:

1.  **Testes de Controller (`@WebMvcTest`):** Testam a camada de interface HTTP, validação de JSON e status codes, isolando a lógica de negócio via mocks.
2.  **Testes de Service (Unitários):** Testam a lógica de negócio pura, isolando o acesso ao banco de dados e contextos de segurança.

### 1. Camada de Controller (Integration/Slice Tests)

Nesta camada, o Spring sobe um contexto parcial da aplicação focado apenas na web layer.

#### 📄 `DescarteControllerTest`
Visa garantir que os endpoints de gestão de descartes (resíduos) estejam respondendo corretamente para os perfis de **GERADOR** e **COLETOR**.

* **Cenários Cobertos:**
    * `POST /api/v1/descartes`: Sucesso na criação de uma solicitação (Status 201). Valida se o ID e o nome do material retornam corretamente.
    * `GET /api/v1/descartes/historico`: Listagem do histórico do gerador. Valida estrutura do JSON e mapeamento de campos (ex: nome do ponto de coleta).
    * `GET /api/v1/descartes/pendentes`: Listagem de descartes pendentes para coletores.
    * `POST /api/v1/descartes/{id}/status`: Atualização de status (ex: para CONCLUÍDO) retornando `204 No Content`.
* **Segurança:** Utiliza `@WithMockUser` para simular usuários autenticados com as roles apropriadas.

#### 📄 `MaterialControllerTest`
Verifica a exposição dos tipos de materiais recicláveis disponíveis no sistema.

* **Cenários Cobertos:**
    * `GET /api/v1/materiais`: Retorno de lista preenchida (valida tamanho e campos).
    * `GET /api/v1/materiais`: Retorno de lista vazia (edge case).

#### 📄 `PontoColetaControllerTest`
Testa o cadastro e visualização de pontos de coleta, incluindo validação de dados de entrada.

* **Cenários Cobertos:**
    * `POST /api/v1/pontos`: Sucesso na criação (Status 201). Verifica se o JSON de resposta contém dados aninhados (materiais).
    * `POST /api/v1/pontos`: **Falha de Validação** (Status 400) quando o nome do ponto é vazio.
    * `GET /api/v1/pontos/meus`: Listagem apenas dos pontos pertencentes ao usuário logado.

---

### 2. Camada de Service (Unit Tests)

Nesta camada, não subimos o contexto do Spring. Usamos `@ExtendWith(MockitoExtension.class)` para testes rápidos e focados na regra de negócio.

#### ⚙️ `MaterialServiceTests`
Testa a lógica de transformação de Entidades para DTOs (Data Transfer Objects).

* **Lógica Testada:**
    * Mapeamento correto de `Material` (Entity) para `MaterialDTO`.
    * Verificação de chamadas ao `MaterialRepository`.
    * Comportamento ao não encontrar registros (lista vazia).

#### ⚙️ `PontoColetaServiceTest`
Contém regras de negócio complexas, incluindo validação de segurança (quem é o dono do ponto) e relacionamentos.

* **Lógica Testada:**
    * **Criação:** Busca de materiais via IDs, associação com o usuário logado (via mock do `SecurityContextHolder`) e salvamento.
    * **Segurança (Delete):** Valida se uma `UnauthorizedAccessException` é lançada quando um usuário tenta deletar um ponto que não lhe pertence.
    * **Listagem:** Garante que o método `listarMeusPontosColeta` filtra os resultados usando o usuário autenticado no contexto.

---

## Como Executar os Testes

Para rodar os testes via terminal (Maven):

```bash
./mvnw test