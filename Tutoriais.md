# Links Úteis

## Tutoriais em Video
- [Tutorial Básico de RAG](https://drive.google.com/file/d/1JYMsaGLMKBOiRALe_1zi3ayHdjFAe4EC/view?usp=sharing)
- [Tutorial Básico de React Native](https://drive.google.com/file/d/1G68PtDXVRCmXPR8LKDd-aId-WB6N3uUx/view?usp=sharing)

## Backend e API

### FastAPI Quickstart
Guia oficial de introdução ao FastAPI, ponto de partida para compreender rapidamente a estrutura básica do backend.

Link: https://fastapi.tiangolo.com/tutorial/first-steps/

<html>
<body>
<!--StartFragment--><html><head></head><body><p></p><hr><h1> Guia Prático: Desenvolvendo uma API Básica com FastAPI</h1><p>Neste guia, você aprenderá como montar uma API simples utilizando o framework FastAPI. O passo a passo inclui a configuração do ambiente, instalação das dependências e criação de rotas utilizando os principais métodos HTTP (GET, POST, PUT e DELETE).<p>
  Link para tutorial:
  <a href="https://drive.google.com/drive/folders/1DWAfDWFzQL5Qsj9WqzAdRHNpCpirDQyB?usp=sharing" target="_blank">
    Tutorial FastAPI
  </a>
</p> </p><h2> Requisitos Necessários</h2><p>Antes de iniciar o projeto, certifique-se de possuir:</p><ul><li><p>Python instalado (preferencialmente versão 3.10 ou superior)</p></li><li><p>Visual Studio Code</p></li><li><p>Extensão Python configurada no VSCode</p></li></ul><p>Para conferir se o Python está instalado corretamente, execute no terminal:</p><pre><code class="language-bash">python --version
</code></pre><hr><h1> Etapa 1: Criando a Estrutura do Projeto</h1><p>Abra o terminal e execute os seguintes comandos para criar a pasta do projeto:</p><pre><code class="language-bash">mkdir testApi
cd testApi
</code></pre><p>Depois, crie o arquivo principal da aplicação:</p><pre><code class="language-bash">touch main.py
</code></pre><hr><h1> Etapa 2: Instalando as Dependências</h1><p>Agora instale o FastAPI juntamente com o Uvicorn, responsável por executar o servidor ASGI:</p><pre><code class="language-bash">pip install fastapi[all]
</code></pre><hr><h1> Etapa 3: Desenvolvendo a API</h1><p>No arquivo <code inline="">main.py</code>, adicione o código abaixo:</p><pre><code class="language-python">from fastapi import FastAPI

app = FastAPI()

@app.get("/")

async def root():
    return {"message": "Hello World"}

class Item(BaseModel):
    name: str
    price: float

db = {}

@app.post("/items/{item_id}")
def salvar_item(item_id: int, item: Item):
    db[item_id] = item.dict()
    return {"message": "Item salvo com sucesso!"}

@app.get("/item")
def listar_itens():
    return db

@app.delete("/items/{item_id}")
def deletar_item(item_id: int):
    if item_id in db:
        del db[item_id]
        return {"message": "Item deletado com sucesso!"}
    else:
        return {"message": "Item não encontrado!"}
</code></pre><hr><h1> Métodos HTTP Utilizados na API</h1><p>A arquitetura REST utiliza métodos HTTP para representar diferentes operações dentro da aplicação. Veja como cada rota foi implementada:</p>
Método HTTP | Endpoint | Operação | Finalidade
-- | -- | -- | --
GET | / | Read | Exibe uma mensagem inicial
GET | /item/ | Read | Mostra os itens
POST | /items/{item_id} | Create | Cria um item
DELETE | /items/{item_id} | Delete | Remove um item

<p>Essas rotas representam as operações básicas de CRUD (Create, Read, Update e Delete) seguindo os princípios REST.</p><hr><h1> Etapa 4: Inicializando o Servidor</h1><p>Para executar a aplicação, utilize o comando abaixo no terminal:</p><pre><code class="language-bash">fastapi dev main.py

</code></pre><h3>Explicando o comando:</h3><ul><li><p><code inline="">main</code>: corresponde ao nome do arquivo <code inline="">main.py</code></p></li><li><p><code inline="">app</code>: representa a instância da aplicação FastAPI</p></li></ul><p>Após executar o comando, abra no navegador o endereço exibido no terminal para acessar sua API.</p><hr></body></html><!--EndFragment-->
</body>
</html>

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

# 1. Instalando o PostgreSQL / Conexão Inicial

## Ubuntu / Debian

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
```

## Windows

1. Faça o download em:
   - https://www.postgresql.org/download/windows/

2. Execute o instalador e siga as etapas.

3. Você pode utilizar:
   - **pgAdmin 4** (interface gráfica)
   - `psql` (terminal)

---

# Conectando ao PostgreSQL pelo pgAdmin

Após a instalação:

1. Abra o **pgAdmin 4**.
2. No menu lateral esquerdo, clique com o botão direito em:

   **Servers → Register → Server...**

3. Na aba **General**, dê um nome para a conexão.
   - Exemplo: `Banco Local`

4. Na aba **Connection**, preencha:

| Campo | Valor |
|---|---|
| **Host name/address** | `localhost` |
| **Port** | `5432` |
| **Username** | `postgres` |
| **Password** | senha definida na instalação |

> Você também pode usar o IP do Docker ou servidor remoto.

5. Clique em **Save**.

Seu servidor aparecerá no menu lateral esquerdo.

---

# 2. Criando o Banco e a Tabela

## Criando o Banco de Dados (Interface)

1. Expanda o servidor no menu esquerdo.
2. Clique com o botão direito em:

   **Databases → Create → Database...**

3. No campo **Database**, digite:

```text
projeto_db
```

4. Clique em **Save**.

---

## Abrindo a Query Tool

1. Clique no banco recém-criado (`projeto_db`).
2. Na barra superior do pgAdmin, clique em:

   **Query Tool**

> O ícone geralmente parece um banco de dados com uma lupa ou raio.

3. Cole o código abaixo:

```sql
CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    cargo VARCHAR(50),
    ativo BOOLEAN DEFAULT TRUE,
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

4. Pressione **F5** ou clique em **Execute/Refresh**.

Você verá a mensagem:

```text
Query returned successfully
```

---

# 3. Inserindo Dados

Abra a **Query Tool** e execute:

```sql
INSERT INTO usuarios (nome, email, cargo, ativo) VALUES 
('Ana Silva', 'ana.silva@email.com', 'Desenvolvedora', true),
('Carlos Souza', 'carlos@email.com', 'Analista', true),
('Mariana Lima', 'mariana@email.com', 'Designer', false);
```

Depois, pressione **F5** para executar.

---

# 4. Consultando Dados

Para buscar informações e testar filtros, utilize a **Query Tool**.

## Ver todos os registros

```sql
SELECT * FROM usuarios;
```

## Busca por texto parcial

```sql
SELECT * 
FROM usuarios 
WHERE cargo ILIKE '%desenvolvedor%';
```

## Filtro com múltiplos critérios

```sql
SELECT nome, email 
FROM usuarios 
WHERE ativo = true;
```

---

# 5. Atualizando Dados

## Opção Visual

1. Abra **View/Edit Data**.
2. Dê um duplo clique na célula que deseja alterar.
3. Modifique o valor.
4. Pressione **Enter**.
5. Clique em **Save Data Changes** (ícone de disquete).

---

## Via Query Tool

```sql
UPDATE usuarios
SET cargo = 'Arquiteta de Software'
WHERE email = 'ana.silva@email.com';
```

---

# 6. Deletando Dados

## Opção Visual

1. Abra **View/Edit Data**.
2. Clique no número da linha para selecioná-la.
3. Clique no ícone de **Lixeira**.
4. Clique no **Disquete** para confirmar.

---

## Via Query Tool

```sql
DELETE FROM usuarios
WHERE id = 2;
```

---

# Dica Rápida

> Pressione **F5** na Query Tool para executar comandos SQL rapidamente.

## Link do YouTube
[Vídeo no YouTube — Tutorial](https://youtu.be/pLCMchGYfNk)

### SQLModel
Permite definir modelos de dados que servem simultaneamente para validação, serialização e mapeamento para tabelas do banco de dados, facilitando a integração entre FastAPI e PostgreSQL.

Link: https://sqlmodel.tiangolo.com/

# Tutorial Básico de RAG (Retrieval-Augmented Generation)

## Objetivo

Este tutorial tem como objetivo apresentar os conceitos fundamentais e um exemplo prático de **RAG (Retrieval-Augmented Generation)**, para que compreendam como funciona uma aplicação capaz de responder perguntas com base em documentos próprios.

### Links 
- [Tutorial em video](https://drive.google.com/file/d/1JYMsaGLMKBOiRALe_1zi3ayHdjFAe4EC/view?usp=sharing)
> Como o foco do vídeo é o tutorial sobre RAG, foi preferido utilizar algo mais básico para a busca vetorial, senão seria preciso mostrar instalação, configuração e outras coisas da extensão do Postgres que fugiria do escopo.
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

```


# Tutorial Básico de React Native

## Objetivo

Este tutorial tem como objetivo apresentar os conceitos fundamentais do **React Native** e demonstrar um exemplo prático de aplicação mobile que consome dados de uma API e utiliza navegação entre telas.

O exemplo base consiste em um aplicativo com duas abas:

1. **Posts** – Realiza uma requisição HTTP para uma API pública e exibe uma lista de posts.
2. **Profile** – Exibe informações estáticas de perfil.

Com esse exemplo, é possível compreender os principais conceitos necessários para iniciar o desenvolvimento de aplicações mobile com React Native.

### Links

- [Tutorial em Video](https://drive.google.com/file/d/1G68PtDXVRCmXPR8LKDd-aId-WB6N3uUx/view?usp=sharing)
- [Documentação Oficial do React Native](https://reactnative.dev/docs/getting-started)
- [Expo Documentation](https://docs.expo.dev/)
- [React Hooks - useState](https://react.dev/reference/react/useState)
- [React Hooks - useEffect](https://react.dev/reference/react/useEffect)


## 1. O que é React Native?

**React Native** é um framework desenvolvido pelo [Meta](https://about.meta.com?utm_source=chatgpt.com) que permite criar aplicações mobile para Android e iOS utilizando **JavaScript ou TypeScript** e a biblioteca [React](https://react.dev?utm_source=chatgpt.com).

Diferentemente de aplicações web, os componentes do React Native (`View`, `Text`, `FlatList`, etc.) são convertidos em componentes nativos do sistema operacional, proporcionando uma experiência próxima à de aplicativos desenvolvidos com tecnologias nativas.


## 2. Principais Conceitos

### Componentes

Aplicações React Native são compostas por funções que retornam elementos de interface.

Exemplo:

```tsx
function Welcome() {
  return <Text>Olá, mundo!</Text>;
}
```

### Estado (useState)

Permite armazenar dados que podem mudar ao longo da execução da aplicação.

Exemplo:

`const [count, setCount] = useState(0);`

Sempre que setCount é chamado, o componente é renderizado novamente com o novo valor.

### Efeitos (useEffect)

Executa código em momentos específicos do ciclo de vida do componente, como ao carregar a tela.

Exemplo:

```tsx
useEffect(() => {
  loadData();
}, []);
```

O array vazio ([]) indica que o efeito será executado apenas uma vez, quando o componente for montado.

### Requisições HTTP (fetch)

Utilizadas para obter ou enviar dados para um servidor.

Exemplo:

```tsx
fetch('https://jsonplaceholder.typicode.com/posts')
  .then(response => response.json())
  .then(data => console.log(data));
```

### Navegação por Abas

A biblioteca React Navigation permite criar múltiplas telas e alternar entre elas.

No exemplo utilizado, é criado um menu inferior com duas abas:

- Posts
- Profile

### Listas (FlatList)

Componente otimizado para renderizar grandes quantidades de dados.

Exemplo:

```tsx
<FlatList
  data={posts}
  keyExtractor={item => item.id.toString()}
  renderItem={({ item }) => <PostCard post={item} />}
/>
```

### Estilização (StyleSheet)

Os estilos são definidos em objetos JavaScript semelhantes ao CSS.

Exemplo:

```tsx
const styles = StyleSheet.create({
  card: {
    padding: 14,
    borderRadius: 10,
  },
});
```