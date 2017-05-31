|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------|
|31/05/2017| 1.0  |Criação do documento                                 | Lucas Andrade, Júlio Xavier, Gesiel Freitas |

## 1. Indicadores de qualidade do processo

### 1.1 Fechamento da Sprint

O fechamento da sprint aponta quais histórias dentre as planejadas para a sprint foram concluídas. Esse indicador permite acompanhar o progresso do valor agregado do projeto em relação ao que foi planejado até o momento. O melhor valor para esse indicador é que todas as histórias planejadas foram dadas como concluídas, caso contrário, é necessário adicioná-la no planejamento da sprint seguinte como débito técnico.

### 1.2 Burndown

O Burndown sinaliza a frequência de trabalho durante uma iteração de desenvolvimento. Para isso, o burndown apresenta o total de pontos planejados para aquela iteração na coluna vertical e o tempo total da iteração. O gráfico é constituído de duas linhas, uma que indica os pontos planejados e que deve diminuir de forma gradativa e constante ao longo do tempo. A outra linha apresenta o progresso real da equipe e deve diminuir a medida que os pontos planejados são entregues. O valor desse indicador permite que a equipe tome conhecimento a respeito da constância dos pontos concluídos e poder planejar melhor as próximas iterações.

## 2. Indicadores de Qualidade do Código

### 2.1 Métricas

Esse indicador permite o mais alto grau de avaliação de código, onde todas as informações advindas deles são utilizadas no final de toda <i>sprint</i> para o planejamento da equipe referente à refatoração. Logo abaixo seguem as métricas usadas no projeto: 

* <b><i>Afferent Connections per Class</i> (ACC):</b> Conexões aferentes de uma classe.
* <b><i>Average Method LOC</i> (AMLOC):</b> Média do número de linhas de código por método.
* <b><i>Average Cyclomatic Complexity per Method</i> (ACCM):</b> Média da Complexidade Ciclomática por método, onde essa métrica pode ser representada através de um grafo de fluxo de controle, onde os nós representam uma ou mais instruções sequenciais e os arcos orientados indicam o sentido do fluxo de controle entre várias instruções.
* <b><i>Number of Methods</i> (NOM):</b> Número de métodos, onde é usado para medir o tamanho das classes em termos das suas operações implementadas.
* <b><i>Coupling Between Objects</i> (CBO):</b> Acoplamento entre objetos, onde é a recíproca da métrica ACC. Mede quantas classes são utilizadas pela classe analisada
* <b><i>Lack of Cohesion in Methods</i> (LCOM4):</b> Ausência de coesão em métodos, onde Para calcular LCOM4 de um módulo, é necessário construir um gráfico não-orientado em que os nós são os métodos e atributos de uma classe. Para cada método, deve haver uma aresta entre ele e um outro método ou variável que ele usa. O valor da LCOM4 é o número de componentes fracamente conectados nesse gráfico.

Legenda das métricas:

![e](https://cloud.githubusercontent.com/assets/18271197/26284083/5da7d266-3e09-11e7-9be4-eb17b9f2744f.png)
