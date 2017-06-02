|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------|
|01/06/2017| 1.0  |Criação do documento                                 | Lucas Andrade, Júlio Xavier, Gesiel Freitas, Vinícius Carvalho, Jhonatan Alves |
|02/06/2017| 1.0  |Elaboração dos tópicos de Atividades e artefatos gerados | GLucas Andrade, Júlio Xavier, Gesiel Freitas, Vinícius Carvalho, Jhonatan Alves |


## 1. Justificativa da Abordagem

### 1.1 Scaled Agile Framework (SAFe)

## 2. Processo de Desenvolvimento

### 2.1 macro processo
![Macroprocesso](images/ProcessDesenhoSafe.png "Macroprocesso")

[Clique aqui para ampliar a imagem](images/ProcessDesenhoSafe.png)

### 2.2 Subprocesso Planejar Sprint

![Macroprocesso](images/ProcessDesenho_planejar_sprint.png "Macroprocesso")

[Clique aqui para ampliar a imagem](images/ProcessDesenho_planejar_sprint.png)

### 2.3 Subprocesso Realizar Sprint 

![Macroprocesso](images/ProcessDesenho_realizar_sprint.png "Macroprocesso")

[Clique aqui para ampliar a imagem](images/ProcessDesenho_realizar_sprint.png)

### 2.4 Subprocesso Gerência de Mudanças
![Macroprocesso](images/ProcessDesenho_mudancas.png "Macroprocesso")

[Clique aqui para ampliar a imagem](images/ProcessDesenho_mudancas.png)

## 3 Nível de portfólio

O nível de portfólio do SAFe aborda a fase de identificar o problema e
entender as necessidades do Framework. É o nível mais alto no desenho do Processo de Engenharia de Software mais especificamente em requisitos, nele estão destinadas atividades relacionadas a abordagem inicial do problema no qual é gerado uma prévia do documento de visão e em seguida, com a equipe já familiarizada com o problema levanta-se tecnicas de elicitação de requisitos para submeter ao publico alvo a fim de determinar o escopo dõ framework.

## 4 Nível de programa

O nível de programa do SAFe contempla a etapa de definição das features
e requisitos do sistema. Nesta etapa terá foco na elaboração de artefatos
derivados do entendimento dos problemas do framework, onde o nível de abstração
será reduzido até ser escrito na forma de um requisito, e depois de uma feature. O documento de visão é derivado desse nível do SAFe, e depois dele o Program Backlog é um artefato que definirá os objetivos das Estórias de usuário.

Neste nível o SAFe foi adaptado para criação da estrutura do framework, onde os seguintes artefatos foram gerados: Diagrama de classes, Documento de arquitetura com o intuito de prover uma visão da estrutura de reutilização do Framework.

## 5 Nível de time

O nível de time é fortemente baseado no Scrum logo exige a existência de
papéis como Scrum Master, do Product Owner e do time de desenvolvimento. É a
parte do processo que aborda a produção do produto, no qual o trabalho é guiado
por instâncias diferentes, a definição do time backlog por exemplo, é a coleção de coisas que um time deve fazer, ele deriva do product backlog (que se encontra um nível acima do nível de time). No nível de time são descritos os passos que a equipe de desenvolvimento deve seguir durante as sprints e a preparação da mesma. O nível de time também engloba as estratégias após a conclusão (ou não) de uma sprint, de uma feature, de um épico até a entrega final do produto.

## 6 Papéis

### 6.1 Nível de portfólio

* <b>Product Owner</b>
* <b>Gerente de Portfólio</b> - É o membro responsável por entender e
abstrair o problema do P.O trabalhando com o problema com o maior grau de
abstração e assim definindo os temas estratégicos. A partir disso, elaborar uma
versão inicial do documento de visão e levar o problema para o gerente de
programa.

### 6.2 Nível de programa

* <b>Product Owner</b>

* <b>Gerente de programa</b> - É o membro responsável por receber o
problema do gerente de portfólio, compreende-lo, e a partir disso definir os épicos
e features e por último repassá-los para o Dev Team. Basicamente ele deve ser a
conexão entre gerente de portfólio e time de desenvolvimento.

### 6.3 Nível de time

* <b>Development Team </b> - Membros responsáveis pelo desenvolvimento
e implementação da solução em software baseado nos problemas do cliente que
foram identificados.

* <b>Scrum Master</b> - Membro da equipe responsável por garantir que
cada uma das práticas do Scrum seja cumprida corretamente pelo restante do
time.

* <b>Product Owner</b> - É o membro responsável por manter o product
backlog visível a todos, priorizar as histórias que vão fazer parte do backlog da
sprint, ele deve garantir o valor do trabalho que a equipe entrega. O Product
Owner é o único membro responsável por aceitar as histórias implementadas na
sprint.

