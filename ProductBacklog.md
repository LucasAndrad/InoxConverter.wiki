# Backlog do Produto

## Histórico de Revisão

|Data      |Versão|Modificações|Autor|
|----------|------|------------|-----|
|31/05/2017|1.0   | Criação do documento |  Nicácio Arruda   |
|19/03/2017|2.0   | Atualização do documento com novas US |  Vinícius Carvalho  |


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