20/06/2017| 1.0 | Estrutura inicial do Documento| Gesiel Freitas |

## 1. Introdução

Este manual tem por finalidade auxiliar os usuários a usar a gem Inox Converte em seus projetos Ruby e Ruby ons Rails. Foi desenvolvida por alunos de graduação da universidade de Brasília UnB.

## 2. Instalação

A instalação pode ser feita de duas maneiras distintas, mas ambas tem o mesmo resultado.

1 - Para realizar a instalação da Inox Converter em seu projeto adicione essa linha no seu GemFile da sua aplicação.
	
	 gem 'inox_converter'

Após isso no terminal execute o comando abaixo

	 bundle install

pronto a inox converter já esta pronta para uso.	

2 - Para instalar a partir do gem install execute o comando abaixo

	gem install inox_converter

pronto a inox converter já esta pronta para uso.

## 2. Convertendo unidades de comprimento

2.1 exemplos de conversão

<p><b>exemplo:</b> converter 20 quilometro para metro</p>

	<i>metro = InoxConverter.convertLenght(20, "kilometer", 'meter')</i>

<p><b>metro:</b> guarda o valor de retorno da conversão.
<<p><b>kilometer ou kilometre: </b>unidade de medida que você dispoe no caso vale 20 referente ao primeiro valor do parametro da função.</p>
<p><b>meter ou metre: </b>unidade que deseja obter o retorno, no exemplo acima o retorno será 20000 metros</p>

<p><b>Observação importante:</b> todos os parametros da funcão devem esta em inglês.</p>

<p><b>exemplo:</b> converter 30 decâmetro em decímetro</p>

	<i>decimetro = InoxConverter.convertLenght(30, "decameter", "decimeter")</i>

onde:
<p><b>decimetro:</b> guarda o valor de retorno da conversão.
<<p><b>decameter ou decametre: </b>unidade de medida que você dispoe no exemplo vale 30 referente ao primeiro valor do parametro da função.</p>
<p><b>decimeter ou decimetre: </b>unidade que deseja obter o retorno, no exemplo acima o retorno será 2000 decimetros</p>

### 2.2 Limitando as casas decimais

<p><b>exemplo:</b> converter 344.4 decimetros em decâmetros</p>

	<i>decamentro = InoxConverter.convertLenght(344.4, "decimeter", "decameter").round(2)</i>

<p><b>decamentro:</b> guarda o valor de retorno da conversão igual a 3.44.
<p><b>decimeter ou decimetre:</b>unidade de medida que você dispoe no exemplo vale 30 referente ao primeiro valor do parametro da função.</p>
<p><b>decameter ou decametre: </b>unidade que deseja obter o retorno, no exemplo acima o retorno será 3.44 decâmetros</p>
<p><b>round(2)</b>arredonda para duas casas decimais a conversão</p>

Para saber quais unidades de comprimento a Inox Converter suporta clique <a href="Tipos-de-Coversao.md">aqui</a> Conversão]]


## 4. Convertendo unidades de volume

## 5. Convertendo unidades de massa

## 6. Convertendo unidades de massa

## 7. Convertendo unidades de tempo

## 7. Convetendo Data e hora

## 8. convertendo moedas