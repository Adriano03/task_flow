# TaskFlow

TaskFlow é um aplicativo de gerenciamento de tarefas desenvolvido com Flutter.
O projeto foi criado com foco em boas práticas de desenvolvimento mobile, organização de código e arquitetura escalável.

Ele demonstra a utilização de gerenciamento de estado com Bloc, injeção de dependências, integração com Firebase e consumo de APIs.

## Objetivo

O objetivo deste projeto é demonstrar conhecimentos práticos em desenvolvimento Flutter seguindo padrões utilizados em projetos profissionais.

Entre os principais pontos abordados estão:

* Arquitetura organizada por features
* Gerenciamento de estado com Bloc
* Injeção de dependências
* Integração com Firebase
* Boas práticas de UI e UX
* Monitoramento e analytics
* Testes unitários

## Funcionalidades

* Autenticação de usuários
* Criação de tarefas
* Edição de tarefas
* Marcar tarefas como concluídas
* Exclusão de tarefas
* Sincronização em nuvem
* Monitoramento de erros
* Registro de eventos de uso

## Tecnologias utilizadas

* Flutter
* Dart
* Bloc (State Management)
* GetIt (Dependency Injection)
* Firebase Authentication
* Cloud Firestore
* Firebase Analytics
* Firebase Crashlytics

## Injeção de Dependências

O projeto utiliza **GetIt** para gerenciamento de dependências.

GetIt é um Service Locator simples e eficiente que permite registrar e acessar dependências de forma centralizada, facilitando a organização do código e melhorando a testabilidade da aplicação.


## Arquitetura

O projeto segue uma estrutura inspirada em **Clean Architecture**, separando responsabilidades entre camadas.

lib/

core/
  di/
  services/
  theme/

features/

auth/
  data/
  domain/
  presentation/

tasks/
  data/
  domain/
  presentation/

Essa abordagem facilita manutenção, testes e evolução do projeto.

## Banco de Dados

As tarefas são armazenadas utilizando **Cloud Firestore**, permitindo sincronização em tempo real entre dispositivos.

## Analytics e Monitoramento

O projeto integra ferramentas do Firebase para análise e monitoramento do aplicativo:

* Firebase Analytics para registro de eventos
* Firebase Crashlytics para monitoramento de erros em produção

## Testes

O projeto inclui testes unitários para regras de negócio e gerenciamento de estado utilizando Bloc.

## Como executar o projeto

1. Clone o repositório

git clone https://github.com/seu-usuario/taskflow_flutter

2. Instale as dependências

flutter pub get

3. Configure o Firebase para Android e iOS

4. Execute o projeto

flutter run

## Estrutura do projeto

A organização do código segue o princípio de separação por funcionalidades, facilitando manutenção e escalabilidade da aplicação.

Cada feature contém suas próprias camadas de dados, domínio e apresentação.

## Licença

Este projeto é apenas para fins de estudo e demonstração de arquitetura e boas práticas em Flutter.
