# Visão geral
A arquitetura do sistema segue uma organização top-down baseada em camadas, com separação clara de responsabilidades entre entrada, lógica de negócio, domínio e persistência. O objetivo principal é garantir baixo acoplamento, alta coesão e facilidade de evolução, especialmente considerando a integração com serviços de inteligência artificial.

O sistema pode ser dividido nos seguintes sub-sistemas principais:

### 1. Camada de Entrada (Controller)

Responsável por receber as requisições do cliente (aplicação mobile) via API REST.
Essa camada atua como ponto de entrada único do sistema, validando dados iniciais e delegando o processamento para os serviços apropriados.

### 2. Camada de Serviços (Application / Service Layer)

Contém a lógica de negócio da aplicação e coordena o fluxo principal do sistema.
Os principais módulos dessa camada são:

- WorkoutService: responsável pela orquestração dos treinos
- AdaptationService: responsável pela adaptação dos treinos com base no feedback
- LLMFacade: responsável pela comunicação com o modelo de linguagem

Essa camada centraliza as regras do sistema e garante que mudanças na lógica não impactem diretamente outras partes da aplicação.

### 3. Camada de Domínio (Domain Layer)

Contém as entidades principais do sistema, como User, Workout, Exercise e Feedback.
Essa camada representa o núcleo do negócio, sendo independente de frameworks ou tecnologias externas.

### 4. Camada de Persistência (Repository Layer)

Responsável pelo acesso e manipulação dos dados no banco.
O módulo Repository abstrai completamente o acesso ao banco de dados, permitindo que mudanças na tecnologia de persistência não impactem as demais camadas.

### Regras de Comunicação

A comunicação entre os módulos segue regras bem definidas:

- O Controller se comunica apenas com os Services
- Os Services podem acessar:
  - outros services (quando necessário)
  - o Repository
  - o Domain
- O Domain não depende de nenhuma outra camada
- O acesso ao banco é feito exclusivamente via Repository
- A comunicação com serviços externos (LLM, notificações, storage) é feita de forma indireta, principalmente através do LLMFacade

Essa abordagem segue o princípio de inversão de dependência, reduzindo o acoplamento entre componentes.

### Padrão Arquitetural

A arquitetura adotada é inspirada no padrão Camadas (Layered Architecture) com elementos de Clean Architecture, principalmente pela separação entre domínio, serviços e infraestrutura.

Além disso, há uso explícito de padrões de projeto:

- Facade: encapsula a complexidade da integração com o modelo de IA
- Strategy: permite variar o comportamento de adaptação de treinos
- Factory: centraliza a criação de objetos complexos

Esses padrões ajudam a tornar o sistema mais modular, extensível e testável.

### Integração com Sistemas Externos

O sistema se comunica com serviços externos de forma desacoplada:

- Modelo de linguagem (Gemini API) → via LLMFacade
- Serviços de notificação (FCM/APNs) → para envio de alertas ao usuário
- Armazenamento de mídia (Object Storage) → para conteúdo de exercícios
- Vector Store (RAG) → para recuperação de contexto semântico

A utilização do padrão Facade garante que mudanças nesses serviços tenham impacto mínimo no restante do sistema.

### Uso de Bibliotecas e Frameworks

O sistema utiliza tecnologias modernas para acelerar o desenvolvimento e garantir escalabilidade:

FastAPI: construção da API REST
React Native: desenvolvimento mobile
PostgreSQL: persistência de dados estruturados
Bibliotecas de IA (Python): suporte ao RAG e integração com LLM

### Considerações Gerais

A arquitetura foi projetada para:

Suportar evolução futura (ex: troca de modelo de IA)
Facilitar manutenção e testes
Permitir escalabilidade dos componentes
Isolar dependências externas

O uso de separação em camadas aliado a padrões de projeto torna o sistema robusto e preparado para crescimento.

# Detalhamento dos Módulos

## Módulo: Controller (Camada de Entrada)

### Responsabilidade
Receber requisições do usuário (frontend) e delegar para os serviços apropriados.

### Funcionalidades
- Receber dados de onboarding
- Solicitar geração de treino
- Registrar execução de treino
- Receber feedback do usuário

## Módulo: `WorkoutService`

### Responsabilidade
Orquestrar todas as operações relacionadas a treinos.

### Funcionalidades
- Criar treino inicial
- Solicitar geração de treino ao LLMFacade
- Utilizar a Factory para instanciar treinos
- Recuperar histórico de treinos
- Coordenar adaptação de treinos

### Interações
- Usa `WorkoutFactory`
- Usa `LLMFacade`
- Usa `AdaptationService`
- Usa `Repository`

## Módulo: `AdaptationService`

### Responsabilidade
Definir como os treinos serão ajustados com base no feedback do usuário.

### Funcionalidades
- Selecionar estratégia de adaptação
- Aplicar ajuste no treino

### Padrão aplicado: Strategy
A adaptação de treino é implementada utilizando o padrão Strategy, permitindo diferentes comportamentos conforme o feedback do usuário.

#### Estratégias
- `EasyAdaptationStrategy`
- `MediumAdaptationStrategy`
- `HardAdaptationStrategy`

### Vantagem
- Facilita extensão futura
- Evita lógica condicional extensa (if/else)

## Módulo: `LLMFacade`

### Responsabilidade
Centralizar toda a comunicação com o modelo de linguagem (Gemini), abstraindo sua complexidade.

### Funcionalidades
- Gerar treino personalizado
- Interpretar input do usuário
- Explicar treino
- Realizar busca de contexto (RAG)

### Padrão aplicado: Facade
O LLMFacade encapsula:
- chamadas à API do modelo
- lógica de montagem de prompt
- recuperação de dados (RAG)

### Vantagem
- Evita acoplamento direto com o modelo
- Facilita troca futura de provedor

## Módulo: `WorkoutFactory`

### Responsabilidade
Criar instâncias de treino de forma padronizada.

### Funcionalidades
- Construir estrutura inicial de treino
- Garantir consistência dos objetos criados

### Padrão aplicado: Factory
A criação de objetos `Workout` é centralizada na factory.

### Vantagem
- Evita duplicação de lógica de criação
- Facilita manutenção da estrutura de treino

## Módulo: Repository

### Responsabilidade
Gerenciar persistência de dados no banco.

### Funcionalidades
- Salvar e recuperar usuários
- Salvar e recuperar treinos
- Salvar feedback
- Consultar histórico

### Observações
- Abstrai o acesso ao banco de dados
- Permite troca futura de banco sem impacto nos services

## Módulo: Domain (Entidades)

### Responsabilidade
Representar os dados principais do sistema.

### Entidades principais
- `User`
- `Workout`
- `Exercise`
- `Feedback`

## Padrões de Projeto Utilizados

### Strategy
- Aplicado em: `AdaptationService`
- Objetivo: variar o comportamento de adaptação de treino

### Facade
- Aplicado em: `LLMFacade`
- Objetivo: simplificar integração com o modelo de linguagem e RAG

### Factory
- Aplicado em: `WorkoutFactory`
- Objetivo: padronizar criação de treinos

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
- Frontend Mobile: `React Native`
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

O frontend será desenvolvido com foco em dispositivos móveis utilizando React Native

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