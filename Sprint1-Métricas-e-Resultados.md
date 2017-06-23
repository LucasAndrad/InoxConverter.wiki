## Métricas Sprint 1

## Histórico de Revisão

|Data      |Versão|Modificações|Autor|
|----------|------|------------|-----|
|16/06/2017|1.0   | Criação do documento |  Nicácio Arruda   |
|22/06/2017|1.1   | Complementação do documento |  Nicácio Arruda   |


## 1. Planejamento da Sprint
### 1.1 Backlog da Sprint
![Sprint2](images/sprint1.png)

### 1.2 Histórias
### US01 - Converter Moeda - x Ponto
<table>
<tr>
  <th>Como</th>
  <td>Desenvolvedor</td>
</tr>
<tr>
  <th>Desejo</th>
  <td>Converter moedas em meu Projeto</td>
</tr>
<tr>
  <th>Para</th>
  <td>que eu possa utilizar diferentes moedas conforme a localização do cliente</td>
</tr>
</table>

**Critérios de aceitação:**

* A aplicação deve fazer uso de uma API que fornecerá as informações necessárias para fins de cambio e cotação
* A moeda principal que servirá de base para calcular os demais valores será o dólar


### US02 - Converter Comprimento - x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Desenvolvedor</td>
</tr>
<tr>
  <th>Desejo</th>
  <td>Converter o Comprimento em meu Projeto</td>
</tr>
<tr>
  <th>Para</th>
  <td>que eu possa utilizar diferêntes medidas de Comprimento conforme a localização e vontade do cliente.</td>
</tr>
</table>

**Critérios de aceitação:**

* A aplicação deve realizar as conversões necessárias tomando como base a unidade metro.


### US03 - Converter Volume - x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Desenvolvedor</td>
</tr>
<tr>
  <th>Desejo</th>
  <td>Converter o Volume em meu Projeto</td>
</tr>
<tr>
  <th>Para</th>
  <td>que eu possa utilizar diferentes medidas de Volume conforme a localização e vontade do cliente.</td>
</tr>
</table>

**Critérios de aceitação:**

* A aplicação deve realizar as conversões necessárias tomando como base a unidade metro cúbico.


### US04 - Converter Área - x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Desenvolvedor</td>
</tr>
<tr>
  <th>Desejo</th>
  <td>Converter a Área em meu Projeto</td>
</tr>
<tr>
  <th>Para</th>
  <td>que eu possa utilizar diferentes medidas de Área conforme a localização e vontade do cliente.</td>
</tr>
</table>

**Critérios de aceitação:**

* A aplicação deve realizar as conversões necessárias tomando como base a unidade metro quadrado.

## 2 Resultados
### 2.1 Histórias Finalizadas

Ao final da Sprint todas as histórias foram entregues e devidamente testadas.

### 2.2 qualidade
#### Cobertura (Rspec)

![Cobertura](images/rspecSprit1.jpg)


#### RubyCritic Overview

![Overview](images/rubycritc_overview_sprint1.jpg)

#### Avaliação da qualidade de cada arquivo(RubyCritic)

![Code](images/rubycritic_code_sprint1.jpg)


### Análise dos Resultados:

Os resultados obtidos mostram que o projeto obteve nota A em todos os aspectos medidos, isso demonstra que o projeto está com uma boa qualidade quanto a:

* Duplicação de código

* Complexidade ciclomática

* Boas práticas e Padronização = Verifica a utilização de boas práticas em projetos rails, analisa se o código está de acordo com as especificações estabelecidas pela comuidade rails. (Flay)

* Flog = Índice que mede a qualidade geral do código. Quanto pior o código, maior a pontuação. Quanto maior a pontuação, mais difícil é testar.
