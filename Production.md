# Production environment on cirkus
Applikasjonen har en apache og uwsgi-instans på cirkus.

For å starte uwsgi-instansen på nytt (altså, restarte django på folkemunne) kan man gjøre 

`touch /var/www/samfundet.no/fg-beta/reload`