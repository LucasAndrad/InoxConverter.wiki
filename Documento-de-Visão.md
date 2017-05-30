## Histórico da revisão

|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------|
|29/05/2017|0.1   |Criação do documento, introdução, posicionamento     |Vinícius Carvalho|

## 1. Introdução
<p align="justify">&emsp;&emsp; O documento de visão, tem como principal função obter um entendimento geral e objetivo do sistema proposto, através da exposição de suas características. Sendo responsável por alinhar o entendimento acerca do produto, através da abordagem de questões referentes ao mesmo. </p>

### 1.1 Finalidade
<p align="justify">&emsp;&emsp; A finalidade deste documento é abordar o projeto de forma ampla, expondo as características gerais de forma clara e objetiva, para que todos os envolvidos possam ter uma visão única do projeto. </p>

### 1.2 Escopo
<p align="justify">&emsp;&emsp; Este documento atende à disciplina de Desenho de Software do curso de Engenharia de software da Faculdade do Gama (FGA) da Universidade de Brasília (UnB). Dentro da disciplina, o grupo composto por Gesiel dos Santos Freitas, Vinícius da Silva Carvalho, Jhonatan Alves, Nicácio Arruda Bezerra Neto, Lucas Andrade Oliveira e Júlio César Xavier Portela de Souza, tem como objetivo desenvolver um projeto a fim de aplicar os conhecimentos adquiridos em sala, bem como construir um software que possa facilitar a conversão internacional de medidas, para que desenvolvedores usufruam de uma <i>gem</i> disponível. </p>

<p align="justify">&emsp;&emsp; A solução de software deve contemplar uma aplicação em <i>Ruby on Rails</i> que auxilie na conversão de medidas universais. Para isso a aplicação deve fornecer o recurso de conversão de: Medidas de Comprimento, Massa, Tempo, Temperatura, Velocidade, Volume, Data e Conversor de Moedas. </p>

### 1.3 Definições, Acrônimos e Abreviações
**Rails** - Framework da linguagem de programação Ruby para desenvolvimento WEB.<br>

## 2. Posicionamento
### 2.1 Descrição do Problema
<table>
  <tr>
    <td style="backgroud-color:gray">O problema de</td>
    <td>falta de uma ferramenta simples para geração de <i>landing pages</i></td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">afeta</td>
    <td>o setor de marketing</td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">cujo o impacto é</td>
    <td>um maior custo para utilizar <i>landing pages</i></td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">Uma boa solução seria</td>
    <td>uma aplicação simples para geração de <i>landing pages</i></td>
  </tr>
</table>

### 2.2 Sentença de Posição do Produto
<table>
  <tr>
    <td style="backgroud-color:gray">Para</td>
    <td>o responsável pelo marketing digital</td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">Que</td>
    <td>Não possui uma ferramenta acessível e otimizada para criação de <i>landing pages</i></td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">O Landing Generator</td>
    <td>É uma aplicação de gestão de <i>landing pages</i></td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">Que</td>
    <td>facilitará a criação das <i>landing pages</i></td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">ao contrário</td>
    <td>de desenvolver uma página do zero</td>
  </tr>
  <tr>
    <td style="backgroud-color:gray">Nosso produto</td>
    <td>oferecerá uma ferramenta de geração automática de <i>landing pages</i></td>
  </tr>
</table>

## 3. Descrição dos envolvidos e dos usuários
### 3.1 Resumo dos envolvidos
|Nome           |Descrição |Responsabilidades
|---------------|----------|----------------|
|Responsáveis pelo marketing|Equipe responsável pelo marketing em busca da captação de dados de potenciais clientes | Criar ferramentas para a obtenção de tais dados.

### 3.2 Resumo dos usuários
|Nome           |Descrição |Responsabilidades| Envolvido
|---------------|----------|-----------------|----------|
|Membro da equipe de marketing|Um membro da equipe que ficará responsável pela criação das <i>landing pages</i>| Criar a <i>landing pages</i> com base nas necessidades da equipe|Cliente

### 3.3 Ambiente do usuário

### 3.4 Principais Necessidades dos Usuários ou dos Envolvidos
<p align="justify">&emsp;&emsp; O objetivo deste projeto é desenvolver uma solução de software que facilite a geração de <i>landing pages</i> de forma acessível a todos, já que grande parte das <i>landing pages</i> disponíveis no mercado podem apresentar um custo elevado. A partir dessa afirmação podemos identificar uma necessidade que os profissionais de marketing têm hoje em dia, que é mais facilidade e menor custo na criação de <i>landing pages</i>. </p>
<table>
  <tr style="backgroud-color:gray">
    <th>Necessidade</th>
    <th>Prioridade</th>
    <th>Solução Atual</th>
    <th>Solução Proposta</th>
  </tr>
  <tr>
    <td>Criar landing pages personalizáveis</td>
    <td>Alta</td>
    <td>Desenvolvimento manual ou uso de sistemas de terceiros</td>
    <td>Um framework que possa ser incorporado ao sistema institucional</td>
  </tr>
  <tr>
    <td>Criação de modelos de landing pages</td>
    <td>Média</td>
    <td>Não há</td>
    <td>Um framework que possibilite armazenar modelos de landing pages para uso</td>
  </tr>
  <tr>
    <td>Criação de Thank-you-page</td>
    <td>Alta</td>
    <td>Ferramentas de terceiros ou desenvolvimento manual</td>
    <td>Um framework que incorpore em suas landing pages a criação das Thank-you-page dentro do sistema institucional</td>
  </tr>
  <tr>
    <td>Criação de modelos de Thank-you-page</td>
    <td>Média</td>
    <td>Não há</td>
    <td>Um framework que possibilite armazenar modelos de Thank-you-page para uso</td>
  </tr>
  <tr>
    <td>Tracking de clicks dentro da página</td>
    <td>Média</td>
    <td>não há</td>
    <td>Captura automática de clique em links dentro da landing page</td>
  </tr>
  <tr>
    <td>Tracking de acessos na página</td>
    <td>Baixa</td>
    <td>Ferramentas externas ao sistema</td>
    <td>Acesso a essa informação dentro do próprio framework</td>
  </tr>
  <tr>
    <td>Enviar Thank-you-email</td>
    <td>Média</td>
    <td>Não há</td>
    <td>Envio automático no framework</td>
  </tr>
</table>

### 3.5 Demografia de mercados

## 4. Visão geral do produto

### 4.1 Perspectiva do Produto

### 4.2 Suposições e Dependências

## 5. Recursos
<p align="justify">&emsp;&emsp; Os recursos do sistema foram descritos em formato de casos de uso, encontrados em documentos paralelos, como Diagrama de Casos de Uso e Especificação de Caso de Uso. </p>

## 6. Outros Requisitos do Produto
### 6.1 Requisitos Funcionais

|ID  |Descrição|Prioridade|
|----|--------|----------|
|RF01|*******************|Média|
|RF02|*******************|Alta|
|RF03|*******************|Média|
|RF04|*******************|Alta|
|RF05|*******************|Alta|
|RF06|*******************|Alta|
|RF07|*******************|Média|
|RF08|*******************|Média|
|RF09|*******************|Alta|

### 6.1 Requisitos não funcionais

|ID  |Descrição|Prioridade|
|----|--------|----------|
|RNF01|-----|Alta|
|RNF02|-----|Baixa|
