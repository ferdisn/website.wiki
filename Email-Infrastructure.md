Original note from Google Keep:

***
Dovecot replication
http://blog.le-vert.net/?p=160 

Tutorial basic mail
https://www.rosehosting.com/blog/mailserver-with-virtual-users-and-domains-using-postfix-and-dovecot-on-a-centos-6-vps/

Relayhost postfix utk smtp2go
https://www.smtp2go.com/setupguide/postfix/

IMAPS
https://www.rosehosting.com/blog/set-up-ssl-encrypted-connection-in-postfix-dovecot-and-apache/

IMAPS
STARTTLS di port 587
no auth di port 25
opportunistic di port 25

gedein ukuran mail
***
connect SSH Tunnel untuk PgAdmin `ssh -L 5433:localhost:5432 root_bellatrix`

https://wiki.gentoo.org/wiki/Complete_Virtual_Mail_Server/Postfix_to_Database

http://shirkerphp.blogspot.co.id/2013/10/howto-rebuild-postfix-with.html

reject_unknown_client akan menolak semua mail dari IP yang tidak punya PTR record. Simsalabim berkurang drastis.

variable untuk setting query postfix http://www.postfix.org/pgsql_table.5.html

REASSIGN OWNED https://www.postgresql.org/docs/8.2/static/sql-reassign-owned.html buat mindahin right ke user yang bener
