# Links Úteis

## Backend e API

### FastAPI Quickstart
Guia oficial de introdução ao FastAPI, ponto de partida para compreender rapidamente a estrutura básica do backend.

Link: https://fastapi.tiangolo.com/tutorial/first-steps/

## Frontend Mobile

### React Native Documentation
Documentação oficial do React Native, contendo instruções de instalação, configuração do ambiente, criação de componentes, navegação e integração com APIs. Fundamental para o desenvolvimento da aplicação mobile.

Link: https://reactnative.dev/docs/getting-started


## Inteligência Artificial

### Gemini API Documentation
Documentação oficial da API Gemini, do Google, com exemplos de autenticação, geração de embeddings, chamadas para modelos generativos e integração com aplicações externas.

Link: https://ai.google.dev/gemini-api/docs

## Banco de Dados

### PostgreSQL Documentation
Documentação oficial do PostgreSQL, incluindo instalação, comandos SQL, modelagem de tabelas, índices, consultas e recursos avançados. Referência essencial para o desenvolvimento e manutenção do banco de dados da aplicação.

Link: https://www.postgresql.org/docs/

### SQLModel
Permite definir modelos de dados que servem simultaneamente para validação, serialização e mapeamento para tabelas do banco de dados, facilitando a integração entre FastAPI e PostgreSQL.

Link: https://sqlmodel.tiangolo.com/

# Tutorial Básico de RAG (Retrieval-Augmented Generation)

## Objetivo

Este tutorial tem como objetivo apresentar os conceitos fundamentais e um exemplo prático de **RAG (Retrieval-Augmented Generation)**, para que compreendam como funciona uma aplicação capaz de responder perguntas com base em documentos próprios.

### Links 
- [Tutorial em video]()
- [Documentação Gemini sobre Embeddings](https://ai.google.dev/gemini-api/docs/embeddings?hl=pt_br)
- [pgvector - extensão de busca vetorial no Postgres](https://github.com/pgvector/pgvector)


# 1. O que é RAG?

**RAG (Retrieval-Augmented Generation)** é uma arquitetura que combina duas tecnologias:

1. **Recuperação de informações (Retrieval)** – Localiza trechos relevantes em uma base de documentos.
2. **Geração de texto (Generation)** – Utiliza um modelo de linguagem (LLM) para produzir uma resposta com base nesses trechos.

A principal vantagem dessa abordagem é permitir que o modelo responda utilizando informações específicas do projeto, empresa ou domínio, sem necessidade de treinamento adicional.


# 2. Fluxo Geral do Sistema

```text
┌─────────────────────────────────────────────────────────────┐
│                    ETAPA DE INDEXAÇÃO                       │
└─────────────────────────────────────────────────────────────┘

Documentos (PDF, TXT, HTML, DOCX)
                │
                ▼
      Extração do texto bruto
                │
                ▼
      Divisão em pequenos trechos (Chunks)
                │
                ▼
      Geração de Embeddings
                │
                ▼
       Armazenamento em Banco Vetorial


┌─────────────────────────────────────────────────────────────┐
│                     ETAPA DE CONSULTA                       │
└─────────────────────────────────────────────────────────────┘

Pergunta do Usuário
                │
                ▼
      Geração do Embedding da Pergunta
                │
                ▼
     Busca por Similaridade Vetorial
                │
                ▼
      Recuperação dos Chunks Mais Relevantes
                │
                ▼
     Montagem do Prompt com Contexto
                │
                ▼
        Modelo de Linguagem (LLM)
                │
                ▼
            Resposta Final