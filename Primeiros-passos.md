### ##1ª Passo 

Para o inicio, deve ser necessário criar o usuário 'bkp' em sua Mikrotik, para isso pode se ultilizar o ambiente gráfico disponibilizado pelo Winbox, ou colar o comando abaixo no terminal do router:

> /user add name=bkp password=SUASENHAAQUI comment="Usuario de Backup do Sistema" group=full

Vale ressaltar que a permissão do usuário deve ser full para que o mesmo tenha os privilégios necessários para gerar os arquivos de backup.

### ##2ª Passo 

Em seu servidor Linux que vai ser adicionado o script, baixe o mesmo e o mova para o diretório: 

> /opt/Backup_Script/ 

Esse foi o diretório usado como base para o desenvolvimento do script.

### ##3ª Passo

Caso você ainda não possua instalado, instale o serviço ssh em seu servidor, em distribuições Debian pode ser usado com permissões de root, o seguinte comando:

> apt install ssh -y

Com o serviço SSH instalado vá no diretório:

> 	cd /root/.ssh/

Caso o diretório não exista, o mesmo pode ser criado com o comando:

> 	mkdir -p /root/.ssh/

Após criado e acessado, iremos gerar uma chave que permitirá que o Servidor acesse os Mikrotiks sem a necessidade de digitar usuário e senha.
Para gerar usaremos o comando abaixo no diretório /root/.ssh/:
	
> 	ssh-keygen -t dsa
	
O mesmo irá solicitar algumas informações adicionais que não existe a necessidade de serem preenchidas, pode apenas se apertar enter até que a chave seja gerada e lhe apresente uma mensagem de sucesso na tela, será algo do tipo:

> +---[DSA 1024]----+ <br>
> |    .            | <br>
> |     = .         | <br>
> |    E B o        | <br>
> |     * X o       | <br>
> |    o * S        | <br>
> |   . o o +       | <br>
> |    .   . .      | <br>
> |       o o       | <br>
> |        +        | <br>
> +-----------------+ <br>


Caso apareça essa randomart image, significa que sua chave foi gerada com sucesso.
