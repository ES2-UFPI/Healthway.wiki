# [Vídeo aula (Kauã)](https://drive.google.com/file/d/1osBLnyRJY3BVQPhzbRWc248Q2RsB8OC1/view?usp=sharing)

# Instalando o Visual Studio Code e Flutter

### Para baixar o Visual Studio Code (VS Code) pelo Chrome no Linux Ubuntu, siga os seguintes passos:
Abra o Google Chrome.
Acesse o site oficial do Visual Studio Code: https://code.visualstudio.com/.
Clique no botão Download for Linux. O site detectará automaticamente sua distribuição (Ubuntu) e oferecerá a versão adequada.
O arquivo de instalação será baixado no formato .deb (pacote para distribuições baseadas no Debian, como o Ubuntu).
Após o download, abra a pasta onde o arquivo foi salvo e dê um clique duplo no arquivo .deb.
O Ubuntu abrirá o Instalador de Pacotes. Clique em Instalar para iniciar a instalação.
Após a instalação, você pode abrir o Visual Studio Code pela Dash (menu de aplicativos) ou digitando code no terminal.

### Para baixar e instalar o Flutter como extensão do Visual Studio Code, siga estes passos:
Instale o Visual Studio Code: Se ainda não tiver o VS Code, baixe e instale-o conforme os passos que mencionei anteriormente.
Abra o Visual Studio Code.
Acesse a seção de Extensões e Clique no ícone de Extensões na barra lateral esquerda (ou pressione Ctrl + Shift + X).
Pesquise pelo Flutter e Na barra de pesquisa, digite "Flutter".
Instale a extensão e Clique na extensão chamada "Flutter" (desenvolvida pela equipe do Flutter) e depois clique no botão Instalar.

# Comandos Flutter
### flutter create:
Este comando é usado para criar um novo projeto Flutter. Ao executar flutter create nome_do_projeto, ele cria uma estrutura de diretórios básica com todos os arquivos necessários para começar a desenvolver um aplicativo Flutter, como arquivos de configuração e código inicial.

### flutter doctor:
O comando flutter doctor verifica se o seu ambiente de desenvolvimento está corretamente configurado para usar o Flutter. Ele checa a instalação do SDK, ferramentas do Android, Xcode (para iOS), e outras dependências. Ele fornece um relatório com informações sobre o status do seu ambiente e indica se há algo faltando ou desatualizado.

### flutter run:
Usado para compilar e executar um aplicativo Flutter em um dispositivo conectado ou emulador. Quando você está dentro de um diretório de projeto Flutter e executa flutter run, o Flutter compila o código do seu aplicativo e o envia para o dispositivo ou emulador para ser executado.

# Arquivos Flutter
Um projeto Flutter possui uma estrutura de pastas organizada, onde cada diretório tem uma função específica. Abaixo está uma breve descrição das principais pastas:

### android/:
Contém os arquivos e configurações do projeto Android. Aqui estão localizados os arquivos de configuração do Gradle, além do código específico para a plataforma Android, como o MainActivity.java ou MainActivity.kt.

### ios/:
Contém os arquivos e configurações do projeto iOS. Aqui ficam os arquivos de configuração do Xcode, incluindo o código nativo para iOS, como o AppDelegate.swift, além de recursos como ícones e imagens específicas para iOS.

### lib/:
Esta é a pasta onde você coloca a maior parte do código Dart do seu aplicativo. O arquivo principal, main.dart, está aqui e é o ponto de entrada do seu aplicativo Flutter. Todos os widgets e lógica do aplicativo serão organizados dentro desta pasta.

### test/:
Contém os arquivos de teste do aplicativo. Aqui, você pode escrever testes unitários ou de widget para garantir que sua aplicação funcione corretamente. O Flutter fornece suporte para testes com pacotes como flutter_test.

### build/:
Pasta gerada automaticamente que contém os arquivos compilados do aplicativo. Quando você executa ou compila o aplicativo, o código nativo e os assets são gerados e armazenados aqui. Normalmente, você não interage diretamente com essa pasta.

### web/ (se aplicável):
Contém os arquivos específicos para a versão web do seu aplicativo. Quando você cria um aplicativo Flutter para a web, essa pasta é usada para armazenar o código e os assets relacionados à versão web.