Cronjob für das Aufrufen und speichern von Content aus dem Web.
```
sudo crontab -e
```
wichtig das **sudo**, da ansonsten nur befehle ausgeführt werden können die ohne Freigabe möglich sind.

```
*/1 * * * * wget -O  /home/www-data/httpdocs/FOLDER/data.xml http://URL/PATH/data.xml
```
Der eigentliche Eintrag in der Job-Tabelle.