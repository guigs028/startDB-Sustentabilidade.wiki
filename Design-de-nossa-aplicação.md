
## Recursos Visuais
* Link pro Figma: 


## Wireframe

<img width="719" height="735" alt="image" src="https://github.com/user-attachments/assets/63bc3be3-581c-4ca7-809a-fdb3fc5c9788" />


## Telas do Figma da nossa aplicação 
Não oficial (talvez mude)
<img width="1193" height="841" alt="image" src="https://github.com/user-attachments/assets/9371787c-e626-422a-9877-53a558e5d94b" />


## 🗺️ Sitemap & Fluxo de Navegação

A aplicação possui uma estrutura condicional baseada no tipo de perfil: **Visitante**, **Gerador** (Cidadão) ou **Coletor** (Ponto de Coleta).

### 1. Acesso Público (Visitante)
* **Landing Page (Tela 1)**
    * **Objetivo:** Apresentar a solução e educar sobre o descarte correto.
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

## 🎨 Diretrizes Visuais (Style Guide)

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