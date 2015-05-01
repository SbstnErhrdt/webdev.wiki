```
Min   Hour  Day   Mon   Weekday
*     *     *     *     *  BEFEHL
-     -     -     -     -
|     |     |     |     |
|     |     |     |     +----- Wochentag (0 - 7) 
|     |     |     +------- Monat (1 - 12)
|     |     +--------- Tag (1 - 31)
|     +----------- Stunde (0 - 23)
+------------- Minute (0 - 59)

# Ausführung jede Minute

*\1 * * * BEFHEL
```

Cronjob für das Aufrufen und speichern von Content aus dem Web.
```
sudo crontab -e
```
wichtig das **sudo**, da ansonsten nur befehle ausgeführt werden können die ohne Freigabe möglich sind.

```
*/1 * * * * wget -O  /home/www-data/httpdocs/FOLDER/data.xml http://URL/PATH/data.xml
```
Der eigentliche Eintrag in der Job-Tabelle.

