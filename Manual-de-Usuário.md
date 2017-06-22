|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------|
|20/06/2017| 0.5 | Estrutura inicial do Documento| Gesiel Freitas |
|22/06/2017| 1.0 | Finalizando Documento | Lucas Andrade |
|22/06/2017| 1.1 | Corringindo erros de digitação | Gesiel Freitas|

## 1. Introdução

Este manual tem por finalidade auxiliar os usuários a usar a gem Inox Converte em seus projetos Ruby e Ruby ons Rails. Foi desenvolvida por alunos de graduação da universidade de Brasília UnB.

Inox Converter é uma gem para conversão de medidas universais(peso, volume, tempo, moedas ...) além de formatação de hora e data nos principais formatos conhecidos.

## 2. Instalação

A instalação pode ser feita de duas maneiras distintas, mas ambas tem o mesmo resultado.

### 2.1 Gemfile 
Para realizar a instalação da Inox Converter em seu projeto adicione essas duas linhas no GemFile da sua aplicação.

```ruby	
  gem 'inox_converter'
  gem 'rest-client'
```
Após isso no terminal execute o comando abaixo

```script
  bundle install
```
pronto a inox converter já esta pronta para uso.	

### 2.2 Terminal
Para instalar a partir do gem install execute o comando abaixo

```script
  gem install inox_converter
  gem install rest-client
```

pronto a inox converter já esta pronta para uso.

## 3. Convertendo unidades
Abaixo temos um exemplo para cada tipo de conversão e uma lista com as unidades possível de cenversão

### 3.1 Comprimento
<p><b>exemplo:</b> converter 20 quilômetros para metros</p>

```ruby	
  metro = InoxConverter.convertLenght(20, "kilometer", 'meter')
```

<p><b>metro:</b> guarda o valor de retorno da conversão.
<p><b>kilometer ou kilometre: </b>unidade de medida que você dispoe no caso vale 20 referente ao primeiro valor do parametro da função.</p>
<p><b>meter ou metre: </b>unidade que deseja obter o retorno, no exemplo acima o retorno será 20000 metros</p>

<p><b>Observação importante:</b> todos os parametros da funcão devem esta em inglês.</p>

### 3.2 Área
<p><b>exemplo:</b> converter 10 hectares para kilometros quadrados</p>

```ruby	
  quilometros_quadrados = InoxConverter.convertArea(10, "hectare", "km2")
```

### 3.3 Moedas
<p><b>exemplo:</b> converter 10 Reais para Dolares Americanos</p>

```ruby	
  usd = InoxConverter.convertCurrency(10, "BRL", "USD")
```
<p>Para converter moedas deve-se utilizar as siglas em maiúsculas como no exemplo acima, para saber quais moedas estão disponíveis e suas siglas clique no link do final da página.</p>

### 3.4 Formatação Data
<p><b>exemplo:</b> formatar para formato brasileiro dia / mês / ano</p>

```ruby	
  data = InoxConverter.convertDateFormat(Date.today, "DMY")
```

### 3.5 Massa
<p><b>exemplo:</b> converter 0.9 toneladas para gramas </p>

```ruby	
  massa = InoxConverter.convertMass(0.9, "tonne", "g")
```

### 3.6 Tempo
<p><b>exemplo:</b> converter 1 minuto para segundos </p>

```ruby	
  time = InoxConverter.convertTime(1, "min", "s")
```

### 3.7 Formação Hora
<p><b>exemplo:</b> Formartar hora para 24 horas com minutos e segundos </p>

```ruby	
  time_24h_format = InoxConverter.convertTimeFormat(Time.now, "24hms")
```

### 3.8 Volume
<p><b>exemplo:</b> converter 1.459 litro para metro cúbico </p>

```ruby	
  volume = InoxConverter.convertVolume(1.459, "l", "m3")
```

### 3.9 Limitando as casas decimais

<p><b>exemplo:</b> converter 344.4 decimetros em decâmetros com duas casas decimais</p>

```ruby
  decamentro = InoxConverter.convertLenght(344.4, "decimeter", "decameter").round(2)
```

<p><b>decamentro:</b> guarda o valor de retorno da conversão igual a 3.44.
<p><b>decimeter ou decimetre:</b>unidade de medida que você dispoe no exemplo vale 30 referente ao primeiro valor do parametro da função.</p>
<p><b>decameter ou decametre: </b>unidade que deseja obter o retorno, no exemplo acima o retorno será 3.44 decâmetros</p>
<p><b>round(2)</b>arredonda para duas casas decimais a conversão</p>

<p><b>exemplo:</b> converter 20 euros em dolares</p>

```ruby 
  usd = InoxConverter.convertCurrency(10, "EUR", "USD").round(3)
```
<p>Limitando o resultado em 3 casas decimais</p>

Para saber os tipos de conversão realizados pela Inox Converter clique no link a seguir: 
* [[Tipos-de-Conversão]]
