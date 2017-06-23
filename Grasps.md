## Histórico de Revisão

|Data      |Versão|Modificações|Autor|
|----------|------|------------|-----|
|22/06/2017|1.0   | Criação do documento |  Nicácio Arruda   |

## Sumário

[1. Introdução](#1-introdução)
[2. Aplicabilidade no projeto](#2-Aplicabilidade-no-projeto)
[4. Referências](#4-referências)
## Introdução
 _**"A ferramenta crucial de projeto para desenvolvimento de software é uma mente bem educada em princípios de projeto."**_
Larman Craig.

Com base no estudo do contexto e análise do projeto de objetos, iniciou-se o processo de implementação orientado as boas práticas de projeto e desenvolvimento. Nesse contexto, buscou-se desenvolver os principais casos de uso previstos para a 1ª e 2ª Iteração. Na 3ª Iteração, buscou-se alinhar o desenvolvimento de novas funcionalidades com a aplicação de padrões de projeto, bem como, a análise do trabalho que já havia sido feito a partir desta perspectiva.

<p align='justify'>Grasp – General Responsibility Assignment Software Patterns) é um conjunto de princípios e padrões para design de software usando a programação orientada a objetos.</p>
<p align='justify'>O GRASP indica a melhor forma de como atribuir responsabilidades a classes. De diferentes formas, o GRASP tem 9 padrões que são:</p>

* Controller
* Creator
* Hight cohesion
* Indirection
* Expert
* Low Coupling
* Polymorphism
* Protected Variations
* Pure fabrication

## 2. Aplicabilidade no projeto

### 2.1 Pure Fabrication

<p align='justify'>É uma classe que não representa nenhum conceito no domínio do problema, ela apenas funciona como uma classe prestadora de serviços, e é projetada para que possamos ter um baixo acoplamento e alta coesão no sistema.</p>

## Aplicabilidade no projeto
Esse padrão foi utilizado no projeto a partir da implementação do padrão GOF Facade, representado pela classe InoxCoverter. Neste caso a classe InoxCoverter tem apenas a função de tornar-se uma faixada para facilitar a utilização do usuário. É um exemplo clássico de invenção pura, visto que esta classe não representa um objeto no mundo real, é apenas uma prestadora de serviços ao usuário.

Para mais informações acerca da modelagem e implementação acesse [[Facade GoF]]


### 2.2 Polymorphism

<p align='justify'>As responsabilidades devem ser atribuídas a abstrações e não a objetos concretos, permitindo que eles possam variar conforme a necessidade.</p> -->

## Aplicabilidade no projeto
Este padrão foi aplicado no projeto por intermédio da classe Converter, onde esta possui métodos abstratos como o método initDictionary, e este método é sobrescrito nas classes que herdam de Converter (Area, Currency, Lenght, Mass, Time, Volume, DateFormat e TimeFormat)

Para mais informações acerca da modelagem e implementação acesse [[Strategy GoF]] e [[Documento de Arquitetura]]


### 2.3 Expert
<p align='justify'>Este padrão determina quando devemos delegar  a responsabilidade para um outro objeto que seja especialista naquele domínio.</p>

## Aplicabilidade no projeto

### 2.4 Protected Variations
<p align='justify'>Este padrão protege o sistema com a variação de componentes, encapsulando o comportamento que realmente importa.</p>

## Aplicabilidade no projeto
Este padrão é aplicado ao projeto por meio da implementação da classe Converter, que encapsula os métodos convert e addUnit, protegendo-os contra a variação. Esta característica não se repéte nos metodos abstratos desta mesma classe, possibilitando que estes variem conforme a necessidade

Para mais informações acerca da modelagem e implementação acesse [[Strategy GoF]] e [[Documento de Arquitetura]]


### 2.4 High Cohesion

<p align='justify'>Este padrão determina que as classes devem se focar apenas na sua responsabilidade.</p>

## Aplicabilidade no projeto
Este padrão é aplicado nas classes que derivam da classe Converter ((Area, Currency, Lenght, Mass, Time, Volume, DateFormat e TimeFormat). Estas classes possuem uma alta coesão pois tratam apenas das regras relacionadas as suas próprias unidades, no caso em questão, tratam apenas de seus discionários de unidades

Para mais informações acerca da modelagem e implementação acesse [[Strategy GoF]] e [[Documento de Arquitetura]]


### 2.5 Low Coupling

<p align='justify'>Este padrão determina que as classes não devem depender de objetos corretos e sim de abstrações, permitindo que haja mudanças sem impacto.</p>

## Aplicabilidade no projeto
Este padrão é aplicado no projeto através da implementação das classes que sobrescrevem os métodos abstratos da classe Converter (Area, Currency, Lenght, Mass, Time, Volume, DateFormat e TimeFormat). Neste contexto pódemos modifica-las sem que haja alteração do comportamento da classe pai (Converter), este comportamento é desejado visto que queremos que alguns métodos da classe pai não mudem, como é o caso dos métodos convert e addUnit, pois eles oferecem uma interface comum para a realização das operações por parte do usuário, independentemente das implementações nas classes filhas

Para mais informações acerca da modelagem e implementação acesse [[Strategy GoF]] e [[Documento de Arquitetura]]


## 3. Referências

1. GRASP – Coisas que todo programador deveria saber disponível em: https://bytesdontbite.com/2015/03/26/grasp-coisas-que-todo-programador-deveria-saber/

2. Conheça os Princípios GRASP disponível em: http://ramonsilva.net/boas-praticas/grasp/principios-grasp/

3. Padrões GRASP disponível em: https://webserver2.tecgraf.puc-rio.br/~ismael/Cursos/Cidade_FPSW/aulas/Modulo1_Intro_Grasp_GoF/Grasp/PadroesGRASP.pdf
