O Postfix é um Agente de Transferência de E-mail (MTA) de código aberto popular que pode ser usado para rotear e entregar e-mails em um sistema Linux.

Para instalar, execute o seguinte comando:


`$ sudo apt-get install postfix`

Durante a instalação, algumas mensagens de configuração surgirá, a primeira será a de General type of mail configuration, escolha "Internet Site":


![General type of mail configuration](https://imgur.com/Ck74QnP.png)


A próxima é a System mail name, use seu domínio:


![System mail name](https://imgur.com/bEPcrZv.png)


Em seguida, Root and postmaster mail recipient, selecione a conta de destino dos emails:


![Root and postmaster mail recipient](https://imgur.com/Yhlp7Wu.png)


Other destinations to accept mail for é o destino dos emails que o postfix aceitará:


![Other destinations to accept mail for](https://imgur.com/1QgRdTf.png)


Escolha se vai sincronizar os emails, Force synchronous updates on mail queue: 


![Force synchronous updates on mail queue?](https://imgur.com/TVogC2z.png)


Local networks é uma lista que o servidor está prestes a transmitir: 


![Local networks](https://imgur.com/L3dfcV2.png)


Mailbox size limit, isso pode ser usado para limitar o tamanho das mensagens:


![Mailbox size limit](https://imgur.com/mnnrUUg.png)


Selecione o protocolo: 


![Internet protocols to use](https://imgur.com/AMe54bl.png)


Depois de instalado, você pode localizar as configurações do postfix em **/etc/postfix/main.cf**.
Verifique a versão e se o postfix está ativo com os seguintes comandos:


`$ postconf mail_version`


`$ sudo systemctl status postfix`


![Postfix status](https://imgur.com/NZSzIIt.png)


# Testar Postfix


Para testar o Postfix, use o seguinte comando: 


`$ telnet gmail-smtp-in.l.google.com 25`


Se a resposta for a seguinte, seu Postfix está prontinho:


![](https://imgur.com/seLXTOK.png)