Este capítulo visa apresentar as telas de design de nossa aplicação a fim de demonstrar a **evolução**, **interface** e **fluxo de navegação**.

> Utilizamos o [Lovable](https://lovable.dev/) alimentado por um design de exemplo e o esboço de nossa ideia para gerar um Design mais proximo do que almejavamos, e nos guiar na construção das telas após isso transferimos para o Figma e mapeamos as cores.

Link do Figma: https://www.figma.com/design/papolSWLpcvXhH1Q3PiE82/startDB-Sustentabilidade?m=auto&t=Le449GC4puv5leS0-1

## Wireframe
Esboço simples inicial da aplicação envolvendo os fluxos do sistema.

<img width="719" height="735" alt="image" src="https://github.com/user-attachments/assets/63bc3be3-581c-4ca7-809a-fdb3fc5c9788" />

> Disclaimer: Este esboço foi o ponta pé inicial para a estruturação das telas no figma e da construção do Frontend 

## Telas do Figma da nossa aplicação 
Essas telas servirão como base para o desenvolvimento da nossa aplicação 

<img width="915" height="601" alt="image" src="https://github.com/user-attachments/assets/822e7cee-92b9-45ac-98f1-76c1dddf1310" />

> Disclaimer: Elas sofrerão algumas alterações durante o desenvolvimento e podem estar levemente diferentes da aplicação final.


## Sitemap & Fluxo de Navegação

A aplicação possui uma estrutura condicional baseada no tipo de perfil: **Visitante**, **Gerador** (Cidadão) ou **Coletor** (Ponto de Coleta).

### 1. Acesso Público (Visitante)
* **Landing Page (Tela 1)**
    * **Objetivo:** Apresentar a solução.
    * **Componentes:** Navbar (Login/Cadastro), Seção Hero (Sobre o Sistema), Rodapé Institucional.
    * **Login/Registro:** Modal ou Card incorporado na Home que direciona o usuário para o dashboard correto.

### 2. Fluxo do Gerador (Cidadão)
* **Dashboard (Tela 2 - Gerador)**
    * **Filtros:** Barra de busca para filtrar pontos por categoria de resíduo (Ex: Plástico, Vidro).
    * **Resultados:** Lista de locais de coleta compatíveis com o filtro.
    * **Histórico:** Lista de descartes realizados pelo usuário com indicador de **Status** (Pendente/Aprovado).
    * **Ação Principal:** Botão/Formulário de "Novo Descarte" (Categoria, Peso, Descrição).
* **Perfil (Tela 3)**
    * Visualização e edição de dados pessoais.

### 3. Fluxo do Coletor (Instituição)
* **Dashboard (Tela 2 - Coletor)**
    * **Boas-vindas:** Nome da Instituição em destaque.
    * **Meus Pontos:** Lista de pontos de coleta ativos gerenciados pela conta.
        * *Ações:* Editar Ponto, Remover Ponto.
    * **Entregas Recebidas:** Lista de descartes submetidos por geradores para aquela instituição.
    * **Ação Principal:** Cadastrar novo ponto de coleta e definir itens aceitos.
* **Perfil (Tela 3)**
    * Edição de dados da instituição.

---

## Diretrizes Visuais (Style Guide)

### Paleta de Cores
*Definições baseadas no tema de sustentabilidade.*

| Nome | Hex (Placeholder) | Uso |
| :--- | :--- | :--- |
| **Primary Green** | `#2E7D32` | Botões principais (CTA), Logos, Destaques |
| **Secondary Blue** | `#1565C0` | Links, Informações secundárias |
| **Background** | `#F5F5F5` | Fundo da aplicação |
| **Surface** | `#FFFFFF` | Cards, Modais, Containers |
| **Text Primary** | `#212121` | Títulos e parágrafos principais |
| **Status Warning** | `#FF9800` | Status "Pendente" |
| **Status Error** | `#D32F2F` | Mensagens de erro, Botão remover |