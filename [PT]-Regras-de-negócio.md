### 1.0. **Criação de denúncia**

| ID        | Regra de negócio                                                                | Entrada do sistema                                                | Faixa de valores                                                                                            | Técnica de teste             |
| :-------- | :------------------------------------------------------------------------------ | :---------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- | :--------------------------- |
| **RN001** | Novas denúncias recebem um ID único e sequencial.                               | ciCriação de uma nova denúna.                                     | N/A (ID é gerado pelo sistema).                                                                             | Teste de Transição de Estado |
| **RN002** | O endereço completo da denúncia é a combinação de rua, número e complemento.    | Criação de denúncia com os campos `rua`, `número`, `complemento`. | `rua`: String válida/inválida; `número`: String/Int válido/inválido; `complemento`: String válida/inválida. | Partição de Equivalência     |
| **RN003** | As coordenadas geográficas são geradas para cada denúncia com base no endereço. | Criação de denúncia com um endereço.                              | Endereços que podem ser geocodificados vs. endereços que não podem.                                         | Partição de Equivalência     |
| **RN004** | Denúncias podem ser criadas anonimamente.                                       | Criação de denúncia com a opção de anonimato.                     | Anônima (true), Não anônima (false).                                                                        | Partição de Equivalência     |
| **RN005** | Novas denúncias são definidas com o status "não aprovada".                      | Criação de uma nova denúncia.                                     | N/A (status é definido pelo sistema).                                                                       | Teste de Transição de Estado |
| **RN006** | Novas denúncias começam com zero curtidas.                                      | Criação de uma nova denúncia.                                     | N/A (curtidas são inicializadas pelo sistema).                                                              | Teste de Transição de Estado |

### 2.0. **Curtida de denúncia**

| ID        | Regra de negócio                                             | Entrada do sistema                                   | Faixa de valores                                                           | Técnica de teste         |
| :-------- | :----------------------------------------------------------- | :--------------------------------------------------- | :------------------------------------------------------------------------- | :----------------------- |
| **RN007** | Um morador só pode curtir uma denúncia que exista.           | Curtir denúncia (`ID do morador`, `ID da denúncia`). | `ID da denúncia`: Existente, Inexistente.                                  | Partição de Equivalência |
| **RN008** | Um morador não pode curtir a mesma denúncia mais de uma vez. | Curtir denúncia (`ID do morador`, `ID da denúncia`). | Denúncia já curtida pelo morador, Denúncia ainda não curtida pelo morador. | Tabela de Decisão        |

### 3.0. **Aprovação de denúncia**

| ID        | Regra de negócio                                               | Entrada do sistema                   | Faixa de valores                          | Técnica de teste             |
| :-------- | :------------------------------------------------------------- | :----------------------------------- | :---------------------------------------- | :--------------------------- |
| **RN009** | Apenas denúncias existentes podem ser aprovadas.               | Aprovar denúncia (`ID da denúncia`). | `ID da denúncia`: Existente, Inexistente. | Partição de Equivalência     |
| **RN010** | A aprovação de uma denúncia altera seu status para "aprovada". | Aprovar denúncia (`ID da denúncia`). | Denúncia com status "não aprovada".       | Teste de Transição de Estado |

### 4.0. **Exclusão de denúncia**

| ID        | Regra de negócio                                 | Entrada do sistema                   | Faixa de valores                          | Técnica de teste         |
| :-------- | :----------------------------------------------- | :----------------------------------- | :---------------------------------------- | :----------------------- |
| **RN011** | Apenas denúncias existentes podem ser excluídas. | Excluir denúncia (`ID da denúncia`). | `ID da denúncia`: Existente, Inexistente. | Partição de Equivalência |

### 5.0. **Visibilidade e filtragem de denúncias**

