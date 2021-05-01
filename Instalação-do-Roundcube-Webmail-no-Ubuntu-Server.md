# Roundcube

O Roundcube Webmail é um cliente IMAP gratuito e de código aberto baseado na web, escrito em PHP. Com sua interface de usuário intuitiva e semelhante a um desktop, o Roundcube oferece uma maneira fácil de verificar e gerenciar seus e-mails usando o navegador da web.

# Instalação e Configuração

Para realizar a instalação, deverá baixar os arquivos, extrair e mover para a pasta **/var/www/html/**, também vamos setar as permissões de acesso dos arquivos:


`$ wget https://github.com/roundcube/roundcubemail/releases/download/1.4.8/roundcubemail-1.4.8.tar.gz`


`$ tar -xvf roundcubemail-1.4.8.tar.gz`


`$ sudo mv roundcubemail-1.4.8 /var/www/html/roundcube`


`$ sudo chown -R www-data:www-data /var/www/html/roundcube/`


`$ sudo chmod 755 -R /var/www/html/roundcube/`

Feito isso, vamos criar a database, usuário e setar os privilégios:


`$ mariadb`


`MariaDB [(none)]> CREATE DATABASE roundcube DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;`


`MariaDB [(none)]> CREATE USER roundcubeuser@localhost IDENTIFIED BY 'password';`


`MariaDB [(none)]> GRANT ALL PRIVILEGES ON roundcube.* TO roundcubeuser@localhost;`


`MariaDB [(none)]> flush privileges;`


`MariaDB [(none)]> quit;`


Agora vamos importar a database:
 

`$ sudo mysql roundcube < /var/www/html/roundcube/SQL/mysql.initial.sql`


Vamos criar uma virtual host no apache, para isso execute o comando:


`$ sudo nano /etc/apache2/sites-available/roundcube.conf`


Agora adicione o seguinte codigo:


<VirtualHost *:80>
 

 ServerName tecmint.com


  DocumentRoot /var/www/html/roundcube/


  ErrorLog ${APACHE_LOG_DIR}/roundcube_error.log


  CustomLog ${APACHE_LOG_DIR}/roundcube_access.log combined


  <Directory />


    Options FollowSymLinks


    AllowOverride All


  </Directory>


  <Directory /var/www/html/roundcube/>


    Options FollowSymLinks MultiViews


    AllowOverride All


    Order allow,deny


    allow from all


  </Directory>


</VirtualHost>


Depois de feito é só habilitar o virtual host e reiniciar o apache:


`$ sudo a2ensite roundcube.conf`


`$ sudo systemctl reload apache2`


Depois de reiniciado, vamos acessar a configuração do Roundcube, no seguinte modo: 


`http://yourdomain.com/roundcube/installer/`


Dê next para seguir a configuração:
![](https://imgur.com/qUjsXr1.png)


Agora, configure a database como foi criado no começo:
![](https://imgur.com/8dPavII.png)


Depois de configurado, você pode ver as configurações no seguinte diretório **/var/www/html/roundcube/config**: 
![](https://imgur.com/wO9Z3C2.png)


Em seguida, você pode realizar um teste enviando e-mails dentro do seu gerenciador:
![](https://imgur.com/REpYUaC.png)


Depois de instalado, vamos remover a pasta installer dentro do diretório do roundcube:


`$ sudo rm /var/www/html/roundcube/installer/ -r`


Agora é só acessar o seu link e digitar usuário e senha:


`http://yourdomain.com/roundcubemail/`


![](https://imgur.com/fsFd992.png)


Essa é sua pagina principal:


![](https://imgur.com/jAw7UPx.png)


Agora vamos criar um usuário e definir sua senha, usando os seguintes comandos:


`$ sudo useradd myusername`


`$ sudo passwd myusername`

