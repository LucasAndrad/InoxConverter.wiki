|Data      |Versão|Modificações                                         |Autor            |
|----------|------|-----------------------------------------------------|-----------------|
|31/05/2017| 1.1 | Criação do documento | Júlio Xavier | 

## 1. Política de Branch

### 1.1 Branch master

A branch master é considerada como a branch de produção, dessa forma, ela deve conter a versão mais estável possível da aplicação. 

### 1.3 Branches de funcionalidade

#### 1.3.1 Estórias de usuário

As branchs para desenvolvimento das estórias de usuário devem ser criadas a partir da branch master e quando a implementação for finalizada a branch master deve ser integrada através de merge e depois de verificada a estabilidade, deve-se realizar merge da branch na master.

Os nomes das branches de caso de uso devem seguir o padrão: ```USID-NomeDaEstoria```. Por exemplo: a branch da estoria que possui ID 01 e nome "Converter Comprimento" deverá ser: ```US01-ConverterComprimento```.

## 2. Política de commit

### 2.1 Mensagem do commit

A mensagem do commit deve ser escrita em inglês e deve respeitar o seguinte padrão:

```Shell
[US01] Description
```

## 3. Monitoramento de atividades

### 3.1 Trello

Para o monitoriamento de atividades a equipe vai usar um Kanban no Trello. No Kanban  constam as atividades que devem ser feitas (to do), as que já estão em andamento (doing) e as que já foram concluídas (done). Além disso é possível acompanhar o progresso de uma atividade em andamento e seus respectivos responsáveis. 
