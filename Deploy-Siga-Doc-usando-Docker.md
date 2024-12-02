Utilizando SO ubuntu 20.04 lts server
--------------------------------------

#### Ajustes sugeridos para o sistema operacional

A Timezone padrão do servidor deve ser modificada para a região em que estamos.

```
sudo dpkg-reconfigure tzdata
```
No menu escolha, por exemplo, America e posteriormente Sao_Paulo.

O arquivo /etc/timezone exibe o fuzo horário escolhido com o comando anterior.
```
cat /etc/timezone
```
```
America/Sao_Paulo
```

Adicionado o idioma Português do Brasil e instale os pacotes de idiomas em português.

```
sudo dpkg-reconfigure locales
```
No menu, selecione as opções:
```
en_US.ISO-8859-1
en_US.UTF-8
pt_BR.ISO-8859-1
pt_BR.UTF-8
```
Escolha pt_BR.UTF-8 como opção padrão. O comando abaixo exibe a configuração:

```
locale -a
```
```
C
C.UTF-8
en_US
en_US.iso88591
en_US.utf8
POSIX
pt_BR
pt_BR.iso88591
pt_BR.utf8
```

Instalação do Docker
--------------------

```
sudo -s
```

```
curl -ssl https://get.docker.com | sh
```
Verificar se o docker está rodando

```
docker ps
```
O resultado deve ser parecido com este
```
CONTAINER ID        IMAGE               COMMAND             CREATED         STATUS              PORTS               NAMES
```
Instalação do docker-compose

```
curl -L https://github.com/docker/compose/releases/download/v2.22.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
```
Dar permissões de execução para o docker-compose
```
chmod +x /usr/local/bin/docker-compose
```
Clonar o repositório siga

&nbsp;
É recomendável estar posicionado em /var

&nbsp;
Abaixo deste diretório vai ser criada a estrutura do siga-docker
```
git clone https://github.com/projeto-siga/siga-docker.git siga-docker
```
Dar permissão de execução para o script

```
chmod a+x start-sigadoc-linux.sh
```
Executar o script

```
./start-sigadoc-linux.sh
```

Escolher a release com a opção 1 e depois com a opção 2, executar e passar o parâmetro quando solicitado

release/11.5


Para acessá-lo, aponte o navegador Google Chrome para http://localhost:8080/siga

Faça login com ZZ99999/Password1 e já poderá ver o Siga funcionando.
