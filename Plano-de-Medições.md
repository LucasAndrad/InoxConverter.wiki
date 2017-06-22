## Histórico de Revisão
| Data       | Versão | Descrição            | Autor             |
|------------|--------|----------------------|-------------------|
| 29/05/2017 | 1.0    | Introdução e GQM     | Vinícius Carvalho |
| 31/05/2017 | 1.2    | Adaptação ao contexto da Gem InoxConverter     | Júlio Xavier e Lucas Andrade |
| 21/06/2017 | 2.0    | Adaptações finais   | Júlio Xavier e Lucas Andrade |

# 1. Introdução

## 1.1. Métricas de software
<p align="justify">Métricas são compostas por procedimentos de medição e escalas de medidas (ISO/IEC9126-1)[2].
Métricas de software lida com a medição do produto de software, isto é, código, documentação e o processo de desenvolvimento. Os dados obtidos desse processo de medição são então analisados e modelados, podendo então serem usados para estimar custo e prazos, bem como medir a produtividade e a qualidade de software (1988, Mills). </p>

<p align="justify">De acordo com Mills[1], boas métricas não devem apenas descrever o produto ou o processo de software, mas além disso, facilitar o desenvolvimento de modelos de predição do processo de desenvolvimento. Assim, o ideal é que as métricas possam ser: </p>
* Simples e calculadas de forma precisa. Deve ser claro como a métrica é coletada.<br>
* Objetiva, ou seja, deve atender um objetivo do projeto. <br>
* apresentar uma boa relação custo-benefício. <br>
* Valida, isto é, deve medir o que foi determinada a medir. <br>
* Robusta - Relativamente insensível a mudanças insignificantes no produto ou processo. <br>

## 1.3 Métricas de código

<p align="justify">"Métricas de código-fonte são aquelas obtidas através da análise do código-fonte"[3]. E código-fonte é “qualquer descrição completamente executável de um sistema de software”[4]. Métricas de código serão sempre importante, pois ele é a unica representação precisa do comportamento do sistema [4]. E não se engane, ele se tornará cada vez mais importante, pois cada vez mais o software se torna mais essencial na sociedade [4]. Mas não se precipite, nem tudo vale a pena ser medido. Deve-se escolher com cuidado o que vai ser medido e assim, garantir a qualidade desejada[4].</p>
Para escolher as métricas do contexto do InoxConverter foi feito um plano GQM, a fim de definir os objetivos da medição e assim poder definir uma rastreabilidade, e no futuro poder identificar medições que se tornarem obsoletas.

# 2.GQM (Goal, Question, Metrics)

## 2.1. Matriz de Rastreabilidade

