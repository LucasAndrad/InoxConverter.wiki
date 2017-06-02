
## Histórico de Revisão
| Data       | Versão | Descrição                          | Autor             |
|------------|--------|------------------------------------|-------------------|
| 29/05/2017 | 1.0    | Criação do documento e estrutura básica | Jhonatan Alves |
| 30/05/2017 | 1.1   | Atualização da introdução | Jhonatan Alves |
| 30/05/2017 | 1.2   | Diagrama de casos de uso incluído | Jhonatan Alves |
| 01/05/2017 | 1.3    | Primeira versão estável do Diagrama de Classes | Jhonatan Alves |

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

 ![Diagrama de Caso de Uso](images/UseCaseDiagram.png "Diagrama de Caso de Uso (1.0)")
    Figura 01 - Diagrama de Casos de Uso.


### 5 Diagrama de classes

![Diagrama de Classes](images/ClassDiagram.png "Diagrama de Classes Atualizado")

### 6.    Visão de Implantação
<p align='justify'>Ao final do projeto o <i>framework</i> desenvolvido deverá ser uma <i>gem</i> disponível para que qualquer desenvolvedor Ruby possa adicioná-la ao seu projeto e consumir seus recursos.</p>
