
## Histórico de Revisão
| Data       | Versão | Descrição                          | Autor             |
|------------|--------|------------------------------------|-------------------|
| 29/05/2017 | 1.0    | Análise da problemática            | Júlio, Nicácio, Gesiel, Jhonatan |
| 29/05/2017 | 1.1    | Criação do documento e estrutura básica | Jhonatan Alves |
| 30/05/2017 | 1.2    | Diagrama de casos de uso incluído | Jhonatan Alves |
| 31/05/2017 | 1.3    | Estruturação do Diagrama de Classes | Todos |
| 01/06/2017 | 1.4    | Primeira versão estável do Diagrama de Classes | Jhonatan Alves |
| 02/06/2017 | 1.5    | Revisão do diagrama e ajustes nos pontos de reutilização | Júlio Xavier | 
| 02/06/2017 | 1.6    | Linkagem com o documento de literatura e atualização do diagrama de casos de uso | Nicácio Arruda |
| 02/06/2017 | 1.7    | Diagrama Classes atualizado | Jhonatan Alves |
| 16/06/2017 | 1.8    | Diagrama Classes atualizado | Jhonatan Alves |
| 18/06/2017 | 1.9    | Especificação Implantação e Instalação | Gesiel Freitas| 
| 22/06/2017 | 2.0    | Detalhamento do padrão arquitetural | Júlio Xavier e Gesiel Freitas |
| 22/06/2017 | 2.1    | atualização do diagrama de classes | Júlio Xavier e Gesiel Freitas |

### 1. Introdução
<p align='justify'>O Documento de Arquitetura de Software tem como propósito fornecer a projeção e especificação da estrutura geral implementada no sistema, fornecendo todas as informações referentes ao controle da arquitetura, além de informações básicas sobre os requisitos arquiteturais e casos de uso presentes. Ele não se limita a apenas mostrar seu modelo arquitetural, mas também leva em consideração todo o sistema, sendo na fase de desenvolvimento ou na de uso do usuário.</p>

### 2.    Representação da Arquitetura
<p align='justify'>Neste projeto a arquitetura segue o padrão arquitetural definido pela comunidade mantenedora das  gems, <b>RubyGems</b>. O padrão deve ser seguido para que a gem possa ser publicada e ficar disponível para comunidade Ruby utilizá-la em seus projetos, ou seja, aceita no repositório global das gems hospedada em www.rubygems.org.</p>

<p align='justify'>Por ser uma arquitetura definida pela comunidade que a mantém, na qual é definida a estrutura de pastas e disposição dos arquivos, tanto de configuração como de implementação, optou-se por seguir tal convenção, até mesmo para facilitar a contribuição de outros desenvolvedores externos à equipe.
</p>

![Estrutura de uma gem](images/estrurura_gem.png "Estrurua de uma gem")<p align='center'>Figura 01 - Estrutura de uma gem</p>

<p align='justify'>A arquitetura foi desenvolvida com foco em um código bem estruturado, de fácil manutenção, reutilizável e que seja extensível sem a necessidade de grandes mudanças na estrutura da aplicação.</p>
<p>Um outro ponto relevante para a arquitetura é o empacotamento da gem, que segue as melhores praticas recomendadas pela comunidade</p>


### 3.    Metas e Restrições de Arquitetura
<p align='justify'>O <i>framework</i> tem como meta facilitar a conversão de medidas de forma simples em uma aplicação Ruby.</p>

### 4.    Visão de Casos de Uso
<p align='justify'>Para melhor compreensão do contexto e funcionamento do sistema foi criado um diagrama de casos de uso para visualização das funções básicas do <i>framework</i>. Para o desenvolvimento, porém, serão utilizados outros artefatos para guiá-lo.</p>

#### 4.1    Atores
Nesse sistema haverá dois atores: o desenvolvedor Ruby e o aplicação que consumirá o <i>framework</i>. O desenvolvedor projetará sua aplicação de forma que ela consuma recursos do <i>framework</i>.

