## Histórico da revisão

|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------| 
|31/05/2017| 0.5 | Estrutura do Documento | Lucas Andrade e Júlio Xavier | 
|01/05/2017| 0.8 | Transcrevendo perguntas e respostas da entrevista | Lucas Andrade e Júlio Xavier | 
|02/05/2017| 1.0 | Conclusão | Lucas Andrade, Júlio Xavier, Gesiel Freitas |

## 1. Introdução
Com o objetivo de definir quais funcionalidades o sistema pretende contemplar foi realizada uma entrevista com o Lucas Andrade (que sugeriu a ideia da gem) para ajuda-lo a compartilhar melhor os detalhes sobre a gem com o restante da equipe.

## 2. Sobre a entrevista
A entrevista teve uma duração de aproximadamente 35 minutos. Uma entrevista relativamente rápida pois as perguntas eram respondidas de forma objetiva, com um detalhamento maior caso algum participante tivesse alguma dúvida.

## 3. Perguntas e respostas
A entrevista foi composta por x perguntas, elaboradas pela equipe (exceto pelo entrevistado).
<br><br>**Pergunta 1. Quais os tipos de medidas vão ser trabalhadas na gem?**
<br>Resposta 1. Medidas como: distancias, volume, área, tempo e moedas.
<br>
<br>**Pergunta 2. Qual a vantagem de ter muitas medidas e conversões na gem?**
<br>Resposta 2. A vantagem é que poderemos atingir um número maior de usuários, e resolver o problema de forma mais ampla, além de ser um diferencial de outras gem's que já tentaram resolver esse problema porém apenas de forma parcial.
<br>
<br>**Pergunta 3. Como será feita a conversão das medidas?**
<br>Resposta 3. A conversão das medidas pode ser feita usando o strategy, onde cada classe filha terá seus próprios métodos de conversão, por exemplo de dolar para real a chamada seria algo do tipo:  dollar_to_real(valor).
<br>
<br>**Pergunta 4. Como será feita a conversão de moedas em tempo real?**
<br>Resposta 4. A conversão de moedas por ser feita consumindo uma [API](https://api.promasters.net.br/cotacao/v1/valores) que fornece a cotação em tempo real.
<br>
<br>**Pergunta 5. Será possível adicionar unidades de medidas que não são contempladas pela aplicação? Por exemplo, um novo tipo de comprimento.**
<br>Resposta 5. Sim, será possível. A gem contemplara um método de de inserção para adicionar novas medidas para conversão.
<br>
<br>**Pergunta 6. O que os desenvolvedores terão que fazer para utilizar a gem/framework?**
<br>Resposta 6. A ideia é que os desenvolvedores apenas chamem os métodos passando os parâmetros corretos de acordo com a documentação da gem.
<br>
<br>**Pergunta 7. Como será feita a conversão de medidas que não tem uma razão exata, como, por exemplo, temperatura?**
<br>Resposta 7. Para essa questão ainda não temos uma solução modularizada, por enquanto cada conversão será um método diferente.
<br>
<br>**Pergunta 8. A gem poderá ser utilizada apenas em aplicações Ruby on Rails ou em Ruby também?**
<br>Resposta 8. Como a gem é escrita apenas em Ruby, ou seja, não utiliza o Rails (que também é uma gem) a gem Inox Converter pode ser usada tanto em Ruby como Ruby on Rails.
<br>
<br>**Pergunta 9. Onde a gem será disponibilizada?**
<br>Resposta 9. A gem será disponibilizada repositório oficial de gem's, o [RubyGems](https://rubygems.org/) 
<br>
<br>**Pergunta 10. A gem tem conversões internacionais (internacionalização)?**
<br>Resposta 10. Sim, a gem tem a proposta de fazer conversão e formatações internacionais com o objetivo de ajudar programadores no mundo todo.
<br>


## 4. Conclusão
Após a entrevista a equipe teve um reunião para discutir sobre os problemas e dificuldades de implemetação do projeto, afim de chegar à uma solução mais modularizada e expansível. 

A resposta da _pergunta 3_ por exemplo não seria modularizada e expansível nem para os desenvolvedores do projeto e nem para os usuários da gem, pois seria nessário criar um método para cada conversão. Para contornar esse problema a equipe iniciou a modelagem do diagrama de classes com o objetivo de ter uma visão melhor do projeto e identificar quais padrões poderiam ajudar a solocionar os obstáculos da implemetação.

Depois de duas reuniões a equipe concluiu que seria possível criar uma solução muito modularizada e expansível usando alguns padrões de projeto. O Facade para a chamada das classes e dos métodos. Com o Strategy e o Template é possível modularizar as conversões e implementá-las com poucos métodos, acabando assim com a ideia engesada da _resposta 3_.

Para consumir os dados da [API](https://api.promasters.net.br/cotacao/v1/valores) foi pensado no Adapter para fazer a adaptação dos dados em JSON fornecidos para um formato que possa ser trabalhado em Ruby.

Por fim foi decidido que o escopo da gem Inox Converter deve contemplar formatos e conversões internacionais (internacionalização) e também que a gem será disponibilizada para os desenvolvedores Ruby no RubyGems. 


## 5. Referências
<br>
[DevMedia](https://www.devmedia.com.br/engenharia-de-software-2-tecnicas-para-levantamento-de-requisitos/9151)
<br>
[Danresa](https://www.danresa.com.br/fabrica-de-software/index.php/principais-tecnicas-de-levantamento-de-requisitos-de-sistemas)
