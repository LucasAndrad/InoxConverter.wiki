## Histórico da revisão

|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------|
|29/05/2017| 1.0  |Criação do documento, introdução, posicionamento do produto     |Vinicius Carvalho e Júlio Xavier|
|30/05/2017| 1.1 | Maior explanação, perfis dos envolvidos, concorrentes, definições e acrônimos, restrições, intervalos de qualidade | Júlio Xavier | 
|31/05/2017| 1.2 | Revisão Geral do documento | Lucas Andrade | 
|31/05/2017| 1.3 | Correções e atualização do documento | Jhonatan Alves | 
|02/06/2017| 1.4 | Linkagem com o documento de literatura | Nicácio Arruda |
|19/06/2017| 1.5 | Especificação dos Requisitos Funcionais e Não Funcionais| Vinícius Carvalho |

## 1. Introdução
<p align="justify">&emsp;&emsp; O documento de visão, tem como principal função obter um entendimento geral e objetivo do sistema proposto, através da exposição de suas características. Sendo responsável por alinhar o entendimento acerca do produto, para que todos os envolvidos possam ter uma visão única do projeto. </p>

### 1.1 Escopo
<p align="justify">&emsp;&emsp; Este documento atende à disciplina de Desenho de Software do curso de Engenharia de software da Faculdade do Gama (FGA) da Universidade de Brasília (UnB). Dentro da disciplina o grupo composto por Gesiel dos Santos Freitas, Vinícius da Silva Carvalho, Jhonatan Alves, Nicácio Arruda Bezerra Neto, Lucas Andrade Oliveira e Júlio César Xavier Portela de Souza, tem como objetivo desenvolver um projeto a fim de aplicar os conhecimentos adquiridos em sala, bem como construir um software que possa facilitar a conversão de medidas e internacionalização e localização de informações como data, moeda e números, para que desenvolvedores possam contar com essa função de forma simples em suas aplicações. </p>

<p align="justify">&emsp;&emsp; A solução de software deve contemplar uma <i>gem</i> em <i>Ruby on Rails</i> que auxilie na conversão de medidas, câmbio bem como a formatação de informações da aplicação de terceiros. Para isso a aplicação deve fornecer o recurso de conversão de: Medidas de Comprimento, Massa, Tempo, Temperatura, Velocidade, Volume e Moeda e formatação de Data, Horário e Números. </p>

### 1.2 Definições, Acrônimos e Abreviações
**Framework** - "Um framework (ou biblioteca), em desenvolvimento de software, é uma abstração que une códigos comuns entre vários projetos de software provendo uma funcionalidade genérica."<br>
**Ruby on Rails** - Framework da linguagem de programação Ruby para desenvolvimento WEB.<br>
**Gem** - “Gem” é uma biblioteca/plugin que contém um conjunto de arquivos Ruby reusáveis, etiquetada com um nome e uma versão.<br>

