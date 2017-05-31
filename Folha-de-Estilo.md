# Folha de Estilo



## Sumário

___

#### [1. Introdução e Objetivos](#1-introdução-e-objetivos-1)

#### [2. Nomenclatura](#2-nomenclatura-1)
>##### [2.1 Classes](#21-classes-1)
>##### [2.2 Métodos](#22-métodos-1)
>##### [2.3 Variáveis e Atributos](#23-variáveis-e-atributos-1)
>##### [2.4 Constantes](#24-constantes-1)

#### [3. Formatação](#3-formatação-1)
>##### [3.1 Identação](#31-identação-1)
>##### [3.2 Tamanho máximo da linha](#32-tamanho-máximo-da-linha-1)
>##### [3.3 Operadores](#33-operadores-1)

#### [4. Comentários](#4-comentários-1)
>##### [4.1 Comentário de Linha](#41-comentário-de-linha-1)
>##### [4.2 Comentário de Bloco](#42-comentário-de-bloco-1)
>##### [4.3 Cabeçalho](#43-cabeçalho-1)

___


## 1. Introdução e Objetivos

Este documento descreve as convenções adotadas para o desenvolvimento do projeto
de Métodos de Desenvolvimento de Software (MDS) e Gestão de Projeto Portifólio de Software (GPP).
Tais convenções facilitaram o entendimento do código e sua manutenção, além de agregar valor ao Software.

*You also can read in english at [Stylesheet](Stylesheet.md)*.

## 2. Nomenclatura
>### 2.1 Classes
>A Nomenclatura de classes deve seguir o padrão `CamelCase`.
>Os nomes das classes devem ser compostos por substantivos que indicam a funcionalidade da mesma.


>### 2.2 Métodos
>A nomenclatura de métodos deve seguir o padrão `snake_case`.
>Tais métodos devem conter pelo menos um verbo e um substantivo em seu nome, ambos indicando sua funcionalidade.


>### 2.3 Variaveis e Atributos
>Variaveis e atributos devem seguir o padrão `snake_case` assim como os métodos.
>Seus nomes devem representar caracteristicas, propriedades  ...


>### 2.4 Constantes
As constantes devem seguir o padrão `SCREAMING_SNAKE_CASE`.


## 3. Formatação
>### 3.1 Indentação
Para a identação use `soft tabs` de dois espaços por nível de recuo.

```Ruby
# ruim - quatro espaços
def algum_metodo
    fazer_algo
end

# ruim - hard tabs
def algum_metodo
  fazer_algo
end

# bom - soft tabs
def algum_metodo
  fazer_algo
end
```

>Note que não há diferença aparente entre `soft tabs` e `hard tabs`,
porém é preferivel usar os `soft tabs`.

>### 3.2 Tamanho máximo da linha

>Não fazer muito coisa na mesma linha. Para isso não acontecer, você deve evitar ultrapassar o limite de 80 caracteres por linha.
>Para quebras de linha, em casos de expressões muito grandes, deve-se usar os seguintes principios:
>
>* Quebrar após virgula
>
>* Quebrar após operadores
>
>* Alinhar a nova linha com o mesmo nivel do inicio da expressão da linha anterior

```Ruby
# ponto de início
def enviar_email(source)
  Mailer.deliver(to: 'bob@example.com,' from: 'us@example.com', subject: 'Mensagem importante', body: source.text)
end

# ruim (dupla identação)
def send_mail(source)
  Mailer.deliver(
      to: 'bob@example.com',
      from: 'us@example.com',
      subject: 'Mensagem importante',
      body: source.text)
end

# bom
def send_mail(source)
  Mailer.deliver(to: 'bob@example.com',
                 from: 'us@example.com',
                 subject: 'Mensagem importante',
                 body: source.text)
end
```
>Note que ao alinhar a nova linha com o mesmo nivel do inicio da expressão da linha anterior a visibilidade da expressão ou dos parametros fica mais facil.

>### 3.3 Operadores

>Use espaços antes e depois de operadores.

```Ruby
soma = 1 + 2
```
>Exceto em operações de expoente:

```Ruby
# ruim - com espaços antes e depois
e = M * c * * 2

# bom - sem espaços
e = M * c**2
```

>Usar espaços sempre após vírgulas,

```Ruby
a, b = 1, 2
```
>Dois pontos,

```Ruby
Mailer.deliver(to: 'bob@example.com')
```
>e ponto e virgula.

```Ruby
def metodo_qualquer; corpo; end
```

>Use espaços antes e depois ao abrir chaves e para fechar chaves use somente um espaço antes.

```Ruby
[1, 2, 3].each { |e| puts e }
```

## 4. Comentários
Todos comentarios devem ser escritos em inglês. Começam sempre com a primeira letra maiuscula e devem ser terminados com um ponto final.

>### 4.1 Comentário de Linha
>Para comentários de uma única linha deve ser utilizado `#`.
>Um espaço deve ser dado entre o `#` e o inicio do comentario.

```Ruby
# Initialize the Rails application.
 Rails.application.initialize!
```

>### 4.2 Comentário de Bloco
>Para comentários de duas ou mais linhas utiliza-se `=begin` para abrir o bloco de comentario e `=end` para fecha-lo.

```Ruby
=begin
descricao da funcionalidade do bloco ou de um unico comando
descricao da funcionalidade do bloco ou de um unico comando
=end
AlgumaClasse.algum_metodo
algum_objeto.algum_metodo
AlgumModulo::AlgumaClasse::SOME_CONST
```
Nota-se que tanto o `=begin` quanto o `=end` devem ficar sozinhos na linha.

>### 4.3 Cabeçalho
>O cabeçalho deve conter o nome do arquivo, sua finalidade, a licença, o nome do projeto e o nome da universidade.

```Ruby
=begin
File: file.rb
Purpose: file controller
License: GPL v3.
GPP/MDS Group 6
UnB - Universidade de Brasilia --- FGA - Faculdade de Engenharias do Gama
=end
```

## 5. Commits
Todos os commits devem ser escritos em inglês. Devem conter um titulo na primeira linha e o corpo de sua mensagem deve ser escrito nas outras linhas.
