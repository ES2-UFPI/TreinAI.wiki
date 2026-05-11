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

# Tutorial básico de PostgreSQL

O PostgreSQL é um banco de dados objeto-relacional de código aberto, que combina robustez e perfomance com várias funcionalidades para armazenar e escalar os mais diversos fluxos de trabalho.

## 1. Instalando o PostGRE / Conexão Inicial
**Ubuntu / Debian:**
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib

**Windows:**
-> Faça o download em: https://www.postgresql.org/download/windows/
-> Execute o instalador e siga as etapas
-> Pode-se utilizar o pgAdmin ou o 'psql' (no terminal).

Após a instalação:
1. Abra o **pgAdmin 4**.
2. No menu lateral esquerdo, clique com o botão direito em **Servers** > **Register** > **Server...**
3. Na aba **General**, dê um nome para a conexão (Ex: *Banco Local*).
4. Na aba **Connection**, preencha:
   * **Host name/address:** `localhost` (ou o IP do seu Docker/Servidor)
   * **Port:** `5432`
   * **Username:** `postgres`
   * **Password:** (a senha que você definiu na instalação)
5. Clique em **Save**. Seu servidor aparecerá no menu esquerdo!

## 2. Criando o Banco e a Tabela
### Criando o Banco de Dados (Via Interface)
1. Expanda o seu servidor no menu esquerdo.
2. Clique com o botão direito em **Databases** > **Create** > **Database...**
3. No campo **Database**, digite `projeto_db` e clique em **Save**.

1. No menu esquerdo, clique sobre o banco recém-criado (`projeto_db`) para selecioná-lo.
2. Na barra superior do pgAdmin, clique no ícone **Query Tool** (Ferramenta de Consulta) - *o ícone parece um banco de dados com uma lupa ou raio*.
3. Cole o código abaixo na área de texto:

```sql
CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    cargo VARCHAR(50),
    ativo BOOLEAN DEFAULT TRUE,
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
* Clique no botão **(Execute/Refresh)** no menu superior ou F5. Aparecerá a mensagem "Query returned successfully".

## 3. Inserindo Dados
Abra a Query Tool e execute:
```sql
INSERT INTO usuarios (nome, email, cargo, ativo) VALUES 
('Ana Silva', 'ana.silva@email.com', 'Desenvolvedora', true),
('Carlos Souza', 'carlos@email.com', 'Analista', true),
('Mariana Lima', 'mariana@email.com', 'Designer', false);

* Execute novamente.

## 4. Consultando Dados
Para buscar informações e testar filtros, usamos a Query Tool.
-> **Ver todos os registros:**
SELECT * FROM usuarios;

-> **Busca por texto parcial:**
SELECT * FROM usuarios WHERE cargo ILIKE '%desenvolvedor%';

-> **Filtro com múltiplos critérios:**
SELECT nome, email FROM usuarios WHERE ativo = true;

## 5. Atualizando Dados
Opção Visual:
Abra o View/Edit Data, dê um duplo clique na célula que deseja alterar (ex: o cargo da Ana), mude o texto, aperte Enter e depois clique no Disquete (Save Data Changes) no menu superior da grade.

Via Query Tool:
UPDATE usuarios 
SET cargo = 'Arquiteta de Software' 
WHERE email = 'ana.silva@email.com';

## 6. Deletando Dados
Opção Visual:
No View/Edit Data, clique no número da linha (à esquerda) para selecionar a linha inteira, depois clique no ícone de Lixeira (Delete) no menu da grade e, em seguida, no Disquete para confirmar.

Via Query Tool:
DELETE FROM usuarios 
WHERE id = 2;

Atalho rápido: Pressione F5 na Query Tool para executar seu código SQL instantaneamente.

## Link do YouTube
[Vídeo no YouTube — Tutorial](https://youtu.be/pLCMchGYfNk)

### SQLModel
Permite definir modelos de dados que servem simultaneamente para validação, serialização e mapeamento para tabelas do banco de dados, facilitando a integração entre FastAPI e PostgreSQL.

Link: https://sqlmodel.tiangolo.com/

# Tutorial Básico de RAG (Retrieval-Augmented Generation)

## Objetivo

Este tutorial tem como objetivo apresentar os conceitos fundamentais e um exemplo prático de **RAG (Retrieval-Augmented Generation)**, para que compreendam como funciona uma aplicação capaz de responder perguntas com base em documentos próprios.

### Links 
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