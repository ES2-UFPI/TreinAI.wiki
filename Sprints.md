# 1ª Iteração

## Sprint Planning

| Descrição       | Valor                                               |
| --------------- | --------------------------------------------------- |
| Data de Início  | 28/05/2026                                          |
| Data de Término | 11/06/2026                                          |
| Total de Pontos | 93                                                  |
| Duração         | 14 dias                                             |
| Líder           | [Artur Sousa](https://github.com/focarica) |

## Funções

| Função               | Nome                                                |
| -------------------- | --------------------------------------------------- |
| Líder, Desenvolvedor | [Artur Sousa](https://github.com/focarica) |
| Desenvolvedor        | [Thalysson Melo](https://github.com/thalyssonmelo)       |
| Desenvolvedor        | [Alan Nunes](https://github.com/alannunes73)    |

## Planejamento do Sprint

|História de Usuário|Atividade                                           | Issue | Pontos | Responsável   | Finalizada |
|-| --------------------------------------------------- | ------ | ------ | ------------- | ---------- |
|[Gerar treino inicial personalizado](https://github.com/ES2-UFPI/TreinAI/issues/1)|Modelar entidades                |  [#22](https://github.com/ES2-UFPI/TreinAI/issues/22)      |   1    | Artur Sousa      |   [ ]     |
|[Gerar treino inicial personalizado](https://github.com/ES2-UFPI/TreinAI/issues/1)|Implementar integração com Gemini |  [#24](https://github.com/ES2-UFPI/TreinAI/issues/24)      |   3    |   Artur Sousa   |   [X]     |
|[Gerar treino inicial personalizado](https://github.com/ES2-UFPI/TreinAI/issues/1)|Implementar recuperação de contexto para geração de treino |  [#25](https://github.com/ES2-UFPI/TreinAI/issues/25)   |  21     |     Artur Sousa   |   [X]     |
|[Gerar treino inicial personalizado](https://github.com/ES2-UFPI/TreinAI/issues/1)|Popular base inicial de exercícios |   [#27](https://github.com/ES2-UFPI/TreinAI/issues/27)  |   34    |   Artur Sousa  |   [X]     |
|[Gerar treino inicial personalizado](https://github.com/ES2-UFPI/TreinAI/issues/1)|Criar tabela de treinos     | [#36](https://github.com/ES2-UFPI/TreinAI/issues/36)    |   3    |    Artur Sousa             |   [X]     |
|[Dicas e Recursos](https://github.com/ES2-UFPI/TreinAI/issues/14)|Criar endpoint GET /tips                |  [#37](https://github.com/ES2-UFPI/TreinAI/issues/37)      |   3    | Alan Nunes      |   [X]     
|[Dicas e Recursos](https://github.com/ES2-UFPI/TreinAI/issues/14)|Criar componente de tour de funcionalidades do app                |  [#38](https://github.com/ES2-UFPI/TreinAI/issues/38)      |   5    | Alan Nunes      |   [X]     |
|[Treino sem equipamentos](https://github.com/ES2-UFPI/TreinAI/issues/10)|Criar filtro de exercícios por modalidade no banco               |  [#39](https://github.com/ES2-UFPI/TreinAI/issues/39)      |   2    | Alan Nunes      |   [X]     |
|[Treino sem equipamentos](https://github.com/ES2-UFPI/TreinAI/issues/10)|Ajustar serviço de geração de treinos considerando a modalidade                |  [#40](https://github.com/ES2-UFPI/TreinAI/issues/40)      |   5    | Alan Nunes      |   [ ]     |
|[Gerar treino inicial personalizado](https://github.com/ES2-UFPI/TreinAI/issues/1)|Criar tabela de usuário no banco | [#31](https://github.com/ES2-UFPI/TreinAI/issues/31) | 2 | Thalysson | [X] |
|[Gerar treino inicial personalizado](https://github.com/ES2-UFPI/TreinAI/issues/1)|Criar endpoint de cadastro | [#32](https://github.com/ES2-UFPI/TreinAI/issues/32) | 3 | Thalysson | [X] |
|[Gerar treino inicial personalizado](https://github.com/ES2-UFPI/TreinAI/issues/1)|Criar endpoint de login | [#33](https://github.com/ES2-UFPI/TreinAI/issues/33) | 5 | Thalysson | [X] |
|[Gerar treino inicial personalizado](https://github.com/ES2-UFPI/TreinAI/issues/1)|Criar tela de cadastro  | [#34](https://github.com/ES2-UFPI/TreinAI/issues/34) | 3 | Thalysson | [X] |
|[Gerar treino inicial personalizado](https://github.com/ES2-UFPI/TreinAI/issues/1)|Criar formulário de perfil físico | [#35](https://github.com/ES2-UFPI/TreinAI/issues/35) | 3 | Thalysson | [X] |

## Avaliação do Desempenho
|Membro| Desempenho| Avaliação|
|-|-|-|
[Alan Nunes](https://github.com/alannunes73)|Indivíduo desenvolveu com êxito todas as funções atribuídas, focadas no onboarding do usuário, com criação de tela protótipo e filtros no banco de dados|1,0|
|[Artur Sousa](https://github.com/focarica)|Indivíduo desenvolveu com êxito todas as funções atribuídas, estruturou o projeto inicial, e focou na parte de IA, busca vetorial, para gerar treinos personalizados|1,0|
|[Thalysson Melo](https://github.com/thalyssonmelo)|Indivíduo desenvolveu com êxito todas as funções atribuídas, tanto no frontend criando telas para coletar os dados iniciais do usuário, assim como no backend para criação de usuários e login seguindo a arquitetura escolhida|1,0|

## Sprint Review
### Planejado
- Estruturar o projeto de forma organizada e modularizada para o pleno desenvolvimento
- Captura de dados específicos para o Usuário com cadastro e login.
- Tour com tutorial  inicial para familiarizar novos usuários.
- Geração de treinos personalizados com dados válidos.

### Implementado
- Projeto com pastas bem organizadas seguindo a arquitetura e padrões escolhidos.
- Funcionalidade de tour implementada.
- Funcionalidade de cadastro e login de usuários implementada.
- Funcionalidade de geração de treinos parcialmente finalizada, faltou expor a API criada para alguma UI.

## Sprint Retrospective
### Problemas identificados
- Histórias de usuários muito genéricas, dificultando a quebra em issues individuais.
- Dificuldade inicial para organização do código e fluxo de trabalho.
- Algumas issues demoraram mais por conta da necessidade de estudar mais alguma tecnologia.
- Falta de experiência com projetos e organização da equipe.

### Ações de Melhoria
- Detalhar melhor histórias de usuários e com fluxos menores.
- Usar a experiência adquirida desta Sprint para superar as dificuldade no fluxo de trabalho.

# 2ª Iteração

## Sprint Planning

| Descrição       | Valor                                               |
| --------------- | --------------------------------------------------- |
| Data de Início  | 25/06/2026                                          |
| Data de Término | 09/07/2026                                          |
| Total de Pontos | 61                                                  |
| Duração         | 14 dias                                             |
| Líder           | [Thalysson](https://github.com/thalyssonmelo) |

## Funções

| Função               | Nome                                                |
| -------------------- | --------------------------------------------------- |
| Líder, Desenvolvedor | [Thalysson Melo](https://github.com/thalyssonmelo) |
| Desenvolvedor        | [Artur Sousa](https://github.com/focarica)       |
| Desenvolvedor        | [Alan Nunes](https://github.com/alannunes73)    |

## Planejamento do Sprint

|História de Usuário|Atividade                                           | Issue | Pontos | Responsável   | Finalizada |
|-| --------------------------------------------------- | ------ | ------ | ------------- | ---------- |
|[Analisar treino](https://github.com/ES2-UFPI/TreinAI/issues/4)| Adicionar analise de treino após gerado               |  [#67](https://github.com/ES2-UFPI/TreinAI/issues/67)      |   3    | Artur Sousa      |   [x]     |
|[Analisar treino](https://github.com/ES2-UFPI/TreinAI/issues/4)| Adicionar nova geração de treino após analise do usuario               |  [#68](https://github.com/ES2-UFPI/TreinAI/issues/68)      |   1    | Artur Sousa      |   [x]     |
|[Adaptação rotina](https://github.com/ES2-UFPI/TreinAI/issues/21)|Adicionar campo sobre rotina |  [#66](https://github.com/ES2-UFPI/TreinAI/issues/66)      |   3    |   Thalysson   |   [x]     |
|[Histórico](https://github.com/ES2-UFPI/TreinAI/issues/9)|Implementar visualização do histórico |  [#69](https://github.com/ES2-UFPI/TreinAI/issues/69)      |   5    |    Alan Nunes   |   [x]     |
|[Sugestão de carga](https://github.com/ES2-UFPI/TreinAI/issues/15)|Mostrar sugestão de carga na tela de visualização de treino |   [#70](https://github.com/ES2-UFPI/TreinAI/issues/70)  |   3    |   Thalysson  |   [x]     |
|[Estimativa de tempo](https://github.com/ES2-UFPI/TreinAI/issues/5) / [Visualizar treino gerado](https://github.com/ES2-UFPI/TreinAI/issues/76)| Criar tela de visualização do treino    | [#30](https://github.com/ES2-UFPI/TreinAI/issues/30)    |   8    |    Artur Sousa             |   [x]     |
|[Histórico](https://github.com/ES2-UFPI/TreinAI/issues/9) / [Visualizar treino gerado](https://github.com/ES2-UFPI/TreinAI/issues/76)|Implementar detalhamento do treino dentro do histórico    | [#77](https://github.com/ES2-UFPI/TreinAI/issues/77)    |   3    |    Artur Sousa             |   [x]     |
|[Treino sem equipamentos](https://github.com/ES2-UFPI/TreinAI/issues/10)|Ajustar serviço de geração de treinos considerando a modalidade                |  [#40](https://github.com/ES2-UFPI/TreinAI/issues/40)      |   5    | Alan Nunes      |   [x]     |
|-|Integração de telas | [#74](https://github.com/ES2-UFPI/TreinAI/issues/74) | 13 | Thalysson | [x] |
|[Acesso em qualquer lugar](https://github.com/ES2-UFPI/TreinAI/issues/78)| Configurar deploy da aplicação  |  [#71](https://github.com/ES2-UFPI/TreinAI/issues/71)      |   8    | Artur Sousa      |   [x]     |
|-| Corrigir estrutura de pastas  |  [#73](https://github.com/ES2-UFPI/TreinAI/issues/73)      |   5    | Artur Sousa      |   [x]     |
|[Pagina Inicial](https://github.com/ES2-UFPI/TreinAI/issues/80)| Criar tela de dashboard da aplicação | [#72](https://github.com/ES2-UFPI/TreinAI/issues/72)      |   3   |    Alan Nunes   |   [x]     |
|-| Corrigir implementação do tour de funcionalidades | [#79](https://github.com/ES2-UFPI/TreinAI/issues/79)      |   1   |    Alan Nunes   |   [x]     |

## Avaliação do Desempenho
|Membro| Desempenho| Avaliação|
|-|-|-|
[Alan Nunes](https://github.com/alannunes73)|Desenvolveu com êxito todas as atividades atribuídas, incluindo a implementação da visualização do histórico de treinos, o ajuste do serviço de geração de treinos de acordo com a modalidade, a criação da tela de dashboard da aplicação e a correção da implementação do tour de funcionalidades.|1,0|
|[Artur Sousa](https://github.com/focarica)|Desenvolveu com êxito todas as atividades atribuídas, implementando a funcionalidade de análise do treino após sua geração, a possibilidade de gerar um novo treino com base na análise do usuário, a tela de visualização de treinos, o detalhamento dos treinos no histórico, a configuração do deploy da aplicação e a reorganização da estrutura de pastas do projeto.|1,0|
|[Thalysson Melo](https://github.com/thalyssonmelo)|Desenvolveu com êxito todas as atividades atribuídas, implementando a funcionalidade que permite ao usuário ajustar o treino conforme sua rotina, a sugestão de carga na tela de visualização do treino, além da integração entre todas as telas da aplicação e da configuração das rotas de navegação.|1,0|

## Sprint Review

### Planejado
- Deploy da aplicação
- Tela para gerar treinos com possibilidade de analisar e gerar novos treinos
- Dashboard da aplicação
- Histórico de treinos do usuário
- Ajustes na geração de treinos considerando a modalidade
- Adicionar campo sobre rotina
- Mostrar sugestão de carga na tela de visualização de treino
- Integração de telas

### Implementado
- Funcionalidade de geração de treinos completa.
- Aplicação acessível de qualquer lugar.
- Dashboard da aplicação desenvolvido.
- Implementação da seção de histórico de treinos, permitindo associar um usuário a zero ou mais treinos.
- Ajuste no serviço de geração de treinos para considerar a modalidade escolhida (com ou sem equipamento).
- Foi adicionado a opção de selecionar os dias da semana disponíveis para treinar
- Dica de como encontrar a carga certa adicionada
- Integração entre todas as telas implementada com sucesso

### Arquitetura e Padrões de Projeto
O sistema segue arquitetura em camadas, organizada em Controller > Service > Domain > Repository. A comunicação entre camadas obedece regras de dependência: Controllers acessam apenas Services, Services acessam Repository e Domain, e o Domain é independente.

<img width="510" height="904" alt="image" src="https://github.com/user-attachments/assets/18c1405f-38ce-4e86-be59-ea3a773718d9" />
<img width="510" height="704" alt="image" src="https://github.com/user-attachments/assets/95a4be81-493c-4468-a21d-c3238b7b3022" />

**Padrões aplicados no projeto de maneira explicita:**
- **Facade** ([Arquivo LLMFacade](https://github.com/ES2-UFPI/TreinAI/blob/main/backend/services/llm_facade.py)): Encapsula a comunicação com as LLMs e a recuperação de contexto via RAG Engine, abstraindo montagem de prompt, chamadas HTTP e busca vetorial no Vector Store (pgvector).
- **Factory** ([Arquivo WorkoutFactory](https://github.com/ES2-UFPI/TreinAI/blob/main/backend/services/workout_factory.py)): Centraliza a criação de objetos `Workout` e `WorkoutExercise`, garantindo consistência na estrutura de treinos salvos e recuperados.


### Testes e Integração Contínua
- **CI-PR (.github/workflows/ci-pr.yml)**: Executa validações automatizadas (como linting e testes) a cada Pull Request, garantindo a integridade do código do monorepo antes de qualquer merge na branch principal.

- **Deploy Frontend (.github/workflows/deploy-front.yml)**: Realiza o build estático do React Native Expo e publica os artefatos diretamente no GitHub Pages, gerenciando a configuração de ambiente e diretórios base (.nojekyll).

- **Deploy Backend (.github/workflows/deploy-back.yml)**: Instalação do CLI do Raliway no runner do Actions e envio do código da API a partir do diretório backend/ de forma automatizada via token.

- **Dockerfile**: Containeriza a aplicação FastAPI.


#### Testes
| Responsavel | Pull Request |
|-|-|
| Artur Sousa | [Implementação do detalhamento de treino dentro do histórico](https://github.com/ES2-UFPI/TreinAI/pull/86) |
| Alan Nunes  | [Ajustar serviço de geração de treinos considerando a modalidade](https://github.com/ES2-UFPI/TreinAI/pull/91) |
| Thalysson  | [Implementação funcionalidade sobre informar rotina](https://github.com/ES2-UFPI/TreinAI/pull/94) |

## Sprint Retrospective
### Problemas identificados
- Organização confusa por conta de dependencias entre issues;
- Dificuldade em entender como a comunicacão com o modelo funcionava de IA funcionava. (Nuvem e Local);
- Historias de Usuarios criada no inicio ficaram confusa ao longo do tempo;

### Ações de Melhoria
- Melhorar organização das issues;
- Planejamento da Sprint mais detalhado para não se tornarem confusas;
- Melhorar comunicação entre a equipe;

## Retrospectiva Geral
- Muitos conteudos no inicio da disciplina pode deixar o inicio do desenvolvimento confuso.
- A semelhança com um fluxo de trabalho real auxilia muito o aprendizado e como trabalhar em equipe.
- Aprendizado sobre Github Actions.
- Aprendizado prático sobre as ferramentas e funcionalidades do Git e do GitHub.
- Dificuldade em compreender a parte relacionada às issues e aos commits. Acredito que uma explicação mais detalhada desses tópicos seria importante para facilitar o aprendizado das próximas turmas.