## 7 Artefatos

* <b>Documento de Visão:</b> Este documento descreve o escopo do projeto, os
objetivos no mais alto nível, descrição do problema, beneficios, para quem está
sendo desenvolvido e o desempenho features e as ferramentas e tecnologias
empregadas para solução do problema.

* <b>Documento de Requisitos não funcionais</b>: Documento que descreve
todos os requisitos não funcionais da aplicação.

* <b>Backlog do Programa:</b> Conjunto de features que são definidas a partir dos requisitos compreendidos, reduzindo o grau de abstração e criando algo mais próximo da implementação física do sistema.

* <b>Diagrama de Classes:</b> É uma representação da estrutura e relações das classes que servem de modelo para objetos.

* <b>Documento de Arquitetura</b> Este documento visa apresentar a arquitetura do Framework e fornecendo a projeção e especificação da estrutura geral implementada.

* <b>Backlog de Time:</b> conjunto de histórias a serem implementadas, e sua
matriz de rastreabilidade entre estas e as features.

* <b>Backlog da Sprint</b> é uma lista de tarefas que o Dev Team se compromete a fazer em uma Sprint.

* <b>Bundown</b>Artefato que mostra a velocidade de desenvolvimento da
equipe ágil (quantos pontos são feitos em tanto tempo).

* <b>Kanban:</b>Quadro de apoio do time ágil, contendo as
tarefas(estórias) que estão sendo efetuadas nessa sprint, e sua situação no
desenrolar da sprint.

* <b>Versão Final:</b> Versão final do sistema, gerada após todos os épicos do
Portfólio backlog terem sido implementadas, e integradas ao projeto principal.


## 8 Atividades
 
* <b>Levantar os requisitos do framework:</b> Essa atividade consiste de usar técnicas de elicitação de requisitos para determinar os requisitos do framework.
 
	<b>Papéis envolvidos:</b><br />
		- Product Owner.<br />
		- Gerente de portfólio.<br />
	<b>Artefatos Gerados:</b><br />
		- Documento de visão.<br />
 
* <b>Levantar requisitos não funcionais:</b> Essa atividade consiste na elaboração dos requisitos não funcionais do framework.
 
	<b>Papéis envolvidos:</b>
		- Gerente de programa;
	<b>Artefatos de entrada:</b>
		- Documento de visão
	<b>Artefatos gerados:</b>
		- Documento contendo os requisitos não funcionais;
 
* <b>Definir backlog de programa:</b> Essa atividade consiste na elaboração da features, após processo de redução da abstração dos épicos.
 
	<b>Papéis envolvidos:</b>
		- Gerente de programa;
	<b>Artefatos de entrada:</b>
		- Documento de visão
	<b>Artefatos gerados:</b>
		-Backlog de programa;

* <b>Criar diagrama de classes:</b> Essa atividade consiste na elaboração do diagrama de classes do framework.
 
	<b>Papéis envolvidos:</b>
		- Gerente de programa;
	<b>Artefatos de entrada:</b>
		- Documento de visão
		- diagrama de casos de uso
	<b>Artefatos gerados:</b>
		- Diagrama de classes;
 
* <b>Criar documento de arquitetura:</b> Essa atividade consiste na elaboração do documento de arquitetura do framework.
 
	<b>Papéis envolvidos:</b>
		- Gerente de programa;
	<b>Artefatos de entrada:</b>
		- Documento de visão
		- diagrama de casos de uso
		- diagrama de classes
	<b>Artefatos gerados:</b>
		- Documento de arquitetura;
 
 
 
* <b>Definir backlog de time:</b> Essa atividade consiste em utilizar os objetivos de incremento e as features do backlog de programa, e elaborar as estórias de usuário.
 
	<b>Papéis envolvidos:</b>
		- Scrum Master.
		- Development Team;
	<b>Artefatos de entrada:</b>
		- Backlog de programa;
	<b>Artefatos gerados:</b>
		- Backlog de time;
 
* <b>Planejar Sprint (+):</b> Essa atividade consiste em planejar o que será feito na sprint.
 
* <b>Priorizar users stories:</b> Esta atividade consiste em selecionar histórias de usuários para para serem implementadas na sprint.
 
	<b>Papéis envolvidos:</b>
		- Product Owner;
		- Dev Team
	<b>Artefatos de entrada:</b>
		- Backlog de time.
	<b>Artefatos de saída:</b>
		- Backlog da Sprint
 
 
