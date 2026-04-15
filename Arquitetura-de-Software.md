# Visão geral
lorem ipsum dolor

# Detalhamento dos módulos
lorem ipsum dolor

# Diagrama de implantação
lorem ipsum 

# Definição Tecnológica:
# Definição Tecnológica

A escolha das tecnologias foi feita considerando simplicidade de desenvolvimento, integração com IA e facilidade de manutenção pelo time.

## Core da Aplicação

- Linguagem Backend: `Python`  
- Framework Backend: `FastAPI`  
- Banco de Dados: `PostgreSQL`  
- Frontend Mobile: 
- Integração com IA: `LLMs via API + abordagem RAG`  

---

## Python (Backend + IA)

O Python foi escolhido como linguagem principal por permitir concentrar tanto a lógica de backend quanto a parte de inteligência artificial em um único ambiente.

- Evita múltiplas linguagens no backend
- Ecossistema forte para IA
- Facilidade de desenvolvimento e prototipação

---

## FastAPI

O FastAPI será utilizado como framework backend para construção da API.

- Simples e rápido de desenvolver
- Boa performance
- Suporte a tipagem
- Documentação automática (Swagger)

- Motivo da escolha:
  - Mais leve que Django para o escopo do projeto
  - Melhor integração com serviços de IA

---

## PostgreSQL

O PostgreSQL será utilizado como banco de dados relacional.

- Estrutura adequada para dados como usuários, treinos e histórico
- Confiável e amplamente utilizado
- Boa integração com Python

- Motivo da escolha:
  - Familiaridade do time
  - Suporte a consultas mais complexas

---

## Frontend Mobile

O frontend será desenvolvido com foco em dispositivos móveis


- Melhor aderência ao uso do app no dia a dia
- Experiência mais adequada para o usuário

---

## Integração com IA (LLM + RAG)

A aplicação utilizará o modelo Gemini via API, com suporte a uma abordagem de RAG (Retrieval-Augmented Generation).

- Geração de treinos personalizados
- Interpretação de input livre
- Explicação de treinos

- Estratégia:
  - Base de dados própria com exercícios e regras
  - Gemini utilizado como camada de geração, não como única fonte de decisão