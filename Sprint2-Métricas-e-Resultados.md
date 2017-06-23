## Sprint 2

## Histórico de Revisão

|Data      |Versão|Modificações|Autor|
|----------|------|------------|-----|
|21/06/2017|1.0   | Criação do documento |  Nicácio Arruda   |
|22/06/2017|1.1   | Complementação do documento |  Nicácio Arruda   |


## 1. Planejamento da Sprint
### 1.1 Backlog da Sprint
![Sprint2](images/sprint2.png)

### 1.2 Histórias

### US05 - Converter Massa - x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Desenvolvedor</td>
</tr>
<tr>
  <th>Desejo</th>
  <td>Converter a Massa em meu Projeto</td>
</tr>
<tr>
  <th>Para</th>
  <td>que eu possa utilizar diferentes medidas de Massa conforme a localização e vontade do cliente.</td>
</tr>
</table>

**Critérios de aceitação:**

* A aplicação deve realizar as conversões necessárias tomando como base a unidade quilo-grama(kg).


### US06 - Converter Tempo - x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Desenvolvedor</td>
</tr>
<tr>
  <th>Desejo</th>
  <td>Converter o Tempo em meu Projeto</td>
</tr>
<tr>
  <th>Para</th>
  <td>que eu possa utilizar diferentes medidas de Tempo conforme a localização e vontade do cliente.</td>
</tr>
</table>

**Critérios de aceitação:**

* A aplicação deve realizar as conversões necessárias tomando como base a unidade segundo(s).


### US07 - Converter Data e Formato de Hora - x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Desenvolvedor</td>
</tr>
<tr>
  <th>Desejo</th>
  <td>Converter o formato de hora e de data em meu Projeto</td>
</tr>
<tr>
  <th>Para</th>
  <td>que eu possa utilizar diferentes medidas de Formato de Data e Hora conforme a localização e vontade do cliente.</td>
</tr>
</table>

**Critérios de aceitação:**
* A conversão deve abranger, no mínimo, o formato de data e hora americano e brasileiro.


### US08 - Instalar o Framework - x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Desenvolvedor</td>
</tr>
<tr>
  <th>Desejo</th>
  <td>instalar o InoxConverter em meu Projet</td>
</tr>
<tr>
  <th>Para</th>
  <td>que eu possa utilizar diferentes formas de conversão conforme a localização e vontade do cliente</td>
</tr>
</table>

**Critérios de aceitação:**
* O Framework deve ser integrado ao Projeto por intermédio de uma _Gem_.
* Deve implantar a _Gem_ para o repositório oficial do Ruby Gem para que todos possam usá-lo


### US09 - Definição da Arquitetura do Projeto - x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Implementador da <i>Gem</i></td>
</tr>
<tr>
  <th>Desejo</th>
  <td>acordar a documentação da <i>Gem</i> implementando padrões de projeto</td>
</tr>
<tr>
  <th>Para</th>
  <td>definição do projeto arquitetural, visando aprimoramento da <i>Gem</i></td>
</tr>
</table>

**Critérios de aceitação:**
* A documentação deve estar presente na wiki do projeto;
* Deve ser apresentada a modelagem do padrão de projeto implementado.

### US10 - Criação da Classe de Conversão - x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Implementador da <i>Gem</i></td>
</tr>
<tr>
  <th>Desejo</th>
  <td>criar a estrutura de conversão</td>
</tr>
<tr>
  <th>Para</th>
  <td>aprimoramento do código do projeto.</td>
</tr>
</table>

**Critérios de aceitação:**
* Deixar claro na documentação a Reutilização de Código.


### US11 - Criação da Estrutura do Facade- x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Implementador da <i>Gem</i></td>
</tr>
<tr>
  <th>Desejo</th>
  <td>criar a estrutura do padrão de projeto Facade</td>
</tr>
<tr>
  <th>Para</th>
  <td>fornecer um acesso único a diversas conversões disponíveis.</td>
</tr>
</table>

**Critérios de aceitação:**
* Modelagem e documentação do padrão de projeto na Wiki.


### US12 - Criação da Estrutura do Adapter- x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Implementador da <i>Gem</i></td>
</tr>
<tr>
  <th>Desejo</th>
  <td>criar a estrutura do padrão de projeto Adapter</td>
</tr>
<tr>
  <th>Para</th>
  <td>fornecer comunicação com API JSON de conversão de moedas.</td>
</tr>
</table>

**Critérios de aceitação:**
* Modelagem e documentação do padrão de projeto na Wiki;
* A _Gem_ deve consumir a API de conversão de moedas em tempo real.

### US13 - Gerenciamento de Erros no domínio- x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Implementador da <i>Gem</i></td>
</tr>
<tr>
  <th>Desejo</th>
  <td>criar validação e tratamento de erros no uso da <i>Gem</i></td>
</tr>
<tr>
  <th>Para</th>
  <td>tratar os erros quando o usuário da gem tentar acessar alguma variável que não pertence ao dicionário.</td>
</tr>
</table>

**Critérios de aceitação:**
* A Gem não deve permitir o uso de variáveis não pertencentes ao domínio (Volume, Massa, etc.);
* Conversões não realizadas devem gerar mensagem ao usuário da Gem.


### US14 - Criar estrutura para testes Rspec - x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Implementador da <i>Gem</i></td>
</tr>
<tr>
  <th>Desejo</th>
  <td>configurar o RSpec no projeto</td>
</tr>
<tr>
  <th>Para</th>
  <td>realizar testes unitários na <i>Gem</i>.</td>
</tr>
</table>

**Critérios de aceitação:**
* Deve ser utilizada a gem rspec na arquivo Gemfile;
* Deverá prover a pasta "spec" no repositório da Gem.



### US15 - Criar estrutura para testes Rspec - x Ponto

<table>
<tr>
  <th>Como</th>
  <td>Implementador da <i>Gem</i></td>
</tr>
<tr>
  <th>Desejo</th>
  <td>configurar o Rubocop e Rubycritic</td>
</tr>
<tr>
  <th>Para</th>
  <td>monitoramento e controle da qualidade do código.</td>
</tr>
</table>

**Critérios de aceitação:**
* O acesso ao relatório de métricas das ferramentas deve estar disponível a todos os desenvolvedores da Gem;
* Deve ser construido um documento com o histórico das métricas da Gem.


## 2 Resultados
### 2.1 Histórias Finalizadas

Ao final da Sprint todas as histórias foram entregues e devidamente testadas.

### 2.2 qualidade

#### Cobertura (Rspec)

![Cobertura](images/rspecSprit2.jpg)


#### RubyCritic Overview
![Overview](images/rubycritic_overview_sprint2.png)

#### Avaliação da qualidade de cada arquivo(RubyCritic)

![Code](images/ruby_critic_code_sprint2.png)


### Análise dos Resultados:

Os resultados obtidos mostram que o projeto continuou com nota A em quase todos os aspectos medidos, isso apenas um arquivo de testes apresentou baixa qualidade, isso se deve a duplicação de código existente, porém isso foi necessário para se testar cada caso de teste, todavia a análise de qualidade geral demonstrou que o projeto está com uma boa qualidade quanto a:

* Duplicação de código

* Complexidade ciclomática

* Boas práticas e Padronização = Verifica a utilização de boas práticas em projetos rails, analisa se o código está de acordo com as especificações estabelecidas pela comuidade rails. (Flay)

* Flog = Índice que mede a qualidade geral do código. Quanto pior o código, maior a pontuação. Quanto maior a pontuação, mais difícil é testar.
