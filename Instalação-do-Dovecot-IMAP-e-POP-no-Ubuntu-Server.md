Dovecot é um servidor de IMAP e POP3 open source para sistemas Linux e UNIX, escrito primariamente com segurança em mente.
Para começarmos, vamos utilizar o seguinte comando de instalação:


`$ sudo apt-get install dovecot-imapd dovecot-pop3d`


Em seguida, reinicie o dovecot:


`$ sudo service dovecot restart`


![](https://imgur.com/XCAF5YC.png)


Você pode configurar o dovecot no diretório **/etc/dovecot/dovecot.conf**:


![](https://imgur.com/yeWOvAm.png)


Para testar se está tudo certo com o dovecot, utilize:
 

`telnet localhost pop3`


![](https://imgur.com/1rYZEVg.png)