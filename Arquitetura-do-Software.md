## Visão Geral

A arquitetura do projeto Healthway segue uma organização **top-down**, estruturada em camadas e dividida em módulos para facilitar a manutenção e o desenvolvimento. A camada de apresentação (cliente) é responsável pela interação direta com o usuário, oferecendo uma interface intuitiva para profissionais de nutrição e pacientes. Essa camada se comunica diretamente com a camada de negócio (lógica) por meio da API do **Healthway** para realizar autenticação e requisitar dados. A camada de negócio processa essas solicitações, aplicando as regras de negócio, como a validação de informações e o acompanhamento de planos alimentares e condições físicas dos pacientes. A camada de dados (banco de dados), por sua vez, é responsável pelo armazenamento e recuperação de todas as informações, garantindo uma gestão eficiente e segura dos dados dos pacientes e profissionais. Bibliotecas e módulos de terceiros são integrados conforme necessário, respeitando regras de comunicação que asseguram a interoperabilidade entre os sistemas, quando aplicável. O uso de padrões arquiteturais, como o **Chain of Responsibility** na camada de negócio, otimiza a modularidade e simplifica a interação entre as camadas, melhorando a escalabilidade e a segurança do sistema.

<div align="center">

![Healthway-Página-2 drawio](https://github.com/user-attachments/assets/f8662ae0-f501-45a4-a3be-565066f538c1)

</div>

## Detalhamento dos Módulos

A aplicação Healthway adota uma arquitetura em camadas, com divisão modular para facilitar manutenção e escalabilidade. A arquitetura inclui a camada de apresentação que interage com a camada de negócio por meio de uma interface única, implementando o padrão **Facade** para simplificar a comunicação. A seguir, o detalhamento dos principais módulos, incluindo suas funcionalidades e os padrões de projeto aplicados.

### 1. **Camada de Apresentação (Cliente)**
   - **Descrição:** Implementada com Flutter, a camada de apresentação fornece a interface do usuário para profissionais de nutrição e pacientes, permitindo que eles agendem consultas, acompanhem planos alimentares e monitorem seu progresso.
   - **Funcionalidades Principais:**
      - **Autenticação de Usuário:** Tela de login e cadastro para pacientes e profissionais.
      - **Dashboard:** Exibição gráfica dos dados de saúde e nutrição.
   - **Padrão de Projeto Utilizado:** 
      - **Observer (ou Event Listener):** Atualiza a interface do usuário com alterações em tempo real, sincronizando os dados de progresso e agendamento com a camada de apresentação.

### 2. **Camada de Negócios (Lógica)**
   - **Descrição:** Implementada com Node.js, a camada de negócios recebe as requisições da camada de apresentação por meio do **Facade**, que atua como um ponto de acesso unificado. A lógica de negócios inclui operações como a validação de dados, o gerenciamento de consultas e o acompanhamento de planos alimentares e progresso dos pacientes.
   - **Funcionalidades Principais:**
      - **Validação e Processamento de Dados:** Aplica regras de negócio para verificar a consistência dos dados dos usuários.
      - **Acompanhamento de Planos Alimentares:** Fornece ao paciente o plano alimentar atual criado pelo seu nutricionista.
   - **Padrão de Projeto Utilizado:**
      - **Facade:** Implementado como uma interface única para interações com a camada de apresentação. Esse módulo encapsula a complexidade das operações internas, como autenticação e gestão de dados, oferecendo uma API simplificada para o cliente.
      - **Chain of Responsibility:** Organiza o fluxo de requisições específicas da lógica de negócios, permitindo que diferentes módulos tratem diferentes tipos de solicitações, como atualizações de progresso e agendamento.

### 3. **Camada de Dados (Banco de Dados)**
   - **Descrição:** Gerida pelo Firebase, a camada de dados é responsável por persistir e recuperar informações, incluindo dados de usuários, registros de consultas e informações de acompanhamento.
   - **Funcionalidades Principais:**
      - **Autenticação e Gerenciamento de Sessões:** Usa o Firebase Authentication para oferecer segurança e integridade dos dados.
      - **Armazenamento de Dados de planos alimentares:** Salva todas as informações sobre dados de planos alimentares.
      - **Sincronização em Tempo Real:** Garante que dados atualizados sejam refletidos na interface de usuário em tempo real.
   - **Integração com Outras Camadas:** A camada de negócios acessa o Firebase diretamente para operações CRUD, enquanto o Facade organiza as requisições de forma simplificada.

## Diagrama de Implantação

<div align="center">

![Healthway-Page-1 drawio](https://github.com/user-attachments/assets/27d9ca15-b8b0-43d9-af3f-3574a88e1b6c)

</div>

O diagrama consiste em três camadas: a **Camada de Apresentação (Cliente)**, que utiliza dispositivos móveis com Flutter para oferecer uma interface de usuário que permite login, monitoramento de progresso e outras funcionalidades, comunicando-se de forma segura com a camada de negócios via API.
A **Camada de Negócios (Lógica)**, hospedada em um servidor Node.js na nuvem utilizando Railway, que gerencia as operações do Healthway utilizando os padrões Facade e Chain of Responsibility para processar requisições, além de interagir com o Firebase para manipulação de dados.
A **Camada de Dados (Banco de Dados)**, que utiliza o Firebase para armazenar e persistir informações de usuários, dados de saúde e outras informações relevantes, implementando o Firebase Authentication para garantir a segurança e privacidade das sessões dos usuários.

## Definição Tecnológica
O projeto irá utilizar as seguintes tecnologias para implementação:

|              |Tecnologia|Linguagem |
|--------------|----------|----------|
|Cliente       |Flutter   |Dart      |
|API           |Node.js   |JavaScript|
|Banco de Dados|Firebase  |NoSQL     |

Outras tecnologias e serviços utilizados para desenvolvimento e implantação:

- Visual Studio Code: editor de código-fonte
- Railway: servidor para implantação da API