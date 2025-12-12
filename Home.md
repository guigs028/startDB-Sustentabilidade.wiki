# Home - Sistema de Gestão de Resíduos

Bem-vindo à wiki do projeto **Sistema de Gestão de Resíduos**, é uma aplicação web colaborativa que conecta **geradores de resíduos** a **coletores**, incentivando práticas ambientais responsáveis como reciclagem, doação, compostagem e descarte correto.

## Tema
O sistema aborda o tema da sustentabilidade através de uma abordagem comunitária e se insere no contexto de **Logistica Reversa**, utilizando a tecnologia para facilitar a conexão entre a geração de resíduos domésticos e sua destinação correta.

Esta wiki documenta o planejamento, decisões técnicas e guias necessários para entender e contribuir com o desenvolvimento do sistema.

---

## Sobre o Projeto
### O Problema

Famílias e pequenas empresas geram diariamente resíduos que poderiam ser reciclados ou reutilizados, mas acabam no lixo comum devido à falta de informação sobre como separar corretamente e à dificuldade logística de encontrar locais que aceitem materiais específicos (como eletrônicos, óleo, vidro ou roupas).


### O Objetivo

- Registrar resíduos gerados para encontrar o melhor destino  
- Exibir pontos de coleta para os geradores no mapa (doação, reciclagem, compostagem etc.) 
- Permitir que coletores se cadastrem informando endereços e horários  

## Atores no sistema:

### Gerador
Usuários comuns que desejam descartar itens corretamente.
- Dores: Quer ajudar o meio ambiente mas não sabe onde fica o ecoponto correto do descarte em mão. Como ele vai ajudar o Planeta?
- Objetivo: Encontrar o ponto de descarte mais próximo de forma.

### Coletor
Usuários que disponibilizam pontos de coleta e doação, alimentando o sistema colaborativamente (crowdsourcing).
- Dores: Baixa visibilidade do seu ponto de coleta; recebimento de materiais misturados/errados. Dificultando o reaproveitamento ou descarte correto.
- Objetivo: Divulgar seu local e especificar quais materiais aceita receber a fim de ter em mãos o descarte.

## MVP
1. Autenticação: Login e Cadastro para Geradores e Coletores.
2. Gestão de pontos de coletas (Coletor): Cadastro de locais fisicos com endereço e seleção de materiais aceitos.
3. Busca Inteligente (Gerador): Mapa ou Lista filtravél por tipo de material a ser descartado.
4. Área Educativa: Informações sobre como preparar o residuo para o descarte correto.
5. Registro de descartes pelo Gerador
6. Avaliação de descarte pelo coletor (Concluir ou Negar)

## Requisitos

### Requisitos funcionais (RF)
* [RF-00] - Autenticação e Perfil
  - RF-001: O sistema deve permitir o cadastro de novos usuários, selecionando o tipo de perfil (Gerador ou Coletor).
  - RF-002: O sistema deve permitir o login de usuários cadastrados.
  - RF-003: O usuário deve conseguir editar seus dados básicos de perfil. 
* [RF-01] - Módulo do Gerador
  - RF-010: O Gerador deve poder visualizar uma lista de materiais recicláveis suportados pelo sistema.
  - RF-011: O Gerador deve poder buscar pontos de coleta filtrando por tipo de material (ex: "Onde descarto pilhas?").
  - RF-012: O sistema deve exibir o resultado da busca em formato de lista com endereço detalhado OU marcadores no mapa.
  - RF-013: O Gerador deve ter acesso a uma seção informativa com dicas de reciclagem.
    RF-014: O sistema deve permitir o acompanhamento do status do descarte (ex: Pendente, Concluído ou Negado) para histórico.
* [RF-02] - Módulo do Coletor
  - RF-020: O Coletor deve poder cadastrar um ou mais Pontos de Coleta associados à sua conta.
  - RF-021: No cadastro do ponto, o Coletor deve informar: Nome do Local, Endereço/Coordenadas e Lista de Materiais Aceitos.
  - RF-022: O Coletor deve poder editar ou excluir seus pontos de coleta.
  - RF-023: O Coletor deve visualizar uma lista com todos os seus pontos cadastrados (Dashboard).
  - RF-024: O Coletor deve visualizar uma lista de descartes e ter a possibilidade de Concluir ou Negar o descarte.

### Requisitos não funcionais (RNF)
- [RNF-001] - Disponibilidade: O sistema deve estar disponivel via navegadores como chrome e firefox.
- [RNF-002] - Segurança: As senhas dos usuários devem ser armazenadas de forma criptografada no banco de dados.
- [RNF-003] - Usabilidade: A interface deve ser intuitiva e limpa, permitindo que um usuário encontre um ponto de coleta em no máximo 3 cliques a partir da tela inicial.

---

## Jornada do Usuario
Para entender o fluxo da aplicação, mapeamos as etapas principais de cada perfil:

* Jornada do Gerador (Gerador -> Cidadão)
    - Acesso: O usuário acessa a plataforma e, opcionalmente, faz login.
    - Necessidade: Ele deseja descartar um resíduo específico (ex: Óleo de cozinha).
    - Busca: Ele utiliza a busca ou filtro para encontrar locais que aceitem esse material.
    - Resultado: O sistema exibe os pontos no mapa ou em lista, com endereço e horários.
    - Registro: O gerador registra o descarte, informando o material, quantidade etc.
    - Ação: O usuário se dirige ao local informado.
    - Acompanhamento: Ele pode visualizar o status do descarte (Pendente -> Concluido/Negado)
* Jornada do Coletor (Coletor -> Empresa/ONG)
    - Cadastro: O coletor cria uma conta jurídica/institucional.
    - Configuração: Ele acessa o painel para cadastrar seus Pontos de Coleta.
    - Detalhes: No formulário, ele define o endereço exato e marca os tipos de materiais que aceita (Vidro, Papel, Metal, etc.).
    - Visibilidade: O ponto passa a aparecer imediatamente nas buscas dos Geradores.
    - Gestão: O coletor pode editar ou remover o ponto caso deixe de aceitar determinado material.
    - Recebimento: O coletor visualiza os descartes destinados aos seus pontos
    - Avaliação: Ele pode aceitar ou negar o descarte na plataforma
    - Status: A ação atualiza automaticamente para o Gerador.

---

## Rotas da nossa aplicação (esboço)
- login 
- cadastro 
- pagina informativa
- registrar descarte (gerador)
- meu perfil (gerador / coletor)
- mapa/lista (gerador)
- home items cadastrados (gerador)
- home pontos cadastrados (coletor)
- cadastrar ponto (coletor)
- editar ponto (coletor)
- editar item (gerador) 
- lista de descartes (coletor)
- aceitar descarte (coletor)
- negar descarte (coletor)


