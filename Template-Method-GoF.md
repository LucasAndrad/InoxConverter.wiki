## Histórico da revisão

|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------| 
|02/05/2017| 1.0  |Estruturação do Documento e Descrição do uso do Padrão | Vinicius Carvalho | 
|02/05/2017| 1.1  |Complementação dos tópicos | Nicácio Arruda |

## 1. Template Method
<p align='justify'> O padrão <i>Template Method</i> é utilizado quando uma ordem fixa de passos deve ser seguida para a resolução de um problema porém estes passos podem ser implementados de diferentes maneiras a depender de cada situação.
<p align='justify'>Um <i>Template Method</i> auxilia na definição de um algoritmo com partes do mesmo definidos por métodos abstratos.O Padrão <i>Template Method</i> define o esqueleto de um algoritmo dentro de um método, transferindo alguns de seus passos para as subclasses. O <i>Template Method</i> permite que as subclasses redefinam certos passos de um algoritmo sem alterar a estrutura do próprio algoritmo.</p>

<p aling='justify'>Portanto, o padrão Template Method basicamente oferece um método que define um algoritmo (uma sequência de passos) que pode, por sua vez, ser definido como abstrato para posteriormente ser implementado por uma subclasse. Pode-se notar que a estrutura do algoritmo fica inalterada mesmo com as subclasses fazendo parte da implementação.</p>

### 1.1 Motivação
<p aling='justify'>A motivação para utilizar esse padrão no projeto InoxConverter se deve ao fato da necessidade de facilitar a alteração do algoritmo principal. Permite a reutilização de código sem perder o controle dos algoritmos.</p>

### 1.2 Problema Solucionado
<p aling='justify'>O problema a ser solucionado:
O InoxConverter possui uma série de conversões diretas e indiretas. Para a realização destas conversões uma série de passos fixos deve ser seguida, porém a implementação destes passos nas subclasses varia, um exemplo prático é quando se tem uma conversão direta, onde os passos seguidos serão os mesmos de uma conversão indireta, entretanto, a implementação de cada passo será diferente.

## 2. Modelagem
[![template_method.png](https://s1.postimg.org/cdrl3ize7/template_method.png)](https://postimg.org/image/ev3casjaj/)
### 2.1 Detalhes da modelagem
Na classe abstrata <i>Converter</i> temos a declaração da assinatura do método <i>convert</i> que é um dos passos que devem ser seguidos, e acompanhado dele temos o método template, que definirá a ordem dos passos. Em cada subclasse o passo <i>convert</i> será implementado de forma diferente mas sempre será executado obedecendo a ordem definida no método template.
