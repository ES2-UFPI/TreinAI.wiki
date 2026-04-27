# Visão geral
lorem ipsum dolor

# Detalhamento dos módulos
lorem ipsum dolor

# Diagrama de implantação
![Diagrama de implantação](./Imagens/diagrama_implantacao.png "Diagrama de implantação")

O diagrama é dividido em zonas de implantação, que são detalhadas a seguir.

## Dispositivo do usuário
Essa seção guarda o app mobile (iOS/Android), que é o único ponto de entrada do usuário. Toda a interação — cadastro, entrada de dados pessoais, solicitação de treinos e visualização do histórico — parte daqui. A comunicação com o backend é feita via HTTPS/REST, garantindo segurança e compatibilidade com qualquer cliente móvel.

## Servidor de aplicação
É o coração do sistema. Contém três componentes internos.

O **FastAPI** é a camada de API propriamente dita. Ele recebe as requisições do app, orquestra a lógica de negócio, aciona a geração de treinos e devolve as respostas. É o único nó diretamente exposto ao cliente.

O **RAG Engine** fica a cargo da inteligência contextual. Quando o usuário solicita um treino, esse módulo recupera documentos relevantes do vector store (exercícios, referências de biomecânica, histórico do próprio usuário) e os injeta no prompt enviado ao Gemini, enriquecendo a geração com contexto específico.

A parte de **Autenticação e lógica de negócio** centraliza as regras de validação, controle de acesso e regras de domínio (ex: limites de treino por plano, validação de dados do usuário).

## Armazenamento
É dividido em dois nós. O **PostgreSQL** persiste todos os dados estruturados: perfis de usuário, treinos gerados, histórico de sessões e metadados. O **vector store** armazena os embeddings usados pelo RAG — vetores que representam semanticamente exercícios, instruções e conteúdos de referência, permitindo buscas por similaridade.

## Serviços externos
São dependências de terceiros consumidas via API. O **Gemini API** é o LLM que efetivamente gera o texto dos treinos personalizados com base no contexto montado pelo RAG Engine. O **Push service** (FCM para Android / APNs para iOS) permite que o backend envie notificações ao usuário — lembretes de treino, por exemplo. O object storage guarda arquivos de mídia associados aos exercícios, como imagens ou vídeos demonstrativos.

**Fluxo principal de requisição**
Usuário solicita um treino → o FastAPI recebe a requisição → aciona o RAG Engine, que busca contexto no vector store → monta o prompt enriquecido e chama o Gemini API → o resultado é processado, persistido no PostgreSQL e retornado ao app.

# Definição Tecnológica

A escolha das tecnologias foi feita considerando simplicidade de desenvolvimento, integração com IA e facilidade de manutenção pelo time.

## Core da Aplicação

- Linguagem Backend: `Python`  
- Framework Backend: `FastAPI`  
- Banco de Dados: `PostgreSQL`  
- Frontend Mobile: 
- Integração com IA: `Gemini via API + abordagem RAG`  

## Python (Backend + IA)

O Python foi escolhido como linguagem principal por permitir concentrar tanto a lógica de backend quanto a parte de inteligência artificial em um único ambiente.

- Evita múltiplas linguagens no backend
- Ecossistema forte para IA
- Facilidade de desenvolvimento e prototipação

## FastAPI

O FastAPI será utilizado como framework backend para construção da API.

- Simples e rápido de desenvolver
- Boa performance
- Suporte a tipagem
- Documentação automática (Swagger)

- Motivo da escolha:
  - Mais leve que Django para o escopo do projeto
  - Melhor integração com serviços de IA

## PostgreSQL

O PostgreSQL será utilizado como banco de dados relacional.

- Estrutura adequada para dados como usuários, treinos e histórico
- Confiável e amplamente utilizado
- Boa integração com Python

- Motivo da escolha:
  - Familiaridade do time
  - Suporte a consultas mais complexas

## Frontend Mobile

O frontend será desenvolvido com foco em dispositivos móveis


- Melhor aderência ao uso do app no dia a dia
- Experiência mais adequada para o usuário

## Integração com IA (LLM + RAG)

A aplicação utilizará o modelo Gemini via API, com suporte a uma abordagem de RAG (Retrieval-Augmented Generation).

- Geração de treinos personalizados
- Interpretação de input livre
- Explicação de treinos

- Estratégia:
  - Base de dados própria com exercícios e regras
  - Gemini utilizado como camada de geração, não como única fonte de decisão