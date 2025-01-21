# Planejamento da Iteração III
## Informações da sprint
| **Descrição**| **Valor**|
|:-------------|:---------|
|**Data de início**| 14/01/2025|
|**Data do fim**| 21/01/2025|
|**Total de pontos**| 40 |
|**Duração**| 7 dias |
|**Líder**| [Kauã](https://github.com/Keyone123) |

| Backlog item | Atividade | Issues | Pontos | Finalizada |
|--------------|-----------|:------:|:------:|:----------:|
| PB1: Cadastro de Planos Alimentares | Criação da interface para cadastro de planos alimentares | [#64](https://github.com/ES2-UFPI/Healthway/issues/64), [#12](https://github.com/ES2-UFPI/Healthway/issues/12) | 5 |   |
| PB2: Edição de Planos Alimentares | Criação da interface para edição de planos alimentares | [#64](https://github.com/ES2-UFPI/Healthway/issues/64), [#74](https://github.com/ES2-UFPI/Healthway/issues/74) | 5 | X |
| PB3: Gerenciamento de Refeições | Criação da interface para edição de refeições nos planos alimentares | [#72](https://github.com/ES2-UFPI/Healthway/issues/72) | 8 | X |
| PB3: Gerenciamento de Refeições | Criação da interface para busca por alimentos | [#73](https://github.com/ES2-UFPI/Healthway/issues/73) | 2 | X |
| PB4: Acompanhamento de Planos Alimentares | Criação da interface para acompanhamento do plano alimentar pelo paciente | [#13](https://github.com/ES2-UFPI/Healthway/issues/13) | 5 | X |
| PB9: Visualização do Perfil do Paciente | Criação da interface para visualização do perfil detalhado do paciente | [#7](https://github.com/ES2-UFPI/Healthway/issues/7) | 4 | X |
| PB5: Estrutura Inicial e Design Básico | Implementar o padrão de projeto Facade | [#65](https://github.com/ES2-UFPI/Healthway/issues/65) | 6 | X |
| PB5: Estrutura Inicial e Design Básico | Implementar o padrão de projeto Services | [#92](https://github.com/ES2-UFPI/Healthway/issues/92) | 5 | X |

## Avaliação da equipe
| **Membro da equipe**| **Atividades realizadas**| **Pontos** |
|:-------------|:---------------|:------------|
|**Davi do Nascimento**|  Teste para a tela de perfil de nutricionista e refatoração para a tela de chat| 1 |
|**Iury Filho**| Integração das interfaces de login de usuário, cadastro de nutricionista, listagem de pacientes, visualização e edição de planos alimentares, perfil do paciente, dashboards do paciente e do nutricionista. Criação e integração da tela de edição de refeição. Implementação do padrão de projeto Facade e de endpoints necessários para o front.  | 1 |
|**Kauã Marques**| Teste para o Dashboard do Nutricionista, Refatoração das telas de dashboard do paciente e nutricionista | 1 |
|**Lemuel Cavalcante**| Integração e estilização a API para listagem e busca da tela de alimentos | 1 |
|**Lucas Herlon**|  Criação de novos endpoints para alimentos, refatoração dos models de alimentos e criação de um service | 1 |

## Issues de Teste
| **Membro da equipe**| **Issues**|
|:-------------|:--------------:|
|**Davi do Nascimento**| [#91](https://github.com/ES2-UFPI/Healthway/issues/91) |
|**Iury Filho**| [#80](https://github.com/ES2-UFPI/Healthway/issues/80), [#81](https://github.com/ES2-UFPI/Healthway/issues/81) |
|**Kauã Marques**| [#89](https://github.com/ES2-UFPI/Healthway/issues/89) |
|**Lemuel Cavalcante**|  |
|**Lucas Herlon**| []( ) |

## Issues de Refatoração
| **Membro da equipe**| **Issues**|
|:-------------|:--------------:|
|**Davi do Nascimento**| [#97](https://github.com/ES2-UFPI/Healthway/issues/97) |
|**Iury Filho**| [#65](https://github.com/ES2-UFPI/Healthway/issues/65) |
|**Kauã Marques**| [#90](https://github.com/ES2-UFPI/Healthway/issues/90) |
|**Lemuel Cavalcante**| [#69](https://github.com/ES2-UFPI/Healthway/issues/69) |
|**Lucas Herlon**| [#92](https://github.com/ES2-UFPI/Healthway/issues/92) |

## Padrões de Projeto Usados
| **Padrão de Projeto**| **Issues**| **Uso**|
|:-------------|:--------------:|:-------|
|**Facade**| [#65](https://github.com/ES2-UFPI/Healthway/issues/65) | Une as classes de serviço do front em uma única classe. |
|**Services**| [#92](https://github.com/ES2-UFPI/Healthway/issues/92) | Transfere as operações com o banco feitas pelos controllers para classes de serviço. |