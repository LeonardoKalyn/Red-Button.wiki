# 1. Introdução

Este documento visa descrever toda a especificação de requisitos referente ao software “Red Button”. Incluindo diagramas de casos de uso, interessados e objetivos do software.

### 1.1. Objetivos
* Definir os interessados no sistema e as suas necessidades que devem ser satisfeitas pelo sistema a ser desenvolvido;
* Derivar os casos de uso e requisitos do sistema de forma a orientar a equipe de que será responsável pelo seu desenvolvimento;
* Reduzir retrabalho com projeto, codificação e teste através da especificação minunciosa dos requisitos;
* Facilitar a transferência dos produtos do desenvolvimento para novos usuários, novos clientes, novos ambientes operacionais e novas equipes de desenvolvimento e manutenção;
* Prover uma base para a evolução futura do sistema a partir de uma versão aprovada deste documento.

### 1.2. Publico Alvo
O público alvo consiste em stakeholders tais como desenvolvedores e usuários do sistema RedButton. Os desenvolvedores utilizarão este documento como base para construção do software enquanto os usuários verificam se a solução apresentada é eficaz e corresponde aos seus anseios além de conferir se o software, já construído, está em concordância com as definições aqui apresentadas.

### 1.3. Organização do documento
*  	Introdução – Breve citação dos tópicos presentes neste artefato e o intuito dos mesmos.
*	Descrição do problema e do sistema – Explanação sucinta do domínio do problema e como o sistema se propõe a atender as necessidades levantadas por ele.
* 	Casos de Uso e Requisitos Funcionais – Detalhamento dos cenários de uso funcionais relacionados ao software, com descrição por extenso e formalização dos requisitos funcionais em identificador único, categoria e prioridade de implementação.
*	Requisitos e Restrições não funcionais – Elucidação dos atributos de qualidade e regras de negócio fundamentais para o sistema que não fazem parte do domínio do problema.
* 	Bibliografia – Referências bibliográficas externas a este documento que se fazem relevantes para a constituição e compreensão do mesmo.

# 2.	Descrição do problema e do sistema
O mal súbito pode ser definido como qualquer ocorrência repentina da perda da estabilidade hemodinâmica e/ou neurológica de um indivíduo. As causas para este mal não são bem definidas e não necessariamente precisam estar relacionadas à história pregressa de doenças crônicas. Qualquer pessoa pode ser vítima do mal súbito e o mesmo pode resultar em uma morte inesperada. O sistema de informação em saúde Red Button visa minimizar as chances de óbito das vítimas de mal súbito através de funcionalidades que permitem aos seus usuários solicitar socorro imediato mediante a qualquer situação, mesmo em alto nível de criticidade, e o fácil acesso a suas informações clínicas para agilizar o atendimento do mesmo.

### 2.1.	Identificação e missão do Sistema
O objetivo do aplicativo Red Button é aumentar as chances de resgate da vítima de mal súbito, permitindo que mesmo em momentos críticos ou de pânico seus usuários possam solicitar socorro imediato.

### 2.2.	Domínio do problema e contexto de sua aplicação
A solução do problema consiste na criação de uma aplicação que será desenvolvida no ambiente mobile, e permitirá que mesmo em momentos críticos ou de pânico seus usuários possam solicitar socorro imediato. Pelo acionamento de um botão vermelho, serão fornecidas localização e informações básicas (histórico) do usuário para o serviço de emergência vigente na região do infortúnio, enquanto paralelamente são apresentadas orientações sobre como proceder diante a situação (primeiros socorros) a quem tiver acesso ao aparelho que hospeda o aplicativo. Caso redes móveis não estejam disponíveis, o aparelho faz a ligação para o serviço de emergência pelo usuário. 

### 2.3.	Descrição dos interessados do sistema

