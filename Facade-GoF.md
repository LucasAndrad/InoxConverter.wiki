## Histórico da revisão

|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------|
|02/06/2017| 0.5 | Estrutura inicial do Documento | Lucas Andrade |
|22/06/2017| 1.5 | Adicionando detalhes da modelagem e detalhes de implementação | Nicácio Arruda |



## 1. Facade (façade)
O Facade (façade) é uma padrão de projeto estrutual que tem como objetivo prover uma interface mais simplificada para o cliente de forma a facilitar o acesso à um código maior, como por exemplo uma biblioteca.

### 1.1 Motivação
Como a gem contempla diversos tipos de convesão (moedas, comprimento, volume, temperatura entre outros) e cada tipo é uma classe, o usuário que deseja realizar uma conversão necessita ter conhecimento a respeito da classe. Caso usuário precise realizar conversões de vários tipos ele obrigatóriamente necessita ter conhecimento de várias classes para conseguir usá-las.

### 1.2 Problema Solucionado
Com o objetivo de fornecer um acesso único as diversas conversões disponíveis pela gem, o Facade é usado para prover ao cliente uma única interface na qual ele consiga acessar as funcionalidades das classes de conversão. Com isso o cliente não precisa ter conhecimento sobre todas as classes presentes no sistema pois para usá-las será necessário apenas realizar as chamadas disponíveis pela classe Facade.

Assim a interação dos usuários da gem InoxConverter com a própria gem fica muito mais simples.

## 2. Modelagem
![Facade](images/facade_inoxConverter.png "Modelagem do Facade")
    <p align='center'>Figura 01 - Modelagem do Facade</p>

### 2.1 Detalhes da modelagem
Neste contexto precimos disponibilizar na classe InoxConverter todos os métodos que o usuário necessita para realizar todas as operações possíveis. Os métodos devem ser de fácil utilização, encapsulando toda a lógica complexa e escondendo isto do usuário final

### 2.2 Detalhes da Implementação

Métodos utilizados para realização de conversões. Através desses métodos de fácil uso, o usuário poderá realizar conversões complexas sem a necessidade de conhecer as classes que implementam estas conversões.

![Facade_Code](images/Facade_Code.png)


![Facade_Code1](images/Facade_Code1.png)

Métodos utilizados para adição de novas unidades. Através desses métodos de fácil uso, o usuário poderá novas unidades em dicionários de dados sem a necessidade de conhecer as classes que implementam estas dicionários.


![Facade_Code1](images/Facade_Code2.png)