#### 4.2    Realizações de Casos de Uso
[![UseCaseDiagram1.png](https://s9.postimg.org/kmtkww6v3/Use_Case_Diagram1.png)](https://postimg.org/image/8xpl8xfwb/)<p align='center'>Figura 02 - Diagrama de Casos de Uso.</p>


### 5. Diagrama de Classes

![Diagrama de Classes](images/ClassDiagramV4.png "Diagrama de Classes Atualizado")
    <p align='center'>Figura 03 - Diagrama de Classes.</p>

| Data       |  Versões anteriores                     |
|------------|-----------------------------------------|
| 02/06/2017 | [Versão 1](images/ClassDiagramV1.png)   |
| 02/06/2017 | [Versão 2](images/ClassDiagramV2.png)   |
| 22/06/2017 | [Versão 3](images/ClassDiagramV3.png)   |

### 6. Pontos de Reutilização

Acesse a nossa página de [**Literatura**](https://github.com/vinisilvacar/InoxConverter/wiki/Literatura)
para um material detalhado acerca dos **Frameworks** e **Reutilização de Software**

<p align='justify'>Este <i>framework</i> foi projetado com foco em reutilização e expansibilidade. Foram pensados dispositivos para que esses objetivos fossem contemplados. A seguir podemos ver como isso foi implementado no projeto de software.</p>

#### 6.1 Classe <i>Converter</i>
<p align='justify'>Nessa classe temos o coração da nossa aplicação. A princípio foram projetadas diversas classes que faziam a conversão de diversos tipos de unidades, porém com o amadurecimento do projeto foi possível notar que todas conversões seguiam um mesmo roteiro, diferindo apenas em suas taxas de conversão, independente das unidades e tipos de medidas envolvidas. A partir desse raciocínio chegamos à classe <i>Converter</i> que faz esse processo, mudando apenas as taxas de conversão. Isso possibilitou ser criada uma solução extremamente mais modularizada e expansível. Isso fica bastante evidente ao observarmos que basta uma classe filha ser adicionada com as taxas de conversão da nova medida para termos um novo tipo de conversão, inclusive sem necessitar da utilização de polimorfismo/sobrescrita no processo de conversão, caso as duas medidas tenham conversão direta.</p>

![Classe Converter](images/ConverterClass.png "Classe Converter")
<p align='center'>Figura 04 - Classe <i>Converter</i>.</p>

#### 6.2 Método <i>addUnit</i>
<p align='justify'>Esse método é mais um dispositivo de expansibilidade do <i>framework</i>, onde apenas com a chamada desse método é possível adicionar uma nova unidade de medida às existentes. Devido ao modo como o <i>framework</i> foi projetado, as operações para realizar uma conversão já estão definidas e são genéricas independente da unidade que se use, logo, para criar um novo tipo de conversão basta adicionar as informações da taxa de conversão e do nome da medida utilizando o método <i>addUnit</i>.

### 7.    Visão de Implantação
<p align='justify'>Ao final do projeto o <i>framework</i> desenvolvido deverá ser uma <i>gem</i> disponível para que desenvolvedores Ruby possam adicioná-la a seus projetos e consumir seus recursos através do gerenciador RubyGems.</p>

#### 7.1. RubyGems
<p>RubyGems é um gerenciador de pacotes para a linguagem Ruby que provê um formato padrão para a distribuição de programas Ruby e bibliotecas em um formato chamado de gem("jóia" do inglês), RubyGems foi criado por volta de 2003 e agora faz parte da biblioteca padrão do Ruby versão 1.9 ou superior.</p>
<p>Ele permite que você baixe facilmente, instale e use pacotes de software Ruby no seu sistema, e esse pacote é chamado de gem onde contém aplicações ou bibliotecas Ruby.</p>

#### 7.2. Publicação da InoxConverter no RubyGems

* <p align='justify'><b>Empacotar: </b>Para empacotar a gem é preciso rodar o comando</p> 
    <i>gem build inox_converter.gemspec<i/></p> 
<p align='justify'>Será gerando um arquivo inox_converter.gem</p>

* <p align='justify'><b>Registar uma conta em RubyGems: </b>Para que a gem possa ser publicada no repositorio oficial do ruby é preciso ter uma conta registrada, deve-se acessar o site www.rubygems.org e criar uma conta.</p>

* <p align='justify'><b>enviar a gem para o repositorio: </b>Após a conta ser criada basta rodar o comando </p>
    <i>gem push inox_converter.gem </i>
<p align='justify'>Digitar seu email e senha e pronto, se não tiver outra gem publicada com esse mesmo nome a inox_converter estará publicada no repositorio global.</p>

#### 7.3 Instalação
<p align='justify'>Após a gem ser publicada a inox_converter poderá ser utilizada em qualquer projeto que use a linguagem Ruby e poderá ser instalada de duas maneiras</p>

##### 7.3.1 Através do gemfile

<p align='justify'>Na pasta da aplicação Ruby, especifique a inox_converter como dependencia do seu projeto, junto com suas dependências.</p>

<p align='justify'><i>gem 'inox_converter' </i></p>
<p align='justify'>gem 'rest-client'</p>

<p align='justify'>Depois é só rodar o comando bundle install na raiz da aplicação.</p>


##### 7.3.2 Através do comando gem

<p align='justify'>Na pasta raiz da aplicação rodar o comando</p>

<p align='justify'><i>gem install inox_converter</i></p>
<p align='justify'><i>gem install rest-client</i></p>

<p align='justify'>Pronto a gem inox_converter estará pronta para uso.</p>