| ID        | Regra de negócio                                                    | Entrada do sistema                                   | Faixa de valores                                                          | Técnica de teste             |
| :-------- | :------------------------------------------------------------------ | :--------------------------------------------------- | :------------------------------------------------------------------------ | :--------------------------- |
| **RN012** | O público só pode visualizar denúncias aprovadas.                   | Buscar/Listar denúncias (visão pública).             | Denúncias com status "aprovada" vs. "não aprovada".                       | Partição de Equivalência     |
| **RN013** | Denúncias aprovadas podem ser filtradas por tipo.                   | Buscar denúncias com filtro de `tipo`.               | `tipo`: Válido ("seguranca", etc.), Inválido ("outro").                   | Partição de Equivalência     |
| **RN014** | Denúncias aprovadas podem ser pesquisadas pelo nome do denunciante. | Buscar denúncias por `nome` do denunciante.          | Nome exato, Nome com variação de maiúsculas/minúsculas, Nome inexistente. | Partição de Equivalência     |
| **RN015** | Existe uma visualização separada para denúncias pendentes.          | Acessar a visualização de denúncias pendentes (ADM). | N/A (Acesso a uma funcionalidade).                                        | Teste de Transição de Estado |

### 6.0. **Formatação de dados para visão pública**

| ID        | Regra de negócio                                        | Entrada do sistema                       | Faixa de valores                            | Técnica de teste         |
| :-------- | :------------------------------------------------------ | :--------------------------------------- | :------------------------------------------ | :----------------------- |
| **RN016** | ID do denunciante e status são ocultados publicamente.  | Buscar/Listar denúncias (visão pública). | Denúncias anônimas, Denúncias não anônimas. | Partição de Equivalência |
| **RN017** | O número de curtidas é exibido como uma contagem total. | Visualizar uma denúncia.                 | Denúncia com 0, 1 e N curtidas.             | Análise do Valor Limite  |

### 7.0. **Autenticação e autorização**

| ID        | Regra de negócio                                                     | Entrada do sistema                    | Faixa de valores                                                         | Técnica de teste         |
| :-------- | :------------------------------------------------------------------- | :------------------------------------ | :----------------------------------------------------------------------- | :----------------------- |
| **RN018** | O sistema diferencia perfis `admin` e `morador`.                     | Login (`email`, `senha`).             | Credenciais de `admin`, Credenciais de `morador`, Credenciais inválidas. | Partição de Equivalência |
| **RN019** | Funções de aprovar, excluir e ver pendentes são restritas a `admin`. | Acessar funcionalidades de moderação. | Usuário `admin`, Usuário `morador`, Usuário não logado.                  | Tabela de Decisão        |
| **RN020** | Curtir e buscar por região são restritas a `morador`.                | Acessar funcionalidades de morador.   | Usuário `morador`, Usuário `admin`, Usuário não logado.                  | Tabela de Decisão        |

### 8.0. **Gestão de moradores**

| ID        | Regra de negócio                                       | Entrada do sistema                 | Faixa de valores                                                               | Técnica de teste         |
| :-------- | :----------------------------------------------------- | :--------------------------------- | :----------------------------------------------------------------------------- | :----------------------- |
| **RN021** | Cadastro de morador exige campos específicos.          | Formulário de cadastro de morador. | Campos preenchidos corretamente, campos vazios, campos com formatos inválidos. | Análise do Valor Limite  |
| **RN022** | O `email` do morador deve ser único.                   | Cadastro de morador (`email`).     | Email já existente no sistema, Email novo.                                     | Partição de Equivalência |
| **RN023** | A senha do morador é armazenada de forma segura.       | Cadastro de morador (`senha`).     | N/A (Verificação de implementação).                                            | N/A                      |
| **RN024** | Coordenadas geográficas são geradas para cada morador. | Cadastro de morador com endereço.  | Endereços que podem ser geocodificados vs. endereços que não podem.            | Partição de Equivalência |

### 9.0. **Filtragem e dados de denúncias**

| ID        | Regra de negócio                                    | Entrada do sistema                        | Faixa de valores                          | Técnica de teste         |
| :-------- | :-------------------------------------------------- | :---------------------------------------- | :---------------------------------------- | :----------------------- |
| **RN025** | Moradores buscam denúncias em um raio de até 10km.  | Busca por região (morador logado).        | Denúncias a 9.9km, 10km e 10.1km.         | Análise do Valor Limite  |
| **RN026** | A data e hora de criação são registradas.           | Criação de uma nova denúncia.             | N/A (gerado pelo sistema).                | N/A                      |
| **RN027** | A denúncia deve ser classificada em um tipo válido. | Criação de denúncia (`tipo da denúncia`). | Um dos 6 tipos válidos, um tipo inválido. | Partição de Equivalência |