Acesse a nossa página de [**Literatura**](https://github.com/vinisilvacar/InoxConverter/wiki/Literatura)
para um material detalhado acerca dos **Frameworks** e **Reutilização de Software**


## 2. Posicionamento
### 2.1 Descrição do Problema
<table>
  <tr>
    <td style="backgroud-color:gray">O problema de</td>
    <td>falta de uma <i>gem</i> para conversão de medidas e internacionalização de informações</i></td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">afeta</td>
    <td>o desenvolvimento de softwares</td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">cujo o impacto é</td>
    <td>um maior custo e baixa produtividade em códigos secundários</i></td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">Uma boa solução seria</td>
    <td>uma <i>gem</i> simples, mas completa para conversão de medidas e internacionalização</td>
  </tr>
</table>

### 2.2 Sentença de Posição do Produto
<table>
  <tr>
    <td style="backgroud-color:gray">Para</td>
    <td>desenvolvedores Ruby on Rails</td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">Que</td>
    <td>Não possui uma ferramenta otimizada para conversão de medidas</td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">O InoxConverter</td>
    <td>É uma aplicação de Conversão de Medidas Internacionais</i></td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">Que</td>
    <td>facilitará o uso adequado dessas medidas e a internacionalização da aplicação em que for utilizado</td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">ao contrário</td>
    <td>de desenvolver métodos matemáticos simples de conversão com valores fixos</td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">Nosso produto</td>
    <td>oferecerá uma ferramenta de apoio a conversão de diversas medidas em tempo real (para a conversão de moedas).</td>
  </tr>
</table>

## 3. Descrição dos envolvidos e dos usuários
### 3.1 Resumo dos envolvidos
|Nome           |Descrição |Responsabilidades
|---------------|----------|----------------|
|Equipe de Desenvolvimento do Projeto|Alunos da disciplina de Desenho de Software da UnB| Criação e gerenciamento do sistema de conversão de medidas|
|Patrocinador|Professora na Universidade de Brasília, no campus Faculdade Gama (FGA - UnB), atual professora da disciplina de Desenho de Software| Orientar a equipe em eventuais dúvidas.|

### 3.2 Resumo dos usuários
|Nome           |Descrição |Responsabilidades| Envolvido
|---------------|----------|-----------------|----------|
|Desenvolvedores| Desenvolvedores que utilizam Ruby on Rails | Usufruir do sistema disponível observando o atendimento de suas necessidades|Cliente|

### 3.3 Ambiente do usuário

### 3.4 Principais Necessidades dos Usuários ou dos Envolvidos
<p align="justify">&emsp;&emsp; O objetivo deste projeto é desenvolver uma solução de software que facilite a conversão de medidas universais.
<table>
  <tr style="backgroud-color:gray">
    <th>Necessidade</th>
    <th>Prioridade</th>
    <th>Solução Atual</th>
    <th>Solução Proposta</th>
  </tr>
  <tr>
    <td>Converter medidas</td>
    <td>Alta</td>
    <td>Desenvolvimento manual com uso de valores fixos</td>
    <td>Uma <i>gem</i> que possa ser incorporado ao sistema de terceiros</td>
  </tr>
</table>

### 3.5 Perfis dos Envolvidos

### 3.5.1 Equipe de Gestão e Desenvolvimento

<table class="tg">
  <tr>
    <td class="tg-s6z2">Representantes</td>
    <td class="tg-031e">Gesiel dos Santos Freitas, Vinícius da Silva Carvalho, Jhonatan Alves, Nicácio Arruda Bezerra Neto, Lucas Andrade Oliveira e Júlio César Xavier Portela de Souza</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Descriçao</td>
    <td class="tg-031e">Desenvolvimento e gerenciamento do projeto.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Tipo</td>
    <td class="tg-031e">Estudantes da matéria Desenho de <i>Software</i> ministrada na Universidade do Gama (FGA - UnB).</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Responsabilidades</td>
    <td class="tg-031e">Gerenciar, desenvolver, testar e implantar o <i>software</i></td>
  </tr>
  <tr>
    <td class="tg-s6z2">Critérios de Sucesso</td>
    <td class="tg-031e">Finalizar o desenvolvimento e realizar a entrega da <i>gem</i> no tempo estipulado.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Envolvimento</td>
    <td class="tg-031e">Alto.</td>
  </tr>
  <tr>
    <td class="tg-baqh">Problemas/Comentários</td>
    <td class="tg-yw4l">Organizar e cumprir prazos e metas de acordo com o tempo disponível para o desenvolvimento do software. Lidar com a inexperiência no desenvolvimento de frameworks/gems.</td>
  </tr>
</table>

### 3.5.2.  Orientadores

<table class="tg">
  <tr>
    <td class="tg-s6z2">Representantes</td>
    <td class="tg-031e">Professora Milene Serrano</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Descriçao</td>
    <td class="tg-031e">Professora na Universidade de Brasília, no campus Faculdade Gama (FGA - UnB), atual professora da disciplina Desenho de <i>Software</i></td>
  </tr>
  <tr>
    <td class="tg-s6z2">Tipo</td>
    <td class="tg-031e">Orientadora e avaliadora que dará suporte a respeito do desenvolvimento da <i>gem</i> seguindo os critérios e pré-requisitos que devem ser atendidos na disciplina.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Responsabilidades</td>
    <td class="tg-031e">Avaliar a equipe de desenvolvimento e gestão e orientá-los em eventuais dúvidas</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Critérios de Sucesso</td>
    <td class="tg-031e">Observar o sucesso da equipe de desenvolvimento.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Envolvimento</td>
    <td class="tg-031e">Médio.</td>
  </tr>
  <tr>
    <td class="tg-baqh">Problemas/Comentários</td>
    <td class="tg-baqh">-<br></td>
  </tr>
</table>

<br>

<table class="tg">
  <tr>
    <td class="tg-s6z2">Representante</td>
    <td class="tg-031e">Arthur Temporim</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Descriçao</td>
    <td class="tg-031e">Aluno da Universidade de Brasília, no campus Faculdade Gama (FGA - UnB), atual monitor da matéria Desenho de <i>Software</i>.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Tipo</td>
    <td class="tg-031e">Orientador e avaliador que dará suporte a respeito do desenvolvimento da <i>gem</i>.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Responsabilidades</td>
    <td class="tg-031e">Avaliar e auxiliar a equipe de desenvolvimento.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Critérios de Sucesso</td>
    <td class="tg-031e">Correta avaliação dos artefatos e suporte à equipe.</td>
  </tr>
  <tr>
    <td class="tg-s6z2">Envolvimento</td>
    <td class="tg-031e">Médio.</td>
  </tr>
  <tr>
    <td class="tg-baqh">Problemas/Comentários</td>
    <td class="tg-yw4l">Avaliação e orientação inconsistente do projeto.</td>
  </tr>
</table>

## 3.6 Demografia de mercados

### 3.6.1 Alternativas e Concorrências

#### 3.6.1.1 The Exchange Gem

<p align="justify"> &emsp;&emsp;Oferece fácil acesso a funções de conversão de moedas, no entanto, teve a manutenção descontinuada na versão 2.0 do Ruby e tem propósito mais específico.</p>

#### 3.6.1.2 RubyMoney

<p align="justify"> &emsp;&emsp;<i>Ruby Library</i> para lidar com conversão de moedas, tendo apenas este propósito específico.</p>

## 4. Descrição da Solução

### 4.1 Perspectiva do Produto

<p align="justify"> &emsp;&emsp;O aplicativo tem como objetivo ser uma ferramenta utilizada amplamente por desenvolvedores <i>Ruby on Rails</i> como um "canivete suíço" no que tange à problemas relacionados à conversão e internacionalização de suas aplicações.</p>

### 5. Recursos do produto


| Benefício para o Cliente                  | Recursos de suporte                                                                                                                     |
|---------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Facilita o processo de conversão de moedas | A <i>gem</i> disponibiliza funções para conversão entre moedas de acordo com sua cotação real |
| Facilita a internacionalização da aplicação            | Disponibiliza a formatação e integração com o i18n de datas e horários |
| Conversão entre medidas            | Converte entre unidades dos sitemas de medidas para comprimento, massa, tempo, temperatura, velocidade e volume |

## 6. Requisitos do Produto
### 6.1 Requisitos Funcionais

|ID  |Descrição|Prioridade||
|----|--------|----------|---|
|RF01|O sistema deve realizar a conversão de moedas com cotação em tempo real|Alta|Conversão e Internacionalização|
|RF02|O sistema deve converter medidas de comprimento|Alta|Conversão|
|RF03|O sistema deve converter medidas de volume|Alta|Conversão|
|RF04|O sistema deve converter medidas de área|Alta|Conversão|
|RF05|O sistema deve converter medidas de massa|Alta|Conversão|
|RF06|O sistema deve converter medidas de tempo|Alta|Conversão|
|RF07|O sistema deve converter formatos de hora|Média|Internacionalização|
|RF08|O sistema deve converter formatos de data|Média|Internacionalização|

### 6.1 Requisitos não funcionais

|ID  |Descrição|Prioridade|
|----|--------|----------|
|RNF01|Interoperabilidade - integração entre sistemas|Alta|

# 7. Restrições
* Uso da Internet.
* Utilização da linguagem Ruby.
* Projeto deve ser finalizado até 22/06/2017.

# 8. Intervalos de Qualidade

## 8.1 Requisitos de Implementação

<p align="justify"> &emsp;&emsp;Para a implementação do projeto em Ruby, será utilizado o modelo arquitetural <i>Model-View-Controller</i> (MVC).</p>

## 8.2 Requisitos de Sistema 

<p align="justify"> &emsp;&emsp;Esta aplicação deverá ser acessada através de um navegador.</p>

## 8.3 Requisitos de Design

<p align="justify"> &emsp;&emsp;A composição deste <i>software</i> será feita de maneira a tornar sua utilização autoexplicativa e fácil, de forma que sua documentação auxilie no seu uso.</p>

## 8.4 Requisitos de Portabilidade

<p align="justify"> &emsp;&emsp;A <i>gem</i> será, exclusivamente, para uso em sistemas desenvolvidos em Ruby On Rails, sendo disponibilizada no Github e submetida para o repositório oficial [Ruby Gems](https://rubygems.org)</p>