* <b>Validar users stories:</b> Essa atividade consiste em validar as estórias selecionadas para essa sprint.

	<b>Papéis envolvidos:</b>
		- Product Owner;
	<b>Artefatos de entrada:</b>
		- Backlog da Sprint.
 
 
* <b>Refatorar users stories:</b> Essa atividade consiste em refatorar as
user stories de acordo com as modificações solicitadas pelo P.O
 
* <b>Papéis envolvidos:</b>
- Scrum Master;
- Dev Team;
* <b>Artefatos de entrada:</b>
- Backlog da Sprint.
* <b>Artefatos de saída:</b>
    Backlog da Sprint (Atualizado).
 
 
* <b>Realizar planning poker:</b> Essa atividade consiste na técnica de aferir o nível de dificuldade das users stories por meio de pontos.
 
* <b>Papéis envolvidos:</b>
- Scrum Master;
- Dev Team;
* <b>Artefatos de entrada:</b>
- Backlog da Sprint.
 
* <b>Elaborar kanban:</b> Essa atividade consiste na elaboração do quadro controle de atividades da sprint (kanban).
 
* <b>Papéis envolvidos:</b>
- Scrum Master;
- Dev Team;
* <b>Artefatos de entrada:</b>
- Backlog da Sprint.
* <b>Artefatos de saída:</b>
- Kanban.
--------------------------------------------------------------------------------
* <b>Realizar Sprint (+):</b> Sub-Processo de elaboração de uma sprint.
 
* <b>Criar burndown:</b> Essa atividade consiste no cálculo do burndown da equipe pelo Scrum Master.

* <b>Papéis envolvidos:</b>
- Scrum Master.
* <b>Artefatos de entrada:</b>
- Kanban.
* <b>Artefatos geradas:</b>
- Burndown.
 
* <b>Implementar User Stories:</b> Essa atividade consiste na implementação de fato das user stories constantes na sprint.

* <b>Papéis envolvidos:</b>
- Dev Team.
- Scrum Master.
* <b>Artefatos de entrada:</b>
- Backlog da Sprint.
 
* <b>Realizar reuniões diárias:</b> Essa atividade consiste nas reuniões diárias propostas pela metodologia ágil para sanar dúvidas e dificuldades, e acelerar o processo de desenvolvimento do produto.

* <b>Papéis envolvidos:</b>
- Dev Team.
- Scrum Master.
 
* <b>Realizar revisão e retrospectiva da sprint:</b> Essa atividade consiste em um rito da metodologia ágil de rever os pontos bons e ruins da sprint para melhorar e integrar mais a equipe de desenvolvimento, além da análise do que foi entregue por parte do P.O.

* <b>Papéis envolvidos:</b>
- Dev Team.
- Product Owner.
- Scrum Master.

--------------------------------------------------------------------------------
* <b>Gerenciar Mudanças (+):</b> Sub-processo de gerenciamento de mudanças.
 
* <b>Identificar mudanças:</b> Essa atividade consiste em identificar todas as mudanças que afetam o desenvolvimento do framework.
 
* <b>Papéis envolvidos:</b>
- Product Owner;
- Gerente de portfólio;
* <b>Artefatos de entrada:</b>
- Todos.
 
* <b>Rastrear mudanças:</b> Essa atividade consiste no rastreamento de origem/necessidade da mudança dentro do projeto.
 
* <b>Papéis envolvidos:</b>
- Gerente de portfólio;
* <b>Artefatos de entrada:</b>
- Todos identificados
 
* <b>Validar com os Integrantes:</b> Essa atividade consiste na validação das mudanças com os integrantes do time.
 
* <b>Papéis envolvidos:</b>
- Product Owner;
- Gerente de portfólio;
* <b>Artefatos de entrada:</b>
        - Artefato identificado para aplicar mudança
 
* <b>Aplicar mudanças:</b> Essa atividade consiste na alteração do backlog de programa de acordo com as mudanças efetuadas.
 
* <b>Papéis envolvidos:</b>
- Gerente de portfólio;
* <b>Artefatos de entrada:</b>
- Mudanças identificadas e validadas
* <b>Artefatos de entrada:</b>
- Artefatos com as mudanças aplicadas.
--------------------------------------------------------------------------------
 
* <b>Gerar versão final:</b> Essa atividade consiste na elaboração da versão final do software depois de todo processo ser executado.
 
* <b>Papéis envolvidos:</b>
- Dev Team;
- Scrum Master;
* <b>Artefatos gerado:</b>
- Produto final;


## 9 Referencias

1. Scrum - Desenvolvimento Ágil. Disponível em:
<http://www.desenvolvimentoagil.com.br/scrum/> acesso 25 de setembro de 2016.



