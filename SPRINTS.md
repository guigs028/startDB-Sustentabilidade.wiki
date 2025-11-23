# Plano das Sprints do Sistema de Gestão de Resíduos

## 📌 Visão Geral

O sistema será desenvolvido em **4 sprints**, cada uma com **5 dias**, incluindo prototipação, funcionalidades para dois tipos de usuários (gerador e coletor), página informativa, CRUD de itens, mapa com pontos de coleta e indicadores.

---

## Diagrama

<img width="1718" height="555" alt="image" src="https://github.com/user-attachments/assets/2ff38433-07a5-4649-a1c5-45ba86c7edf5" />


## 🟦 Sprint 1 - Prototipação + Estrutura Base (5 dias)

### 🎯 Objetivo
Criar protótipo navegável, definir arquitetura e implementar autenticação + perfis.

### ✔ Tarefas

#### **Dia 1 - Prototipação**
- Wireframes no Figma
- Telas: login, cadastro, dashboard de gerador, dashboard de coletor, CRUD, mapa, perfil, página informativa
- Fluxo do usuário completo

#### **Dia 2 - Arquitetura Técnica**
- Escolha das tecnologias
- Modelagem do BD
- Definição das rotas API
- Setup do frontend e backend

#### **Dia 3 - Autenticação**
- Login, cadastro, JWT
- Papéis: gerador e coletor

#### **Dia 4 - Página Informativa**
- Lista de resíduos
- Descrição do descarte correto

#### **Dia 5 - Interface Base Pós-Login**
- Dashboard do gerador
- Dashboard do coletor
- Estrutura básica de navegação

---

## 🟩 Sprint 2 - CRUD de Itens + Estrutura do Mapa (5 dias)

### 🎯 Objetivo
Funcionalizar registro de resíduos e implementar mapa base.

### ✔ Tarefas

#### **Dia 1 - CRUD de Itens**
- Criar item (tipo, destino, quantidade)
- Editar/Excluir

#### **Dia 2 - Listagem e Filtros**
- Histórico do usuário
- Filtros por tipo e destino

#### **Dia 3 - Botão "Verificar locais no mapa"**
- Ação integrada ao CRUD

#### **Dia 4 - Implementação do Mapa**
- Leaflet ou Google Maps
- Geolocalização do usuário

#### **Dia 5 - Cadastro de Pontos de Coleta**
- Nome do ponto
- Categoria
- Endereço
- Horários
- Descrição

---

## 🟧 Sprint 3 - Integração do Mapa + Perfil (5 dias)

### 🎯 Objetivo
Mostrar pontos reais no mapa e desenvolver página de perfil.

### ✔ Tarefas

#### **Dia 1 - Geocodificação**
- Converter endereço → coordenadas (Nominatim)

#### **Dia 2 - Exibir Pontos no Mapa**
- Carregar markers do backend
- Popups com dados do coletor

#### **Dia 3 - Filtros do Mapa**
- Doação, reciclagem, compostagem, rejeitos

#### **Dia 4 - Página de Perfil**
- Editar dados pessoais
- Ver itens cadastrados
- Ver pontos de coleta (coletor)

#### **Dia 5 - Testes e Ajustes**
- Testes integrados do fluxo completo

---

## 🟨 Sprint 4 - Indicadores + Finalização do MVP (5 dias)

### 🎯 Objetivo
Finalizar o sistema e gerar valor final ao usuário.

### ✔ Tarefas

#### **Dia 1 - Indicadores Ambientais**
- Volume por semana
- % reciclado vs rejeito

#### **Dia 2 - Indicadores do Coletor**
- Visualizações do ponto
- Confirmações (crowdsourcing)

#### **Dia 3 - Refinos de UX/UI**
- Responsividade
- Ajustes de layout

#### **Dia 4 - Testes Finais**
- Unitários e de integração
- Correções finais

#### **Dia 5 - Entrega do MVP**
- Documentação
- Deploy
- Preparação para apresentação

---

## ✅ Resultado Final

Ao final, o sistema terá:
- ✔ Autenticação com dois papéis
- ✔ Página informativa
- ✔ CRUD completo
- ✔ Mapa com pontos reais
- ✔ Indicadores ambientais
- ✔ Perfil do usuário
- ✔ MVP publicado