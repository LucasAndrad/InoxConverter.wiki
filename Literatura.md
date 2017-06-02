## Framework e Reutilização de Software

Segundo Gimenes & Huzita (2005), Um dos principais objetivos da Engenharia de Software. Através da reutilização de software obtém-se um aumento da qualidade e redução dos esforços de desenvolvimento. A orientação a objetos fornece funcionalidades para que classes possam ser reutilizadas, bem como métodos por meio de seus mecanismos de herança e polimorfismo (Lundberg & Mattsson 1996). Componentes de software definem unidades reutilizadas que oferecem serviços através de interfaces bem definidas (Gimenes & Huzita, 2005). Padrões de Projeto é outra abordagem mais abstrata que objetiva a reutilização de projetos e soluções para problemas recorrentes.(Gamma et al., 1995).

Além destas formas de reutilização, a tecnologia de frameworks possibilita que uma família de produtos seja gerada a partir de uma única estrutura que captura os conceitos mais gerais de família deaplicações (Pinto, 2000).

De acordo com _Craig Larman_ em seu livro **Apply UML and Patterns**, Second Edition _"Frameworks consistem em um conjunto extensível de objetos para funções relacionadas."_ O author cita exemplos comos os Frameworks GUI, como AWT ou SWING do Java. O framework possui como característica fornecer implementações para funções básicas e invariáveis e também fornecer mecanismos para que o desenvolvedor conecte funções variadas, ou modificar as funções existentes.

_"O framework Swing GUI da Java oferece muitas classes e interfaces para funções GUI básicas. Os desenvolvedores podem adicionar widgets especializados na forma de subclasse das classes Swing e substituindo determinados métodos. Os desenvolvedores também podem conectar um comportamento variável de resposta a eventos predefinidos, classes de widgets (como JButton) registrando ouvintes ou assinantes utilizando para isso o padrão Observer." (Larman, Craig)_


Principais Características de um Framework segundo _Larman_:

* É um conjunto coesivo de interfaces e classes que colaboram para fornecer
Serviços para o núcleo, parte invariativa de um subsistema lógicoÉ um conjunto coesivo de interfaces e classes que colaboram para fornecer serviços para o núcleo, parte invariativa de um subsistema lógico

* Contém classes concretas (e especialmente) abstratas que definem interfaces para se adequar, interações de objeto para participar, e outros invariantes.

* Geralmente (mas não necessariamente) requer que o usuário da estrutura defina sub classes de classes de estrutura existentes para usar, personalizar, e estender os serviços de estrutura

* Tem classes abstratas que podem conter métodos abstratos e concretos.

* Fazem jus do Princípio de Hollywood: "Não nos ligue, nós o chamaremos". Isso significa que as classes definidas pelo usuário (por exemplo, novas subclasses) receberão mensagens das classes predefinidas do Framework. 

* As classes definidas por usuários são geralmente tratados pela implementação de métodos abstratos de superclasse.

* Alto grau de reutilização, se o reúso é o foco, parta para um framework.