![Matriz de Rastreabilidade Top-Down](https://raw.githubusercontent.com/wiki/VinyPinheiro/CapGama/images/matrizRastreabilidade_topDown.png)

<p align="justify">Baseado na visão Top-Down de objetivos, questões e métricas, para conseguir atingir o caminho para a definição e interpretação, uma matriz de rastreabilidade vertical e horizontal foi criada.</p>
<p align="justify">Os objetivos são os primeiros elementos da matriz representados pela letra "O" em maiúsculo, as questões definidas são os segundos elementos da matriz representados pela letra "Q" em maiúsculo, e as métricas são os terceiros e últimos elementos representados pela letra "M" em maiúsculo.</p>

## 2.2. Objetivos Estratégicos
A coleta e análise de métricas relacionadas ao projeto InoxConverter tem como objetivo garantir o sucesso da aplicação e da entrega.

### 2.2.1. Garantir qualidade de código

|Analisar|código|
|:---:|:---:|
|Com o propósito de|melhorar|
|Com respeito a|Manutenibilidade do software|
|Sobre o ponto de vista do|desenvolvedor|
|No contexto do |projeto InoxConverter|

## 2.3. Questões
As questões, derivadas dos objetivos, são perguntas que atendem as necessidades dos objetivos por informação. A partir das respostas dessas perguntas e da analise das mesmas os objetivos podem ser alcançados. 

**Sobre a qualidade interna do software (O.1)**

|||
|---|---|
|**Foco na qualidade** <br/> **- Q.1.1** O produto apresenta uma boa manutenibilidade? <br/> **- Q.1.2** O produto é confiável?|**Fatores de variação** <br/> - A produtividade não atender a expectativa; <br/> - Conhecimento da equipe limitado;|
|**Hipótese de baseline** <br/> - Utilização de Padrões de Projeto GRASP; <br/> - Utilização de Padrões de Projeto GOF; <br/>Falta de coesão <br/> - 0 - 2 de acoplamento;|**Impacto das hipóteses de base line**<br/> - Baixa qualidade do produto de software;<br/> - Baixa manutenibilidade.|

## 2.4. Métricas

|Métrica|M.1.1.1 - Cobertura de teste|
|---|---|
|**Objetivo da Medição**|Garantir que o software não contenha erros de lógica ou digitação, assim tendo uma possível garantia de qualidade.|
|**Descrição**|A cobertura de deste é dada pela proporção entre linhas testadas e a quantidade total de linhas de código. A cobertura de código é importante para acompanhar o andamento dos desenvolvimento dos testes. Testes estes que garantem a qualidade e um error mínimo de erros de desenvolvimento.|
|**Fórmula**|Cobertura = Linhas testadas / Linhas totais|
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Nicácio Arruda<br/> Periodicidade ou Evento: Ao final da sprint<br/>Ferramenta: Simplecov|
|**Análise**| A cobertura de testes deve está acima de 95%|
|**Providências**| A equipe deve sincronizar o desenvolvimento das funcionalidades com o desenvolvimento de testes. Aumentar a cobrança entre os membros|

|Métrica|M.1.1.2 - Complexidade ciclomática média por Método(CC)|
|---|---|
|**Objetivo da Medição**|Garantir a manutenibilidade do código, facilitando assim evoluções futuras.|
|**Descrição**|Complexidade ciclomática é o número de caminhos independentes dentro do grafo de nós dentro do sistema. Cada nó é um bloco de código sequencial do sistema.<br/>De forma resumida e sucinta, complexidade ciclomática equivale ao número de desvios (ou estruturas condicionais) mais 1. Como a coleta consiste em contar o número de condicionais, a métrica também é chamada de complexidade condicional. Ela indica o número de testes que o fragmento de software precisa ter para cobrir todos caminhos linearmente independentes de execução.[5]|
|**Fórmula**|Cálculada pela ferramenta|
|**Escala da Medição**|Racional|
|**Coleta**|Responsável: Nicácio Arruda.<br/> Periodicidade ou Evento: Final da sprint. <br/>Ferramenta: Rubycritic|
|**Análise**| De acordo com a ferramenta |
|**Providências**|Caso a métrica esteja acima do esperado, a equipe deve buscar estratégias para melhorar o código|
#3. Referências

[1] Mill, Everald E. **Software Métrics**. SEI - Carnegie Mellon University, 1988. [Link](http://www.sei.cmu.edu/reports/88cm012.pdf)

[2]ISO/IEC9126-1(2001) ISO/IEC9126-1. **Software engineering – product quality – part 1: Quality model.** International Organization for Standardization and International Electrotechnical Com-
mission. [Link.](http://luizcamargo.com.br/arquivos/NBR%20ISO_IEC%209126-1.pdf)

[3] Filho, Carlos Morais de Oliveira Filho **Kalibro: interpretação de métricas de código-fonte**, 2013, 89f, dissertação (Mestrado em Ciências), Instituto de Matemática e Estatística, USP. [Link.](http://www.teses.usp.br/teses/disponiveis/45/45134/tde-25092013-142158/publico/dissertacao.pdf)

[4] Harman(2010) Mark Harman. **Why source code analysis and manipulation will always be important**. Em 10th IEEE Working Conference on Source Code Analysis and Manipulation (SCAM). [Link.](http://www0.cs.ucl.ac.uk/staff/mharman/scam10.pdf)

[5] McCabe(1976) Thomas J. McCabe. **A complexity measure**. IEEE Transactions on Software Engineering. [Link.](http://www.literateprogramming.com/mccabe.pdf)

[6] Analizo: **an Extensible Multi-Language Source Code Analysis and Visualization Toolkit**, by Antonio Terceiro , Joenio Costa , João Miranda, Paulo Meirelles, Luiz Romário Rios, Lucianna Almeida, Christina Chavez, and Fabio Kon. Paper published in the Tools Session of the 1st Brazilian Conference on Software, September 2010. Describes analizo, its architecture and research work using analizo. [Link](http://www.analizo.org/publications/analizo-cbsoft2010-tools.pdf)

[7] Meirelles(2013) Paulo Roberto Miranda Meirelles. **Monitoramento de métricas de código-fonte em projetos de software livre**. Tese de Doutorado, Universidade de São Paulo. [Link.](https://social.stoa.usp.br/articles/0030/6046/tesePauloMeirelles.pdf)

[8] Pereira (2015) Marcos Ronaldo Pereira Junior. **Estudo de métricas do código fonte no sistema Android e seus aplicativos**. Trabalho de termino de curso, Universidade de Brasilia [Link](http://bdm.unb.br/bitstream/10483/11317/1/2015_MarcosRonaldoPereiraJunior.pdf)
