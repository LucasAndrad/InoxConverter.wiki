
## Histórico de Revisão
| Data       | Versão | Descrição                          | Autor             |
|------------|--------|------------------------------------|-------------------|
| 29/05/2017 | 1.0    | Análise da problemática            | Júlio, Nicácio, Gesiel, Jhonatan |
| 29/05/2017 | 1.1    | Criação do documento e estrutura básica | Jhonatan Alves |
| 30/05/2017 | 1.2    | Atualização da introdução | Jhonatan Alves |
| 30/05/2017 | 1.3    | Diagrama de casos de uso incluído | Jhonatan Alves |
| 31/05/2017 | 1.4    | Estruturação do Diagrama de Classes | Todos |
| 01/06/2017 | 1.5    | Primeira versão estável do Diagrama de Classes | Jhonatan Alves |
| 02/06/2017 | 1.6    | Revisão do diagrama e ajustes nos pontos de reutilização | Júlio Xavier | 
| 02/06/2017 | 1.7    | Linkagem com o documento de literatura e atualização do diagrama de casos de uso | Nicácio Arruda |
| 02/06/2017 | 1.8    | Diagrama Classes atualizado | Jhonatan Alves |
| 16/06/2017 | 1.9    | Diagrama Classes atualizado | Jhonatan Alves |

### 1. Introdução
<p align='justify'>O Documento de Arquitetura de Software tem como propósito fornecer a projeção e especificação da estrutura geral implementada no sistema, fornecendo todas as informações referentes ao controle da arquitetura, além de informações básicas sobre os requisitos arquiteturais e casos de uso presentes. Ele não se limita a apenas mostrar seu modelo arquitetural, mas também leva em consideração todo o sistema, sendo na fase de desenvolvimento ou na de uso do usuário.</p>

### 2.    Representação da Arquitetura
<p align='justify'>Neste projeto a arquitetura terá como objetivo estruturar e guiar a criação de um <i>framework</i> na linguagem Ruby, resultando em uma <i>gem</i>. A arquitetura foi desenvolvida com foco em um código bem estruturado, de fácil manutenção, reutilizável e que seja extensível sem a necessidade de grandes mudanças na estrutura da aplicação.</p>

### 3.    Metas e Restrições de Arquitetura
<p align='justify'>O <i>framework</i> tem como meta facilitar a conversão de medidas de forma simples em uma aplicação Ruby.</p>

### 4.    Visão de Casos de Uso
<p align='justify'>Para melhor compreensão do contexto e funcionamento do sistema foi criado um diagrama de casos de uso para visualização das funções básicas do <i>framework</i>. Para o desenvolvimento, porém, serão utilizados outros artefatos para guiá-lo.</p>

#### 4.1    Atores
Nesse sistema haverá dois atores: o desenvolvedor Ruby e o aplicação que consumirá o <i>framework</i>. O desenvolvedor projetará sua aplicação de forma que ela consuma recursos do <i>framework</i>.

#### 4.2    Realizações de Casos de Uso
[![UseCaseDiagram1.png](https://s9.postimg.org/kmtkww6v3/Use_Case_Diagram1.png)](https://postimg.org/image/8xpl8xfwb/)<p align='center'>Figura 01 - Diagrama de Casos de Uso.</p>


### 5. Diagrama de Classes

![Diagrama de Classes](images/ClassDiagramV3.png "Diagrama de Classes Atualizado")
    <p align='center'>Figura 02 - Diagrama de Classes.</p>

| Data       |  Versões anteriores                     |
|------------|-----------------------------------------|
| 02/06/2017 | [Versão 1](images/ClassDiagramV1.png)   |
| 02/06/2017 | [Versão 2](images/ClassDiagramV2.png)   |

### 6. Pontos de Reutilização

Acesse a nossa página de [**Literatura**](https://github.com/vinisilvacar/InoxConverter/wiki/Literatura)
para um material detalhado acerca dos **Frameworks** e **Reutilização de Software**

<p align='justify'>Este <i>framework</i> foi projetado com foco em reutilização e expansibilidade. Foram pensados dispositivos para que esses objetivos fossem contemplados. A seguir podemos ver como isso foi implementado no projeto de software.</p>

#### 6.1 Classe <i>Converter</i>
<p align='justify'>Nessa classe temos o coração da nossa aplicação. A princípio foram projetadas diversas classes que faziam a conversão de diversos tipos de unidades, porém com o amadurecimento do projeto foi possível notar que todas conversões seguiam um mesmo roteiro, diferindo apenas em suas taxas de conversão, independente das unidades e tipos de medidas envolvidas. A partir desse raciocínio chegamos à classe <i>Converter</i> que faz esse processo, mudando apenas as taxas de conversão. Isso possibilitou ser criada uma solução extremamente mais modularizada e expansível. Isso fica bastante evidente ao observarmos que basta uma classe filha ser adicionada com as taxas de conversão da nova medida para termos um novo tipo de conversão, inclusive sem necessitar da utilização de polimorfismo/sobrescrita no processo de conversão, caso as duas medidas tenham conversão direta.</p>

![Classe Converter](images/ConverterClass.png "Classe Converter")
<p align='center'>Figura 03 - Classe <i>Converter</i>.</p>

#### 6.2 Método <i>addUnit</i>
<p align='justify'>Esse método é mais um dispositivo de expansibilidade do <i>framework</i>, onde apenas com a chamada desse método é possível adicionar uma nova unidade de medida às existentes. Devido ao modo como o <i>framework</i> foi projetado, as operações para realizar uma conversão já estão definidas e são genéricas independente da unidade que se use, logo, para criar um novo tipo de conversão basta adicionar as informações da taxa de conversão e do nome da medida utilizando o método <i>addUnit</i>.

### 7.    Visão de Implantação
<p align='justify'>Ao final do projeto o <i>framework</i> desenvolvido deverá ser uma <i>gem</i> disponível para que desenvolvedores Ruby possam adicioná-la a seus projetos e consumir seus recursos.</p>