|Interessado(s)|Descrição|
|---|---|
|Paciente / Público em Geral|Pessoa que se encontra sob cuidados médicos e ou possua alguma enfermidade que possa resultar em mal súbito, bem como seus familiares e pessoas de seu convívio, ou pessoa que queira se precaver contra um eventual mal súbito.|
|Serviços de Atendimento Móvel de Urgência / Primeiros Socorros|Unidades de primeiros socorros. Interação direta com o sistema, receberá notificações em casos de urgência, de pacientes cadastrados.|
|Contatos Cadastrados |Familiares, amigos, pessoas próximas do paciente cadastrado. Interação direta com o sistema, receberá notificações em casos de urgência, de seus familiares/amigos/pessoas próximas cadastrados no sistema.|

### 2.4.	Objetivos e Características Esperadas do Sistema

|Interessado(s)|Objetivo ou característica desejada|Benefício adquirido|
|---|---|---|
|Paciente / Público em Geral|Cadastrar suas informações vitais, manter suas informações vitais atualizadas, cadastrar os contados de emergência.|Facilitar em casos de urgência, a solicitação de socorro, atraves da notificação a serviços de atendimento móvel de urgência / primeiros socorros  e os contatos cadastrados, bem como agilizar seu atendimento através de suas informações cadastradas que poderam servir ao medico e outro profissional da saúde.|
|Serviços de Atendimento Móvel de Urgência / Primeiros Socorros|Cadastrado pelo paciente.|Recebimento de notificações em caso emergencial, suítuação de risco de um paciente.|
|Contatos Cadastrados |Cadastrado pelo paciente.|Recebimento de notificações em caso emergencial, suítuação de risco de um familiar/amigo/pessoa próxima cadastrada.|

### 2.5.	Diagnóstico da Situação Atual
Segundo uma pesquisa realizada pelo Instituto do Coração do HC, 212 mil pessoas vem a óbito por ano no Brasil vítima de mal súbito. 
O mal súbito pode ser definido como qualquer ocorrência repentina da perda da estabilidade hemodinâmica e/ou neurológica de um indivíduo, em muita das vezes responsável por retardar ou impossibilitar a solicitação de socorro por parte da vítima.
A tecnologia é hoje um dos meios mais eficazes para facilitar o dia dia do ser humano, tanto na vida pessoal, quanto no trabalho, em diversas áreas e na área da saúde contribuiu e tem contribuído muito para salvar vidas.
Mediante a essas informações e a inexistência de um sistema específico para o fato a equipe teve a ideia da criação de um sistema de informação em saúde focado no auxilio a pacientes vitimas de mal súbito.
O sistema de informação em saúde Red Button será composto por funcionalidades que permitam aos seus usuários solicitar socorro imediato mediante a qualquer situação, mesmo em alto nível de criticidade, e o fácil acesso a suas informações clínicas para agilizar o atendimento do mesmo. 

# 3.	Casos de Uso e Requisitos Funcionais
Nesta seção devem ser identificados os casos de uso do software que será desenvolvido, os atores neles envolvidos e os requisitos funcionais neles tratados.

### 3.1.	Descrição de Casos de Uso
Cada caso de uso deve receber um identificador único, ser categorizado em primário, obrigatório ou opcional e ser descrito em um formato essencial resumido conforme explicado no capítulo 6 da terceira edição do livro “Utilizando UML e Padrões” de Craig Larman. Veja o exemplo a seguir:

##### CSU1 - Apertar o Botão
* Atores: Usuário
* Categoria: Primário
* Descrição:
* Este caso de uso descreve o ato do usuário de apertar o botão para ativar o modo de emergência.

##### CSU2 - Ativação Normal
* Atores: Usuário
* Categoria: Segundário
* Descrição: Este caso de uso acontece quando o usuário abre normalmente o aplicativo utilizando os métodos convencionais do celular.

##### CSU3 - Ativação por Acelerometro
* Atores: Usuário
* Categoria: Secundário
* Descrição: Este caso de uso acontece quando o acelerômetro do celular detecta movimentações bruscas e abre automaticamente o aplicativo para o usuário poder acionar o modo de emergência.

