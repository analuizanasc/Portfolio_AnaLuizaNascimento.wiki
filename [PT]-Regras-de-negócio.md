### 1.0. **Criação de denúncia**

| RN001 | Novas denúncias recebem um ID único e sequencial.
| RN002 | O endereço completo da denúncia é a combinação de rua, número e complemento.
| RN003 | As coordenadas geográficas são geradas para cada denúncia com base no endereço.
| RN004 | Denúncias podem ser criadas anonimamente; nesse caso, o ID do denunciante não é armazenado.
| RN005 | Todas as novas denúncias são inicialmente definidas com o status "não aprovada".
| RN006 | Novas denúncias começam com zero curtidas.                                                             

### 2.0. **Curtida de denúncia**

| RN007 | Um morador só pode curtir uma denúncia que exista.
| RN008 | Um morador não pode curtir a mesma denúncia mais de uma vez.

### 3.0. **Aprovação de denúncia**

| RN009 | Apenas denúncias existentes podem ser aprovadas.
| RN010 | A aprovação de uma denúncia altera seu status para "aprovada".

### 4.0. **Exclusão de denúncia**

| RN011 | Apenas denúncias existentes podem ser excluídas.

### 5.0. **Visibilidade e filtragem de denúncias**

| RN012 | O público só pode visualizar denúncias aprovadas.
| RN013 | Denúncias aprovadas podem ser filtradas por tipo.
| RN014 | Denúncias aprovadas podem ser pesquisadas pelo nome do denunciante (sem distinção entre maiúsculas e minúsculas).
| RN015 | Existe uma visualização separada para denúncias pendentes (não aprovadas).

### 6.0. **Formatação de dados para visão pública**

| RN016 | Ao exibir denúncias publicamente, o ID do denunciante e o status de aprovação são ocultados.
| RN017 | O número de curtidas é exibido como uma contagem total, não como uma lista de moradores individuais que curtiram.

### 7.0. **Autenticação e autorização**

| RN018 | O sistema diferencia dois perfis de usuário: `admin` e `morador`.
| RN019 | A aprovação, exclusão e visualização de denúncias pendentes são restritas a usuários com perfil de `admin`.
| RN020 | Apenas usuários com perfil de `morador` podem curtir uma denúncia ou realizar buscas por região.

### 8.0. **Gestão de moradores**

| RN021 | O cadastro de um novo morador exige o fornecimento de `nome`, `cpf`, `cep`, `endereço`, `número`, `quantidade de moradores na residência`, `email` e `senha`.
| RN022 | O `email` utilizado no cadastro de um morador deve ser único no sistema.
| RN023 | A senha do morador é armazenada de forma segura, utilizando criptografia (hash).
| RN024 | As coordenadas geográficas são geradas para cada morador com base em seu endereço.

### 9.0. **Filtragem e dados de denúncias**

| RN025 | Moradores podem buscar por denúncias aprovadas em um raio de até 10km de sua residência.
| RN026 | A data e hora de criação de cada denúncia são registradas.
| RN027 | A denúncia deve ser classificada em um dos seguintes tipos: "violencia domestica", "seguranca", "saude", "transporte publico", "vizinhança" ou "infraestrutura".
