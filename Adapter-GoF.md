## Histórico da revisão

|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------| 
|31/05/2017| 1.0 | Estrutura inicial do Documento | Lucas Andrade | 

## 1. Adapter
Adapter (as vezes chamado de Wrapper) é um padrão GoF estrutural que tem como finalidade converter uma interface de um classe para que essa se comunique com a interface de outra classe inconpatível. Assim quando temos uma classe cuja a interface possui respostas ou conteúdos que não combinam com o esperado pelo cliente (ou por outra classe intermediária). 

### 1.1 Motivação
A motivação para utilizar esse padrão no projeto InoxConverter se deve ao fato da necessidade de consumir dados de uma API de cotação de moedas. Os dados fornecidos pela API não possuem um formato esperado pela a linguagem Ruby, ou seja, não são compatíveis com a gem.

### 1.2 Problema Solucionado
O problema a ser solucionado é que o Adapter vai tratar os dados fornecidos pela API (em formato JSON) para que eles possam ser utilizados nas funções de conversão escritas em código Ruby (versão da linguagem 2.3.1). Com isso o Adapter se mostra bastante eficiente para resolver a imcompatibilidade dos dados manipulados entre as classes da aplicação.

## 2. Modelagem

### 2.1 Detalhes da modelagem