##### CSU4 - Ativação por Sequência de Botões
* Atores: Usuário
* Categoria: Secundário
* Descrição: Este caso de uso acontece quando o usuário aperta uma sequencia de botões definida por ele, (como por exemplo, apertar 3 vezes o botão de volume do celular), e isso traz o aplicativo para a tela para que o usuário possa acionar o modo de emergência.

##### CSU5 - Ativar Modo de Emergência
* Atores: Usuário
* Categoria: Primário
* Descrição: Este caso de uso acontece quando o usuário aperta o botão, não importando de que forma o aplicativo foi acionado. O modo de emergência aciona um alarme sonoro para que pessoas perto possam ajudar o usuário.

##### CSU6 - Cancelar o Modo de Emergência
* Atores: Usuário
* Categoria: Secundário
* Descrição: Este caso de uso acontece quando o usuário decide cancelar o modo de emergência após ter ativado. Ele pode ter ativado sem querer, e aí pode cancelar o modo.

##### CSU7 - Ligar para o Serviço de Emergência
* Atores: Sistema
* Categoria: Primário
* Descrição: Este caso de uso acontece quando o modo de emergência é ativado e o celular não possui acesso a rede de dados moveis. Logo, o celular liga para o numero de emergência (disponível em qualquer condição pela operadora) automaticamente para o usuário para que o mesmo possa dizer sua localização e o que houve, qual o problema que está ocorrendo.

##### CSU8 - Enviar Informações para Emergência
* Atores: Sistema
* Categoria: Primário
* Descrição: Este caso de uso acontece quando o modo de emergência é ativado e o celular possui acesso a rede de dados móveis. O celular envia informações como localização e dados do usuário para o serviço de emergência para ativar o chamado de emergência e agilizar o atendimento.

##### CSU9 - Mostrar Informações de Procedimentos
* Atores: Sistema
* Categoria: Secundário
* Descrição: Este caso de uso acontece quando o modo de emergência é ativado, e são mostradas na tela informações os procedimentos cadastrados pelo próprio usuário para quem for for ajudar saber o que deve fazer e o que deve ter cuidado.

##### CSU10 - Cadastrar Informações Vitais
* Atores: Usuário
* Categoria: Secundário
* Descrição: Este caso de uso acontece quando o usuário vai nas configurações do aplicativo e cadastra as informações vitais e de procedimento que serão mostradas na tela durante o modo de emergência e serão enviadas na mensagem para o serviço de emergência.

##### CSU11 - Enviar Mensagem de Emergência
* Atores: Sistema
* Categoria: Secundário
* Descrição: Este caso de uso acontece quando o modo de emergência é ativado, e mensagens de emergência são enviados para os contatos cadastrados, contendo localização e informações de procedimento.

##### CSU12 - Cadastrar Contato de Emergência
* Atores: Usuário
* Categoria: Secundário
* Descrição: Este caso de uso acontece quando o usuário vai nas configurações do aplicativo e cadastra os contatos de emergência que irão receber mensagens quando o modo de emergência for ativado.
 responsável por controlar todas as mudanças e disponibilizar a todos os envolvidos as versões e os itens de configuração corretos e íntegros (artefatos de software) para que falhas do tipo não atrapalhem a evolução do desenvolvimento (auditoria das configurações).

### 3.2. Lista de Doenças e Alergias

| Doenças:                    | Alergias:        |
|-----------------------------|------------------|
| Alcoolismo                  | Acaro            |
| Alzheimer                   | Amendoim         |
| Arritmias cardíacas         | Camarão          |
| Asma                        | Canela           |
| AVC                         | Frutas cítricas  |
| Colesterol alto             | Frutos do mar    |
| Diabetes                    | Glúten           |
| Hepatite viral              | Leite            |
| Hipertensão arterial        | Milho            |
| HIV                         | Ovo              |
| Insuficiência renal crônica | Peixe            |
| Leucemia                    | Picada de Abelha |
|                             | Pimenta          |
|                             | Polen            |
|                             | Rinite Alergica  |
|                             | Soja             |