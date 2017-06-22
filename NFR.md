|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------|
|01/06/2017| 1.0  | Listagem dos requisitos não-funcionais, estratégias, rascunho do NFR | Gesiel Freitas e Júlio Xavier |
|01/06/2017| 1.1  | Modelagem do NFR e especificação mais detalhada | Gesiel Freitas |
|22/06/2017| 2.0  | Atualização do framework e edição dos tópicos   | Gesiel Freitas |

## 1. Introdução

<p style="text-align: justify;">Um requisito não funcional segundo a IEEE pode ser entendido como os requisitos de que descrevem como o sistema irá fazer algo, mas não como fazer, em outras palavras estar diretamente ligado a satisfação do usuário ao utiliza-lo.</p>

## 2. Modelagem

![NFR-Framework](images/nfr_desenhoV2.jpg "NFR-Framework")


## 3. Especificações

### 3.1 Confiabilidade

* <p align='justify'><b>Precisão:</b> Esta propriedade visa garantir a precisão dos cálculos das conversões, uma vez que o framework não faz arrendondamentos de calcúlos por padrão, somente se o usuário quiser este arrendodamento o mesmo estará ciente desta operação, desse modo mantém-se a precisão de acordo com o que o usuário precisar.

* <p align='justify'><b>Disponibilidade:</b> Propriedade de o framework esta disponível para uso,  esta proproedade foi alcançada com a publicação da Inox Converter no repositorio global do RubyGems onde a mesma ficará disponível para uso através da sua instalação.

### 3.2 Usabilidade

* <p align='justify'><b>Aprendizagem:</b> Esta característica esta ligada ao uso, uma vez que faz-se uso do framework o usuário estará familiarizado com as funcionalidades do mesmo, este requisito de qualidade pode ser visto com a implementação do padrão Facade, onde o mesmo tira a complexidade de uso do sistema se comportando como uma fachada.


* <p align='justify'><b>Proteção contra erros do usuário:</b>	O Framework deve esta preparado para se proteger aos erros cometidos pelos usuários que o utilizaram, um bom exemplo de como essa caracteristica esta tratada no inox converter é para o caso de o usuário tentar usar uma moeda que não esta disponível para conversão, retornando o valor zero(0).</p>

### 3.3 Manutenibilidade


* <p align='justify'><b>Reusabilidade:</b>	A Reusabilidade é um atributo de qualidade presente na Inox converter por ser uma gem, a mesma pode ser usada em multiplas aplicações diferentes, bastando integrar a mesma ao seu projeto.</p>

## 4. Referências

NFR Framework - Disponível em:<http://jaejaneiro.orgfree.com/engsofnfr.pdf> acessado em 01 de junho de 2017.

