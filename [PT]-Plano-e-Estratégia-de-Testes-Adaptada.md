# Plano e Estratégia de Testes Adaptada

Este documento apresenta o Plano e a Estratégia de Testes para a API do **Sistema de Reclamações**, uma plataforma projetada para que moradores possam registrar e acompanhar denúncias, enquanto administradores gerenciam e moderam essas solicitações.

![Complaints API](https://github.com/user-attachments/assets/9a3bfd9f-dbc8-4dea-b5e0-d2203f0c5da1)

A estrutura deste plano foi adaptada do padrão ISO-29119-3 e está organizada nas seguintes seções:
*   [Épico e User Stories](#2-user-stories-e-estimativa-de-esforço-em-testes)
*   [Condições de Teste](#3-condições-de-teste-e-camadas)
*   [Automação de Teste](#4-automação-de-teste)
*   [Mapeamento de Dados](#5-mapeamento-de-dados-de-teste)
*   [Testes Exploratórios](#6-testes-exploratórios)

O projeto de automação foca em validar a lógica de negócio, a integração dos componentes e a segurança da API, utilizando um conjunto de ferramentas robustas do ecossistema Node.js. Para a definição dos cenários, foram aplicadas técnicas de teste como **Partição de Equivalência**, **Análise de Valor Limite** e **Teste de Transição de Estado**, garantindo uma cobertura eficaz das regras.

## 1. Épico e Estimativa Geral de Esforço em Testes

| Código | Descrição               | Esforço |
| :----- | :---------------------- | :------ |
| EP001  | Sistema de reclamações  | 10 dias |

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição                               | Esforço |
| :----- | :-------------------------------------- | :------ |
| US001  | Criação de denúncia                     | 2 dias  |
| US002  | Curtida de denúncia                     | 1 dia   |
| US003  | Aprovação e Exclusão de denúncia        | 1 dia   |
| US004  | Visibilidade e filtragem de denúncias   | 2 dias  |
| US005  | Autenticação e Autorização              | 2 dias  |
| US006  | Gestão de Moradores                     | 2 dias  |

## 3. Condições de Teste e Camadas

### 3.1. US001: Criação de denúncia

| ID    | Condição                                                              | Resultado Esperado                                       | Camada | Automação |
| :---- | :-------------------------------------------------------------------- | :------------------------------------------------------- | :----- | :-------- |
| CT001 | Criar uma denúncia                                                    | Um ID único e sequencial deve ser gerado.                | API    | Sim       |
| CT002 | Criar duas denúncias em sequência                                     | O ID da segunda deve ser maior que o da primeira.        | API    | Sim       |
| CT003 | Criar denúncia com `rua`, `número` e `complemento` válidos            | O endereço é combinado corretamente.                     | API    | Sim       |
| CT004 | Criar denúncia apenas com `rua` e `complemento`                       | O sistema deve retornar um erro de campo obrigatório.    | API    | Sim       |
| CT005 | Criar denúncia com campo `número` inválido (texto)                    | O sistema deve retornar um erro de validação.            | API    | Sim       |
| CT006 | Criar denúncia com endereço válido                                    | As coordenadas geográficas (latitude/longitude) são geradas. | API    | Sim       |
| CT007 | Criar denúncia com endereço inválido/inexistente                      | O sistema deve tratar o erro de geocodificação.          | API    | Sim       |
| CT008 | Criar denúncia com a opção de anonimato marcada como `true`           | O ID do denunciante não é salvo.                         | API    | Sim       |
| CT009 | Criar denúncia com a opção de anonimato marcada como `false`          | O ID do denunciante é salvo.                             | API    | Sim       |
| CT010 | Criar uma nova denúncia                                               | O status inicial deve ser "não aprovada".                | API    | Sim       |
| CT011 | Criar uma nova denúncia                                               | O contador de curtidas é inicializado com 0.             | API    | Sim       |
| CT012 | Criar denúncia com um dos 6 tipos válidos                             | A denúncia é criada com sucesso.                         | API    | Sim       |
| CT013 | Tentar criar denúncia com um tipo inválido                            | O sistema deve retornar um erro de validação.            | API    | Sim       |

### 3.2. US002: Curtida de denúncia

| ID    | Condição                                                    | Resultado Esperado                               | Camada | Automação |
| :---- | :---------------------------------------------------------- | :----------------------------------------------- | :----- | :-------- |
| CT014 | Tentar curtir uma denúncia com um ID existente              | A curtida é registrada e a contagem aumenta.     | API    | Não       |
| CT015 | Tentar curtir uma denúncia com um ID inexistente            | O sistema deve retornar um erro de "não encontrado". | API    | Não       |
| CT016 | Curtir uma denúncia pela primeira vez                       | A contagem de curtidas aumenta em 1.             | API    | Não       |
| CT017 | Tentar curtir a mesma denúncia uma segunda vez com o mesmo usuário | A contagem de curtidas não deve aumentar.        | API    | Não       |

### 3.3. US003: Aprovação e Exclusão de denúncia

| ID    | Condição                                       | Resultado Esperado                               | Camada | Automação |
| :---- | :--------------------------------------------- | :----------------------------------------------- | :----- | :-------- |
| CT018 | Tentar aprovar uma denúncia com um ID existente | O status da denúncia muda para "aprovada".       | API    | Sim       |
| CT019 | Tentar aprovar uma denúncia com um ID inexistente | O sistema deve retornar um erro de "não encontrado". | API    | Sim       |
| CT020 | Aprovar uma denúncia com status "não aprovada"  | O status muda para "aprovada".                   | API    | Sim       |
| CT021 | Tentar excluir uma denúncia com um ID existente | A denúncia é removida do sistema.                | API    | Sim       |
| CT022 | Tentar excluir uma denúncia com um ID inexistente | O sistema deve retornar um erro de "não encontrado". | API    | Sim       |

### 3.4. US004: Visibilidade e filtragem de denúncias

| ID    | Condição                                                    | Resultado Esperado                                       | Camada | Automação |
| :---- | :---------------------------------------------------------- | :------------------------------------------------------- | :----- | :-------- |
| CT023 | Listar denúncias na visão pública                           | Apenas denúncias com status "aprovada" são exibidas.     | API    | Sim       |
| CT024 | Filtrar denúncias por um tipo válido                         | Apenas denúncias daquele tipo são retornadas.            | API    | Não       |
| CT025 | Filtrar denúncias por um tipo inválido                       | A lista de retorno é vazia.                              | API    | Não       |
| CT026 | Pesquisar pelo nome exato de um denunciante                 | A denúncia correta é retornada.                          | API    | Não       |
| CT029 | Visualizar uma denúncia não anônima na visão pública        | O ID do denunciante não é exibido.                       | API    | Sim       |
| CT030 | Visualizar uma denúncia na visão pública                    | O campo de status não é exibido.                         | API    | Sim       |
| CT034 | Buscar denúncias e verificar se um resultado a 9.9km de distância | O resultado é incluído na busca.                         | API    | Sim       |
| CT036 | Buscar denúncias e verificar se um resultado a 10.1km de distância | O resultado não é incluído na busca.                     | API    | Sim       |

### 3.5. US005: Autenticação e Autorização

| ID    | Condição                                                    | Resultado Esperado                               | Camada | Automação |
| :---- | :---------------------------------------------------------- | :----------------------------------------------- | :----- | :-------- |
| CT037 | Fazer login com credenciais de `admin`                       | O perfil retornado é `admin`.                    | API    | Sim       |
| CT038 | Fazer login com credenciais de `morador`                     | O perfil retornado é `morador`.                  | API    | Sim       |
| CT039 | Tentar fazer login com credenciais inválidas                | O sistema retorna um erro de autenticação.       | API    | Sim       |
| CT040 | Tentar aprovar uma denúncia com um usuário `morador`        | O sistema retorna um erro de autorização.        | API    | Sim       |
| CT041 | Tentar excluir uma denúncia com um usuário `morador`        | O sistema retorna um erro de autorização.        | API    | Sim       |
| CT043 | Tentar curtir uma denúncia com um usuário `admin`           | O sistema retorna um erro de autorização.        | API    | Sim       |

### 3.6. US006: Gestão de Moradores

| ID    | Condição                                                    | Resultado Esperado                               | Camada | Automação |
| :---- | :---------------------------------------------------------- | :----------------------------------------------- | :----- | :-------- |
| CT045 | Tentar cadastrar um morador sem preencher um campo obrigatório | O sistema retorna um erro de campo obrigatório.  | API    | Sim       |
| CT046 | Tentar cadastrar um morador com um `cpf` em formato inválido | O sistema retorna um erro de validação.          | API    | Sim       |
| CT047 | Tentar cadastrar um novo morador com um email que já existe | O sistema retorna um erro de "email já cadastrado". | API    | Sim       |
| CT048 | Cadastrar um morador com um email novo                      | O cadastro é bem-sucedido.                       | API    | Sim       |

## 4. Automação de Teste

### 4.1. Ferramentas de Automação

| Ferramenta | Uso                               | Camada |
| :--- | :--- | :--- |
| Mocha | Framework de testes para Node.js | API |
| Chai | Biblioteca de asserção para BDD/TDD | API |
| Supertest | Biblioteca para testar APIs HTTP | API |

### 4.2. Casos de Teste Automatizados

A escolha dos casos de teste a serem automatizados foi baseada em uma análise de risco do produto, levando em consideração a criticidade das funcionalidades e o tempo estimado para a execução do projeto. Foram priorizados os fluxos principais que garantem a integridade e o funcionamento essencial do sistema.

| User Story | Casos de Teste Automatizados | Ferramentas |
| :--- | :--- | :--- |
| US001 | Todos os casos de teste de criação e validação de campos. | Mocha, Chai |
| US003 | Casos de teste de aprovação e exclusão por ID. | Mocha, Chai |
| US004 | Casos de teste de visibilidade. | Mocha, Chai |
| US005 | Casos de teste de login para `admin` e `morador`, e validação de permissões. | Mocha, Chai |
| US006 | Casos de teste de cadastro de morador, validação de campos e email único. | Mocha, Chai |

## 5. Mapeamento de Dados de Teste

| ID do Teste | Massa de Dados (Entrada) |
| :--- | :--- |
| CT001 | `{ "titulo": "Lâmpada queimada", "tipo": "iluminacao", "rua": "Rua Teste", "numero": "123" }` |
| CT004 | `{ "titulo": "Lixo acumulado", "tipo": "limpeza", "rua": "Rua Exemplo" }` |
| CT013 | `{ "titulo": "Festa barulhenta", "tipo": "evento", "rua": "Rua A", "numero": "456" }` |
| CT015 | `{ "complaintId": "9999" }` (ID inexistente) |
| CT039 | `{ "email": "usuario@inexistente.com", "senha": "senhaerrada" }` |
| CT047 | `{ "nome": "Usuário Repetido", "email": "email@existente.com", "cpf": "12345678900" }` |

## 6. Testes Exploratórios

Para complementar os testes estruturados, será aplicada uma abordagem de testes exploratórios guiada pela heurística **VADER**, que foca em áreas críticas da API.

VADER é um mnemônico para:
*   **V**erbs (Verbos): Validar o uso correto e incorreto dos verbos HTTP (`GET`, `POST`, `PUT`, `DELETE`).
*   **A**uthorization (Autorização): Testar as permissões de acesso, tentando realizar ações com perfis diferentes (`admin`, `morador`) e sem autenticação.
*   **D**ata (Dados): Enviar dados em formatos inesperados, como tipos incorretos, valores nulos, vazios ou maliciosos (XSS, SQL Injection).
*   **E**rrors (Erros): Verificar se as mensagens de erro são claras e se os códigos de status HTTP são retornados corretamente.
*   **R**esponsiveness (Capacidade de resposta): Analisar o tempo de resposta e o comportamento da API sob múltiplas requisições.