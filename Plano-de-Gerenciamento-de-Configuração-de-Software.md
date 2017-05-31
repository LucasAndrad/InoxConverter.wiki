# Plano de Gerenciamento de Configuração

## Histórico de Revisão
| Data       | Versão | Descrição            | Autor          |
|------------|--------|----------------------|----------------|
| 25/03/2017 | 1.0    | Criação do documento | Jhonatan Alves |
| 27/03/2017 | 1.1    | Revisão              | Nicácio Arruda |
| 09/04/2017 | 1.2    | Revisão e padronização do documento  | Júlio Xavier |
| 31/05/2017 | 1.3    | Adaptação ao framework proposto | Júlio Xavier | 

## 1. Introdução

<p align="justify">&emsp;&emsp; O Plano de Gerenciamento de configuração contém as atividades do Gerenciamento de Controle de Configuração e Mudança que serão executadas durante o ciclo de vida do produto ou do projeto. Ele detalha o cronograma de atividades, as responsabilidades atribuídas e quais recursos serão necessários para o desenvolvimento do projeto. </p>

### 1.1 Definições, Acrônimos e Abreviações

* <b>Framework -</b> Códigos comuns que provêm funcionalidades genéricas para um nicho de sistema

* <b>Rails -</b> Framework da linguagem de programação Ruby para desenvolvimento WEB

## 2. Gerenciamento de Configuração de Software

### 2.1 Ferramentas, Ambiente e Infra-estrutura
<p align="justify">&emsp;&emsp; As ferramentas de software a serem utilizadas deverão ser padronizadas, para que não ocorram incompatibilidades na hora do desenvolvimento. Será utilizada uma ferramenta de virtualização, o Vagrant, para que todos membros da equipe de desenvolvimento trabalhem no mesmo ambiente de desenvolvimento. </p>

## 3. O Programa de Gerenciamento de Configuração

### 3.1 Organização

#### 3.1.1 Métodos de Identificação
<p align="justify">&emsp;&emsp; Os artefatos produzidos terão seu nome de acordo com o título do artefato, sem abreviação. Os únicos artefatos que podem ter abreviação são os Casos de Uso. Nesse caso o nome do artefato deverá ser: UC<Número> - <Nome do caso de uso>. </p>

#### 3.1.2 Baselines do Projeto
<p align="justify">&emsp;&emsp; Ao fim de cada sprint do projeto teremos uma nova baseline, tendo assim um incremento no número da versão do sistema 1.0, no caso de atualizações e correções de erros em versões passadas, deve-se utilizar o código da versão anterior sendo que o dígito após o "ponto" deve ser acrescido um 1.1. </p>

### 3.2 Controle de Configuração e Mudança

#### 3.2.1 Milestones
<p align="justify">&emsp;&emsp; As solicitações de mudanças devem ser criadas através de issues disponibilizadas neste repositório. Deve ser criada uma milestone com o título <CRXX>, a descrição deve conter a informação de quais casos de uso essa milestone irá afetar e deve haver uma data limite para conclusão. </P>

#### 3.2.2 Issues
<p align="justify">&emsp;&emsp; Após a criação da milestone, deve ser criado uma issue para cada solicitação de alteração. Cada issue deve ter um título simples que dite a mudança. Na descrição deve haver: </p>

* Data da Solicitação;

* Data da Aprovação;

* Quem aprovou a alteração;

* Especificação da alteração.

<p align="justify">&emsp;&emsp; A issue deve ser ligada a sua milestone. O uso da milestone é para agrupar algumas solicitações em um pacote de alterações com prazo de entrega. </p>

### 3.3 Commits 

#### 3.3.1 Casos de uso
<p align="justify">&emsp;&emsp; Os nomes dos commits devem ser relevantes ao conteúdo inserido ou retirado do repositório. Devem ser escritos em língua inglesa e conter conteúdo significativo, suficiente para identificação do que e onde houve alteração de código. </p>

#### 3.3.2 Solicitação de mudança
<p align="justify">&emsp;&emsp; Deve seguir o tópico 3.3.1 e no conteúdo do commit e deve haver o código da issue gerado pelo Github. </p>

### 4. Ferramentas
<p align="justify">&emsp;&emsp; Abaixo estão descritas as versões das ferramentas que serão utilizadas no desenvolvimento. </p>

* <b> Git - </b> Controle de versão

* <b> GitHub -  </b> Hospedagem do repositório

* <b> Ruby 2.3.1 -  </b> Linguagem de programação

* <b> Rails 5.0.1 -  </b> Framework para desenvolvimento web

* <b> PostgreSQL 9.5.5 </b> 

* <b> Travis -  </b> Ferramenta de Configuração Contínua

* <b> Vagrant -  </b> Virtualização de ambiente

* <b> Heroku -  </b> Ferramenta de Deploy Automatizado
