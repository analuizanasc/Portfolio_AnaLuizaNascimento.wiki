## 1.0. Criação de denúncia

| ID da Regra | Regra de Negócio |
|--------------|-----------------------|
| RN001 | Novas denúncias recebem um ID único e sequencial. |
| RN002 | O endereço completo de uma denúncia é a combinação de rua, número e complemento. |
| RN003 | Coordenadas geográficas são geradas para cada denúncia com base no endereço fornecido. |
| RN004 | Denúncias podem ser feitas de forma anônima; nesse caso, o ID do denunciante não é armazenado. |
| RN005 | Todas as novas denúncias são inicialmente definidas com o status “não aprovada”. |
| RN006 | Novas denúncias começam com zero curtidas. |

## 2.0. Curtidas em denúncias

| ID da Regra | Regra de Negócio |
|--------------|-----------------------|
| RN007 | Um morador só pode curtir uma denúncia existente. |
| RN008 | Um morador não pode curtir a mesma denúncia mais de uma vez. |

## 3.0. Aprovação de denúncias

| ID da Regra | Regra de Negócio |
|--------------|-----------------------|
| RN009 | Somente denúncias existentes podem ser aprovadas. |
| RN010 | Aprovar uma denúncia atualiza seu status para “aprovada”. |

## 4.0. Exclusão de denúncias

| ID da Regra | Regra de Negócio |
|--------------|-----------------------|
| RN011 | Somente denúncias existentes podem ser excluídas. |

## 5.0. Visibilidade e filtragem de denúncias

| ID da Regra | Regra de Negócio |
|--------------|-----------------------|
| RN012 | O público pode visualizar apenas denúncias aprovadas. |
| RN013 | Denúncias aprovadas podem ser filtradas por categoria. |
| RN014 | Denúncias aprovadas podem ser pesquisadas pelo nome do denunciante (sem diferenciação entre maiúsculas e minúsculas). |
| RN015 | Há uma visualização dedicada para denúncias pendentes (não aprovadas). |

## 6.0. Formatação de dados para visualização pública

| ID da Regra | Regra de Negócio |
|--------------|-----------------------|
| RN016 | Ao exibir denúncias publicamente, o ID do denunciante e o status de aprovação devem ser ocultados. |
| RN017 | O número de curtidas deve ser exibido como uma contagem total, e não como uma lista de moradores que curtiram a denúncia. |

## 7.0. Autenticação e autorização

| ID da Regra | Regra de Negócio |
|--------------|-----------------------|
| RN018 | O sistema diferencia dois papéis de usuário: `admin` e `morador`. |
| RN019 | A aprovação, exclusão e visualização de denúncias pendentes são restritas a usuários com o papel `admin`. |
| RN020 | Somente usuários com o papel `morador` podem curtir uma denúncia ou realizar buscas regionais. |

## 8.0. Gerenciamento de moradores

| ID da Regra | Regra de Negócio |
|--------------|-----------------------|
| RN021 | O cadastro de um novo morador requer os seguintes dados: `nome`, `cpf`, `cep`, `endereço`, `número`, `tamanho da residência`, `email` e `senha`. |
| RN022 | O `email` utilizado no cadastro deve ser único no sistema. |
| RN023 | As senhas dos moradores devem ser armazenadas de forma segura, utilizando criptografia (hashing). |
| RN024 | Coordenadas geográficas são geradas para cada morador com base em seu endereço. |

## 9.0. Filtragem e dados de denúncias

| ID da Regra | Regra de Negócio |
|--------------|-----------------------|
| RN025 | Moradores podem buscar denúncias aprovadas em um raio de até 10 km a partir de seu endereço cadastrado. |
| RN026 | A data e hora de criação de cada denúncia devem ser registradas. |
| RN027 | Cada denúncia deve ser classificada em uma das seguintes categorias: “violência doméstica”, “segurança”, “saúde”, “transporte público”, “vizinhança” ou “infraestrutura”. |
