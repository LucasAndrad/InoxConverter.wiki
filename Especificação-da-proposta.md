## Histórico da revisão

|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------|
|02/06/2017| 1.0  | Criação do documento, Introdução e Gem         |Júlio Xavier|
|02/06/2017| 1.1  | Proposta                                       |Júlio Xavier e Lucas Andrade|

## 1. Introdução
<p align="justify">&emsp;&emsp; O presente documento visa detalhar, por meio de uma especificação em linguagem natural, a proposta a ser desenvolvida como segundo trabalho da disciplina <i>Desenho de Software</i> no semestre 2017/1. </p>

## 2. Gem
<p align="justify">&emsp;&emsp; <i>Gem</i> é uma biblioteca em um formato auto-suficiente, um conjunto de arquivos Ruby reusáveis, identificada através de um arquivo chamado Gemspec com nome e versão. </p>
<p align="justify">&emsp;&emsp; <i>RubyGems</i> é um sistema de pacotes Ruby que visa facilitar a criação, compartilhamento e instalação de bibliotecas.</p>

## 2. Proposta
<p align="justify">&emsp;&emsp; Foi observada na própria experiência do time alguns gargalos que, além de interromper o raciocínio do desenvolvedor, acabam por tomar tempo, acarretando em diversos outros prejuízos a projetos, como, por exemplo, aumento de custos. Tais gargalos são caracterizados pela necessidade de conversão entre tipagens, unidades de medidas, conversão de moedas - necessitando a busca de uma cotação que em breve ficará desatualizada ou configuração de uma API -, internacionalização (Formatação de data e hora), entre outros.</p>
<p align="justify">&emsp;&emsp; Visto isso, a gem <b>InoxConverter</b> procura surgir como um "canivete suíço" para esse tipo de problema, disponibilizando conversões entre as tipagens/unidades de medida mais populares, conversão de moedas e formatação de data e hora internacionais. De forma que o desenvolvedor possa simplesmente chamar um método da gem e receber como retorno o resultado desejado, otimizando seu tempo e evitando trabalho desnecessário, além disso, a gem conta com conexão com API's para obter, por exemplo, a cotação de moedas em tempo real.</p>
<p align="justify">&emsp;&emsp; Já visando o aspecto de reusabilidade e extensibilidade, é possível adicionar novas medidas facilmente à gem, considerando que a arquitetura do projeto favorece esse aspecto, há uma classe abstrata base para conversão de medidas, da qual todas as classes de conversão herdam delas.</p>
<p align="justify">&emsp;&emsp; Ainda visando a praticidade, será possibilitado ao desenvolvedor adicionar novas unidades de medida à nossa aplicação de forma simples, caso necessário. Por exemplo: caso um desenvolvedor queira adicionar uma nova unidade de medida de comprimento chamada "CIC" que é 2,5 vezes maior que o metro, basta chamar um método da Gem informando o nome da medida e o número "2.5" como parâmetros. </p>