### É possível ver todas as propriedades possíveis de serem alteradas no sistema acessando:
```
https://sua_url_siga/sigaex/api/v1/test
```

### Não permite adicionar arquivos com as seguintes extensões (Por padrão bloqueia além destes, arquivos .pdf) 
```
<property name="sigaex.arquivosAuxiliares.extensoes.excecao" value=".bat,.exe,.sh,.dll"/>
```

### Remove aviso de base teste em algumas telas do sistema
```
<property name="siga.base.teste" value="false"/>
```

### Ajusta URL Base do Sistema
```
<property name="siga.base.url" value="https://siga.suacidade.rs.gov.br"/>
```

### Se não for utilizar o Workflow é preciso desabilitar
```
<property name="sigawf.ativo" value="false"/>
```

### Mostra na página inicial que o ambiente é oficial
```
<property name="siga.ambiente" value="prod"/>
```

### Ajusta o caminho para autenticar documentos e não ficar localhost
```
<property name="sigaex.autenticidade.url" value="https://siga.suacidade.rs.gov.br/sigaex/public/app/autenticar"/>
```

### Remove o aviso que a base é de teste na tela do usuário trocar senha
```
<property name="siga.versao.teste" value="false"/>
```

### Estampa acima do nome do subscritor, após assinado - documento assinado eletronicamente - 
```
<property name="sigaex.assinatura.estampar" value="true"/>
```
