# Produksjonsmiljø på cirkus
Applikasjonen har en apache og en uwsgi-instans på cirkus. Disse finnes hhv i 

`/etc/uwsgi/apps-availible/fg-beta.samfundet.no.ini`

`/etc/apache2/sites-availible/fg-beta.samfundet.no.conf`

For å starte uwsgi-instansen på nytt (altså, restarte django på folkemunne) kan man gjøre 

`touch /var/www/samfundet.no/fg-beta/reload`

# Database
Databasen er opprettet med

`createuser --no-superuser fg_prod_owner`

`createdb --if-not-exists fg_web_2019`

`psql fg_web_2019`

`ALTER USER fg_web_2019 WITH ENCRYPTED PASSWORD '<passord>';`

`GRANT ALL PRIVILEGES ON DATABASE fg_web_2019 TO fg_web_owner;`