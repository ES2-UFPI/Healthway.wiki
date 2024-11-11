## Preparação do Ambiente
* [Preparação do ambiente no Docker]( https://github.com/ES2-UFPI/Healthway/wiki/Cria%C3%A7%C3%A3o-e-prepara%C3%A7%C3%A3o-do-ambiente-com-Docker-e-Docker-Compose)
## Flutter
## Node.js e Express
## Firebase

## 1. Criando um novo projeto flutter:

no terminal:

flutter create <nomedoprojeto>

## 2. Abra o projeto no editor de sua preferencia

## 3. No firebase logado, crie um novo projeto, após isso selecione o sistema operacional mobile que deseja integrar:

## 3.1 Para android: 

<img width="433" alt="Captura de Tela 2024-11-10 às 20 22 03" src="https://github.com/user-attachments/assets/96c2f21f-ce9a-4f3c-9bdc-44b0749b4bb2">

procure pelo nome do pacote no diretorio: android/app/build.gradle
 
ex: 
android {
    namespace = "com.example.appfirebase"
    compileSdk = flutter.compileSdkVersion
    ndkVersion = flutter.ndkVersion

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_1_8
        targetCompatibility = JavaVersion.VERSION_1_8
    }

o nome do pacote é: com.example.appfirebase

## 4. Baixe o arquivo google-services.json
## cole-o na pasta raiz app

## 5. depois cole essa linha nos arquivos build.gradle no diretorio raiz app e settings.gradle em plugins 

id 'com.google.gms.google-services' version '4.4.2' apply false


## Para integracao ios: 

## 1. Cole o nome do pacote encontrado no arquivo: ios/Runner.xcodeproj/project.xcworkspace

busque por PRODUCT_BUNDLE_IDENTIFIER 

buildSettings = {
				ASSETCATALOG_COMPILER_APPICON_NAME = AppIcon;
				CLANG_ENABLE_MODULES = YES;
				CURRENT_PROJECT_VERSION = "$(FLUTTER_BUILD_NUMBER)";
				DEVELOPMENT_TEAM = G5W7UB3F98;
				ENABLE_BITCODE = NO;
				INFOPLIST_FILE = Runner/Info.plist;
				LD_RUNPATH_SEARCH_PATHS = (
					"$(inherited)",
					"@executable_path/Frameworks",
				);
				PRODUCT_BUNDLE_IDENTIFIER = com.example.appfirebase;
				PRODUCT_NAME = "$(TARGET_NAME)";
				SWIFT_OBJC_BRIDGING_HEADER = "Runner/Runner-Bridging-Header.h";
				SWIFT_VERSION = 5.0;
				VERSIONING_SYSTEM = "apple-generic";
			};

nome do pacote: com.example.appfirebase;

depois baixe o arquivo GoogleServico-Info.plist e cole-o em ios/Runner

## Railway
Pré-requisitos:
- Conta do GitHub
- Conta no Railway
- Projeto em Node.js
- Um arquivo principal, como index.js ou app.js, configurado para iniciar o servidor.

Passo a Passo para Deploy:
- Crie um novo projeto no Railway e selecione **Deploy** from **GitHub repo**.
- Autorize o Railway a acessar sua conta no GitHub e selecione o repositório do projeto.
- Automaticamente o Railway começará a fazer o Build e o Deploy da aplicação, quando o processo for concluído, o Railway fornecerá uma URL pública para acessar a aplicação.
- Acesse a URL para testar se a aplicação está funcionando como esperado.
- Toda vez que for feito um git push para o repositório, o Railway detectará automaticamente e reiniciará o processo de Build e Deploy, facilitando o Deploy contínuo.