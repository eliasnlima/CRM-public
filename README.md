# 📊 CRM – Sistema de Gestão Comercial

Sistema web desenvolvido para **gestão de carteira de clientes e acompanhamento comercial**, criado a partir de um **cenário real de empresa**, com levantamento de requisitos, validação com usuários e foco em controle operacional e gerencial.

O CRM atende tanto o **vendedor**, no dia a dia de atendimento ao cliente, quanto a **gestão**, permitindo acompanhamento de desempenho, identificação de clientes sem atendimento e realocação de carteiras.

## 🔒 Disponibilidade do Código

Este projeto foi desenvolvido para **uso real em uma empresa**.  
Por esse motivo, o **código-fonte não está disponível publicamente**.

O repositório tem caráter **demonstrativo**, com o objetivo de apresentar:
- Funcionalidades do sistema
- Regras de negócio implementadas
- Fluxos de uso para vendedor e administrador
- Decisões técnicas adotadas no projeto

O acesso ao código pode ser **disponibilizado sob solicitação**, para fins de avaliação técnica.

---

## 🎯 Objetivo do Projeto

Criar um sistema que permita:

- Organização da carteira de clientes por vendedor  
- Registro e histórico de interações comerciais  
- Acompanhamento de atendimentos ao longo do tempo  
- Apoio à gestão comercial na tomada de decisão  

O projeto foi pensado para **uso real**, priorizando regras de negócio, rastreabilidade das informações e escalabilidade.

---

## 👥 Perfis de Acesso

### 🔹 Vendedor

- Login com autenticação JWT  
- Visualização da própria carteira de clientes  
- Importação de clientes via arquivo CSV (modelo padronizado)  
- Filtros por:
  - Status do cliente (prospecção, cliente novo, acompanhamento, inativo etc.)
  - Data de atendimento agendado
  - Nome ou código do cliente  
- Visualização detalhada do cliente  
- Alteração de status do cliente  
- Agendamento da próxima interação  
- Registro de interações comerciais:
  - Descrição do atendimento
  - Histórico completo de interações salvas no banco de dados  

---

### 🔹 Administrador (Gestor)

- Login com autenticação e identificação de perfil administrador  
- Visualização de todos os vendedores cadastrados  
- Acesso à carteira de clientes de cada vendedor  
- Filtros gerenciais:
  - Clientes atendidos em determinado período  
  - Clientes sem atualização dentro de um intervalo de tempo  
- Identificação de clientes sem atendimento (apoio à gestão)  
- Realocação de clientes entre vendedores  
  - Todas as interações e histórico do cliente são mantidas, independentemente do vendedor  

---

## 🧠 Regras de Negócio Implementadas

- Cada vendedor só acessa seus próprios clientes  
- Administradores têm visão global do sistema  
- Histórico do cliente é preservado mesmo após troca de vendedor  
- Importação de clientes via CSV segue um modelo padrão para evitar inconsistências  
- Controle de status e agendamentos para acompanhamento contínuo  

---

## 🛠️ Tecnologias Utilizadas

### Back-end
- Node.js  
- Express.js  
- API RESTful  
- Autenticação com JWT  
- Regras de negócio centralizadas no back-end  

### Banco de Dados
- MongoDB + Mongoose  
- PostgreSQL  
- Migração de dados de MongoDB para PostgreSQL, incluindo adaptação de schema e regras de negócio

### Infraestrutura & Deploy
- Hospedagem em cloud (Railway, Vercel / Netlify)  
- Versionamento de código com Git  

---

## 🧪 Processo de Desenvolvimento

- Levantamento de requisitos com base em necessidades reais
- Definição de fluxos de uso para vendedor e gestor
- Implementação incremental das funcionalidades
- Testes manuais com foco em regras de negócio
- Coleta de feedbacks de usuários
- Apresentação do sistema e proposta de plano de implementação contínua

---
## 📸 Demonstração

As imagens abaixo ilustram os principais fluxos do sistema para os perfis de **vendedor** e **administrador**.  
Todos os dados exibidos são **fictícios** e utilizados **exclusivamente para fins de demonstração**.

---

### 👤 Vendedor – Lista de Clientes

Nesta tela são exibidos todos os clientes pertencentes à carteira do vendedor logado no sistema.

<img width="1840" height="905" alt="Lista de clientes do vendedor" src="https://github.com/user-attachments/assets/e7508242-e472-4096-a1f8-9d0d654c6d55" />

O vendedor pode:
- Filtrar clientes por status do funil de vendas  
  *(Todos os clientes, Prospecção, Em negociação, Cliente novo, Inativo e Reativado)*  
- Filtrar clientes com atendimento agendado na data selecionada  
- Visualizar um resumo da quantidade de clientes em cada etapa do funil  
- Adicionar novos clientes manualmente  
- Importar uma lista de clientes via arquivo CSV  

**Observação:**
- Clientes pertencentes ao mesmo **grupo econômico** (filiais ou franquias da mesma empresa) são exibidos de forma agrupada, facilitando a gestão da carteira.

---

### 👤 Vendedor – Informações do Cliente

Ao selecionar um cliente, o vendedor tem acesso aos dados cadastrais e ao histórico completo de interações.

<img width="1737" height="889" alt="Detalhes do cliente e histórico de interações" src="https://github.com/user-attachments/assets/216c6338-669f-49af-8531-5815f336c3c0" />

O vendedor pode:
- Alterar o status do cliente dentro do funil de vendas  
- Agendar a próxima data de contato com o cliente  
- Registrar novas interações realizadas  

---

### 🧑‍💼 Administrador – Lista de Vendedores

O gestor pode visualizar todos os vendedores cadastrados no sistema.

<img width="1494" height="623" alt="Lista de vendedores cadastrados" src="https://github.com/user-attachments/assets/c1336190-7b51-4ce0-b96f-ff0eb90a5811" />

---

### 🧑‍💼 Administrador – Desempenho do Vendedor

Nesta tela é exibido um resumo do desempenho do vendedor selecionado na tela anterior.

<img width="1500" height="899" alt="Resumo de desempenho do vendedor" src="https://github.com/user-attachments/assets/33debf85-d390-4fe3-9534-3f8dca85cbfe" />

O gestor pode:
- Filtrar quantos clientes tiveram interações registradas no dia selecionado  
- Identificar clientes que não receberam atendimento dentro de um período específico  
- Visualizar a lista completa de clientes da carteira do vendedor  

---

### 🧑‍💼 Administrador – Lista de Clientes do Vendedor

O gestor pode visualizar os clientes pertencentes à carteira do vendedor e realizar a **realocação de clientes** para outros vendedores.

<img width="1453" height="854" alt="Lista de clientes da carteira do vendedor" src="https://github.com/user-attachments/assets/df4126e8-c20d-47b2-beb0-5b5585306d50" />

Essa funcionalidade é utilizada em cenários onde, por decisão gerencial, o atendimento de um cliente precisa ser transferido de um vendedor para outro.

<img width="426" height="391" alt="Modal de realocação de cliente" src="https://github.com/user-attachments/assets/00eafeed-1138-438f-8616-3412d8cf56e9" />

---
## 📄 Licença

© 2026 Elias Nery Lima. Todos os direitos reservados.

Este projeto é de **propriedade intelectual exclusiva do autor**.  
Nenhuma parte deste repositório, incluindo ideias, textos, imagens, fluxos, regras de negócio ou documentação, pode ser copiada, modificada, distribuída ou utilizada sem **autorização prévia e expressa do autor**.

O acesso ao código-fonte é restrito e disponibilizado apenas sob solicitação para fins de avaliação técnica.
