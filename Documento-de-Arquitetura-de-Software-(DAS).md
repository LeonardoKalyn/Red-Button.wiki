<!-- Documento de Arquitetura de Software -->
RedButton
===================
Índice Analítico
----------------
* 1. [Introdução](#1-introdução)
    * 1.1 [Finalidade](#11-finalidade)
    * 1.2 [Escopo](#12-escopo)
    * 1.3 [Definições, Acrônimos e Abreviações](#14-definições-acrônimos-e-abreviações)
    * 1.4 [Referências](#15-referências)
    * 1.5 [Visão Geral](#13-visão-geral)
* 2. [Representação da Arquitetura](#2-representação-da-arquitetura)
* 3. [Visão de Casos de Uso](#3-visão-de-casos-de-uso)
    * 3.1 [Detalhamento dos Casos de Uso](#31-detalhamento-dos-casos-de-uso)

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

Tópico 3 **(Metas e Restrições da Arquitetura)**: descrição de metas e restrições da aplicação;

Tópico 4 **(Visão de Casos de Uso)**:  descrição do diagrama de casos de uso;

Tópico 5 **(Visão Lógica)**: descrição do diagrama de classes ;

Tópico 6 **(Visão de Processos)**: descrição do diagrama de atividades;

Tópico 7 **(Visão de Implantação)**: descrição do diagrama de implantação, mostrando aspectos sobre a estrutura em termos de tempo de execução;

Tópico 8 **(Visão de Implementação)**: descrição do diagrama de componentes e padrões arquiteturais;

Tópico 9 **(Referências Bibliográficas)**: links e demais referências externas que contribuíram para a elaboração deste documento.

## 2. Representação da Arquitetura

Este documento apresenta a arquitetura como uma série de visões: visão de casos de uso, visão lógica, visão de processos, visão de implantação e visão de implementação. Essas visões são apresentadas como modelos e utilizam a Linguagem Unificada de Modelagem (UML).

## 3. Visão de Casos de uso

As descrições detalhadas dos casos de uso do sistema estão presentes no arquivo de requisitos. A seguir, na Figura 1, representamos o diagrama dos casos de uso da aplicação: 

![Diagrama](https://raw.githubusercontent.com/LeonardoKalyn/Red-Button/master/Recursos/Diagramas/Diagrama%20de%20Caso%20de%20Uso.png)