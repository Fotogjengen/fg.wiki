# Production environment on cirkus
Applikasjonen har en apache og en uwsgi-instans på cirkus. Disse finnes hhv i 

`/etc/uwsgi/apps-availible/fg-beta.samfundet.no.ini`

`/etc/apache2/sites-availible/fg-beta.samfundet.no.conf`

For å starte uwsgi-instansen på nytt (altså, restarte django på folkemunne) kan man gjøre 

`touch /var/www/samfundet.no/fg-beta/reload`

