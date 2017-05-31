## 1. Política de Branch

### 1.1 Branch master

A branch master é considerada como a branch de produção, dessa forma, ela deve conter a versão mais estável possível da aplicação. 

### 1.3 Branches de funcionalidade

#### 1.3.1 Estórias de usuário

As branchs para desenvolvimento das estórias de usuário devem ser criadas a partir da branch master e quando a implementação for finalizada, deve ser realizado merge com a branch [master]().

Os nomes das branches de caso de uso devem seguir o padrão: ```USID-NomeDaEstoria```. Por exemplo: a branch da estoria que possui ID 01 e nome "Converter Comprimento" deverá ser: ```US01-ConverterComprimento```.

## 2. Política de commit

### 2.1 Mensagem do commit

A mensagem do commit deve ser escrita em inglês e deve respeitar o seguinte padrão:

```Shell
[US01] Description
```
