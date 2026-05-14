# Visão geral
A arquitetura do sistema segue uma organização top-down baseada em camadas, com separação clara de responsabilidades entre entrada, lógica de negócio, domínio e persistência. O objetivo principal é garantir baixo acoplamento, alta coesão e facilidade de evolução, especialmente considerando a integração com serviços de inteligência artificial.

O sistema pode ser dividido nos seguintes sub-sistemas principais:

<p align="center">
  <img 
    width="300" 
    height="500" 
    alt="ImagemOficial" 
    src="https://github.com/user-attachments/assets/b8e0d804-6bf7-456e-8fb1-f97e9199a3e5" 
  />
</p>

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
![Diagrama de implantação](./Imagens/Deployment_diagram004.jpg "Diagrama de implantação")

O diagrama é dividido em zonas de implantação, que são detalhadas a seguir.

## Dispositivo do usuário
Essa seção guarda o app mobile (iOS/Android), que é o único ponto de entrada do usuário. Toda a interação — cadastro, entrada de dados pessoais, solicitação de treinos e visualização do histórico — parte daqui. A comunicação com o backend é feita via HTTPS/REST, garantindo segurança e compatibilidade com qualquer cliente móvel.

## Camada de Entrada - Controller
O **FastAPI (Backend Python)** é a porta de entrada do servidor. Ele recebe as requisições do app, distribui o processamento para a camada de serviços e devolve as respostas ao cliente. É o único nó da arquitetura diretamente exposto ao app. Também é responsável por acionar o **Gemini API** (via HTTPS/REST) quando a geração de conteúdo pelo LLM se faz necessária.

## Camada de Serviços - Service Layer
É o núcleo da lógica de negócio. Contém cinco componentes internos:
- **RAG Engine** — responsável pela inteligência contextual. Quando o usuário solicita um treino, esse módulo recupera documentos relevantes do Vector Store (exercícios, referências biomecânicas, histórico do usuário) e os injeta no prompt enviado ao Gemini, enriquecendo a geração com contexto específico.
- **WorkoutService** — orquestra a criação e o gerenciamento dos treinos, coordenando os demais serviços para montar o plano personalizado.
- **LLMFacade** — atua como intermediário entre os serviços internos e o modelo de linguagem. Encapsula a comunicação com o Gemini API, abstraindo detalhes de protocolo e formatação de prompts.
- **AdaptationService** — aplica adaptações aos treinos com base no progresso, feedback e limitações do usuário, tornando o plano dinâmico ao longo do tempo.
- **Autenticação** — centraliza as regras de validação, controle de acesso e integridade dos dados (ex.: verificação de credenciais, validação de perfil). Também é responsável por autorizar o acesso ao **Object Storage**, onde ficam os arquivos de mídia dos exercícios.

## Camada de Domínio - Domain Layer
Define as entidades centrais do sistema — os objetos de negócio que transitam entre todas as camadas:
- **User** — representa o perfil e os dados do usuário.
- **Workout** — encapsula a estrutura de um treino gerado.
- **Exercise** — descreve um exercício individual, com suas propriedades e metadados.
- **Feedback** — registra as avaliações e respostas do usuário sobre os treinos realizados.

## Camada de Persistência - Repository Layer
O Repository atua como camada de abstração de acesso aos dados, isolando a lógica de negócio dos detalhes de armazenamento. A partir dele, dois mecanismos de persistência são acionados:
- **PostgreSQL** (via SQL/ORM) — persiste todos os dados estruturados: perfis de usuário, treinos gerados, histórico de sessões e metadados.
- **Vector Store** (via query vetorial) — armazena os embeddings usados pelo RAG Engine — vetores que representam semanticamente exercícios, instruções e conteúdos de referência, viabilizando buscas por similaridade.

## Serviços externos
São dependências de terceiros consumidas via API. O **Gemini API** é o LLM que efetivamente gera o texto dos treinos personalizados com base no contexto montado pelo RAG Engine. O **Push service** (FCM para Android / APNs para iOS) permite que o backend envie notificações ao usuário — lembretes de treino, por exemplo. O **Object Storage** armazena arquivos de mídia associados aos exercícios, como imagens ou vídeos demonstrativos, acessados mediante autorização pelo serviço de Autenticação.

**Fluxo principal de requisição**
Usuário solicita um treino:
1. App Mobile envia a requisição via HTTPS/REST ao FastAPI.
2. FastAPI aciona o WorkoutService, que coordena os demais serviços.
3. O RAG Engine busca exercícios e histórico do usuário por similaridade semântica no Vector Store e repassa ao LLMFacade, que chama o Gemini API para gerar o treino.
4. O AdaptationService ajusta o treino ao perfil do usuário.
5. O resultado é persistido no PostgreSQL via Repository.
6. O FastAPI consolida a resposta e devolve ao app; o usuário visualiza o treino.

Além disso, o **Push Service** pode disparar notificações e o **Object Storage** fornece as mídias dos exercícios.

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