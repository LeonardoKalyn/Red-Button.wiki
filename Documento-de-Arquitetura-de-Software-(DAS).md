<!-- Documento de Arquitetura de Software -->
![redButton_icone](https://github.com/LeonardoKalyn/Red-Button/blob/master/Recursos/Logo/icon%2050x50.gif)RedButton
===================
Índice Analítico
----------------
* 1. [Introdução](#1-introdução)
    * 1.1 [Finalidade](#11-finalidade)
    * 1.2 [Escopo](#12-escopo)
    * 1.3 [Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)
    * 1.4 [Referências](#14-referências)
    * 1.5 [Visão Geral](#15-visão-geral)
* 2. [Representação da Arquitetura](#2-representação-da-arquitetura)
* 3. [Visão de Casos de Uso](#3-visão-de-casos-de-uso)
* 4. [Visão Lógica](#4-visão-lógica)
    * 4.1 [Visão Geral](#41-visão-geral)
    * 4.2 [Diagrama de Classes](#42-diagrama-de-classes)
* 5. [Visão de Processos](#5-visão-de-processos)
    * 5.1 [Diagrama de Atividades](#51-diagrama-de-atividades)
* 6. [Visão de Implementação](#6-visão-de-implementação)
    * 6.1 [Visão Geral](#61-visão-geral)
    * 6.2 [Diagrama de Componentes](#62-diagrama-de-componentes)
    * 6.3 [Padrões Arquiteturais](#63-padrões-arquiteturais)
        * 6.3.1 [Camadas MVC](#631-camadas-mvc)

Documento de Arquitetura de Software
------------------------------------

## 1. Introdução

Uma vez terminada a elicitação de requisitos de um sistema, obtém-se a necessidade de se ter uma solução de como deve ser estruturado o software de modo que venha atender as restrições e funcionalidades que o software necessita. E esta solução se define em partes neste documento de arquitetura de software.

### 1.1 Finalidade

A finalidade deste documento é definir o modelo de arquitetura a ser aplicado ao desenvolvimento do aplicativo RedButton, e reunir as informações necessárias ao controle das atividades de arquitetura do projeto, apresentando uma visão macro dos requisitos estruturais e não-funcionais a fim de suportar o desenvolvimento do aplicativo.

Mesmo não possuindo uma definição consensual, a arquitetura de software de um sistema computacional pode ser definida através de suas estruturas, que são compostas de elementos de software, de propriedades externamente visíveis desses componentes, e do relacionamento entre eles. Ou seja, a arquitetura define os elementos de software e como eles interagem entre si.

### 1.2 Escopo

Este Documento de Arquitetura de Software se aplica ao aplicativo “RedButton”, um aplicativo para dispositivos Android. Este projeto se refere à disciplina “Prática em Engenharia de Software” do curso de Engenharia de Software da Universidade Federal de Goiás.

### 1.3 Definições Acrônimos e Abreviações

**API** - Application Programming Interface;

**App** - Aplicativo;

**Widget** - Componente de uma interface gráfica exterior ao app;

**US** - Unidade de Saúde;

**USs** - Unidades de Saúde;

**SAMU** - Serviço de Atendimento Móvel de Urgência;

**MVC** - Model View Controller;

**Node.js** - Node.js é uma multi-plataforma um ambiente de execução de código aberto para desenvolvimento de aplicações Web do lado do servidor. Aplicativos Node.js são escritos em JavaScript e podem ser executados dentro do tempo de execução dentro de sistemas OS X, Microsoft Windows, Linux , FreeBSD, NonStop , IBM AIX, IBM System ze IBM i. Node.js fornece uma arquitetura orientada a eventos e uma API de E / S sem bloqueio projetado para otimizar o throughput e escalabilidade de um aplicativo para web em tempo real. Ele usa o motor V8 JavaScript do Google para executar código , e uma grande porcentagem dos módulos básicos são escritos em JavaScript. Node.js contém uma biblioteca embutida para permitir aplicativos agirem como um servidor web sem servidores como o Apache HTTP Server, Nginx ou IIS.

**Express** - Express é um framework de aplicações web escrita em Node.js que fornece um conjunto robusto de recursos para web e aplicações móveis.

**Mongoose** - Mongoose é um framework schema-based para modelagem de dados no Node.js para MongoDB. Ele oferece um conjunto completo de operações CRUD e até mesmo validações que permitem tornar o NOSQL minimamente relacional.

**MongoDB** – SGBD que utiliza uma linguagem própria NoSQL;

### 1.4 Referências

[Localization Android API](https://developers.google.com/maps/documentation/android-api/?hl=pt-br)

[Sensores (acelerômetro, giroscópio)](https://developer.android.com/guide/topics/sensors/sensors_motion.html)

### 1.5 Visão Geral

Após a definição da finalidade e escopo deste documento, abaixo vamos estar descrevendo a arquitetura escolhida que melhor soluciona os problemas e necessidade encontrados neste projeto. Assim vamos estar apresentando em 5 visões sendo elas casos de uso, lógica, processo, implantação e implementação.
Acompanhe a estrutura deste documento, em tópicos:

Tópico 1 **(Introdução)**: apresentação do objetivo, escopo e visão geral do projeto;

Tópico 2 **(Representação da Arquitetura)**: informações sobre a arquitetura da aplicação e sua abrangência;

Tópico 3 **(Visão de Casos de Uso)**:  descrição do diagrama de casos de uso;

Tópico 4 **(Visão Lógica)**: descrição do diagrama de classes;

Tópico 5 **(Visão de Processos)**: descrição do diagrama de atividades;

Tópico 6 **(Visão de Implementação)**: descrição do diagrama de componentes e padrões arquiteturais;

Tópico 7 **(Referências Bibliográficas)**: links e demais referências externas que contribuíram para a elaboração deste documento.

## 2. Representação da Arquitetura

Este documento apresenta a arquitetura como uma série de visões: visão de casos de uso, visão lógica, visão de processos, visão de implantação e visão de implementação. Essas visões são apresentadas como modelos e utilizam a Linguagem Unificada de Modelagem (UML).

## 3. Visão de Casos de uso

As descrições detalhadas dos casos de uso do sistema estão presentes no arquivo de requisitos. A seguir, na Figura 1, representamos o diagrama dos casos de uso da aplicação: 

![Diagrama](https://raw.githubusercontent.com/LeonardoKalyn/Red-Button/master/Recursos/Diagramas/Diagrama%20de%20Caso%20de%20Uso.png)

## 4. Visão Lógica

Descreve as classes mais importantes, sua organização em pacotes e subsistemas de serviço, e a organização desses subsistemas em camadas.

### 4.1 Visão Geral

A visão geral do RedButton é composta por 3 pacotes:

**View**: Este não esta preocupado em como a informação foi obtida ou onde ela foi obtida, apenas exibe a informação ao usuário.

**Controller**: Este determina o fluxo de apresentação servindo como uma camada intermediária, ou seja, o intercessor entre o View e o Model.

**Model**: Este é responsável por tudo o que a aplicação irá fazer. Modelando os dados e o comportamento do sistema, bem como preocupa com o armazenamento, manipulação e geração de dados, sendo um encapsulador de dados e de comportamento independente da apresentação (view). 

### 4.2 Diagrama de Classes

As classes que serão implementadas no protótipo estão representadas na figura 4, onde as setas indicam as direções dos fluxos de comunicação entre as classes, mostrando como o sistema irá funcionar.

A arquitetura MVC divide o projeto em 3 camadas, a View será o conjunto de interfaces (telas) que serão vistas pelos usuários comuns e pelos usuários administradores, ela se comunica com a Controller, que receberá dados da View e irá executar funções de negócios e comunicação com o repositório de dados. A Model (repositório de dados) irá persistir todas as informações que o aplicativo pretende salvar, além de existirem métodos de consulta, remoção, atualização e inserção.

![Diagrama de classe](https://raw.githubusercontent.com/LeonardoKalyn/Red-Button/f9a685ba2f9dc5e2952ed704196545974cac8a9a/Recursos/Diagramas/Diagrama%20de%20Classe%20-%20RedButton.png)

## 5. Visão de Processos

O sistema é gerenciado por meio de processos, esses processos podem ser divididos com base na sua capacidade de influência para o sistema como um todo, podendo ser classificados em dois tipos:

**Processos leves**: São processos de baixa importância dentro do sistema, tais como threads de baixa prioridade criadas para processamento paralelo.

**Processos pesados**: São processos de alto impacto dentro do sistema como um todo, em que o mau gerenciamento pode comprometer outras áreas do sistema ,tais como threads criadas para a interação com o usuário.

### 5.1 Diagrama de Atividades

![Diagrama de atividades](https://raw.githubusercontent.com/LeonardoKalyn/Red-Button/master/Recursos/Diagramas/Diagrama%20de%20atividades.png)

## 6. Visão de Implementação

### 6.1 Visão Geral

Seguindo o padrão arquitetural MVC ,o sistema pode ser dividido em 3 camadas : Model, view, controller. Nessas camadas são separados as classes do código com base em sua influência no sistema. As classes da camada view são responsáveis apenas pelo front-end do sistema. As classes da camada model são as classes atômicas e as classes compostas essenciais para construção do sistema. As classes da camada controller são responsáveis pela construção do back-end do sistema.

### 6.2 Diagrama de Componentes

![Diagrama de componetes](https://raw.githubusercontent.com/LeonardoKalyn/Red-Button/f9a685ba2f9dc5e2952ed704196545974cac8a9a/Recursos/Diagramas/Diagrama%20de%20Componentes%20-%20RedButton.png)

### 6.3 Padrões Arquiteturais

### 6.3.1 Camadas MVC

O padrão arquitetural Model-View-Controller (MVC) é uma forma de quebrar uma aplicação, ou até mesmo um pedaço da interface de uma aplicação, em três partes: o modelo, a visão e o controlador. O MVC inicialmente foi desenvolvido no intuito de mapear o método tradicional de entrada, processamento, e saída que os diversos programas. No padrão MVC, se tem o mapeamento de cada uma dessas três partes para o padrão MVC:

**Model (Modelo)**: Tem acesso a toda e qualquer informação sendo essa vinda de um
banco de dados; O Mongoose Models é o selecionado para a implementação da interface com o banco de dados. Já a modelagem de dados consiste em models criados com o mongoose a partir de schemas que atuam como entidades e DAOs ao mesmo tempo. A estruturação dos arquivos para o projeto mobile que consistirão do Model estarão dentro da pasta app>java>model. Dentro desta pasta, conterão as classes responsáveis por realizar a comunicação com o banco de dados.

**View (Visão)**: É responsável por tudo que o usuário final visualiza, toda a interface,
informação, não importando sua fonte de origem, é exibida graças a camada de visão;Implementa a parte de apresentação do aplicativo para o usuário e também funciona como meio de entrada dos dados do usuário (dados digitados pelo usuário).

**Controller (Controlador)**: É responsável por controlar todo o fluxo de informação.
Implementa o recebimento e resposta das requisições HTTP por routes e controllers, orquestra (converte/manipula/traduz) os dados nos sentidos top/down e bottom/up e estabelece comunicação com os componentes de Modelo através de comunicação com a camada de visão.


O sistema Android não requer qualquer modelo: a escolha da arquitetura e a qualidade da aplicação dependem muito da experiência do desenvolvedor. Soluções heterogêneas desaceleram o desenvolvedor, enquanto o padrão de design conhecido não só poderia aumentar o tempo de desenvolvimento, mas melhorar a capacidade de manutenção, extensibilidade e o desempenho da aplicação. Nessa adaptação do MVC toda a View é representado por XML, arquivos estes que estão presentes na **pasta app>res>layout**. Já as Controllers estão localizadas na **pasta app>java>com.example.RedButton**, e a Model na **pasta Model**.