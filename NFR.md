|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------|
|01/06/2017| 1.0  | Listagem dos requisitos não-funcionais, estratégias, rascunho do NFR | Gesiel Freitas e Júlio Xavier |
|01/06/2017| 1.1  | Modelagem do NFR e especificação mais detalhada | Gesiel Freitas |

## 1. Introdução

<p style="text-align: justify;">Um requisito não funcional segundo a IEEE pode ser entendido como os requisitos de que descrevem como o sistema irá fazer algo, mas não como fazer, em outras palavras estar diretamente ligado a satisfação do usuário ao utiliza-lo.</p>

## 2. Modelagem

![NFR-Framework](images/nfr_desenho.jpg "NFR-Framework")


## 3. Especificações

### 3.1 Confiabilidade
* <p align='justify'><b>Tolerância a Falhas:</b> Esta propriedade permite que após falhas em alguns de seus componentes (módulos) o framework continue operando.</p>

* <p align='justify'><b>Integridade:</b> Esta propriedade visa garantir a precisão dos cálculos das conversões.

* <p align='justify'><b>Disponibilidade:</b> Propriedade de o framework estar disponível para uso, sempre que possível, se adequando as atualizações do ruby.

### 3.2 Usabilidade
* <p align='justify'><b>Aprendizagem:</b> Esta característica esta ligada ao uso, uma vez que faz-se uso do framework o usuário estará familiarizado com as funcionalidades do Framework.

* <p align='justify'><b>Operabilidade:</b>	O Framework deve se manter funcional dentro dos requisitos estabelecidos para seu perfeito uso.

* <p align='justify'><b>Proteção contra erros do usuário:</b>	O Framework deve esta preparado para se proteger aos erros cometidos pelos usuários que o utilizaram.</p>

### 3.3 Manutenibilidade

* <p align='justify'><b>Modularidade:</b> O Framework é dividido em partes, onde estas partes são responsáveis por determinada ação especifica do sistema facilitando sua manitenção.</p>

* <p align='justify'><b>Reusabilidade:</b>	Pode ser acoplado novos valores para conversão, como novas funcionalidades.</p>

## 4. Referências

NFR Framework - Disponível em:<http://jaejaneiro.orgfree.com/engsofnfr.pdf> acessado em 01 de junho de 2017.

