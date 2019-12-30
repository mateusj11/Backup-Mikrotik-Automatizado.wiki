Alterado por Matheus J, ultilizando como base um código encontrado na internet em: https://thiagoferreira.net/index.php/2015/06/17/backup-automatico-de-mikrotik-em-maquina-com-linux-backup-local/ 
Todo o crédito da ideia Inicial a Thiago Ferreira por postar na internet seu código para que a todas pudessem ultilizar.


O código tem como objeitvo gerar backups de Roteadores Mikrotik (http://mikrotik.com) de forma automaziada, no qual o administrador de redes tenha apenas que adicionar o usuário 'bkp' em uma nova rb, e adicionar seu ip no arquivo de endereços que o script usa como base para que o código possa efetuar o backup sempre que a rotina for executada.