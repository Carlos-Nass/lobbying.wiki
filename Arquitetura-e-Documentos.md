# Diagramas C4

## Visão Geral

![Diagrama de caso de uso (1)](https://github.com/user-attachments/assets/9468b608-3b02-471f-bf9d-f9ff7cbadb11)

Este diagrama demonstra a interação entre os principais componentes do sistema Lobbying.


1. **Usuário**:

 * Representa uma pessoa que utiliza o sistema Lobbying para buscar vagas personalizadas.

2. **Lobbying**:

 * É o sistema de filtragem busca de vagas personalizadas baseadas no perfil do usuário. Sistema oferece um teste de personalidade integrado a plataforma e uma analise com IA sobre seu perfil, facilitando a sua interação com Empresas e afins.

3. **Gemini API**:

 * A API do Gemini é usado pelo sistema Lobbying para realizar a analise de perfil do usuário. O Gemini pega as perguntas e as respostas do usuário fazendo a analise e associando o usuário a uma das cinco personalidades disponíveis.

## Visão de Contêineres 

![Diagrama de caso de uso](https://github.com/user-attachments/assets/493a0b63-446c-462a-89d4-dfd622de9d82)

Este diagrama detalha a arquitetura completa do sistema Lobbying, desde a interação do usuário até a comunicação com a API externa e o banco de dados.


1. **Usuário**:

 * O usuário interage com o sistema Lobbying por meio de uma interface gráfica. Ele pode visualizar vagas e realizar testes de personalidade. No caso de uma conta empresarial, o usuário tem funcionalidades adicionais, como cadastrar novas vagas no sistema, além das funções padrão.

2. **Front-end**:

 * Este componente apresenta a interface gráfica que os usuários utilizam para interagir com o sistema. Ele é responsável por captar as ações do usuário e enviar requisições ao back-end no formato JSON, utilizando o protocolo HTTP.

3. **Back-end**:

 * O back-end, hospedado em um servidor Tomcat, processa as requisições recebidas do front-end. Ele se comunica com o banco de dados PostgreSQL para armazenar e recuperar informações e integra-se à API Gemini para processar os resultados dos testes de personalidade. Todas as comunicações entre o back-end, o banco de dados e a API Gemini utilizam o formato JSON sobre HTTP.

4. **Banco de Dados** (PostgreSQL):

 * O sistema utiliza o banco de dados PostgreSQL para armazenar dados persistentes, como informações de usuários, vagas, personalidades e tags associadas. O back-end realiza consultas e atualizações no banco de dados para fornecer as informações necessárias ao front-end.

5. **API Gemini**:

 * A API Gemini é um serviço externo integrado ao sistema Lobbying. Ela processa as perguntas e respostas dos testes de personalidade e retorna o perfil comportamental do usuário. O back-end recebe esses resultados, armazena-os no banco de dados e os envia para o front-end, permitindo que o usuário visualize os resultados.

## Diagrama de Caso de Uso

![Diagrama de caso de uso (2)](https://github.com/user-attachments/assets/a160de25-9659-4621-9e9f-08c77689351b)

Este diagrama ilustra os casos de uso relacionados ao sistema de cadastro, vagas e personalidade.

**Atores**

* **Usuário**: Usuário padrão do sistema, tem acesso a grande parte das funcionalidades.

* **Empresa**: Usuário com permissão de Cadastrar novas vagas no sistema, tem todas as funções que o Usuário possui.

* **IA Gemini**: Sistema externo que realiza o processamento das respostas do usuário.

### Requisitos do Sistema

## Requisitos funcionais

**RF-001** - O sistema deve permitir o cadastro de usuários.

**RF-002**- O sistema deve mostrar os testes de personalidade disponíveis para o usuário 

**RF-003** - O sistema deve receber dados dos testes de comportamento e processá-los.

**RF-004** - O sistema deve ser capaz de recomendar vagas baseado no perfil comportamental.

**RF-005** - O sistema deve permitir o armazenamento dos resultados dos testes e das vagas cadastradas no sistema.

## Requisitos Não-funcionais

**RNF-001** - O sistema deve fornecer segurança tais como proteção de dados sensíveis dos funcionários, garantindo conformidade com regulamentações de privacidade, como GDPR (Regulamento Geral de Proteção de Dados) e LGPD (Lei Geral de Proteção de Dados).

**RNF-002** - O sistema deve ter controle de acesso baseado em papéis para garantir que apenas usuários autorizados tenham acesso a funções do sistema

**RNF-003** - O sistema deve ter resposta rápida, mesmo em períodos de pico de uso.

**RNF-004** - O sistema deve ter capacidade de lidar com grandes volumes de dados.

**RNF-005** - O sistema deve ter uma interface intuitiva e amigável para facilitar o uso por parte dos usuários.

**RNF-006** - O sistema deve ter facilidade de manutenção e atualização do sistema, incluindo correções de bugs e implementação de novos recursos.
