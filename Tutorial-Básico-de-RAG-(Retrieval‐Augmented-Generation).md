# Tutorial Básico de RAG (Retrieval-Augmented Generation)

## Objetivo

Este tutorial tem como objetivo apresentar os conceitos fundamentais e um exemplo prático de **RAG (Retrieval-Augmented Generation)**, para que compreendam como funciona uma aplicação capaz de responder perguntas com base em documentos próprios.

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